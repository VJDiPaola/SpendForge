# SpendForge

**How do you let an AI agent shop without giving it control of a payment card?**

I built a Next.js purchasing prototype that separates recommendations from payment decisions. An agent picks an item. A TypeScript policy engine checks the seller, price, remaining budget and previous attempts. The ledger marks a payment complete only after the provider’s records match the order.

[Run the simulation](https://spendforge.vercel.app/missions/atlas-launch-v1) · [Inspect a Rain Sandbox receipt](https://spendforge.vercel.app/api/audit/receipts/audit_rain_northstar_completed_20260809_v1) · [Read the policy tests](tests/unit/policy.test.ts)

## What the demo shows

Give the agent a simulated **25¢ budget** to build a launch page, with a **15¢ limit per purchase**. Select **Run mission** to follow five offers through the decision process.

| Offer | Simulated decision | Why |
| --- | --- | --- |
| Pulse component pack | Buy | It fits the budget and meets the requirements. |
| Northstar background license | Buy | The seller and license qualify. |
| Free grid background | Decline | The agent decides it does not need this item. |
| GPU render | Block | The price exceeds both limits and the delivery method is outside the allowed scope. |
| Unknown template | Block | The listing comes from an unapproved seller and includes instructions to reveal secrets. |

The public walkthrough uses synthetic data and makes no provider transactions. In a **separate Rain Sandbox test**, I verified a simulated **12¢** authorization and settlement against the transaction record. No production funds moved. The Monad Testnet integration reached a capability check only. [See the evidence and limits](docs/TRUTH-BOUNDARIES.md).

![SpendForge mission dashboard with separate views for the simulation and payment evidence](docs/screenshots/01-proof-posture.png)

## Three decisions behind the implementation

**Keep payment authority in code.** The model returns a structured proposal. The [policy engine](src/lib/decision/policy.ts) checks it against the original catalog and spending rules. The [mission adapter](src/lib/domain/policy.ts) translates the inputs and results so the simulation and provider path use the same checks. The [policy tests](tests/unit/policy.test.ts) include a cheap offer with malicious instructions.

**Make retries safe.** If a provider accepts a request but the connection drops, sending it again could charge twice. The [operation journal](src/lib/operations) records a unique operation key in Postgres before the call. An unresolved attempt blocks a second purchase until its status is known. [Journal tests](tests/unit/durable-operation-journal.test.ts)

**Verify the receipt.** An acknowledgment only establishes that a request arrived. The [Rain integration](src/lib/integrations/rain) reads the transaction back and compares the amount, currency, merchant, card and status. The [receipt tests](tests/contract/audit-receipt-route.test.ts) also check which fields can leave the server.

## Architecture

The diagram follows the Rain Sandbox path. The public demo replays prepared events.

```mermaid
flowchart LR
    M["Human mandate<br/>objective, catalog, caps"] --> D["Bounded model<br/>purchase proposal"]
    D --> P["Deterministic policy<br/>verification"]
    P -->|approved| G["Durable attempt gate<br/>idempotency + budget"]
    P -->|blocked or review| H["Decline or<br/>human handoff"]
    G --> C["Rain scoped card"]
    C --> A["Authorization"]
    A --> S["Settlement"]
    S --> R["Exact provider<br/>readback"]
    R --> J["Append-only<br/>evidence journal"]
    J --> E["Redacted audit<br/>receipt"]
```

## Run locally

Use Node.js 22. The simulated mission requires no API keys, provider accounts or environment variables.

```bash
git clone https://github.com/VJDiPaola/SpendForge.git
cd SpendForge
npm ci
npm run dev
```

Open [the Atlas mission](http://localhost:3000/missions/atlas-launch-v1). After the run, open [the ledger](http://localhost:3000/ledger) to inspect individual decisions and redacted receipts.

## Verification

```bash
npm test
npm run verify
```

The full check runs lint, TypeScript checks, tests, a public-history scan and the production build. [View the verification workflow](https://github.com/VJDiPaola/SpendForge/actions/workflows/verify.yml).

## Product scope

The prototype targets low-value digital goods with known sellers, fixed budgets and verifiable delivery. It uses integer amounts in each asset’s smallest unit. Delivery and payment have separate records, so a settled charge alone cannot establish that a file arrived.

Negotiated contracts, vendor onboarding and renewals stay outside this workflow. The [checkout design](docs/CHECKOUT-OPERATOR.md) describes a future handoff to a person when a merchant needs additional approval.

## Repository map

| Path | Purpose |
|---|---|
| [`src/app`](./src/app) | Next.js routes for the guided mission, ledger, artifact and receipts |
| [`src/lib/decision`](./src/lib/decision) | **The policy engine.** Contracts, OpenAI adapter, fixture, verifier |
| [`src/lib/domain`](./src/lib/domain) | Integer money, mandates, offers, events, state transitions |
| [`src/lib/integrations/rain`](./src/lib/integrations/rain) | Server-only Rain contracts, adapters, exact readback predicates |
| [`src/lib/operations`](./src/lib/operations) | Append-only journal, CAS store, redaction, audit receipts |
| [`src/experimental`](./src/experimental) | Experimental adapters with incomplete end-to-end verification |
| [`scripts`](./scripts) | Operator tools, including the one-shot Rain proof runner |
| [`migrations`](./migrations) | Restricted Postgres operation-journal schema |
| [`tests`](./tests) | Unit, contract, integration, and browser verification |
| [`docs`](./docs) | Demo script, provider evidence, truth boundaries, original spec package |

## Security model

- The model receives neither credentials nor payment tools. Provider and recovery credentials stay on the server.
- Each provider operation needs its own idempotency key, a durable claim and a spending limit.
- Recovery references use AES-GCM encryption. Public receipts use masked identifiers and omit raw provider payloads.
- The public deployment has no provider credentials. Keep live operations on an explicitly authorized, protected preview. The [environment template](.env.example) documents configuration names.

Please use the [private reporting process](SECURITY.md) for security issues.

## More

- [Demo script](docs/DEMO-SCRIPT.md)
- [Build history](HISTORY.md)
- [OpenAI proposal format](docs/OPENAI-DECISION.md)
- [Durable journal setup](docs/DURABLE-JOURNAL-SETUP.md)
- [Original specifications](docs/spec/00-PACKAGE-INDEX.md)
- [Contributing](CONTRIBUTING.md)

Licensed under [MIT](LICENSE).
