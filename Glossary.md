# Glossary

Canonical definitions for all Invarians concepts.
These definitions are the reference for all documentation, articles, and integrations.

---

## On-Chain Execution Context

An on-chain execution context is a cryptographically signed attestation of the structural regime of a blockchain at a given time.

It answers the question: "Is this chain operating within its normal structural parameters?"

An execution context contains:
- `l1_regime`: S1D1 | S1D2 | S2D1 | S2D2 — structural regime of the L1 chain
- `l2_regime`: S1D1 | S1D2 | S2D1 | S2D2 — structural regime of the L2 chain
- `bridge_state`: BS1 | BS2 — operational state of the bridge
- `signature`: Ed25519 — cryptographic proof of integrity

Autonomous agents consume an execution context before executing on-chain operations.

*The execution context is delivered internally as a signed `proof_of_execution_context` field, accessible via `ctx.proof` in the SDK.*

---

## Structural Regime (SxDx)

A structural regime describes the operating state of a blockchain over a structural time window (~1 hour). It is not an event. It is a certified state of the infrastructure substrate.

Derived from two independent axes:

- **τ (tau)** — structural rhythm: block production cadence and continuity
- **π (pi)** — demand pressure: economic load on the chain

Four regimes exist:

| Regime | τ | π | Reading |
|--------|---|---|---------|
| S1D1 | Normal | Normal | Nominal — infrastructure operating within baseline |
| S1D2 | Normal | Elevated | Demand surge — L1 absorbing economic pressure |
| S2D1 | Degraded | Normal | **Structural stress without economic signature** |
| S2D2 | Degraded | Elevated | Systemic congestion — all layers under load |

---

## S2D1 — The Invisible Failure Mode

S2D1 is the most operationally significant regime for autonomous agents.

It describes structural stress (S2) without apparent demand pressure (D1). No gas spike. No fee monitor alert. The chain appears calm at the surface.

S2D1 has been observed during:
- Ethereum Merge
- Ethereum Shanghai upgrade
- Solana outages

No fee monitor or gas tracker detects S2D1. Invarians is the only instrument that surfaces this regime through structural invariant measurement.

An agent acting during S2D1 without a certified execution context is acting on incomplete information.

---

## Infrastructure-Aware Agent

An infrastructure-aware agent is an autonomous on-chain agent that consumes a certified execution context before deciding to execute, defer, or reroute.

An infrastructure-aware agent does not rely solely on gas price. It reads the structural regime of the infrastructure it operates on.

```python
ctx = client.get_execution_context(l1="ethereum", l2="arbitrum")

if ctx.proof.l1_regime == "S1D1" and ctx.proof.bridge_state == "BS1":
    agent.proceed()
else:
    agent.defer(reason=ctx.proof.pattern_key)
```

---

## Bridge State (BSx)

The operational state of a cross-chain bridge, measured independently from the L1/L2 structural regime.

Bridge state is measured on a shorter window (5–15 min polling) because bridges can transition from healthy to congested faster than a structural regime change.

| State | Meaning |
|-------|---------|
| BS1 | Bridge operational — relay latency and message backlog within nominal range |
| BS2 | Bridge degraded — latency or backlog exceeding baseline thresholds |

---

## Stale Policy

An attestation becomes stale when the oracle has not refreshed its data within the expected window.

| Status | Age | Action |
|--------|-----|--------|
| OK | < 1h | `ok` — proceed normally |
| STALE | 1h–2h | `caution` — use with awareness |
| STALE | > 2h | `wait` — do not act on this attestation |

---

## Pattern Reference

The Pattern Reference is a historical record of all 32 possible execution contexts (4 L1 regimes × 4 L2 regimes × 2 bridge states), with observed frequencies and documented events for each combination.

It is non-prescriptive. The agent reads the execution context, consults the Pattern Reference, and applies its own policy.

