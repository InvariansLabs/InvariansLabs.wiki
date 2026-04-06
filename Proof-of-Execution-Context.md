# Execution Context

An on-chain execution context is a cryptographically signed attestation of the structural regime of blockchain infrastructure at a given time.

It answers the question: **"Is this chain operating within its normal structural parameters?"**

---

## What an execution context contains

```json
{
  "l1_regime": "S1D1",
  "l2_regime": "S1D1",
  "bridge_state": "BS1",
  "pattern_key": "S1D1×S1D1×BS1",
  "issued_at": "2026-04-03T10:00:00Z",
  "expires_at": "2026-04-03T11:00:00Z",
  "signature": "inv_sig_..."
}
```

| Field | Description |
|-------|-------------|
| `l1_regime` | Structural regime of the L1 chain (S1D1 · S1D2 · S2D1 · S2D2) |
| `l2_regime` | Structural regime of the L2 chain |
| `bridge_state` | Operational state of the bridge (BS1 · BS2) |
| `pattern_key` | Composite key: L1 × L2 × Bridge — maps to Pattern Reference |
| `issued_at` | Timestamp of attestation |
| `expires_at` | TTL: 1 hour from issuance |
| `signature` | HMAC-SHA256 — verifiable integrity |

---

## What execution context is not

An execution context attestation is not a recommendation. Invarians does not prescribe agent behavior.

Invarians certifies the state. The agent applies its own execution policy.

```python
# Invarians certifies the state
ctx = client.get_execution_context(l1="ethereum", l2="arbitrum")

# The agent applies its own policy
l1 = ctx.proof.l1_regime      # "S1D1"
bridge = ctx.proof.bridge_state  # "BS1"

if l1.startswith("S1") and bridge == "BS1":
    agent.proceed()
elif l1 == "S2D1":
    agent.defer(reason="structural stress detected")
else:
    agent.reroute()
```

---

## Why cryptographic signing matters

The signature allows any downstream system to verify that the attestation was produced by Invarians and has not been altered.

An agent logging its execution context at execution time creates an auditable record: "at this timestamp, the infrastructure was in this certified state, and I acted accordingly."

This is execution accountability — not just execution.

---

## The pattern_key

The `pattern_key` is a composite identifier: `L1 × L2 × Bridge`.

Example: `S1D1×S1D2×BS1`

This key maps directly to the Pattern Reference — the historical record of observed frequencies and events for each combination of states.

32 possible combinations exist (4 L1 regimes × 4 L2 regimes × 2 bridge states).

---

## Temporal composite structure

The execution context is not a single-speed measurement. It combines:

| Layer | Measurement window | Method |
|-------|--------------------|--------|
| L1 regime | ~1 hour | EMA α=0.1818, 3-confirmation hysteresis |
| L2 regime | ~1 hour | Same method, L2-calibrated metrics |
| Bridge state | 5–15 min | Direct operational probe |

The agent receives structural (slow) + operational (fast) information in a single signed payload.

---

## Stale attestations

An execution context attestation expires after 1 hour. Consuming a stale attestation carries increasing risk:

| Age | `oracle_status` | `stale_action` | Recommended behavior |
|-----|----------------|----------------|---------------------|
| < 1h | OK | `ok` | Proceed normally |
| 1h–2h | STALE | `caution` | Use with awareness |
| > 2h | STALE | `wait` | Do not act on this attestation |

The SDK enforces stale policy automatically. Configure with `stale_policy="raise"` to raise `StaleError` on stale data.

---

## Reference

- [Glossary](Glossary)
- [Structural Regimes](Structural-Regimes)
- [Integration Guide](Integration-Guide)
- [API reference](https://agentic.invarians.com/api.html)
- [Python SDK](https://github.com/InvariansLabs/invarians-py)
