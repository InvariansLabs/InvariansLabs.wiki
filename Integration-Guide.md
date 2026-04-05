# Integration Guide

How an autonomous agent consumes an on-chain execution context from Invarians.

---

## Install

```bash
pip install invarians
```

---

## Quick start

```python
from invarians import InvariansClient

client = InvariansClient(api_key="inv_your_key")

# Get execution context for L1 + L2 + bridge
ctx = client.get_execution_context(l1="ethereum", l2="arbitrum")

print(ctx.proof.pattern_key)       # "S1D1×S1D1×BS1"
print(ctx.proof.l1_regime)         # "S1D1"
print(ctx.proof.bridge_state)      # "BS1"
print(ctx.stale_action)            # "ok" | "caution" | "wait"
print(ctx.l1.meta.is_actionable()) # True
```

---

## Execution policy pattern

Invarians certifies the state. The agent applies its own policy.

```python
ctx = client.get_execution_context(l1="ethereum", l2="arbitrum")

l1 = ctx.proof.l1_regime
l2 = ctx.proof.l2_regime
bridge = ctx.proof.bridge_state

# Nominal — proceed
if l1 == "S1D1" and bridge == "BS1":
    agent.proceed()

# Structural stress — do not act
elif l1.startswith("S2"):
    agent.defer(reason=f"structural stress: {ctx.proof.pattern_key}")

# Bridge degraded — reroute or defer
elif bridge == "BS2":
    agent.reroute(reason="bridge degraded")

# Demand surge — proceed with elevated gas
elif l1 == "S1D2":
    agent.proceed(gas_multiplier=1.3)
```

---

## L1 only (no L2)

```python
attestation = client.get_l1_attestation("ethereum")

print(attestation.regime)        # "S1D1"
print(attestation.stale_action)  # "ok"
print(attestation.is_actionable()) # True
```

---

## Stale policy

Configure how the SDK handles stale attestations:

```python
# Default: return caution/wait in stale_action field
client = InvariansClient(api_key="inv_your_key")

# Raise StaleError on stale data
client = InvariansClient(api_key="inv_your_key", stale_policy="raise")
```

```python
from invarians import StaleError

try:
    ctx = client.get_execution_context(l1="ethereum", l2="arbitrum")
except StaleError as e:
    print(e.chain)            # "ethereum"
    print(e.data_age_seconds) # 5000
    agent.defer(reason="stale attestation")
```

---

## Chain support

| Chain | Status | Notes |
|-------|--------|-------|
| Ethereum | Actionable | Full calibration — M1 validated |
| Arbitrum | Low confidence | Calibration in progress |
| Base | Low confidence | Calibration in progress |
| Optimism | Low confidence | Calibration in progress |
| Solana | Partial | τ calibrated · π pending |
| Avalanche | Not actionable | Calibration pending |

Check chain status programmatically:

```python
from invarians import chain_meta

meta = chain_meta("ethereum")
print(meta.is_actionable())          # True
print(meta.calibration_confidence)   # "HIGH" | "LOW" | "NONE"
```

---

## MCP integration (LLM agents)

Invarians exposes a Model Context Protocol (MCP) server for LLM-native agent frameworks (Claude, GPT, custom).

The agent calls `get_execution_context()` as a native tool in its reasoning loop — no custom integration required.

```
mcp install invarians-mcp
```

The LLM agent receives the execution context as structured tool output and incorporates it into its reasoning before acting on-chain.

---

## Reference

- [Glossary](Glossary)
- [Structural Regimes](Structural-Regimes)
- [Execution Context](Proof-of-Execution-Context)
- [API reference](https://agentic.invarians.com/api.html)
- [Python SDK](https://github.com/InvariansLabs/invarians-py)
