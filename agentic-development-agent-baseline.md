# Agentic Development Environment: Agent Baseline + Ephemeral Sandboxes

*Discussion / recommendation note from 16 Dec 2026. Not a final architecture decision.*

## Context

We have an internal AI agent with access to the code repo, Jira, and Splunk. Following the Anthropic AI-native SDLC flow — `intent.md` → `spec.md` → plan/build → test → deploy → maintain, with human review gates — the question is: once the agent has built a change, where does it run so we can validate it *before* the MR/PR is ready for review, especially in a microservices system where a change touches a few services and calls others?

## Recommendation

Maintain an agent-only **Agent Baseline**: all ~10 domain services (loyalty, notification, customer, order, menu, etc.) at mainline versions, updated on merge/release. For each intent, spin up an **ephemeral sandbox** containing copies of *only the touched services* — for example, order checkout and order submit — while the other eight keep running in the baseline. Only sandbox-tagged traffic (a routing header such as `x-sandbox: intent-123`, propagated through the gateway/service mesh) reaches the ephemeral copies; everything else hits the baseline. This is not shared QA (agent churn would collide with human QA/UAT), not a permanent dev environment (drift, snowflake, queue), and not a full 10-service clone per agent.

Call routing works in both directions, with one condition:

- **Touched → untouched:** the ephemeral service calls the baseline version, or the sandbox copy if that service was also forked.
- **Untouched → touched:** works only when the sandbox header/context propagates from the entry point through every hop. The test harness enters through the gateway with the header, and routing follows the call chain.

| Name | What it is |
|---|---|
| **Agent Baseline** | Stable set of all services at mainline versions; agent-only; updated on merge/release; brought up on demand (see lifecycle below) |
| **Ephemeral Sandbox / MR Preview** | Per-intent forked copies of only the touched services; auto-expires |
| **Shared QA** | Post-merge regression, integration, and UAT; protected from agent traffic |

## Validation flow

1. Intent created (`intent.md`), spec written and approved (`spec.md`).
2. Agent builds the change in its own sandbox; unit, component, and contract tests run there. Baseline wake-up starts in parallel (see below).
3. The agent **declares** what it touched — services, entry points, downstream writes, test journeys. The platform **provisions** the ephemeral forks deterministically from a service catalog. Agent declares, platform provisions, agent validates.
4. A bot creates a fresh synthetic sign-up (backend sign-up/sign-in) for the sandbox, and smoke and end-to-end synthetic journeys run against the sandbox with the routing header, as that sandbox's own synthetic customer.
5. The agent returns an **evidence pack**: diff, test results, traces/logs tagged by intent ID, screenshots if there is UI, contract changes, and baseline wake time.
6. Human review gate → merge → shared QA regression/UAT → staging/production.

Trigger choice: industry practice is often a draft MR/PR that triggers the preview environment. If validation must happen before any MR exists, key the sandbox to the intent ID and commit SHA instead — same mechanics, different trigger — and attach the evidence pack when the MR is created.

## On-demand baseline lifecycle

The baseline does not need to run always. Bring all ~10 baseline services up on demand, only when an MR/intent needs validation, and scale down to zero otherwise.

- **Wake trigger:** intent ready for validation, draft MR opened, or agent build nearing completion — early enough that baseline warm-up overlaps the agent's build/test preparation, not after it.
- **Wake sequence:** reconcile the baseline to current mainline versions first (GitOps — it may have gone stale while down), scale deployments 0→1 (2 maximum where needed), pass a readiness/health gate for every service, warm caches and connections, then fork the touched services and run validation. If the baseline is not healthy within a time budget, fail the validation run clearly rather than testing against a half-up system.
- **Lease / reference counting:** each active sandbox holds a lease on the baseline, so multiple MRs share one warmed baseline. Shutdown happens only when no leases remain and an idle timer (e.g. 30–60 minutes) expires.
- **Cost honesty:** scaling pods to zero saves little if the AKS node pool stays up — nodes are the cost. Real saving needs a dedicated agent node pool that scales to zero via the cluster autoscaler, accepting node cold-start minutes; or a hybrid of scheduled warm hours during the working day plus on-demand wake outside them. The shared Azure SQL / MongoDB / Redis / Service Bus instances stay up (or use serverless/auto-pause tiers where suitable) — compute down does not mean data plane down.
- **Cold-start mitigations:** pre-pulled images, small pods, readiness probes tuned for fast start, and a keep-one-warm option during business hours if wake latency starts hurting agent throughput.
- **Gotchas while down:** Service Bus messages accumulate and drain as a backlog on wake — use message TTL, purge stale sandbox subscriptions, and guard side effects. Scheduled jobs/cron must not catch-up storm on wake — disable them in the baseline or make them idempotent.

## Compute and routing (Azure, assumed AKS)

The system already runs in Azure; compute is assumed to be AKS (to confirm), kept deliberately small — few cores, stable enough for agent testing:

