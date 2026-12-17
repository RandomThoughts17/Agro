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
4. A bot creates a fresh synthetic sign-up (backend sign-up/sign-in) for the sandbox, and smoke and end-to-end synthetic journeys run against the sandbox with the routing header, as that sandbox's own synthetic customer.
5. The agent returns an **evidence pack**: diff, test results, traces/logs tagged by intent ID, screenshots if there is UI, and any contract changes.
6. Human review gate → merge → shared QA regression/UAT → staging/production.

Trigger choice: industry practice is often a draft MR/PR that triggers the preview environment. If validation must happen before any MR exists, key the sandbox to the intent ID and commit SHA instead — same mechanics, different trigger — and attach the evidence pack when the MR is created.

## Data stores

Because the baseline is agent-only (no human QA/UAT sign-off there), the cost-driven leaning is to **share the database** to reuse existing data and avoid paying for a database per sandbox. Partitioning, if it is needed at all, is about parallel agents not interfering with each other — not about cost or separate databases. Treat it as a tiered escalation, not a default:

- **Level 0 — no partitioning (starting point).** Shared database as-is; each sandbox test runs as its own synthetic customer, so natural keys (customer ID) separate the data with no schema change. Reference/master data (menu, stores, configuration, pricing) is shared, read-only. This is likely sufficient for order checkout/submit. Shan's planned mechanism: a bot performs a fresh backend sign-up/sign-in per sandbox, so every sandbox test gets a brand-new synthetic identity and its own orders/loyalty state. Guardrails: synthetic identity creation exists only in the Agent Baseline (a test identity path / allowlisted synthetic accounts, never enabled in QA or production), one unique identity per sandbox, accounts flagged synthetic and cleaned up on teardown.
- **Where level 0 breaks:** shared mutable entities. Two agents testing loyalty points on the same customer, decrementing the same inventory, or an assertion like "exactly one order exists" while another agent creates one — producing random test failures unrelated to the agent's own change. The risk is agent-vs-agent, not agent-vs-human.
- **Level 1 — `sandbox_id` tag** on transactional rows/documents, for cleanup, traceability in Splunk, and scoping assertions. Add it only when cross-agent interference or cleanup pain actually appears; note that it means touching schemas.
- **Level 2 — enforced isolation:** Row-Level Security (Azure SQL), schema-per-sandbox, or a per-sandbox MongoDB database in the same cluster. Only for proven interference or destructive/contract-phase migrations. Do not start here.
- **Migration exception:** expand-only, backward-compatible schema changes may use the shared database at any level. Destructive or contract-phase migrations need the level-2 isolated schema/branch for that sandbox.
- **Recommendation:** start at level zero with a unique synthetic customer per sandbox; escalate only on evidence.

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

## Azure implementation sketch

Confirmed stack: the system already runs in Azure, with Azure SQL Server, MongoDB, Redis cache, and Azure Service Bus. The cost principle is **shared instances** — a sandbox never gets new database/messaging instances of its own; any per-sandbox separation is logical, inside the shared instances, and follows the tiered model above.

- **Azure SQL:** one shared database. Level 0: no schema change — synthetic customers and natural keys separate sandbox data, reference data shared read-only. Level 1 (only on evidence of interference/cleanup pain): a `sandbox_id` column on transactional tables. Level 2 (proven interference or destructive migrations): Row-Level Security predicates on `sandbox_id`, or a schema-per-sandbox in the same database. Expand-only migrations may run in the shared database; destructive/contract-phase migrations stay isolated.
- **MongoDB:** same tiers. Level 0: synthetic customers, natural keys. Level 1: a `sandboxId` field on transactional documents with compound indexes and a TTL index so sandbox data auto-purges. Level 2: a per-sandbox database in the same cluster — still no new cluster.
- **Azure Cache for Redis:** same instance, key prefix per sandbox (`sbx-<intent>:...`), prefixed pub/sub channels, and no `FLUSH` operations from sandboxes.
- **Azure Service Bus:** same namespace. Per-sandbox queue, or a topic subscription with a SQL filter rule on a `sandboxId` application property — the baseline subscription excludes sandbox-tagged messages, the sandbox subscription accepts only its own. `AutoDeleteOnIdle` handles teardown. Queues are never shared between baseline and ephemeral consumers.
- **Compute (assumed AKS, to confirm):** namespace per sandbox, kept deliberately small — Shan does not want many cores running. Baseline runs 1 replica per service (2 only where stability or the entry point needs it); ephemeral forks run exactly 1 pod per touched service. Small CPU/memory requests with limits, a per-sandbox namespace ResourceQuota capping pods/cores, no HPA for sandboxes, and TTL shutdown. Header routing mechanism still to choose (ingress/service mesh, with Azure API Management as a possible entry point that injects and propagates the sandbox header). Each sandbox gets a managed identity with least-privilege RBAC, secrets stay in Key Vault, and per-sandbox configuration uses a label in Azure App Configuration.
- **Cost:** 1–2 pods maximum per service, ephemeral compute shuts down on TTL, the baseline scales down off-hours, and shared data/messaging instances avoid per-sandbox instance cost entirely.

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

