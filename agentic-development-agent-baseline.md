# Agentic Development Environment: Agent Baseline + Ephemeral Sandboxes

*Discussion / recommendation note from 16 Dec 2026. Not a final architecture decision.*

## Context

We have an internal AI agent with access to the code repo, Jira, and Splunk. Following the Anthropic AI-native SDLC flow — `intent.md` → `spec.md` → plan/build → test → deploy → maintain, with human review gates — the question is: once the agent has built a change, where does it run so we can validate it *before* the MR/PR is ready for review, especially in a microservices system?

## Recommendation in one paragraph

Maintain an agent-only **Agent Baseline**: all ~10 domain services (loyalty, notification, customer, order, menu, etc.) running at mainline versions, updated on merge/release. For each intent, spin up an **ephemeral sandbox** containing copies of *only the touched services* — for example, order checkout and order submit — while the other eight keep running in the baseline. Only sandbox-tagged traffic (a routing header such as `x-sandbox: intent-123`, propagated through the gateway/service mesh) reaches the ephemeral copies; everything else hits the baseline. This is not shared QA, not a permanent dev environment, and not a full 10-service clone per agent. (A full clone is an alternative only if every service is lightweight and the whole stack spins up fast.)

## Naming

| Name | What it is |
|---|---|
| **Agent Baseline** | Stable set of all services at mainline versions; agent-only; updated on merge/release |
| **Ephemeral Sandbox / MR Preview** | Per-intent forked copies of only the touched services; auto-expires |
| **Shared QA** | Post-merge regression, integration, and UAT; protected from agent traffic |

## How calls route

- **Touched → untouched:** the ephemeral service calls the baseline version, or the sandbox copy if that service was also forked.
- **Untouched → touched:** works only when the sandbox header/context propagates from the entry point through every hop. The test harness enters through the gateway with the header, and routing follows the call chain.

## Flow

1. Intent created (`intent.md`), spec written and approved (`spec.md`).
2. Agent builds the change in its own sandbox; unit, component, and contract tests run there.
3. The agent **declares** what it touched — services, entry points, downstream writes, test journeys. The platform **provisions** the ephemeral forks deterministically from a service catalog. Agent declares, platform provisions, agent validates.
4. Smoke and end-to-end synthetic journeys run against the sandbox with the routing header.
5. The agent returns an **evidence pack**: diff, test results, traces/logs tagged by intent ID, screenshots if there is UI, and any contract changes.
6. Human review gate → merge → shared QA regression/UAT → staging/production.

Trigger choice: industry practice is often a draft MR/PR that triggers the preview environment. If validation must happen before any MR exists, key the sandbox to the intent ID and commit SHA instead — same mechanics, different trigger — and attach the evidence pack when the MR is created.

## Data stores

Because the baseline is agent-only (no human QA/UAT sign-off there), the cost-driven leaning is to **share the database** to reuse existing data and avoid paying for a database per sandbox — with cheap logical partitioning instead of physical separation:

- **Reference/master data** (menu, stores, configuration, pricing): shared, read-only.
- **Transactional data** (orders, carts, loyalty balances): every write tagged with the sandbox/intent ID, using synthetic customers, enforced where possible (e.g. Postgres row-level security), and purged on teardown. Cache keys get a per-sandbox prefix.
- **Migration exception:** expand-only, backward-compatible schema changes may use the shared database. Destructive or contract-phase migrations need an isolated schema/branch for that sandbox.
- **Risk if unpartitioned:** parallel agents collide on the same customer/balance, hit unique constraints, and produce non-repeatable tests. The risk is agent-vs-agent, not agent-vs-human.

## Queues, topics, service bus

- **Never share a queue** — competing consumers steal each other's messages; an ephemeral consumer would take baseline messages.
- **Shared topic with a filtered per-sandbox subscription** is fine and cheap.
- Events published by an ephemeral service are captured and asserted in the sandbox, not consumed by the baseline — no real emails or payments. Use egress guardrails / mock adapters for side effects.
- Baseline-to-ephemeral async flow is triggered by synthetic events the test harness injects into the sandbox.
- To validate a full async journey (e.g. order → loyalty → notification), fork the downstream consumer closure into the sandbox even if that code is unchanged.

## Cost controls

- Ephemeral sandboxes shut down automatically on a TTL (a few hours) or when the MR closes.
- Cap concurrent sandboxes with a quota.
- The baseline's idle cost matters more than short-lived forks: since it is agent-only, scale it down off-hours or wake it on demand.

## Industry precedent

This pattern predates coding agents; what is new is connecting agents to it.

- Uber (SLATE) and Lyft (Staging Overrides) built request-level sandboxing in-house: fork only changed services, share a stable baseline, route by key.
- Signadot commercialized that pattern on Kubernetes and cites customers such as Brex and DoorDash (vendor claims).
- Preview-environment lineage: Heroku/GitLab Review Apps, Vercel/Netlify deploy previews, and Argo CD's ApplicationSet pull-request generator (namespace per PR).
- Shopify Spin is the full ephemeral environment alternative.
- Coding agents (Cursor, Codex, Claude Code, Copilot, Devin) run isolated per-task sandboxes but mostly validate at repo level, leaving the microservices-baseline verification gap this design fills.

Sources:

- https://www.signadot.com/docs/concepts/introduction
- https://dev.to/signadot/creating-sandboxes-in-kubernetes-at-scale-5f6p

## Open questions

- Which database technology? It decides the partitioning mechanism.
- How much of the service flow is synchronous HTTP/gRPC vs event-driven?
- Is Kubernetes with a service mesh already available for header-based routing?
- Build the sandbox layer in-house, or buy (e.g. Signadot-like) and focus on the agent/governance layer?
