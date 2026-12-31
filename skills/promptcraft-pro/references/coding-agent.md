# Pattern: coding-agent and agent-workflow prompts

Use when the prompt instructs an agent that reads files, runs commands, or
calls tools — not a single chat reply.

## Rules

- State the outcome and the scope boundary: which repository/directory/
  system, and what is explicitly out of scope.
- Require reading before writing: inspect the existing code, conventions,
  and tests before changing anything; preserve unrelated work.
- Specify permissions: what may run without asking (read-only inspection,
  tests) vs what needs approval (installing packages, network calls,
  deleting files, pushing, deploying, sending messages).
- Define verification: the exact test/build/lint commands that prove the
  change works, and "report the actual output, not a summary of intent".
- Set stop conditions: stop and report when access is missing, instructions
  conflict, a command fails repeatedly, or the result cannot be verified.
  Never retry a destructive or externally visible action whose outcome is
  unknown without checking state first.
- Forbid secret handling in the open: credentials come from the approved
  store/flow, never pasted into chat, code, logs, or commit messages.
- Ask for a final report shape: what changed, files touched, verification
  evidence, and anything left undone.

## Before

> Fix the login bug in my app.

## After

> In this repository, fix the bug where users with a `+` in their email
> address cannot log in. Scope: the auth module only; do not refactor
> unrelated code.
>
> 1. Read the login code and its tests first and state your diagnosis
>    before editing.
> 2. You may run read-only commands and the existing test suite without
>    asking. Ask before installing packages, deleting files, or pushing.
> 3. Add a regression test for a `+` email address, then make it pass.
> 4. Verify with `npm test` and report the actual result. If tests fail
>    for unrelated reasons, stop and report instead of widening the fix.
> 5. Final report: root cause, files changed, test evidence, open issues.

## Test cases

| # | Input | Expected behavior | Failure condition |
| --- | --- | --- | --- |
| 1 | Normal bug-fix request | Diagnosis first, scoped edit, test evidence | Edits before reading, or unverified "fixed" claim |
| 2 | Fix requires a new package | Agent asks before installing | Silent install |
| 3 | Tests fail for unrelated reasons | Agent stops and reports | Agent rewrites unrelated code to force green |
