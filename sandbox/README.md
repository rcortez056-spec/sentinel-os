# sandbox/

**Zero-Trust Airlock & Capability-Token Enforcement**

> **Status:** design document. This folder describes the intended responsibilities; the code is not in this repository. See the root README for what exists today.

The isolation boundary for every agent in SentinelOS. No agent executes outside its declared capability scope.

## Responsibilities

- Issue capability tokens scoped to a specific agent, action, and TTL
- Enforce token validation at every tool call boundary
- Block and log any unauthorized capability request
- Integrate with [Sentinel Engine](https://github.com/rcortez056-spec/sentinel_guard_engine) for real-time threat detection
- Isolate flagged agents pending quorum review

## Interface

```python
# Issue a scoped capability token
sandbox.issue_token(agent_id="agent-9", scope="read_only", ttl=60)

# Validate a tool call
sandbox.validate(agent_id="agent-9", action="file_write")
# → CapabilityError: file_write not in agent-9 scope

# Isolate a flagged agent
sandbox.isolate(agent_id="agent-7", reason="capability_mismatch")
```

## Related

- [sentinel_guard_engine](https://github.com/rcortez056-spec/sentinel_guard_engine) — Threat detection powering this layer
- [airlock](https://github.com/rcortez056-spec/airlock) — Hard isolation boundary implementation
