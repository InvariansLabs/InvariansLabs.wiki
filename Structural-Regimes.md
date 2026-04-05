# Structural Regimes

A structural regime is the certified operating state of a blockchain over a ~1 hour window.

It is derived from two independent axes: **τ (structural rhythm)** and **π (demand pressure)**.

---

## The two axes

### τ — Structural rhythm

τ measures block production cadence and continuity. It captures whether the chain is producing blocks at its expected rate, with expected finalization patterns.

τ is **not** gas price. τ is not mempool depth. τ is the physical rhythm of the chain.

A degraded τ (S2) can occur with no visible economic signature — no fee spike, no congestion visible to end users.

### π — Demand pressure

π measures the economic load on the chain: transaction volume, fee pressure, and demand relative to baseline.

π can be elevated (D2) while τ remains healthy (S1). This is the typical DeFi demand surge scenario.

---

## The four regimes

### S1D1 — Nominal

τ: Normal · π: Normal

The chain is operating within its structural baseline. Block production is regular. Economic demand is within historical norms.

S1D1 represents ~95% of observed Ethereum time.

**For autonomous agents**: nominal execution conditions. Proceed with standard parameters.

---

### S1D2 — Demand surge

τ: Normal · π: Elevated

The chain's physical structure is healthy. Economic demand is elevated — high transaction volume, elevated fees.

The chain is absorbing demand pressure without structural degradation.

Observed during: DeFi Summer, NFT minting events, ETF-driven demand surges.

**For autonomous agents**: infrastructure is sound. Adjust gas parameters for elevated demand. Proceed with awareness.

---

### S2D1 — Structural stress (invisible)

τ: Degraded · π: Normal

**This is the most operationally significant regime for autonomous agents.**

The chain shows structural degradation — irregular block cadence, finalization anomalies — with no corresponding demand signature. Gas monitors show nothing. Fee trackers show nothing. The chain appears calm.

This is the failure mode that conventional monitoring cannot detect.

Observed during:
- Ethereum Merge (September 2022)
- Ethereum Shanghai upgrade (April 2023)
- Solana outage events

**For autonomous agents**: do not rely on gas price or fee monitors alone. S2D1 requires a structural attestation. Acting without a certified execution context during S2D1 is acting blind.

---

### S2D2 — Systemic congestion

τ: Degraded · π: Elevated

Maximum stress. Structural degradation combined with elevated demand. All layers under load simultaneously.

S2D2 represents ~0.2% of observed Ethereum time.

**For autonomous agents**: avoid non-critical execution. Defer or reroute.

---

## L1 → L2 causality

Structural regimes propagate across layers with characteristic signatures:

| L1 State | L2 response | Physical reading | Agent action |
|----------|-------------|-----------------|-------------|
| S1D1 | π↓ μ↓ σ↓ | Calm global | Execute |
| S1D2 | π↑ μ stable σ stable | L1 demand — L2 absorbing normally | Execute with elevated gas |
| S2D1 | π↓ μ↑ σ↑ | **Structural stress invisible at L1 surface** | Warning — check execution context |
| S2D2 | π↑ μ↑ σ↑ | Systemic congestion all layers | Defer |

---

## Why a ~1 hour window

The structural regime is not a real-time measurement. It is a regime — a sustained state measured over a calibrated window.

The EMA (α = 0.1818, N = 10) converges over ~10 samples. At 1 sample/hour, this represents ~10 hours of chain behavior. A regime requires 3 consecutive confirmations before changing (hystérésis).

This means:
- A regime change takes ~3 hours to confirm
- The measurement is stable and noise-resistant
- MEV, arbitrage, and short-term fee spikes do not create false regime changes

The question Invarians answers: **"Is this chain operating within its normal structural parameters?"** — not "what happened in the last 5 minutes?"

---

## Reference

- [Glossary](Glossary)
- [Execution Context](Proof-of-Execution-Context)
- [Integration Guide](Integration-Guide)
- [API reference](https://agentic.invarians.com/api.html)
