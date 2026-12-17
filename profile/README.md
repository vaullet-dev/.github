# Vaullet

Vaullet is a wallet core that apps and game servers call directly. Every cent keeps its type: cash, bonus, or held. One
core serves several domains, and we start with iGaming.

> **Status, December 2026:** we are redesigning Vaullet from the ground up, and we haven't built the new design yet. The
> earlier version still runs at [vaullet.dev](https://vaullet.dev).

**Start here:** [the new design](https://github.com/vaullet-dev/architecture#readme), with the main picture, the
decisions and the open questions.

## Repositories

| Repository | What it holds |
|---|---|
| [architecture](https://github.com/vaullet-dev/architecture) | The new design, and the documents of the earlier version |
| [wallet-ledger-service](https://github.com/vaullet-dev/wallet-ledger-service) | Earlier version: balances and holds |
| [wallet-transaction-service](https://github.com/vaullet-dev/wallet-transaction-service) | Earlier version: debits and credits |
| [wallet-auth-service](https://github.com/vaullet-dev/wallet-auth-service) | Earlier version: accounts and staff |
| [backend-common](https://github.com/vaullet-dev/backend-common) | Earlier version: shared Java libraries |
| [gitops](https://github.com/vaullet-dev/gitops) | The cluster that runs vaullet.dev |
| [web](https://github.com/vaullet-dev/web) | The vaullet.dev page |

## Licence

**© 2026 Predrag Arsić. All rights reserved.** Published for reading and evaluation. Brief quotation with attribution is
fine; reproducing these documents, or building from them commercially, is not. The same terms apply across every
repository in this organisation.

Ask if you want to do something the licence does not cover.