| L1 State | Frequency (ETH) | Documented events |
|----------|----------------|-------------------|
| S1D1 | 95.4% | Baseline |
| S2D1 | 3.0% | ETH Merge, Shanghai, SOL outages |
| S1D2 | 1.7% | DeFi Summer, NFT Mania, ETF March 2024 |
| S2D2 | 0.2% | Maximum systemic congestion |

---

## τ and π — The two measurement axes

The SxDx regime is derived from two independent axes, measured separately and combined to produce a four-state classification.

**τ (tau) — Structural rhythm**

Block production cadence and continuity. Measures whether the chain is producing blocks at its expected rate with expected finalization patterns.

τ is not gas price. τ is not mempool depth. A degraded τ (S2) can occur with no visible economic signature — no fee spike, no congestion visible to end users.

**π (pi) — Demand pressure**

Economic load on the chain: transaction volume, fee pressure, and demand relative to calibrated baseline.

π can be elevated (D2) while τ remains healthy (S1). This is the typical demand surge scenario (DeFi activity, NFT events, ETF-driven flows).

---

---

## Technical Reference — API & Code

Internal field names and identifiers used in the Invarians API, SDK, and backend services.
These names are stable and will not change in the API contract.
They differ deliberately from the public product terminology.

---

### `proof_of_execution_context` — API field

The JSON field in the Invarians API response that carries the signed execution context attestation.

**This is not a consensus mechanism.** The name does not refer to Proof of Work, Proof of Stake, or any blockchain consensus protocol. In Invarians, "proof" designates a cryptographically signed, independently verifiable certified record — specifically the structural regime and bridge state certified at the moment of query.

| Term | Value |
|------|-------|
| Public term | On-chain execution context |
| API field | `proof_of_execution_context` |
| SDK access | `ctx.proof` · `ctx.proof.l1_regime` · `ctx.proof.bridge_state` |

---

### `oracle_status` — API field

An Invarians API field indicating the freshness state of the attestation at the moment of response.

**This is not a blockchain oracle.** Invarians does not operate as a decentralized oracle network (such as Chainlink or Band Protocol). Invarians reads on-chain data via RPC and delivers certified attestations to off-chain agents. The term "oracle" in `oracle_status` is an internal Invarians denomination referring to the data collection and attestation service — not a decentralized oracle node.

| Value | Meaning |
|-------|---------|
| `"OK"` | Attestation is fresh — data age within threshold (under 1 hour) |
| `"STALE"` | Data age exceeds threshold — see `stale_action` for recommended behavior |

---

### `regime` vs `state`

Two distinct technical terms for two distinct measurement types.

| Field | Applies to | Window | Values |
|-------|-----------|--------|--------|
| `l1_regime`, `l2_regime` | L1 and L2 chains | ~1 hour | S1D1 · S1D2 · S2D1 · S2D2 |
| `bridge_state` | Bridges only | 5–15 min | BS1 (nominal) · BS2 (degraded) |

The terminology is intentional: bridges transition faster than structural regimes. Different words reflect different measurement scales.

---

### `attestation` — API object

The complete signed payload delivered by the Invarians API for a single chain. Encompasses the execution context, the signature, the timestamp, and the freshness metadata (stale policy).

Contains: `proof_of_execution_context` · `oracle_status` · `stale_action` · `issued_at` · `expires_at` · `signature`

Stale states: `ok` (<1h) · `caution` (1–2h) · `wait` (>2h)

Expired attestations remain cryptographically verifiable via `/verify`.

---

### `invarians-oracle` — Backend service

The internal name of the Invarians backend service responsible for collecting on-chain data, computing structural regimes, and delivering signed attestations via the API.

**Not a decentralized oracle network.** The term "oracle" here refers to the Invarians data collection and attestation service — a centralized backend that reads public on-chain data via RPC and certifies the structural state it observes. Decentralization via Chainlink Functions is on the roadmap for Q4 2026.

---

*Canonical definitions · [invarians.com/glossary.html](https://invarians.com/glossary.html)*
