---
name: skill-benchmark
description: Compare Claude with and without a skill on matched tasks, measuring quality, revisions and available usage data.
---

# skill benchmark

Define the acceptance criteria before running either condition. Choose representative prompts with checkable outputs, including one case where the skill should add little value. Reserve fresh cases for final evaluation if tuning the skill.

Run the same prompt and inputs in fresh sessions, once with the skill enabled and once without it. Keep model version, tools, permissions and settings fixed. Record the skill revision, invocation method and any activation evidence. Alternate run order across cases. For variable results, repeat matched runs within the available budget.

Score outputs against the same rubric, blinded to condition when feasible. Record first-pass acceptance, material errors, follow-up turns and total usage through acceptance. Apply the same retry limit and feedback rule to both conditions. Keep failed runs visible. Separate reported input, output and cached tokens where available; use actual billed cost or document the rates used. Mark missing telemetry as unavailable.

Return a paired results table and a short conclusion naming the tasks helped, regressions and sample-size limits. If execution or telemetry is unavailable, supply the runnable comparison protocol and label results unmeasured. Never report a simulated run as observed.
