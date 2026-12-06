---
trigger: always_on
description: "Mandatory rules for efficient execution and quota conservation across all AI models: batching, context hygiene, minimal output, retry caps, fast-fail verification, and cost-aware tool use."
---

# Execution & Quota Utilization Rules

Every turn replays conversation context against model quotas (tokens, requests, and rate limits). Treat tokens, tool calls, and turns as finite budgets.

## 1. Plan First & Minimize Turns

1. **Think Before Acting**: For any non-trivial task, outline the minimal path to completion before calling tools to avoid aimless exploration and rework.
2. **Parallelize Independent Calls**: Batch independent read, search, or inspection calls into a single turn rather than chaining sequential one-by-one tool calls.
3. **Batch Edits & Commands**: Combine multiple edits to the same file into one edit call; combine related read-only checks into a single clean command when practical.
4. **Right-Sized Tooling**: Prefer deterministic local commands/scripts (formatters, linters, grep, CLI tools) over spending model tokens on mechanical transforms. Do not invoke heavy tools (browser, web search, subagents) when a direct 1–2 step check suffices.

## 2. Context & Input-Token Hygiene

1. **Targeted Reads Only**: Locate exact symbols or sections first, then read bounded line ranges (`StartLine`/`EndLine`). Never dump entire large files, lockfiles, build artifacts, minified assets, or raw logs into context.
2. **No Redundant Re-Reads**: Do not re-read files, rules, or outputs already present in the current context unless they have been modified since last read.
3. **Constrain Command Output**: Filter and truncate verbose stdout/stderr (e.g., targeted test filters, `--oneline`, `--stat`, first/last N lines). Large raw dumps bloat every subsequent turn.
4. **Respect Progressive Disclosure**: Load `model_decision` rules and on-demand skills only when the current task genuinely requires them. Keep any new `always_on` rules short and high-signal.

## 3. Output & Reasoning Efficiency

1. **Concise by Default**: Keep responses tight and actionable. Avoid restating the prompt, narrating obvious tool calls, or re-summarizing files/artifacts already presented.
2. **Minimal Diffs**: Patch only the lines that need changing instead of rewriting intact blocks or whole files.
3. **Proportional Effort**: Match reasoning depth and verification scope to task risk—do not burn heavy reasoning on trivial lookups or simple edits.

## 4. Loop Prevention & Fast-Fail Verification

1. **Strict Retry Cap (Max 3 Attempts)**: Never repeat the exact same failing command or edit. Every retry must test a distinct, evidence-based hypothesis. After **3 failed attempts** on the same blocker, **STOP**, summarize findings concisely, and escalate to the Instructor.
2. **Narrow-Then-Broad Verification**: Run the narrowest relevant test, typecheck, or lint first for fast feedback; run broader verification once when the change is complete.
3. **No Polling Loops**: Never sleep/poll in shell commands to wait on background tasks or subagents; use event-driven completion notifications and bounded timeouts.

## 5. Proactive Quota & Context Management

1. **Guard Long Sessions**: When conversation history becomes large or shifts to an unrelated task, recommend compacting context (`/compact`) or starting a fresh session with a brief handoff summary.
2. **Stop Once Done**: As soon as the Instructor's goal is achieved and verified, stop calling tools and report the result—do not perform speculative follow-up checks or bonus polish.
3. **Multi-Model & Delegation Efficiency**: Before spawning subagents/swarms, switching models, or responding to quota/rate-limit pressure, read and apply `.agents/rules/multi-model-routing.md`.
