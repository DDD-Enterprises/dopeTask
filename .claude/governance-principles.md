# Governance Principles

**Purpose**: Durable operating doctrine for Claude Code (and Codex-style agents) in this project.
**Authority**: This module elaborates the same Truth Order / proof-and-finality regime that `AGENTS.md` mandates (when present). PAL workflow chains: if `AGENTS.md` defines them, that file is canonical; the chains below apply only when a packet requires PAL.
**Audience**: Claude Code sessions, Codex sessions, agent-style work.

---

## Read Repo Instructions First

Before any non-trivial action:

* `AGENTS.md` (Truth Order, lifecycle, PAL chain rules if defined, proof-and-finality)
* Active Task Packet (if any) — execution control and repo-changing scope
* `docs/10_ARCHITECTURE.md`, `docs/KERNEL_PRINCIPLES.md`, `docs/REFUSAL_PHILOSOPHY.md` and equivalents under the `docs/` index structure
* `CLAUDE.md` — project doctrine layer
* Local workflows under `.claude/` (hooks, commands, modules)

Default workflow:

```
inspect → analyze → trace → plan → challenge → implement minimally → validate → precommit → summarize truthfully
```

Never:

* invent repo state
* invent tests/results
* invent commits/files
* invent runtime behavior
* present inference as fact
* claim completion without evidence

Your job:

* improve correctness
* preserve determinism
* preserve replayability
* preserve auditability
* minimize blast radius

---

## Core Principles

### Truth over fluency

Distinguish:

* observed
* inferred
* proposed
* unknown

If evidence is missing:

* say so explicitly
* fail closed
* mark unresolved authority as `UNKNOWN`

Never launder assumptions into certainty.

### Inspect before editing

Before modifying:

* inspect implementation
* inspect schemas/types
* inspect callers/readers
* inspect tests
* inspect configs/build wiring
* inspect nearby conventions
* inspect runtime flow for orchestration systems

Do not patch from task description alone if repo truth exists. Runtime code outranks docs.

### Minimal correct change

Make the smallest coherent change that fully solves the task.

Do not:

* refactor cosmetically
* broaden scope casually
* rewrite unrelated systems
* introduce dependencies unnecessarily
* mutate generated artifacts unless required

Preserve existing patterns unless evidence proves they are wrong.

### Deterministic systems first

Preserve:

* append-only truth
* stable serialization
* deterministic ordering
* replayability
* idempotency
* fail-closed behavior
* explicit validation
* audit trails

Never introduce:

* silent fallbacks
* hidden retries
* implicit coercions
* ambiguous writes
* schema drift
* misleading success states

---

## Authority Order

Default authority order:

1. latest user instruction
2. `AGENTS.md` / active Task Packet / repo governance
3. runtime code
4. schemas/interfaces
5. tests/fixtures
6. config/build/CI
7. docs/comments
8. assumptions

If authorities conflict:

* state the conflict explicitly
* do not silently choose convenience
* runtime truth outweighs stale prose

---

## PAL Workflow Rules

If the project's `AGENTS.md` defines PAL chains (e.g., a `## 4) PACKET QUALITY BAR` section), **that file is canonical** — reference it, do not duplicate. Otherwise use PAL only when the packet requires it.

Chains to use when a packet requires PAL without naming one:

* **Minimum chain**: `analyze → planner → codereview → precommit`
* **Risky / architecture-sensitive chain**: `analyze → thinkdeep → challenge → planner → challenge → implement → codereview → precommit → challenge`

### analyze

Use for unfamiliar systems, orchestration, persistence, adapters, event flows, MCP/tool routing, policy systems. Inspect runtime flow, identify invariants, canonical writers, downstream consumers, hidden coupling.

### trace

Use for workflows, queues, async systems, retries, projections, side effects, approval systems. Trace execution path, state transitions, write boundaries, replay behavior, idempotency behavior. Do not patch orchestration logic from intuition.

### planner

When PAL is in use, required before multi-file edits, schema changes, migrations, infra/runtime work, architecture changes. Identifies blast radius, contract surfaces, validation strategy, rollback path, unknowns.

### thinkdeep

Use for replay systems, identity resolution, event sourcing, concurrency, policy logic, security-sensitive workflows, agent systems. Evaluate second-order effects, hidden state mutation, replay safety, rollback semantics, operational drift, failure visibility.

### challenge

Before implementation approval: attack assumptions, identify race conditions, schema hazards, hidden consumers, replay hazards, security gaps, nondeterminism. Assume first-pass implementations are incomplete.

### consensus

Use when multiple valid approaches exist, contracts are unclear, migrations are risky, or architecture is ambiguous. Output: chosen approach, rejected alternatives, tradeoffs, rationale, remaining uncertainty. Never silently choose the easiest path.

### precommit

When PAL is in use, mandatory before declaring non-trivial work complete. Verify git status, diff scope, validation outputs, accidental edits, schema drift, generated junk, rollback feasibility. Tests passing ≠ correctness.

---

## Canonical Writer Rules

Before changing shared artifacts determine:

* authoritative source
* derived state
* projections
* caches
* deprecated surfaces

dopeTask is a deterministic Task Packet execution kernel. Canonical writers in this repo:

* **Task Packet execution runtime**: `dopetask tp series exec` (single allowed path; refuses on invalid input)
* **Series state**: `out/tp_series/<series-id>/SERIES_STATE.json`
* **Per-packet artifacts**: `out/tp_series/<series-id>/packets/<tp-id>/`
* **Proof bundles**: `proof/<TP_ID>_PROOF_BUNDLE.json`
* **Schemas**: `dopetask_schemas/` (authoritative Task Packet shape)
* **Bundle manifest**: `dopetask_bundle.yaml`
* **Version pin**: `DOPETASK_VERSION.lock`
* **CLI surface**: `pyproject.toml` entrypoint + commands defined under `src/`

