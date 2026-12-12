---
name: oqa
description: Verify a code change with evidence instead of saying "done" from memory. Use when the user asks to verify, QA, check, or prove a change ("verify this", "is it really done?", "run QA", "mutation test this", "prove the tests catch it"), before claiming a coding task is complete or committing it, when starting work that should end in a verified result (write the spec first), or when looking at an unfamiliar repository for risky modules. OQA picks the checks the change needs from a fixed rule table, breaks the changed lines on purpose to see that the tests notice, traces each expected result to a passing test, records every result against a fingerprint of the code, and answers DONE only when every required check has evidence for the code as it is now.
---

# OQA — evidence-based verification

OQA replaces "I think it's done" with a verdict built from recorded evidence.
Every result is written down with a **fingerprint of the code it looked at**; changing one line makes all earlier evidence stale.
The verdict is `DONE` only when every required check has good evidence for the code as it is now and the user approved the spec.

OQA is a procedure, not a program: it ships no scripts and adds nothing to the machine. The checks run with the project's own test command, git, and the review agents of this plugin. That means it holds only as far as it is followed — **when a step cannot be done, say so; never fill it in from expectation.**

`<root>` below is the root of the git repository being verified. Its working state lives in the `.oqa` folder at `<root>`. Every file OQA writes there is a Markdown file; below they are named without the extension.

The detailed procedures are in the `verify` reference, in the `references` folder next to this skill. The review targets are in the `review-scope` reference beside it. The spec template is in the `templates` folder.

## Rules

1. **Not run = not done.** Never report a check as passed unless it ran in this session and you saw its output. If a tool, a test command or a step is missing, say that.
2. **The verdict table decides.** Fill it in from the evidence file as the `verify` reference describes. If it does not come out `DONE`, do not tell the user the work is complete; give the reasons it lists.
3. **The spec comes first and the user approves it.** Write the expected results before changing code. Only the user's own words, in double quotes, go under `## Approval` — never write an approval yourself.
4. **Do not lower the bar mid-way.** Do not shorten the finish line, skip mutants, or declare a mutant equivalent to reach `DONE`. If a required check cannot be completed, stop and ask the user.
5. **A finding is not closed by saying it was fixed.** Accepting a finding needs a reproduction test that failed before the fix.
6. **Estimate before launching subagents.** Tell the user roughly how many tokens a review agent will read before starting it.
7. **Unknown is not pass.** A test that timed out, a step that was skipped, a file nobody looked at: each is "cannot judge", never folded into a pass.

## Files in the `.oqa` folder

| File | What it holds | Who writes it |
|---|---|---|
| `specs/<date>_<name>` | the spec of one piece of work (a copy of the spec template) | you, approved by the user |
| `current` | the name of the spec in use, one line | you |
| `tests` | how to run the tests: one row per test file or suite, with its command and roughly how long it takes | you, once per repository |
| `evidence` | one row per check run: date, check, fingerprint, result, basis. **Append only** — never edit or delete an earlier row | you, right after each check |
| `findings` | one row per review finding, with its state | you |

Commit the specs, `current`, `tests` and `findings` with the work. The evidence file may be committed or kept local; either way the fingerprint, not the commit, ties it to the code.

## The fingerprint

The fingerprint is the id of the git tree of the whole working tree — tracked and untracked files, ignored files left out, the `.oqa` folder left out — computed without touching the real index. To measure it from `<root>`:

1. Copy git's index file to a temporary index file inside the git folder
2. Point git at that temporary index (git's index-file environment setting) for the next two steps only
3. Stage every change into the temporary index, excluding the `.oqa` folder (an "add all" with an exclude pathspec)
4. Ask git to write a tree from that index; it prints one 40-character id — that is the fingerprint
5. Delete the temporary index and clear the setting, so the real index and the next git command are untouched

Same code → same id; any edit to a file outside the `.oqa` folder → a different id. If any step fails, the fingerprint is unknown and so is every check that needs it.

## The loop for one change

1. **Spec.** Copy the spec template into the `.oqa` specs folder as `<date>_<name>` and write that name into `current`. Fill in what and why, the numbered expected results (`- E1 …`) and the finish line (the check names this work must satisfy, from the rule table in the `verify` reference). Show it to the user and wait for approval; put their words under `## Approval`.
2. **Test list.** If the `tests` file does not exist, write it: find how the project runs its tests (its README, CI configuration, package scripts), run them once on the clean commit, and record each command with its pass count and run time. A test that already fails before the change is written down as such — it cannot be used to judge anything until it passes.
3. **Change the code and write tests.** Tag the test that proves each expected result with a comment `verifies: <spec name>/E1` (in the test file's comment syntax).
4. **Plan the checks.** Ask git for the changed files with their added and removed line counts, and for untracked files; match them against the rule table in the `verify` reference, and write the picked checks into the spec's `## Results` as a plan: each check, required or recommended (required = on the finish line), and the reason.
5. **Reviews first**, if any were picked. For each: measure the fingerprint, launch the agent, judge its findings, add a row to the evidence file with the fingerprint measured **before** the agent started. Agents shipped with this plugin: `silent-review`, `reasoning-review`, `reasoning-refute`, `blind-check`. Record findings in the findings file; fix them together. At most two review rounds — if a third seems needed, ask the user.
6. **Test checks, once, before committing:** regression tests, mutation, traceability — the procedures are in the `verify` reference. Each adds its own row to the evidence file.
7. **Verdict.** Measure the fingerprint now and fill in the verdict table (the `verify` reference, "The verdict"). `DONE` → commit, spec included. `INCOMPLETE` → fix only the listed reasons, then repeat from step 4 (any fix changes the fingerprint and turns all evidence stale — collect fixes and redo once). `NEEDS DECISION` → tell the user exactly what is listed and let them decide. `UNKNOWN` → something could not be measured; say what.

Run steps 4–7 **before** committing: the checks are about the uncommitted change.

## Reading the results

| You see | Meaning | What to do |
|---|---|---|
| mutant **survived** | a changed line was broken on purpose and every test still passed | add a test that pins that behaviour, or — only if no test could ever tell the difference — declare it as an equivalent mutant (the `verify` reference); the verdict then asks the user |
| mutant **killed** | a test failed on the broken line, and the same test passed on the unbroken code | nothing — this is what a working test looks like |
| mutant **timed out** | the test hung on the broken line | not killed: unknown whether a test checks that rule. Look at it |
| **gap** | changed lines that no test runs through | add a test, or say that the lines are not covered |
| evidence row **stale** | the row's fingerprint differs from the fingerprint now | run that check again |
| check **missing** | no row at all for this check | run it, or ask the user to take it off the finish line |
| **cannot judge** | something could not be measured (no test selected, a test failing before any mutant, a file nobody can check) | read the reason and fix the cause; it is not a pass |
