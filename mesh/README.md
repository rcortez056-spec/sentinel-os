# mesh/

**Model Router, Semantic Cache & FinOps Metering**

> **Status:** design document. This folder describes the intended responsibilities; the code is not in this repository. See the root README for what exists today.

The intelligence routing layer of SentinelOS. Routes agent requests to the right model at the right cost tier, with semantic caching to avoid redundant API calls.

## Responsibilities

- Route agent requests across model providers (GPT-4o, Claude, Gemini, etc.)
- Semantic cache: detect near-duplicate requests (similarity ≥ 0.90) and return cached responses
- Enforce per-agent rate limits
- Meter token usage and cost per agent per task
- Surface FinOps reports to `console/`

## Interface

```python
# Route a request
mesh.route(agent_id="agent-11", prompt="Summarize ticket #442", model="auto")

# Check cache
mesh.cache.lookup(prompt="Summarize ticket #442")
# → Cache hit — similarity: 0.94 — saved 1 API call

# Get cost report
mesh.metering.report(agent_id="agent-11")
# → tokens: 847 | cost: $0.0032
```