- Baseline: 1 replica per service, 2 maximum where stability or the entry point needs it. Ephemeral forks: exactly 1 pod per touched service, in a per-sandbox namespace.
- Small CPU/memory requests with limits, a per-sandbox namespace ResourceQuota capping pods/cores, no HPA for sandboxes, concurrent-sandbox quota, and TTL shutdown (a few hours, or on MR close).
- Header-routing mechanism still to choose: ingress/service mesh, with Azure API Management as a possible entry point that injects and propagates the sandbox header.
- Each sandbox gets a managed identity with least-privilege RBAC; secrets stay in Key Vault; per-sandbox configuration uses a label in Azure App Configuration.

## Data stores and messaging (Azure)

Because the baseline is agent-only (no human QA/UAT sign-off there), the cost-driven choice is to **share the database** and reuse existing data, rather than paying for a database per sandbox. The same principle applies across the stack: shared Azure SQL, MongoDB, Redis, and Service Bus instances — a sandbox never gets new instances of its own; any per-sandbox separation is a logical object inside the shared instance.

Partitioning, if it is needed at all, is about parallel agents not interfering with each other — not about cost. Treat it as a tiered escalation, not a default:

- **Level 0 — no partitioning (starting point).** Shared database as-is; each sandbox runs as its own synthetic customer, created by a bot doing a fresh backend sign-up/sign-in per sandbox, so natural keys (customer ID) separate the data with no schema change. Reference/master data (menu, stores, configuration, pricing) is shared, read-only. Likely sufficient for order checkout/submit. Guardrails: synthetic identity creation exists only in the Agent Baseline (test identity path / allowlisted synthetic accounts, never enabled in QA or production), one unique identity per sandbox, accounts flagged synthetic and cleaned up on teardown.
- **Where level 0 breaks:** shared mutable entities — two agents testing loyalty points on the same customer, decrementing the same inventory, or an assertion like "exactly one order exists" while another agent creates one — producing random failures unrelated to the agent's own change. The risk is agent-vs-agent, not agent-vs-human.
- **Level 1 — `sandbox_id` tag** on transactional rows/documents, for cleanup, traceability in Splunk, and scoping assertions. Add only when cross-agent interference or cleanup pain actually appears; it means touching schemas.
- **Level 2 — enforced isolation:** Row-Level Security or schema-per-sandbox (Azure SQL), or a per-sandbox MongoDB database in the same cluster. Only for proven interference or destructive/contract-phase migrations. Do not start here. Expand-only, backward-compatible migrations may use the shared database at any level.

Per-store mapping:

- **Azure SQL:** one shared database; level 0 needs no schema change, level 1 adds a `sandbox_id` column on transactional tables, level 2 adds RLS predicates or a schema-per-sandbox in the same database.
- **MongoDB:** same tiers; level 1 is a `sandboxId` field with compound indexes and a TTL index so sandbox data auto-purges; level 2 is a per-sandbox database in the same cluster — still no new cluster.
- **Azure Cache for Redis:** same instance, key prefix per sandbox (`sbx-<intent>:...`), prefixed pub/sub channels, no `FLUSH` operations from sandboxes.
- **Azure Service Bus:** same namespace; per-sandbox queue, or a topic subscription with a SQL filter rule on a `sandboxId` application property (baseline subscription excludes sandbox-tagged messages, sandbox subscription accepts only its own), with `AutoDeleteOnIdle` for teardown.

Messaging rules, independent of partitioning level:

- **Never share a queue** — competing consumers steal each other's messages; an ephemeral consumer would take baseline messages. Filtered topic subscriptions are the cheap, safe alternative.
- Events published by an ephemeral service are captured and asserted in the sandbox, not consumed by the baseline — no real emails or payments. Use egress guardrails / mock adapters for side effects.
- Baseline-to-ephemeral async flow is triggered by synthetic events the test harness injects into the sandbox.
- To validate a full async journey (e.g. order → loyalty → notification), fork the downstream consumer closure into the sandbox even if that code is unchanged.

## Industry precedent

This pattern predates coding agents; what is new is connecting agents to it, so we are not the first to do this.

- Uber (SLATE) and Lyft (Staging Overrides) built request-level sandboxing in-house: fork only changed services, share a stable baseline, route by key.
- Signadot commercialized that pattern on Kubernetes and cites customers such as Brex and DoorDash (vendor claims).
- Preview-environment lineage: Heroku/GitLab Review Apps, Vercel/Netlify deploy previews, Argo CD's ApplicationSet pull-request generator (namespace per PR); Shopify Spin is the full ephemeral environment alternative.
- Coding agents (Cursor, Codex, Claude Code, Copilot, Devin) run isolated per-task sandboxes but mostly validate at repo level, leaving the microservices-baseline verification gap this design fills. Our differentiation is the governance layer: intent/spec as contract, agent declares, platform provisions, evidence pack, human gate.

Sources:

- https://www.signadot.com/docs/concepts/introduction
- https://dev.to/signadot/creating-sandboxes-in-kubernetes-at-scale-5f6p

## Open questions

- Header-routing mechanism on AKS (ingress/service mesh, API Management?), and confirming AKS as the compute platform.
- On-demand policy details: wake trigger point, idle shutdown timer, node-pool scale-to-zero vs scheduled warm hours, acceptable wake latency.
- How much of the service flow is synchronous HTTP/gRPC vs event-driven?
- Build the sandbox layer in-house, or buy (e.g. Signadot-like) and focus on the agent/governance layer?