- Compute assumed AKS (confirm) with 1 replica per baseline service (2 maximum where needed) and exactly 1 pod per ephemeral fork — which header-routing mechanism (ingress/service mesh, API Management)?
- How much of the service flow is synchronous HTTP/gRPC vs event-driven?
- Build the sandbox layer in-house, or buy (e.g. Signadot-like) and focus on the agent/governance layer?

## Appendix: Discussion capture (16 Dec 2026)

*Compact Q&A record of the discussion behind this note. Recommendation/discussion capture, not a final architecture decision.*

- **Separate agentic dev environment, share QA, or bring back the dev environment?** → None of those as-is: an agent-only Agent Baseline plus ephemeral forks of the touched services. Not shared QA (agent churn would collide with human QA/UAT), not a permanent dev environment (drift, snowflake, queue).
- **Touching 2 of 10 services (order checkout, order submit) — spin up all 10 per agent?** → No. Fork only the touched services; the other eight stay in the baseline, and only sandbox-header traffic reaches the forks. Untouched → touched routing works only when the header/context propagates from the entry point.
- **What is the baseline called?** → **Agent Baseline** for the stable all-services mainline set (updated on merge/release); **Ephemeral Sandbox / MR Preview** for the per-intent forks; **Shared QA** stays post-merge regression/UAT.
- **Who else does this — are we the first?** → No. The pattern predates agents: Uber SLATE and Lyft Staging Overrides built request-level sandboxing in-house; Signadot commercialized it on Kubernetes and cites Brex/DoorDash; preview environments (Heroku/GitLab Review Apps, Vercel/Netlify, Argo CD namespace-per-PR) are the other lineage. Coding agents validate mostly at repo level — baseline microservices verification is the gap this fills.
- **Separate databases per sandbox are expensive — share the same database and existing data, since the baseline is agent-only?** → Yes. Shared instances with logical separation where needed; cost controlled by TTL shutdown of ephemeral forks and baseline scale-down off-hours, since baseline idle cost dominates.
- **What is the stack?** → Azure: Azure SQL Server, MongoDB, Redis cache, Azure Service Bus — hence the Azure implementation sketch above.
- **Why partitioning at all — don't want it?** → Fair pushback; partitioning is only about parallel agents not interfering, not cost. Tiered model: level 0 (no partitioning, unique synthetic customer per sandbox) is the starting point; add a `sandbox_id` tag (level 1) or enforced isolation (level 2) only on evidence of interference, cleanup pain, or destructive migrations. Queues are still never shared and Service Bus subscriptions stay filtered — those are cheap logical objects, not schema partitioning.
- **How does each sandbox get its own synthetic customer at level 0?** → Shan's plan: a bot creates a fresh sign-up per sandbox (backend sign-up/sign-in), so each sandbox test runs as its own synthetic customer with its own orders/loyalty state. Guardrails: synthetic identity creation only in the Agent Baseline (test identity path / allowlisted synthetic accounts, never in QA/prod), unique identity per sandbox, flagged synthetic, cleaned up on teardown.
- **What compute, and how big?** → Safely assume AKS. Keep it simple and stable enough for agent testing without many cores running: baseline 1 replica per service (2 maximum where stability/entry point needs it), ephemeral forks exactly 1 pod per touched service, small requests/limits, per-sandbox namespace ResourceQuota, no HPA for sandboxes, TTL shutdown. Header-routing mechanism still to choose.
