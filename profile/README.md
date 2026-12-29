# Vaullet

Vaullet is a wallet, promo, fidelity and referral system for betting platforms and online shops. Many tenants share one
platform, and each one sets its own rules. We start with betting platforms.

> **Status, December 2026:** we are redesigning Vaullet from the ground up, and we haven't built the new design yet. The
> earlier version still runs at [vaullet.dev](https://vaullet.dev).

**Start here:** [the new design](https://github.com/vaullet-dev/architecture#readme), with the main picture, the
decisions and the open questions.

## How the new services talk

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vaullet-dev/architecture/master/docs/design/service-calls-dark.svg">
  <img alt="Game providers and banks reach the transaction service through the adapter. The user and transaction services call each other and the wallet service, and Referral, Fidelity, Promo and notifications use the message relay" src="https://raw.githubusercontent.com/vaullet-dev/architecture/master/docs/design/service-calls-light.svg">
</picture>

The [architecture page](https://github.com/vaullet-dev/architecture/blob/master/arch.md#how-the-services-talk)
explains the picture.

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
