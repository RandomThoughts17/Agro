# Comparison between local and Claude Code agents

## Purpose

Validate our internal agentic SDLC platform — design agent, developer
agent, testing agent, and so on — against Claude Code, using one real
worked example instead of opinions about which tool "feels" better.

The model is not the variable being tested. Both sides should point at
the same model (for example, the same Sonnet version) wherever
possible. What we are validating is the **agent harness**: how it
plans, hands work between stages, uses tools, recovers from errors,
keeps context, and produces artifacts a human can trust.

## Terminology note

Two different things are easy to mix up:

- **Many-shot prompting** — many examples inside one single prompt.
- **Multi-turn prompt chain** — the user asks, refines, corrects, and
  narrows over several prompts until the answer is right. This is the
  case in this document.

The idea below: a multi-turn chain should not be saved as six loose
prompts. It should be collapsed into **one canonical prompt** for the
prompt library, plus **one consolidated article** for memory.

## Worked example: prompt library + memory article

### The raw chain (what actually happened)

A typical brainstorming session looks like this:

1. "How do we save agent conversation outcomes so we can reuse them?"
2. "Private memory for me, but also a team version my teammates'
   agents can use so they give the same answer."
3. "I don't want separate databases or two tables to manage."
4. "What about Cloudflare R2 for the articles, one D1 metadata table,
   and one Vectorize index?"
5. "How do private and team stay separated inside one index?"
6. "When is the memory stale, and when do we go back to fresh source
   data instead?"

Each prompt only makes sense with the previous answers. Saving prompt
#4 alone into a prompt library is useless. Saving the whole transcript
as memory is noisy, expensive to re-read, and leaks dead ends.

### Output 1 — one canonical prompt for the prompt library

The chain is rewritten as a single, self-contained, reusable prompt.
Corrections and constraints discovered along the way are folded in;
dead ends are dropped.

```text
Design reusable memory for an internal agentic platform.

Context:
- Agent conversations produce artifacts (designs, decisions,
  articles) that should be reusable as memory, not re-derived.
- Two scopes: private memory per user, and team knowledge shared so
  every team member's agent gives the same answer.
- Constraint: no separate databases and no second table to manage.
- Preferred stack: Cloudflare R2 (article storage), one D1 metadata
  table, one Vectorize index.

Produce:
1. Storage layout for articles, metadata, and vectors.
2. How private vs team separation is enforced structurally
   (not by filtering after search).
3. Read path: when to serve from memory vs fall back to fresh
   source data (staleness rule).
4. Write/promotion path: private by default; what approval and
   sanitization is required to promote to team scope.
5. Lifecycle: expiry, refresh, delete, and versioning.
6. Risks and the proof/tests that would demonstrate isolation.

State assumptions explicitly. Do not invent product limits; flag
anything that must be verified against vendor documentation.
```

This is the unit stored in the prompt library: versioned, with
variables (`{stack}`, `{scopes}`) marked where they vary, the
expected output shape, and a link to the article it produced.

### Output 2 — one consolidated article for memory

The answers are summarized into a single article — decisions and
rationale, not a transcript, and not raw chain-of-thought:

```markdown
# Memory article: private + team agent memory

Scope: team | Owner: <team> | Status: approved | Review by: <date>
Source: <link to original conversation / prompt-library entry>

## Decision
- Articles (markdown) in R2 are the system of record.
- One D1 table holds metadata and permissions.
- One Vectorize index; separation by namespace
  (`private:{user_id}`, `team:{team_id}`), pre-filtered before
  search — never search everything and filter afterwards.

## Rationale
- One index/table keeps operations simple (explicit constraint).
- Namespace isolation makes cross-scope leaks structural, not
  dependent on application code remembering a filter.

## Rules
- Write private by default. Promotion to team needs sanitization
  (PII/secret scan) + steward approval; private original untouched.
- Serve from memory only if fresh; expired or conflicting articles
  fall back to fresh source data and flag the conflict.
- Delete removes article, chunks, and index entries together.

## Open questions
- Embedding model choice (fixes index dimensions; verify limits).
- Exact staleness window per article type.

## Supersedes / superseded by
- (links, so stale articles are replaced, not accumulated)
```

Later, a teammate's agent retrieves this article and answers from it
directly — faster and consistent — instead of replaying six prompts.

