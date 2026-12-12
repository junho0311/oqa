# OQA

**Evidence-based verification for code changes made with Claude Code.**

A coding agent says "done" from memory. OQA makes it prove it: every check leaves a row of evidence tied to a fingerprint of the code it looked at, and the verdict `DONE` / `INCOMPLETE` is built from that evidence alone. Change one line afterwards and the evidence is stale — the verdict goes back to `INCOMPLETE` until the checks run again.

OQA is a skill and four review agents — instructions only. It ships no scripts, installs nothing, and runs nothing of its own: the checks use git, your project's own test commands, and Claude Code subagents.

## Quick start

```
/plugin marketplace add junho0311/oqa
/plugin install oqa@oqa
```

Then, in a project under git, ask Claude:

> verify this change with OQA

Claude writes a short spec with you (what should be true when the work is done), you approve it, and Claude runs the checks and reports the verdict.

- **Needs:** git, and a test suite that runs from a command line.
- **Works on:** any language. Mutation testing uses the project's own mutation tool when one is installed; otherwise Claude makes the mutants by hand in a throw-away copy.

## What it does

- **Picks the checks a change needs** from a fixed rule table (kind and size of the change, what the spec asks for), with the reason for each.
- **Mutation testing on the changed lines.** Each changed line is broken on purpose in a throw-away copy, and at least one test must fail for the mutant to count as killed. A mutant that survives is a line your tests do not pin down.
- **Requirement tracing.** Every numbered expected result in the spec (`E1`, `E2`, …) must have a test tagged `verifies: <spec>/E1`, and that test must pass.
- **Reviews by separate subagents.** `silent-review` (five kinds of silent failure), `reasoning-review` and `reasoning-refute` (find a flaw by reasoning, then try to knock the finding down), `blind-check` (re-judge without seeing the conclusion). Findings go into a ledger; accepting one requires a reproduction test.
- **A verdict from evidence, not from the conversation.** Every result is recorded with the git tree hash of the working tree; the verdict counts only rows whose hash equals the code now, plus open findings and the user's approval.

What a verdict looks like when one added line can be broken without any test failing:

```
### Verdict — 2026-01-15, fingerprint 3f9c2a…
| check | required | state | latest row |
|---|---|---|---|
| Regression Test | yes | ok | pass — 48 passed |
| Mutation Test | yes | failed | fail — 14 mutants, 13 killed, 1 survived (calc.py:41 `<` → `<=`) |
| Requirements Traceability | yes | ok | pass — E1, E2 traced |

INCOMPLETE — Mutation Test failed: calc.py:41 survived.
```

## What OQA keeps in your repository

Everything lives under `.oqa/`, as Markdown:

| File | Purpose |
|---|---|
| `tests.md` | how to run the tests, with pass counts and run times |
| `specs/*.md`, `current` | specs with expected results, finish line, approval, and the verdict |
| `evidence.md` | one row per check run: date, check, fingerprint, result, what was counted |
| `findings.md` | review findings and how each was closed |

## What runs on your machine

- **Your test commands**, in the repository and in throw-away copies of it outside the repository (for mutation testing). Mutants are never written into the repository itself.
- **git**, read-only except for a temporary index file used to compute the code fingerprint.
- **Your project's mutation or coverage tool**, only if it is already installed. OQA does not install one.

No network access of its own, no downloads, no credentials, no hooks.

## Privacy

- **OQA collects nothing.** There is no server, no account, no analytics and no telemetry. The author receives no data from anyone who installs it.
- **What is written stays in your repository**, under `.oqa/`. OQA does not record git author names or e-mail addresses, the account name or the machine name.
- **The review subagents are Claude Code subagents.** When one runs, the code it reads goes to the model exactly as in any other Claude Code session, under the terms of your own Claude plan. OQA adds no other recipient.

## Limits — read before relying on it

- **It is a procedure, not a program.** Nothing outside the conversation enforces it: the evidence is only as honest as the run it was copied from. The skill tells Claude to write a row only for output it saw in the session, and to say so when a step could not be done.
- **It measures tests, not truth.** A requirement nobody wrote down is not traced, and a wrong expected result that is tested faithfully still passes.
- **A tagged test that passes is not proof of a good test.** Tracing checks that the tagged test exists and passes; mutation shows whether the tests together bite the changed lines.
- **Mutation testing is slow.** Each mutant runs the tests that cover its line. The skill estimates the time first and asks before a run over 30 minutes.
- **It guards against honest mistakes, not against tampering.** Evidence, specs and the approval line are plain text files.
- **The reviewing subagents are the same model family as the author.** They catch real problems, but they are a weaker independent eye than another vendor's model or a human reviewer.

## Layout

```
.claude-plugin/plugin.json
skills/oqa/            the skill, the spec template, reference docs
agents/                silent-review, reasoning-review, reasoning-refute, blind-check
```

## License

MIT
