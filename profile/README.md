<p align="center">
  <img src="./assets/subrail-logo-160.png" width="96" height="96" alt="SubRail logo" />
</p>

<h1 align="center">SubRail</h1>
<p align="center"><b>An open recurring-payments protocol on Stellar.</b></p>

<p align="center">
  <a href="https://github.com/subrail-protocol/subrail-contracts/actions"><img src="https://img.shields.io/github/actions/workflow/status/subrail-protocol/subrail-contracts/ci.yml?branch=main&label=contracts%20CI" alt="contracts CI status"></a>
  <a href="https://github.com/subrail-protocol/subrail-contracts/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
  <a href="https://drips.network"><img src="https://img.shields.io/badge/funding-Drips-6C5CE7.svg" alt="Funded via Drips"></a>
</p>

---

Merchants define billing plans. Subscribers authorize capped, non-custodial pull-payments against them. Think **"Stripe Billing as a public protocol"** — automatic recurring charges where the subscriber, not the merchant, holds the power, and no company sits in the middle taking a cut or writing the rules.

## The problem

Auto-billing today runs on trust in a company, not on trust in a system:

- **Subscribers hand over open-ended charging power.** Once your card is on file, there's no on-chain, enforceable limit to what a merchant *could* charge — you're relying on their good behavior and your bank's dispute process after the fact.
- **Cancelling is deliberately hard.** Retention flows, "call us to cancel," dark patterns — because the merchant controls the mechanism.
- **Card rails don't reach everyone.** In much of the world — including large parts of Nigeria and other emerging markets — recurring card billing barely works. Businesses fall back to WhatsApp payment reminders and bank-transfer screenshots, manually, every single month.
- **Every intermediary takes a cut and sets terms.** Stripe, Paystack, and similar platforms solve the mechanics but insert themselves as the authority over both sides of the relationship.

## How SubRail is different

- **The subscriber sets a hard per-period cap.** A charge above it is impossible at the protocol level — not a policy, a constraint the contract enforces.
- **Plans are immutable.** What you agreed to can never silently change. A merchant can stop offering a plan, but never mutate it under existing subscribers.
- **One-click cancel, instant refund.** Cancelling returns the full unused balance immediately. No retention flow, no waiting.
- **Permissionless settlement.** Anyone can run a keeper and call `charge()`. Every safety property — the cap, the schedule, the grace period — is enforced by the contract itself, not by trusting whoever calls the function.
- **Non-custodial by design.** Funds sit in a per-subscription balance the subscriber controls and can withdraw at any time; SubRail never takes custody beyond what's needed for the next payment.

## A concrete example

1. A merchant creates a plan: **$5/month**, with a 7-day grace period.
2. A subscriber subscribes, setting their own cap: *"this merchant may charge me at most $5, once per month — never more."* They deposit $15 upfront (three months' cover).
3. On day 0, the first $5 moves immediately. Balance: $10.
4. 30 days later, a keeper (anyone, running a simple script) calls `charge()`. The contract checks the date, checks the cap, moves $5. Balance: $5.
5. If the merchant's contract tried to charge $6 instead, or tried to charge twice in the same period, the call fails outright — not because of a policy, because the contract's math doesn't allow it.
6. The subscriber decides to cancel. One transaction. The remaining $5 is refunded to their wallet immediately.

No dashboard login, no support ticket, no company in between deciding whether the cancellation "goes through."

## Why Stellar

- **Sub-cent fees and ~5 second finality** — recurring billing means frequent settlement; the fee and latency profile of most L1s makes that impractical at real-world scale.
- **Native asset support** — stablecoins and fiat-pegged assets exist as first-class Stellar assets, not wrapped tokens, which matters for a protocol meant to feel like everyday money.
- **Soroban's resource-metered execution** makes permissionless keeper calls (`charge()` being callable by anyone) economically predictable rather than a gas-auction free-for-all.
- **Stellar's existing footprint in payments and remittances**, especially across Africa, aligns with where recurring on-chain billing is most needed and least served today.

## The protocol, in three repos

| Repo | What it is |
| --- | --- |
| [`subrail-contracts`](https://github.com/subrail-protocol/subrail-contracts) | Soroban smart contracts — the on-chain rulebook: plans, subscriptions, billing state machine. |
| [`subrail-api`](https://github.com/subrail-protocol/subrail-api) | NestJS backend — event indexer, keeper worker that triggers due charges, merchant REST API, webhooks. |
| [`subrail-web`](https://github.com/subrail-protocol/subrail-web) | Next.js frontend — merchant dashboard and subscriber portal, Stellar Wallets Kit integration. |

```
merchant ──[create_plan]──> Plan (immutable price/interval/grace)
subscriber ──[subscribe: cap + optional lifetime ceiling + deposit]──> Subscription
keeper ──[charge, permissionless]──> price moves balance → merchant, once per period
subscriber ──[deposit / withdraw / pause / resume / cancel]──> full control
```

Full subscription state machine, contract API reference, and local dev/deploy instructions live in the [`subrail-contracts` README](https://github.com/subrail-protocol/subrail-contracts#readme).

## License

MIT across all repos.
