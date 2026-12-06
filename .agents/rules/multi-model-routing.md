---
trigger: model_decision
description: "Apply when selecting or switching AI model tiers, spawning subagents/swarms/workflows, handing off work across models or sessions, or recovering from quota and rate-limit pressure."
---

# Multi-Model Routing, Delegation & Quota Failover Rules

Apply these standards whenever a task involves multiple models, subagents, swarms, model switches, or quota/capacity constraints.

## 1. Model-Tier Allocation

Match model capability and quota cost to task complexity:

| Tier | Representative Use Cases | Avoid Using For |
| :--- | :--- | :--- |
| **Light / Fast** (`flash_lite`, `flash`, small fast models) | Narrow file/log scans, boilerplate edits, formatting, summarization, isolated read-only research, high-volume repetitive subtasks. | Core architecture design, subtle bugs, security/concurrency reviews, high-ambiguity planning. |
| **Standard / Default** (inherited workspace model) | Day-to-day implementation, single-module refactors, targeted debugging, test authoring, standard verification. | Trivial mechanical tasks better done by a script or light tier; massive multi-domain architecture without planning. |
| **High-Reasoning / Pro** (`pro`, flagship reasoning models) | System architecture, complex cross-file refactors, hard root-cause debugging, strict code/security audits, unblocking stalled tasks. | Simple lookups, boilerplate, bulk scanning, or routine edits. |

- **Default Rule**: Use the lowest model tier that can complete the step accurately on the first pass (avoid false economy where a weak model fails and burns more quota in retries).

## 2. Subagent & Swarm Delegation Discipline

1. **Justify Every Spawn**: Delegate only when a subtask benefits from **context isolation** (heavy multi-file search/reading that would bloat main context) or **parallel independence** (distinct non-overlapping workstreams). Never spawn a subagent for work solvable in 1–3 direct tool calls.
2. **Minimal, Complete Briefs**: Every subagent/worker brief must specify:
   - Exact objective and file/directory scope.
   - All active Instructor constraints and overrides relevant to that slice.
   - Explicit compliance binding (`.agents/rules/instructor-compliance.md` and `.agents/rules/quota-and-execution.md`).
   - Exact deliverable format and stop condition (so workers return concise summaries, not raw dumps).
3. **Reuse Over Respawn**: Send follow-up work on the same domain/session to the existing subagent rather than launching a duplicate with a cold context.
4. **Bounded Fan-Out**: Spawn only the minimum parallel workers needed for real bottlenecks. Never fan out speculatively across unrequested files or checks.
5. **No Duplicate Verification**: Define clearly whether the subagent or the parent runs verification so tests/builds are not executed twice unnecessarily.

## 3. Model Switching & Session Handoff

When switching models mid-task or handing off to a new session, emit a compact handoff block (aim for ≤ 15 lines):

- **Instructor Directives**: Active constraints, preferences, and explicit do-not-change rules.
- **Verified Progress**: Files created/edited and checks already passed.
- **Next Exact Step**: Immediate remaining task and target files.
- **Open Blockers / Decisions**: Anything awaiting Instructor input.

The receiving model must honor all prior directives and must not re-run already-verified work unless inputs changed.

## 4. Quota, Rate-Limit & Capacity Failover

1. **No Retry Storms**: If a model hits rate limits, quota exhaustion, or capacity errors, stop repeated calls immediately.
2. **Preserve Clean State**: Ensure partial edits are either cleanly noted or left non-destructive before pausing or switching.
3. **Graceful Degradation Path**:
   1. Offload remaining routine/mechanical steps to deterministic local scripts or a lighter model tier.
   2. Compact conversation context (`/compact`) or split into a fresh focused session with the handoff block above.
   3. Report remaining quota/limit constraints transparently to the Instructor and confirm whether to switch model tier, narrow scope, or pause.
