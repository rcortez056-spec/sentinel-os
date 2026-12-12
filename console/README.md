# console/

**Control Plane — Live Dashboard & Fleet Monitor**

> **Status:** demo only. The page at the repo root (`index.html`) shows scripted, simulated data. There is no running control plane behind it.

The operational interface for SentinelOS. Displays agent fleet status, ledger state, threat counters, and event feed (simulated data in this demo).

## Features

- Live terminal feed — boot sequence, redteam runs, ledger verifications
- KPI cards — Tasks Scheduled, Agents Running, Ledger Blocks, Threats Blocked
- Subsystem registry — status indicators for all 6 subsystems
- Live event feed — sandbox blocks, ledger seals, cache hits, quorum events
- Architecture overview — component descriptions with cross-repo links

## Demo

**[sentinel-os-wheat.vercel.app](https://sentinel-os-wheat.vercel.app)**

Built as a static HTML control plane. No backend required — all numbers, terminal output and events are scripted to demonstrate the architecture in one page.
