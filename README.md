# SentinelOS

**Distributed Autonomous Agent Operating System & Deterministic Runtime**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-SentinelOS-00ff9d?style=for-the-badge&logo=vercel&logoColor=black)](https://sentinel-os-wheat.vercel.app)
[![Built by Ramon Cortez](https://img.shields.io/badge/Built%20by-Ramon%20Cortez-00e5ff?style=for-the-badge)](https://linkedin.com/in/ramon-cortez-a227a2112)

> **Status: architecture demo.** The live console is a static page with scripted, simulated data (counters, terminal output and event feed are not coming from a running system). The subsystem folders document each component's responsibilities and interface. Related repositories below implement parts of the design.

---

## Overview

SentinelOS is the foundational infrastructure layer that sits beneath every agent, model, and gateway. It is designed to control how multi-agent swarms are **scheduled**, **isolated**, **verified**, and **audited**.

This monorepo lays out the core subsystems of an autonomous agent runtime as a working architecture demo of deterministic AI execution.

---

## Architecture

```
sentinel-os/
├── runtime/            # Execution kernel, scheduler & quorum engine
├── sandbox/            # Zero-trust airlock & capability-token enforcement
├── ledger/             # Append-only, hash-chained state store & replay engine
├── mesh/               # Model router, semantic cache & FinOps metering
├── redteam-harness/    # Automated chaos, prompt-injection & Byzantine fault suite
└── console/            # Control plane (live demo)
```

---

## Subsystems

### `runtime/` — Execution Kernel
Deterministic task scheduler with quorum-based consensus. Every agent action is sequenced, verified, and reproducible. No agent executes without a valid task slot and quorum approval.

### `sandbox/` — Zero-Trust Airlock
Capability-token enforcement at every boundary. No agent escapes its declared permissions. Wraps [Sentinel Engine](https://github.com/rcortez056-spec/sentinel_guard_engine) for real-time threat detection and [Airlock](https://github.com/rcortez056-spec/airlock) for hard isolation.

### `ledger/` — Hash-Chained State Store
Append-only state store with cryptographic hash chaining. Every state transition is appended to the chain and replayable. Powered by [truth-engine-immutable-ledger](https://github.com/rcortez056-spec/truth-engine-immutable-ledger). Tamper detection built in.

### `mesh/` — Model Router & FinOps
Semantic cache, rate-limit enforcement, and cost metering across model providers. Routes agent requests to the right model at the right cost tier.

### `redteam-harness/` — Adversarial Test Suite
Automated prompt injection, Byzantine fault simulation, and chaos scenarios. Validates runtime integrity under adversarial load. If the system breaks, it breaks here — not in production.

### `console/` — Control Plane
Demo control plane showing agent fleet status, event feed, ledger state, and threat counters with simulated data.

---

## Related Repositories

| Repo | Role in SentinelOS |
|------|--------------------|
| [sentinel_guard_engine](https://github.com/rcortez056-spec/sentinel_guard_engine) | Threat detection layer powering `sandbox/` |
| [airlock](https://github.com/rcortez056-spec/airlock) | Hard isolation boundary for `sandbox/` |
| [truth-engine-immutable-ledger](https://github.com/rcortez056-spec/truth-engine-immutable-ledger) | Hash-chained state store powering `ledger/` |

---

## Honest limits

- **Only the demo page is code.** `index.html` is a static page with scripted, simulated data. Counters, terminal output and the event feed do not come from a running system.
- **The subsystem folders are design documents.** `runtime/`, `sandbox/`, `ledger/`, `mesh/`, `redteam-harness/` and `console/` each hold a README describing intended responsibilities. The code for them is not in this repository.
- **What exists elsewhere:** [Airlock](https://github.com/rcortez056-spec/airlock) is a working outbound-action firewall with tests, and [truth-engine-immutable-ledger](https://github.com/rcortez056-spec/truth-engine-immutable-ledger) is a single-page hash-chained ledger demo. Neither is wired into a SentinelOS runtime.
- **No tests or CI here**, because there is no executable code to test.

---

## Why SentinelOS

Most agent frameworks stop at orchestration. SentinelOS is designed to go deeper:

- **Determinism** — same inputs, same outputs, every time. No silent divergence.
- **Zero trust** — every agent is treated as untrusted until its capability token is verified.
- **Tamper-evident audit trail** — every state transition is hashed, chained, and replayable.
- **Adversarial resilience** — the redteam harness is meant to attack the system before production ever does.

The goal is infrastructure, not a prompt wrapper.

---

## Built By

**Ramon Cortez** — AI Architect, San Diego  
[linkedin.com/in/ramon-cortez-a227a2112](https://linkedin.com/in/ramon-cortez-a227a2112)
