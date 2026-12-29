# VTC-Editor

Visual editor schemas, Framework widget registry, documentation, and compiler implementation plan for **Engine 2** (Anti-DOM v1.0).

## Directory Structure

- `schema/` — Authoritative Anti-DOM v1.0 JSON Schemas (`app.schema.json`, `page.schema.json`, `widgets.schema.json`), `compiler-rules.md`, and reference `examples/`.
- `widgets.json` — Live Framework component registry (`registryVersion: "2.0.0"`).
- `scripts/` — Registry generator scripts (`generate-widgets.mjs`).
- `compiler-plan/` — 4-phase multi-agent workflow plan suite (`00-MASTER-PLAN.md` through `05-AGENT-ORCHESTRATION-GUIDE.md`).
- `Docs/` — Architecture and product documentation.
