# ledger/

**Append-Only Merkle DAG State Store & Deterministic Replay Engine**

> **Status:** design document. This folder describes the intended responsibilities; the code is not in this repository. See the root README for what exists today.

The immutable audit layer of SentinelOS. Every state transition is cryptographically hashed, chained, and replayable.

## Responsibilities

- Append every agent state transition as a new block
- Hash-chain each block to the previous (Merkle DAG)
- Detect tampering via hash mismatch verification
- Support deterministic replay from any block height
- Expose block state to `console/` and `runtime/`

## Interface

```python
# Append a state transition
ledger.append(agent_id="agent-7", event="capability_mismatch", payload={...})
# → Block #9342 sealed — hash: 7f3a9b2c...

# Verify chain integrity
ledger.verify(from_block=9330)
# → [PASS] Blocks 9330-9342: all hashes valid

# Replay from a block
ledger.replay(from_block=9330, to_block=9342)
```

## Related

- [truth-engine-immutable-ledger](https://github.com/rcortez056-spec/truth-engine-immutable-ledger) — Core Merkle DAG implementation
