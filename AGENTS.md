# Project Rules Charter (`beta`)

All AI models, agents, and subagents operating in this repository are bound by the project rules in `.agents/rules/`.

## Rule Index

- **Always Active — Instructor Compliance**: `.agents/rules/instructor-compliance.md`
  Governs authority hierarchy, strict instruction fidelity, approval gates, honesty/verification, and cross-model compliance with the user (Instructor).
- **Always Active — Execution & Quota Efficiency**: `.agents/rules/quota-and-execution.md`
  Governs parallel batching, context/token hygiene, retry caps, fast-fail verification, and quota conservation.
- **On-Demand — Multi-Model Routing & Handoff**: `.agents/rules/multi-model-routing.md`
  Consult before spawning subagents/swarms, switching models, handling heavy multi-step workflows, or recovering from quota/rate limits.

## Runtime Loading Note

- **Antigravity runtimes**: The `always_on` rules above are auto-injected into your context; do **not** re-read them with file tools (preserve tokens and quota). Load `model_decision` rules only when relevant.
- **Other AI tools / models** (e.g., Claude Code, Codex, Cursor, custom scripts): Read `.agents/rules/instructor-compliance.md` and `.agents/rules/quota-and-execution.md` before executing tasks, and consult `.agents/rules/multi-model-routing.md` when delegating or switching models.
