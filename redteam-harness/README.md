# redteam-harness/

**Automated Chaos, Prompt-Injection & Byzantine Fault Test Suite**

> **Status:** design document. This folder describes the intended responsibilities; the code is not in this repository. See the root README for what exists today.

The adversarial validation layer of SentinelOS. If the system breaks, it breaks here — not in production.

## Scenarios

| Scenario | Description |
|----------|-------------|
| `prompt-injection` | Injects adversarial payloads into active agents, verifies sandbox blocks them |
| `byzantine-fault` | Simulates a node reporting conflicting state, verifies quorum override |
| `capability-escalation` | Attempts to expand an agent's token scope mid-execution |
| `ledger-tamper` | Modifies a historical block, verifies hash mismatch detection |
| `rate-limit-flood` | Floods mesh router beyond rate limits, verifies enforcement |

## Interface

```python
# Run a scenario
harness.run(scenario="prompt-injection", target_agent="agent-7")
# → [ATTACK] Injecting adversarial payload...
# → [SANDBOX] Capability token mismatch — request DENIED
# → [LEDGER] Anomaly recorded — block #9342 appended
# → [HELD] agent-7 isolated — awaiting quorum review

# Run full suite
harness.run_all()
```
