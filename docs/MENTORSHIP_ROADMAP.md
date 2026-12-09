# Roadmap de Mentoria — `me-wallet` (.NET + SQL Server)

> **Regra de Ouro (Zero Vibecoding):** O mentor explica os conceitos, arquiteturas, modos de falha bancários e passa micro-passos guiados (um por vez). **O desenvolvedor escreve o código e o T-SQL.** Ao concluir cada passo/desafio, o mentor realiza um **Code Review rigoroso estilo Staff Engineer de Fintech**.

---

## Stack & Arquitetura Alvo

- **Linguagem / Plataforma:** .NET (C#) — Clean Architecture pragmática / Modular Monolith (`Domain`, `Application`, `Infrastructure`, `Api`, `UnitTests`, `IntegrationTests`)
- **Banco de Dados:** **SQL Server 2022 (T-SQL)** — SQL-first com migrations explícitas + Dapper (`Microsoft.Data.SqlClient`) e/ou EF Core com controle explícito de transações
- **Testes:** xUnit + **Testcontainers (`Testcontainers.MsSql`)** (SQL Server real — nunca banco *InMemory* para testar transações, locks e isolamento)
- **Ambiente:** Docker Compose

```mermaid
flowchart LR
    API["ASP.NET Core API<br/>(Idempotency + Validation)"] --> APP["Application Layer<br/>(Use Cases + UoW)"]
    APP --> DOM["Domain Layer<br/>(Money, Ledger Rules)"]
    APP --> INFRA["Infrastructure<br/>(T-SQL / Repos / Outbox)"]
    INFRA --> SQL[("SQL Server<br/>ACID + Locks + Ledger")]
    INFRA --> WORKER["Background Worker<br/>(Outbox + Reconciliation)"]
    WORKER --> SQL
```

---

## Progresso dos Módulos

| Módulo | Tema Principal | Conceitos de Fintech & .NET | Conceitos de SQL Server (T-SQL) | Status |
| :--- | :--- | :--- | :--- | :--- |
| **M0** | Fundação & Setup | Estrutura da Solution, Docker (SQL Server), Migrations, Testes | Conexão `Microsoft.Data.SqlClient`, schemas, migrations T-SQL | 🟡 Em andamento |
| **M1** | Dinheiro & Partidas Dobradas | `Money` Value Object, arredondamento bancário, Double-Entry Ledger, imutabilidade | `DECIMAL(19,4)` vs `MONEY` (armadilha!), `DATETIMEOFFSET`/`DATETIME2`, Clustered vs Non-Clustered PK, `CHECK`, Filtered Unique Index | 🟡 Em andamento |
| **M2** | T-SQL Profundo & Performance | Extrato bancário, consultas analíticas, paginação por cursor | CTEs, Window Functions (*running balance*), `CROSS APPLY`, Índices Clustered/Non-Clustered/`INCLUDE`, Key Lookup, `SET STATISTICS IO, TIME ON`, Execution Plans | ⬜ Pendente |
| **M3** | Concorrência, Locks & ACID | Prevenção de *Double Spending*, Deadlocks, Optimistic vs Pessimistic Locking | Locking padrão (S/U/X) vs **RCSI** & **SNAPSHOT**, Isolation Levels, `WITH (UPDLOCK, ROWLOCK)`, `ROWVERSION`, ordenação determinística de locks | ⬜ Pendente |
| **M4** | Idempotência & Resiliência | `Idempotency-Key`, payload hashing, HTTP semantics (`409`/`422`), retries seguros | `UNIQUE` constraints, tratamento de `SqlException` (`2627` e `2601`), atomicidade chave + ledger | ⬜ Pendente |
| **M5** | Fluxos Bancários Reais | Saldo Disponível vs Bloqueado (*Hold/Capture/Void*), tarifas multi-perna, Estornos (*Reversals*) | Projeção de saldo materializado vs Ledger, `CHECK (Balance >= 0)`, integridade transacional | ⬜ Pendente |
| **M6** | Mensageria Confiável | Dual-Write Problem, **Transactional Outbox** & **Inbox Pattern** | Filas concorrentes no SQL Server com `WITH (UPDLOCK, READPAST, ROWLOCK)` | ⬜ Pendente |
| **M7** | Reconciliação, Auditoria & Segurança | Job de reconciliação contábil, Audit Trail, masking de PII, OpenTelemetry/Logs | Queries de invariantes globais, parâmetros tipados (evitar SQL Injection e *Plan Cache Bloat* / *Implicit Conversion*), noções de SQL Server Ledger | ⬜ Pendente |
| **M8** | Testes de Rigor Bancário | Concorrência sob carga (`Task.WhenAll`), Testcontainers MsSql, simulação de falhas | Validação real de locks, deadlocks (erro `1205`) e rollback | ⬜ Pendente |

---

## Detalhamento dos Marcos

### M0 & M1 — Fundação, Dinheiro e Partidas Dobradas (Double-Entry Ledger)
- **Por que isso importa na banca:** Um sistema financeiro nunca sobrescreve histórico. Todo centavo que entra em uma conta precisa ter saído de outra ($\sum \text{Débitos} = \sum \text{Créditos}$).
- **Entregáveis:**
  1. Estrutura inicial do projeto `me-wallet` + `docker-compose.yml` com SQL Server 2022.
  2. Script T-SQL (`001_create_ledger_schema.sql`) modelando `Accounts`, `LedgerTransactions` e `LedgerEntries` com tipos seguros, índices conscientes e constraints defensivas.
  3. Value Object `Money` em C# com testes unitários cobrindo precisão, moedas diferentes e arredondamento bancário (`MidpointRounding.ToEven`).

### M2 — T-SQL Profundo & Tuning para Sistemas Financeiros
- **Foco:** Dominar T-SQL além do CRUD e entender como o SQL Server armazena e lê páginas de dados.
- **Entregáveis:**
  1. Query de **extrato com saldo acumulado** (*Running Balance*) usando Window Functions.
  2. Query de **reconciliação** por transação e global (CTEs + `GROUP BY` + `HAVING`).
  3. Criação de índices Non-Clustered com `INCLUDE` eliminando *Key Lookups* e análise com `SET STATISTICS IO, TIME ON` + Execution Plan.

### M3 — Concorrência, ACID e Prevenção de *Double Spending*
- **Foco:** Provar na prática como um código sem controle de concorrência perde dinheiro e dominar o modelo de locks e versionamento do SQL Server.
- **Entregáveis:**
  1. Teste automatizado disparando 20 saques/transferências simultâneas contra o mesmo saldo.
  2. Implementação de lock pessimista com `WITH (UPDLOCK, ROWLOCK)` + ordenação determinística de `AccountId` para evitar Deadlock (erro `1205`) em transferências A→B e B→A simultâneas.
  3. Comparação prática com **Optimistic Concurrency** usando `ROWVERSION` + `READ_COMMITTED_SNAPSHOT`.

### M4 — Idempotência Ponta a Ponta
- **Foco:** Garantir *Exactly-Once* diante de timeouts, retries de rede e cliques duplos.
- **Entregáveis:**
  1. Tabela `IdempotencyKeys` e persistência atômica dentro da mesma transação do ledger.
  2. Detecção de conflito de payload (mesma chave com valor/destino diferente) + captura de `SqlException` (`2627` / `2601`).
  3. Testes simulando replay e requisições simultâneas com a mesma `Idempotency-Key`.

### M5 — Operações Financeiras Completas (Holds, Fees e Reversals)
- **Foco:** Modelar o ciclo real de pagamentos bancários.
- **Entregáveis:**
  1. Fluxo de **Reserva (Hold)** → **Captura** ou **Liberação (Void)** separando saldo disponível de saldo bloqueado.
  2. Transferência P2P com cobrança de tarifa (lançamento de 3 pernas no ledger).
  3. **Estorno (Reversal)** imutável (sem `UPDATE`/`DELETE` em lançamentos).

### M6 — Transactional Outbox & Inbox
- **Foco:** Integrar com mensageria/sistemas externos sem perder nem duplicar eventos.
- **Entregáveis:**
  1. Tabela `OutboxMessages` gravada na mesma transação ACID do ledger.
  2. Background Worker em .NET consumindo mensagens em paralelo com `WITH (UPDLOCK, READPAST, ROWLOCK)`.
  3. Endpoint de webhook de depósito usando **Inbox Pattern**.

### M7 — Reconciliação, Auditoria & Observabilidade
- **Foco:** Operação segura e auditável em produção.
- **Entregáveis:**
  1. Serviço de reconciliação detectando qualquer divergência entre saldo materializado e soma do ledger.
  2. Logs estruturados com `CorrelationId` sem vazamento de PII e queries T-SQL blindadas contra *Implicit Conversion* (ex.: `NVARCHAR` vs `VARCHAR` matando índice).
  3. Limites transacionais e proteções da API.

### M8 — Bateria Final de Caos e Rigor Bancário
- **Foco:** Suíte completa de testes de integração com `Testcontainers.MsSql` simulando carga concorrente, estornos, retries, deadlocks e checagem automática das invariantes contábeis ao final de cada cenário.

---

## Ponto Atual (Handoff)

- **Ritmo combinado:** micro-passos guiados (um por vez, com comandos e explicação do porquê), zero vibecoding.
- **Passo atual:** **M0/M1 — Passo 1** (criar a Solution `MeWallet` com os 6 projetos, referências Clean Architecture e validar `dotnet build`).
- **Próximo passo:** **Passo 2** — criar `docker-compose.yml` com SQL Server 2022 e testar a conexão.
