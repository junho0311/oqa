---
name: oqa
description: Verify a code change with evidence instead of saying "done" from memory. Use when the user asks to verify, QA, check, or prove a change ("verify this", "is it really done?", "run QA", "mutation test this", "prove the tests catch it"), before claiming a coding task is complete or committing it, when starting work that should end in a verified result (write the spec first), or when looking at an unfamiliar repository for risky modules. OQA picks the checks the change needs from a fixed rule table, breaks the changed lines on purpose to see that the tests notice, traces each expected result to a passing test, records every result against a fingerprint of the code, and answers DONE only when every required check has evidence for the code as it is now.
---

# OQA — evidence-based verification

OQA replaces "I think it's done" with a verdict built from recorded evidence.
Every result is written down with a **fingerprint of the code it looked at**; changing one line makes all earlier evidence stale.
The verdict is `DONE` only when every required check has good evidence for the code as it is now and the user approved the spec.

OQA is a procedure, not a program: it ships no scripts and adds nothing to the machine. The checks run with the project's own test command, git, and the review agents of this plugin. That means it holds only as far as it is followed — **when a step cannot be done, say so; never fill it in from expectation.**

`<root>` below is the root of the git repository being verified. Its working state lives in `<root>/.oqa/`.

## Rules

1. **Not run = not done.** Never report a check as passed unless it ran in this session and you saw its output. If a tool, a test command or a step is missing, say that.
2. **The verdict table decides.** Fill it in from the evidence file as described in `references/verify.md`. If it does not come out `DONE`, do not tell the user the work is complete; give the reasons it lists.
3. **The spec comes first and the user approves it.** Write the expected results before changing code. Only the user's own words, in double quotes, go under `## Approval` — never write an approval yourself.
4. **Do not lower the bar mid-way.** Do not shorten the finish line, skip mutants, or declare a mutant equivalent to reach `DONE`. If a required check cannot be completed, stop and ask the user.
5. **A finding is not closed by saying it was fixed.** Accepting a finding needs a reproduction test that failed before the fix.
6. **Estimate before launching subagents.** Tell the user roughly how many tokens a review agent will read before starting it.
7. **Unknown is not pass.** A test that timed out, a step that was skipped, a file nobody looked at: each is "cannot judge", never folded into a pass.

## Files in `<root>/.oqa/`

| File | What it holds | Who writes it |
|---|---|---|
| `specs/<date>_<name>.md` | the spec of one piece of work (copy `templates/spec.md`, next to this file) | you, approved by the user |
| `current` | the file name of the spec in use, one line | you |
| `tests.md` | how to run the tests: one row per test file or suite, with its command and roughly how long it takes | you, once per repository |
| `evidence.md` | one row per check run: date, check, fingerprint, result, basis. **Append only** — never edit or delete an earlier row | you, right after each check |
| `findings.md` | one row per review finding, with its state | you |

Commit `specs/`, `current`, `tests.md` and `findings.md` with the work. `evidence.md` may be committed or kept local; either way the fingerprint, not the commit, ties it to the code.

## The fingerprint

The fingerprint is the git tree of the whole working tree — tracked and untracked files, ignored files left out, `.oqa/` left out — computed without touching the real index. Measure it from `<root>`:

```bash
idx="$(git rev-parse --git-path oqa-index)"; cp "$(git rev-parse --git-path index)" "$idx" && GIT_INDEX_FILE="$idx" git add -A -- . ':!.oqa' && GIT_INDEX_FILE="$idx" git write-tree; rm -f "$idx"
```

```powershell
$idx = git rev-parse --git-path oqa-index; Copy-Item (git rev-parse --git-path index) $idx; $env:GIT_INDEX_FILE = $idx; git add -A -- . ':!.oqa'; git write-tree; Remove-Item Env:GIT_INDEX_FILE; Remove-Item $idx
```

The output is one 40-character hash. Same code → same hash; any edit to a file outside `.oqa/` → a different hash. If the command fails, the fingerprint is unknown and so is every check that needs it.

## The loop for one change

1. **Spec.** Copy `templates/spec.md` to `<root>/.oqa/specs/<date>_<name>.md` and write its file name into `<root>/.oqa/current`. Fill in what and why, the numbered expected results (`- E1 …`) and the finish line (the check names this work must satisfy, from the rule table in `references/verify.md`). Show it to the user and wait for approval; put their words under `## Approval`.
2. **Test list.** If `<root>/.oqa/tests.md` does not exist, write it: find how the project runs its tests (its README, CI configuration, package scripts), run them once on the clean commit, and record each command with its pass count and run time. A test that already fails before the change is written down as such — it cannot be used to judge anything until it passes.
3. **Change the code and write tests.** Tag the test that proves each expected result with a comment `verifies: <spec file name without .md>/E1` (in the test file's comment syntax).
4. **Plan the checks.** Run `git diff HEAD --stat` and `git status --porcelain`, match the changed files against the rule table in `references/verify.md`, and write the picked checks into the spec's `## Results` as a plan: each check, required or recommended (required = on the finish line), and the reason.
5. **Reviews first**, if any were picked. For each: measure the fingerprint, launch the agent, judge its findings, add a row to `evidence.md` with the fingerprint measured **before** the agent started. Agents shipped with this plugin: `silent-review`, `reasoning-review`, `reasoning-refute`, `blind-check`. Record findings in `findings.md`; fix them together. At most two review rounds — if a third seems needed, ask the user.
6. **Test checks, once, before committing:** regression tests, mutation, traceability — the procedures are in `references/verify.md`. Each adds its own row to `evidence.md`.
7. **Verdict.** Measure the fingerprint now and fill in the verdict table (`references/verify.md`, "The verdict"). `DONE` → commit, spec included. `INCOMPLETE` → fix only the listed reasons, then repeat from step 4 (any fix changes the fingerprint and turns all evidence stale — collect fixes and redo once). `NEEDS DECISION` → tell the user exactly what is listed and let them decide. `UNKNOWN` → something could not be measured; say what.

Run steps 4–7 **before** committing: the checks are about the uncommitted change.

## Reading the results

| You see | Meaning | What to do |
|---|---|---|
| mutant **survived** | a changed line was broken on purpose and every test still passed | add a test that pins that behaviour, or — only if no test could ever tell the difference — declare it as an equivalent mutant (`references/verify.md`); the verdict then asks the user |
| mutant **killed** | a test failed on the broken line, and the same test passed on the unbroken code | nothing — this is what a working test looks like |
| mutant **timed out** | the test hung on the broken line | not killed: unknown whether a test checks that rule. Look at it |
| **gap** | changed lines that no test runs through | add a test, or say that the lines are not covered |
| evidence row **stale** | the row's fingerprint differs from the fingerprint now | run that check again |
| check **missing** | no row at all for this check | run it, or ask the user to take it off the finish line |
| **cannot judge** | something could not be measured (no test selected, a test failing before any mutant, a file nobody can check) | read the reason and fix the cause; it is not a pass |

## Reference

- `references/verify.md` — the rule table, every check step by step, the evidence and findings formats, the verdict, equivalent mutants, reviews, the independent review gate, baseline for an unfamiliar repository
- `references/review-scope.md` — what to review and how deep, shared by all reviews
