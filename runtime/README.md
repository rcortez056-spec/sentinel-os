# runtime/

**Execution Kernel — Task Scheduler & Quorum Engine**

> **Status:** design document. This folder describes the intended responsibilities; the code is not in this repository. See the root README for what exists today.

The core execution layer of SentinelOS. Responsible for deterministic task scheduling, quorum-based consensus, and agent lifecycle management.

## Responsibilities

- Schedule agent tasks with priority queuing and resource limits
- Enforce quorum consensus before any state-mutating action executes
- Sequence all agent actions so execution is deterministic and reproducible
- Surface execution metrics to the control plane (`console/`)

## Interface

```python
# Schedule a task
runtime.schedule(task_id="t-001", agent_id="agent-7", priority="HIGH")

# Check quorum
runtime.quorum.check(node_count=3, required=2)

# Get execution status
runtime.status(task_id="t-001")
```

## Related

- `sandbox/` — All tasks execute inside the zero-trust airlock
- `ledger/` — Every task outcome is appended to the append-only state ledger
