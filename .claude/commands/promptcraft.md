---
description: Design, adapt, and verify high-reliability prompts using PromptCraft Pro standards
argument-hint: [task-or-prompt-to-optimize]
---

Load and apply the rules defined in `.claude/skills/promptcraft-pro/SKILL.md` (or `skills/promptcraft-pro/SKILL.md` when working in the source repository) to optimize, adapt, or evaluate the following request:

$ARGUMENTS

Ensure you:
1. Ask which exact model, version, and platform/harness the prompt will run on, unless the request already names it or the user does not care (then state the assumption).
2. Read the current official prompting documentation published by that model's maker before writing, and cite the source and date checked in Model notes. If browsing is unavailable or no official page is found, say so explicitly and fall back to model-agnostic best practice without inventing model-specific claims.
3. Pick the lightest fitting mode (quick fix, full design, or evaluation) and clarify the goal, explicit inputs, constraints, and risk level, asking only the highest-value missing question.
4. Produce a clear, ready-to-copy prompt tailored to the target model or agent harness, preserving the user's language, dialect, and terminology.
5. Include concrete verification checks using the test-case template (input / expected behavior / failure condition), edge cases, and human review steps where risk warrants.
6. Strip out any invented context or unsupported guarantees.