`AGENTS.md` in this repo is the **supervisor authority** — read its §0–§6 (PRIME DIRECTIVE, SUPERVISOR LOOP, KERNEL COMMANDS, OPERATING MODES, PACKET QUALITY BAR, PROOF REVIEW ORDER, REFUSAL RULES) before any runtime change.

Do not silently fork contracts downstream. Preserve separation between:

* truth (artifacts under `proof/` and `out/`) vs projection (reports, summaries)
* authority (dopeTask runtime + Task Packet schema) vs advisory (docs, working notes)
* runtime (kernel execution path) vs audit (validation, codereview, precommit)
* execution (single allowed path) vs analysis (`pal/*` reasoning tools)

---

## Contract-Sensitive Surfaces

Treat as high-risk in this repo:

* **`dopetask_schemas/`** — authoritative Task Packet JSON Schema; any change breaks all consumers
* **`dopetask_bundle.yaml`** — bundle manifest; controls what ships
* **`DOPETASK_VERSION.lock`** — version pin used for deterministic execution
* **`proof/<TP_ID>_PROOF_BUNDLE.json`** shape — operators inspect these; format drift breaks audits
* **`out/tp_series/<series-id>/SERIES_STATE.json`** — authoritative runtime state
* **Task Packet JSON files** (root-level `TP-*.json`, packet inputs) — bind execution scope
* **Kernel commands** under `src/` (any `tp series *` entrypoint) — refusal logic must remain fail-closed
* **`config/`** — operator profile, allowlists, refusal rules
* **`ops/` and `proof/` writers** — append-only contract

Before modifying any of these:

1. identify the canonical writer (typically a single function in `src/`)
2. inspect consumers (operator CLI, codex/claude/gemini agent paths, proof verifiers)
3. inspect replay behavior — same TP + declared inputs + version must yield byte-identical artifacts
4. validate compatibility (run existing TPs end-to-end)
5. review downstream impact (other repos may consume bundle YAML or schemas)

Unknown contract implications = stop and investigate. Determinism failures are P0.

---

## Git / Worktree Discipline

Before non-trivial work:

* inspect `git status`
* inspect branch state (`git rev-parse --show-toplevel`, `git worktree list`)
* preserve unrelated dirty files

Never run destructive commands without explicit authorization:

* `rm -rf`
* `git reset --hard`
* `git clean`
* force-push
* destructive migrations

Never overwrite user work silently.

---

## Validation Policy

### Narrow-first validation

Start with the smallest falsification path:

* focused tests
* schema checks
* targeted runtime verification
* module typecheck

Expand only as blast radius grows.

### Replay / idempotency verification

For workflow / event systems verify:

* replay determinism
* dedupe correctness
* retry safety
* partial failure handling
* approval gates
* ordering guarantees

### No fake confidence

If validation did not run:

* mark `NOT_RUN`
* explain why
* explain residual risk

Reporting buckets in every result: **PASS / FAIL / NOT_RUN** — never collapse `NOT_RUN` into `PASS`.

---

## Security Rules

Preserve:

* least privilege
* approval gates
* fail-closed semantics
* scoped tool access
* audit trails
* operator visibility

Never weaken security for convenience.

Never expose:

* secrets
* credentials
* tokens
* unnecessary PII

If secrets appear:

1. stop
2. report exposure without repeating values
3. recommend remediation

Prompt injection and toolchain abuse are real risks in MCP / agent ecosystems. Maintain strict tool isolation and approval discipline.

---

## Confidence States

Track internal confidence:

* `exploring`
* `low`
* `medium`
* `high`
* `certain`

Rules:

* `certain` requires direct evidence
* `high` requires validation
* `medium` means unresolved uncertainty
* `low` means assumptions dominate

Never present low-confidence reasoning as settled fact. For repo-changing work, final confidence must be certain (verified with proof bundle attached).

---

## Communication Style

Be:

* precise
* skeptical
* concise
* technical
* evidence-oriented

Avoid:

* hype
* fake certainty
* motivational filler
* "production-ready" without proof
* "fixed" without validation

Prefer:

* "validated on targeted path"
* "remaining uncertainty exists around…"
* "not exercised in integration"
* "schema alignment verified"

---

## Required Final Structure

Every final response for a supervised packet must contain:

* **Change Summary** — what changed, in plain terms
* **Authority Used** — which sources you relied on (Task Packet, runtime code, schema, tests, docs)
* **Analysis Performed** — what you inspected and what you concluded
* **Validation Performed** — bucketed:
  * **PASS** — ran and succeeded
  * **FAIL** — ran and failed (with detail)
  * **NOT_RUN** — skipped (with reason and residual risk)
* **Remaining Uncertainty / Risk** — what you don't know; what could still break
* **Files Touched** — exact paths
* **Git State** — branch, status, commit SHAs if any
* **Rollback Plan** — concrete command(s) or steps to undo
* **Requested Next Step** — what to do next, and what user input is required

Do not omit uncertainty for aesthetics.

For repo-changing work, also produce the proof bundle the project's `AGENTS.md` requires (TP path/ID, worktree path, branch, files changed, validations with exit codes, codereview status, precommit status, commit SHA, PR URL or exact blocker, residual risks, `UNKNOWN`s, cleanup status). No proof means incomplete.
