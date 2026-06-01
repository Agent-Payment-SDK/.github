# Agent-Payment-SDK

**No agent payment moves without resolved authority.**

The Agent Payment SDK gates every AI-agent payment behind a governance decision. Before money moves, the action is checked for admissibility — purpose, scope, spend limits, delegated authority — and a signed Evidence Pack™ is emitted. Strong-Customer-Authentication aware.

- **Decision before execution.** Every agent action is checked for admissibility — purpose, scope, and delegated authority — *before* it runs.
- **Signed Evidence Pack™ after.** No payment executes without an admissibility verdict and a signed Evidence Pack™.
- **An open wire contract, not a black box.** The request/response shape is a published, versioned contract under Apache-2.0. TypeScript · Python.
- **Runtime-agnostic.** The SDK speaks a published contract; the decision runtime is KYE Protocol™. Verify every record from public keys alone — no access to internals required.

## What it is — and isn't

- **It is** a client for the *published governance contract*: your agent proposes an action, the SDK returns an admissibility verdict and a verifiable Evidence Pack™.
- **It is not** the governance mechanism. This repository publishes the **contract surface** only (schemas, client types, examples). How decisions are computed and how evidence is signed are **not** part of this repository.

## Install

```bash
npm install @agent-sdk/agent-payment-sdk        # TypeScript / JavaScript
pip install agent-agent-payment-sdk             # Python
```

## Shape

```ts
const verdict = await client.authorizePayment(action);
// verdict.admissibility → "admissible" | "refused"
// verdict.evidencePack  → signed, replay-verifiable from public keys
if (verdict.admissibility === "admissible") { /* proceed */ }
```

## Links

- Home: https://agentpaymentsdk.com
- Ecosystem: https://kyeprotocol.com
- License: Apache-2.0

_Part of the KYE Protocol™ Agentic Governance™ ecosystem._