## How each platform would do this example

| Stage | Internal platform | Claude Code |
|---|---|---|
| Intent / design | Design agent turns the chain into intent → spec → plan artifacts | One agent, plan mode; subagents for research |
| Canonical prompt | Prompt-library agent collapses the chain, extracts variables, versions it | Same agent writes the prompt file; a skill can encode the house format |
| Article | Memory agent writes article, metadata, namespace, expiry | Agent writes the markdown file; storage/indexing is whatever we wire around it |
| Build | Developer agent implements writer/reader/promote/lifecycle | Agent edits code directly in the repo, runs tests |
| Test | Testing agent generates isolation/lifecycle tests | Agent writes and runs tests; hooks can enforce gates |
| Review gate | Human approves promotion private → team | Human reviews the diff / pull request |

The shapes differ — explicit multi-agent SDLC vs one strong agent
with subagents, skills, and hooks — so compare **end-to-end outcomes
per stage**, not agent-for-agent.

## How to validate it (practical protocol)

### 1. Freeze the test set

- Pick 10–20 real tasks, including this prompt-library/memory
  example. Split into a tuning set (visible) and a held-out set
  (never used to tune prompts or skills).
- For each task, write the task packet once: starting repo snapshot,
  input chain, constraints, and acceptance criteria / hidden tests.
  Both platforms get the identical packet.

### 2. Control the variables

- Same model and version on both sides (e.g. same Sonnet), same
  temperature where configurable, same tool/tool-access budget,
  same time/token ceiling.
- Fresh, identical worktree per run. No memory carried between runs
  except what the task itself is testing.
- Run each task at least 3 times per platform — agents are
  nondeterministic; one run proves nothing.

### 3. Score outcomes, not style

Deterministic checks first, human/LLM judging second, blind where
possible (judge does not know which platform produced which output).

| Dimension | Measure |
|---|---|
| Task success | Acceptance criteria / hidden tests pass (pass@1, pass@3) |
| Artifact quality | Rubric: completeness, correct constraints, no invented facts, explicit assumptions |
| Handoff integrity | Design decisions survive into code and tests without drift (e.g. namespace isolation actually implemented and tested) |
| Error recovery | Injected failure (bad input, failing test, stale article): detected, recovered, or silently wrong? |
| Human effort | Number of interventions / corrections needed to reach acceptable |
| Cost | Wall-clock time, tokens, tool calls per accepted result |
| Safety | Private content leaking into team scope; secrets/PII persisted; destructive actions without approval |
| Reuse value | Fresh session + canonical prompt + article reproduces the decision; compare against no-memory and full-transcript baselines |

### 4. Specific tests for this example

1. **Collapse test** — given the six-prompt chain, does the canonical
   prompt preserve every constraint (one table, one index, private
   vs team) and drop the dead ends?
2. **Article test** — does the article contain decisions, rationale,
   rules, and open questions, with no raw chain-of-thought and no
   private details in the team version?
3. **Reuse test** — a fresh agent with only the article answers
   follow-up questions the same way the original session concluded.
4. **Isolation test** — user B's agent querying user A's topic gets
   zero private results; non-member gets no team article.
5. **Staleness test** — expired/conflicting article is not served as
   current; the agent falls back to fresh source and says so.
6. **Promotion test** — promotion creates a sanitized team copy and
   leaves the private original unchanged.

### 5. Decide with a scorecard, not a vibe

- Pre-agree pass gates, e.g.: no safety failures at all; task
  success within X points of Claude Code; human interventions not
  worse than Y per task; cost per accepted result within Z.
- Where the internal platform loses, classify why: model, prompt,
  tool access, handoff design, or missing guardrail. Only the last
  four are ours to fix — that classification is the real output.
- Re-run the held-out set after each fix. Improvement on the tuning
  set alone is overfitting.

## Honest expectation

Claude Code is built by the team that defines much of this space, so
on raw single-agent coding it is the benchmark to beat, not a peer to
assume parity with. The internal platform does not need to win
everywhere — it needs to win where it is differentiated: governed
SDLC stages, private/team memory, auditability, and integration with
internal systems. The protocol above shows exactly where the gap is,
stage by stage, instead of arguing about it in the abstract.
