<div align="center">

# Vaullet

**A closed-loop stored-value wallet platform — architecture first, ledger second, everything else on purpose.**

![Java 21](https://img.shields.io/badge/Java-21-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot 3](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)

![ADRs](https://img.shields.io/badge/ADRs-12_(1_superseded)-4c1?style=flat-square)
![Open items](https://img.shields.io/badge/open_items-25_tracked-orange?style=flat-square)
![Ledger tests](https://img.shields.io/badge/ledger_tests-10_passing-4c1?style=flat-square)
![Licence](https://img.shields.io/badge/licence-all_rights_reserved-lightgrey?style=flat-square)

```
        ╭────────────╮╭────────────╮╭────────────╮
        │    CASH    ││   BONUS    ││  LOYALTY   │
    ╭───┴────────────┴┴────────────┴┴────────────┴───╮
    │           V  A  U  L  L  E  T                  │
    │        available · held · withdrawable         │
    ╰────────────────────────────────────────────────╯
```

</div>

---

Money enters by top-up, lives as a balance on an internal ledger, is spent inside one operator's
ecosystem, and may be withdrawn. That is the machinery behind a game economy's purchased and earned
currency, a marketplace's seller balances, or a loyalty programme's stored value.

Vaullet is sold **single-tenant** — one Kubernetes cluster per customer, no `tenant_id`, no shared
infrastructure — and **modular**: the seven sellable modules are contract line items, and a module
the customer did not buy has no pod, no schema and no consumer group.

**This is a portfolio project, built to production-grade B2B standards.** The goal is an architecture
that survives review by a senior engineer — so the decisions are written down in full, the
contradictions between them are tracked with IDs, and the part that decides money is implemented and
under test.

---

## Start here

| | Repository | What you get |
|---|---|---|
| 📐 | **[architecture](https://github.com/vaullet-io/architecture)** | The system: 14 services, 6+1 databases, event topology, deployment model, market positioning |
| 🧾 | **[12 decision records](https://github.com/vaullet-io/architecture/blob/main/docs/adr/README.md)** | Every choice argued, several argued *against* the obvious option, one superseded |
| ⚖️ | **[wallet-ledger-service](https://github.com/vaullet-io/wallet-ledger-service)** | ADR-004 as running code — check-and-reserve, typed money, append-only journal, 10 tests |
| 🔍 | **[Open items register](https://github.com/vaullet-io/architecture/blob/main/docs/adr/TODO.md)** | 25 unresolved items with IDs — 4 of them blocking. Nothing swept under the rug |

**If you read one document**, read
[ADR-004 — Atomic Balance Reservations](https://github.com/vaullet-io/architecture/blob/main/docs/adr/004-atomic-balance-reservations.md).
**If you read one file of code**, read
[`V1__ledger.sql`](https://github.com/vaullet-io/wallet-ledger-service/blob/main/src/main/resources/db/migration/V1__ledger.sql) —
the correctness argument is the schema.

---

## The hook: a lock that never locked

[ADR-001](https://github.com/vaullet-io/architecture/blob/main/docs/adr/001-distributed-locking-for-balance-consistency.md)
specified Redis distributed locking to prevent overdrafts. Reviewing it *before* implementation, the
lock turned out to guard a balance **read**, while the **write** happened asynchronously in another
service, after the lock was released.

An account holds €100. Two withdrawals of €60 arrive 50 ms apart — not even concurrent:

| t | Request A | Request B | Ledger |
|---|---|---|---|
| 1 ms | reads balance: **€100** | — | €100 |
| 2 ms | €100 ≥ €60 → **approve** | — | €100 |
| 4 ms | releases lock | — | €100 |
| 51 ms | — | reads balance: **€100** | €100 |
| 52 ms | — | €100 ≥ €60 → **approve** | €100 |
| ~200 ms | ledger consumes A | | €40 |
| ~250 ms | | ledger consumes B | **−€20** |

[ADR-004](https://github.com/vaullet-io/architecture/blob/main/docs/adr/004-atomic-balance-reservations.md)
replaced it. `available = posted − held`; check-and-reserve is one Postgres transaction; and

```sql
CONSTRAINT account_not_overdrawn CHECK (posted_balance - held_total >= 0)
```

turns an overdraft into a **schema violation** rather than a race the application has to win. Redis
left the correctness path entirely.

Nothing had been implemented and nothing had to be migrated. The mistake cost an afternoon, because
the reasoning was written down plainly enough to be checked and found wrong. **That is what a decision
record is for** — and the reason this organisation had an architecture repository before it had a line
of code.

### The trace is now a test

```
OverdraftTest
  ✓ two withdrawals 50ms apart cannot both be approved — the exact ADR-001 trace
  ✓ eight concurrent withdrawals against a balance that funds one — exactly one wins
  ✓ the database refuses an overdraft even when the application logic is wrong
  ✓ the journal is append-only — an UPDATE silently changes nothing
  ✓ settlement is idempotent — a redelivered event cannot double-post
  ✓ DEBT is an obligation, not a funding source
  ✓ promotional money spends before cash, and only cash is withdrawable
  ✓ a retried reserve returns the existing hold, never a second one
  ✓ the caller sets the hold lifetime, within the deployment's ceiling
  ✓ releasing a hold returns the funds and writes no journal entry

Tests run: 10, Failures: 0, Errors: 0, Skipped: 0
```

Real Postgres via Testcontainers, JDBC rather than an ORM — because an ORM would hide exactly the
statements that have to be reviewed.

---

## The rule that shapes everything

> *A synchronous dependency makes a component core. Optional functionality communicates only through
> events.*

```mermaid
flowchart TD
    OP([Operator backend]):::ext

    subgraph CORE["CORE — always deployed, synchronous"]
        direction LR
        TX["Transaction Service<br/><i>orchestrator</i>"]
        AUTH["Auth"]
        FRAUD["Fraud Detection"]
        LIM["Limits"]
        LEDGER[("Vaullet — the ledger<br/><b>check-and-reserve</b>")]
    end

    KAFKA{{"Kafka"}}:::infra

    subgraph SELLABLE["SELLABLE — any subset, event-driven only"]
        direction LR
        BONUS["Bonus ⭐"]
        LOY["Loyalty"]
        REF["Referral"]
        SUB["Subscription"]
        RISK["Risk Mgmt"]
        NOTIF["Notification"]
        ETL["Reporting ETL"]
    end

    OP -->|REST| TX
    TX --> AUTH
    TX --> FRAUD
    TX --> LIM
    TX ==>|"POST /v1/reservations"| LEDGER

    TX -.->|transaction.*.v1| KAFKA
    LEDGER -.->|ledger.*.v1| KAFKA
    KAFKA -.-> BONUS & LOY & REF & SUB & RISK & NOTIF & ETL
    BONUS -.->|rewards.value-granted.v1| KAFKA
    KAFKA -.-> LEDGER

    classDef ext fill:none,stroke-dasharray:4 3
    classDef infra fill:none
```

Every solid line is synchronous and every solid line ends in a core component. Nothing in the
SELLABLE box is reachable by a solid line — which is why **all 2⁷ = 128 subsets of modules are valid
by construction**, and why the CI matrix collapses from 128 builds to 9. A consumer group that is not
deployed costs nothing; no caller ever gets a connection error for a module the customer did not buy.

The double line is the one that decides money.
([ADR-005](https://github.com/vaullet-io/architecture/blob/main/docs/adr/005-module-composition-and-deployment-topology.md))

---

## What the architecture actually decides

- **Typed money.** Balances are per-grant buckets — `CASH`, `BONUS`, `LOYALTY`, `REFERRAL`, `DEBT` —
  each with its own `withdrawable` flag, expiry and spend priority. A single scalar cannot express
  *"€100, of which €60 is promotional credit with conditions still outstanding."* With no rewards
  module deployed, every account has one `CASH` bucket and the model degrades to a plain balance.
- **Enablement is build-time, not a runtime flag.** *"Not installed"* is demonstrable to a regulator;
  *"flag is false"* requires trusting runtime state.
- **The wire contract outlives its bindings.** Event schemas are authored JSON Schema registered
  `FULL_TRANSITIVE`, with Java and TypeScript generated from them — because a field removed in `v3`
  still exists in retained messages.
- **Identity is not written here.** Keycloak per cluster; Vaullet keeps an account anchor and nothing
  else, so the seven-year ledger is never keyed on a foreign, mutable subject claim.
- **Repositories build; Git deploys.** Immutable image tags, per-cluster Argo CD pulling only its own
  path — the trust direction points outward, and nothing reaches into a licensed operator's cluster.
- **Linkerd over Istio, on arithmetic.** ~30 sidecars per cluster is 300–600 MB under Linkerd versus
  1.5–3 GB under Istio — per customer, permanently.

---

## Technology

Every choice below is argued in an ADR rather than assumed.

| Layer | Stack | The reason it is there |
|---|---|---|
| **Services** | Java 21 · Spring Boot 3 | Virtual threads suit a system that is mostly waiting on Postgres and Kafka |
| **System of record** | PostgreSQL | One `SELECT … FOR UPDATE` and two `CHECK` constraints — an overdraft is a schema violation, not a race |
| **Event backbone** | Apache Kafka | Not just transport: it is what makes modules removable |
| **Cache / limits** | Redis | Deliberately *not* on the correctness path — it was, under the superseded ADR-001, and that was the bug |
| **Search** | Elasticsearch | Fraud pattern search; flagged as a cost worth revisiting rather than defended |
| **Identity** | Keycloak, per cluster | MFA, brute-force detection and OIDC conformance are not things to write yourself |
| **Contracts** | JSON Schema + registry · springdoc-openapi · oasdiff | A breaking change to a published version fails the build |
| **Errors** | RFC 9457 Problem Details | Stable machine-readable codes, one catalogue |
| **Platform** | Kubernetes · Helm · Terraform · Argo CD · Linkerd | One cluster per customer; isolation *is* the cluster boundary |
| **Supply chain** | cosign · SBOM · immutable tags | Images signed, signatures verified at admission |
| **Observability** | Prometheus · Grafana · ELK · Jaeger | `vaullet.reconciliation.mismatch.count` must be zero |

---

## Market value

A **closed-loop stored-value wallet** is a distinct product from a payment gateway (which moves money
between parties and holds none) and from an open-loop card programme (which spends anywhere on a card
network). Value is preloaded, held on an internal ledger, spent inside one ecosystem, sometimes
withdrawn.

**The technical comparables**

| Product | Shape | Relation to Vaullet |
|---|---|---|
| **Formance** | Open-source programmable double-entry ledger, with a *programmable wallets* product built on **holds** | Closest analogue to ADR-004 — the same reservation model, arrived at independently |
| **TigerBeetle** | Purpose-built financial accounting database, very high throughput | What ADR-004's Alternative 3 becomes at scale — a candidate to sit *under* this, not beside it |
| **Fragment**, **Twisp** | Ledger APIs | Ledger primitives without domain logic |
| **Modern Treasury** | Payment operations plus a ledger | Broader scope, US bank-rail oriented |

**The markets that need one**, all running largely the same machinery

| Domain | Examples | Fit |
|---|---|---|
| **Game economies** | Xsolla, Tilia | Strongest fit — "purchased currency" vs "earned, non-cashable currency" *is* the bucket model with `withdrawable` |
| **Retail loyalty** | Starbucks app | Canonical closed-loop stored value: preload, earn, redeem |
| **Super-apps & delivery** | Ride and delivery wallets | Top-up + credits + referral; the Referral and Loyalty modules map directly |
| **Marketplace payouts** | Seller balances | Holds and rolling reserves map onto the reservation model |

**Where this sits**: the ledger correctness of a Formance or TigerBeetle, with the promotional
mechanics that platforms in those markets normally bolt on afterwards — deployed single-tenant, per
operator, with the modules that operator bought.

**What it is not**: not an open-loop card issuer, not a payment gateway or PSP (it consumes rails, it
does not provide them), not a KYC/AML vendor, not an FX or remittance engine. It holds value and moves
it inside one operator's boundary; it does not move money between parties.

---

## Status

| | |
|---|---|
| **Architecture** | 12 ADRs, 1 superseded, reconciled against each other in a pre-implementation review |
| **Ledger** | ADR-004 implemented — schema, reserve/release/balance, 10 tests against real Postgres |
| **Next** | `contracts-common` — authored event schemas, per-domain artifacts |
| **Open items** | [25 tracked](https://github.com/vaullet-io/architecture/blob/main/docs/adr/TODO.md) — 19 open, 6 deferred with triggers, 4 blocking |

The open-items register is deliberately public. An architecture with no unresolved questions has
either shipped or is not being honest.

---

## Licence

**© 2026 Predrag Arsić. All rights reserved.** Published for reading and evaluation. Brief quotation
with attribution is fine; reproducing these documents, or building from them commercially, is not.
The same terms apply across every repository in this organisation.

Ask if you want to do something the licence does not cover.
