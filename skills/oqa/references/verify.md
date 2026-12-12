# Verification

How OQA's checks work, what counts as evidence, and in which order to run them.
Decide **before starting** what you will look at to call the work done — not after the implementation is finished.

`<root>` is the root of the repository being verified. OQA uses only what is already there: git, the project's own test commands, and the agents of this plugin. It adds nothing to the machine.

---

## Definition of done

**If it was not run, it is not done.** Write "done" only after running it — and with OQA, only when the verdict table comes out `DONE`.

- A test that passes without an assertion is fake. A test that does not say what must equal what always passes
- Before starting, write the **success condition as a sentence** (the spec's `## Expected results`, numbered `E1`, `E2`, ...). If you cannot write it, it is not a goal yet
- For work with several steps, write how each step is confirmed

## Fake operation — the worst failure

Talking as if a tool that is not there had been called, and making up its result, is something that really happens.
A verification that runs fake is worse than none: without it the item stays "not confirmed", with a fake run **it is recorded as confirmed**.

| Situation | What to do |
|---|---|
| Before running a tool or command | Check first that it exists |
| When it does not exist | **Say that it does not exist.** Do not pretend and invent a result |
| When falling back to a substitute procedure | State that a substitute was used |
| When only part was run | Write how far it was run. Do not write "mostly passes" |

Because OQA is a written procedure, the evidence file is only as honest as the hand that writes it. **Write a row only for a run whose output you saw in this session**, and copy the numbers from that output.

---

## The rule table — which checks a change needs

Match the changed files (ask git for the diff against HEAD with added and removed line counts per file, and for untracked files; nothing in the `.oqa` folder counts) against this table. Every row whose condition holds is picked.

Kinds of file used below:
- **test file** — under a folder named for tests, or named like a test by the conventions of the project's language (a name that starts or ends with "test")
- **text** — Markdown, plain-text, reStructuredText and AsciiDoc documents, images, PDFs, and the license, notice, changelog and authors files. Nothing else: the git ignore file and the files that list what the project depends on decide which code runs, so they are not text
- **UI** — web pages, stylesheets and front-end scripts or components that render a screen
- **source** — every other file of code; configuration (JSON, YAML, TOML, SQL) counts as source for traceability

| Check | Picked when |
|---|---|
| Regression Test | anything changed |
| Mutation Test | a source file (not a test file) changed |
| Manual Mutation Test | the added lines of a source file hold a regular expression or string splitting/parsing, or 30 or more lines of source changed |
| Requirements Traceability | source, UI or configuration changed and the spec has numbered E items (not when only text or test files changed) |
| E2E UI Test | a UI file changed |
| Silent Failure Review | a changed source file's name contains verdict, judge, score, count, check, tally, fingerprint or valid (with endings such as -s, -ed, -er, -ing, -ation), or 30 or more lines of source changed |
| Reasoning Review | structural change: 2 or more new source files (test files excluded), or 150 or more changed lines of source, UI and configuration together |
| Blind Review | the spec's `## Tools` section names `blind-check` or "blind review" (not when the line says it is not used) |
| Fuzz Test (LLM) | 3 or more regular-expression, parse or split calls on the added lines of one source file |
| Independent Review Gate | the spec's independent review gate is on |
| Baseline | the repository has no `tests` file in the `.oqa` folder yet and the task is "something is wrong somewhere" or the code is unfamiliar |

Line counts are added plus removed lines in the diff against HEAD; for a new untracked file, its line count.

### Finish line

The spec's `## Finish line` lists the check names this piece of work must satisfy, for example
`- Regression Test · Mutation Test · Requirements Traceability`. Picked checks on that line are **required**; picked checks outside it are **recommended**.
The verdict counts only missing or stale *required* checks as incomplete — but a check that was run and **failed** is incomplete even when it is only recommended.
Without the section every picked check is required.
The finish line is part of the spec the user approves — do not shorten it in the middle of verification.
A name on the finish line that is not in the rule table is something to confirm with the user, so a typo does not silently drop a check.

---

## Evidence — the `evidence` file in the `.oqa` folder

One table, one row per run of a check, **appended, never edited**:

```markdown
| date | check | fingerprint | result | basis |
|---|---|---|---|---|
| 2026-01-15 10:42 | Regression Test | 3f9c…(40 chars) | pass | `pytest -q`: 48 passed, 0 failed, 12.3 s |
| 2026-01-15 10:55 | Mutation Test | 3f9c… | fail | 14 mutants: 12 killed, 2 survived (calc line 41 `<`→`<=`, calc line 57 `+1`) |
```

- **check** is a name from the rule table, spelled exactly; a manual mutation list adds its name: `Manual Mutation Test: regexes`
- **fingerprint** is the full 40-character id (the skill, "The fingerprint"). For a test check, measure it right before the run starts and again right after it ends; if the two differ, the code changed under the run and the result is `unknown`. For a review, it is the fingerprint measured **before** the agent was launched — the review looked at that code
- **result** is one of `pass`, `done` (a review whose findings were all judged), `approved` (independent review gate), `fail`, `rejected`, `unknown`. `unknown` is never folded into a pass
- **basis** says what was run and what was counted, copied from the output: the command, the counts, the names of failures and survivors

A row's state for the code now:
- `ok` — the fingerprint equals the fingerprint now and the result is good
- `failed` — the fingerprint equals the fingerprint now and the result is `fail` or `rejected`
- `unknown` — the fingerprint equals the fingerprint now and the result is `unknown`
- `stale` — there are rows for the check, but none with the fingerprint now
- `missing` — no row for the check at all

When a check has several rows with the fingerprint now, the latest one counts.

## Findings — the `findings` file in the `.oqa` folder

```markdown
| id | date | who | severity | check | where | what | state | closed by |
|---|---|---|---|---|---|---|---|---|
| F-1 | 2026-01-15 | silent-review | high | Silent Failure Review | calc line 41 | ... | accepted | repro test `test_min_length_zero` (failed before the fix) |
| F-2 | 2026-01-15 | reasoning-review | medium | Reasoning Review | reader line 12 | ... | rejected | refuted: the caller already strips the value (reader line 8) |
```

- Severity is `high`, `medium` or `low`. States are `open`, `accepted` (needs the reproduction test that failed before the fix — saying it was fixed is not enough), `rejected` and `deferred` (both need the reason)
- An open **high** finding keeps the verdict `INCOMPLETE`
- A finding recorded under a check keeps the verdict `INCOMPLETE` until it is closed, whatever its severity — a review is not finished just by being run
- Update the state in place; do not delete rows

---

## Order of work — at most two review rounds, the test checks once

1. Before changing anything, on a clean commit: make sure the `tests` file exists and its tests pass. A test that fails before the change is fixed first, or written down as unusable
2. Make the change, then plan the checks with the rule table. Of the picked checks run the **reviews first**, collect their findings and fix them all together (reproduction tests, manual mutation)
3. If the rule table picks a review again for the fixed code, run it **once more only** (the second round). If a high finding remains after two rounds, do not run a third — **ask the user**. Without a stopping rule the rounds do not end
4. When there is nothing left to fix: run the test checks once (regression, mutation, traceability; the gate too when it is on), then fill in the verdict
5. If the verdict is `DONE`, commit. If it is `INCOMPLETE`, fix only the reasons given and go back to 4. A fix changes the fingerprint and turns all evidence stale — that is why fixes are collected and made in one go

---

## Regression Test

1. Measure the fingerprint
2. Run the test commands from the `tests` file. Run the whole suite when its recorded time allows (under about 10 minutes); otherwise run the tests that import or call the changed files, and write in the basis how they were chosen
3. Measure the fingerprint again. Same → write the row: `pass` when every selected test passed, `fail` with the names of the failures otherwise. Different → `unknown`
4. A run that stopped halfway, ran zero tests, or whose output you could not read is `unknown`, not `pass` — 0 failures and "did not run" are different

## Mutation Test — break the changed lines on purpose

A test suite that passes says nothing about whether it would notice a mistake. Mutation testing makes small mistakes on purpose in the changed lines and checks that a test fails.

**If the project already uses a mutation-testing tool** (its configuration or documentation says so), use it on the changed lines and copy its counts into the row. If it does not, make the mutants by hand as below.

**Otherwise, by hand:**

1. **Work in a copy.** Copy `<root>` to a scratch folder outside the repository, leaving out the git folder, the `.oqa` folder and generated output. A large folder of third-party code may be left out only if the tests still pass in the copy without it (step 2 shows that). Never mutate files in `<root>` itself — a mutant left behind is a bug you shipped
2. **Baseline in the copy.** Run the selected tests once in the copy, unmutated. If any fails there, stop: a test that already fails makes every mutant look killed. Write `unknown` with the reason
3. **List the mutants.** For every changed or added line of source (not test files, not comments or blank lines), write each applicable mutant:

   | Kind | Example |
   |---|---|
   | compare | `<` → `<=`, `>` → `>=`, `==` → `!=` and back |
   | boolean | `and` → `or`, `&&` → `\|\|`, remove a `not` / `!` |
   | number | `n` → `n + 1`, `0` → `1`, `1` → `0` |
   | arithmetic | `+` → `-`, `*` → `/` |
   | return | return value → `None` / `null` / empty, `True` ↔ `False` |
   | statement | delete a call that has an effect (a write, an append, a raise) |
   | condition | `if c:` → `if True:` and `if False:` |
   | constant | change a string or key used in a comparison or a lookup |

   Write the list into the spec's `## Results` before running: file, line, kind, the line as mutated. The list is the denominator — "14 mutants, 12 killed" means nothing without it
4. **Estimate time**: number of mutants × the selected tests' run time. If it is over 30 minutes, tell the user the estimate and ask whether to go ahead or to narrow the tests first. Do not run a sample to get under the limit — a sample says nothing about the lines that were not tried
5. **Run each mutant**: apply exactly one change in the copy, run the selected tests, record killed (a test failed), survived (all passed) or timed out, then undo that change and confirm the file is back to the original before the next mutant
6. **Delete the copy.** Measure the fingerprint of `<root>`; it must equal the one measured before step 1 (the real code was not touched)
7. **Row**: `pass` when every mutant was killed, `fail` with each survivor (file:line, kind) otherwise, `unknown` when any timed out or was not run. A change with no source to mutate (only tests or text) is `done` with that reason. Changed source with zero possible mutants is `unknown` — it is not known whether the tests bite that change

### Equivalent mutants

A mutant that changes nothing observable cannot be caught by any test. Declare it in the spec's `## Results`:

```
- equivalent mutant: <file>:<line> <kind> — <reason>
```

- File, line and kind must equal those of a survivor; an entry without a reason does not count
- **First see whether a test can catch it.** If a test that compares the function's return value directly kills the mutant, it was not equivalent
- Any declared equivalent mutant makes the verdict `NEEDS DECISION`, so the user looks at the reason — no self-granted exemption

## Manual Mutation Test

For mistakes the operator list above cannot express: one character of a regular expression, a word in a message, one word of a condition.
Write a named list (`regexes`, `messages`, …) of `{file, old text, new text, test}` pairs into the spec's `## Results`. Each old text must appear exactly once in the file — zero or several times means it is unknown which spot was broken. Run each pair in a copy exactly as in the mutation procedure above (baseline first, one change at a time, undo and confirm). Row: `Manual Mutation Test: <list name>` — `pass` all killed, `fail` any survived, `unknown` baseline failed or a text was not found.

## Requirements Traceability

1. Read the spec's `## Expected results` and list every `E<n>`
2. Search the test files for `verifies: <spec name>/E<n>` (the spec name is its file name without `.md`)
3. Each E item needs at least one tagged test file **that passed in the Regression Test run with the fingerprint now**
4. Row: `pass` when every E item has such a test; `fail` listing the items with no tag, a failing test, or a tagged file the run did not include; `unknown` when the spec has an expected result without an E number

A tag marks the whole test file, not one function — keep it honest yourself: the tagged test must really exercise that result.

## Gaps — changed lines no test runs through

When the project already measures coverage (its configuration or documentation says how), run the selected tests with it and list changed lines that were not executed. Without one, a changed line is shown to be tested when a mutant on it was killed. List the remaining gaps in the Mutation Test basis. A gap is incomplete unless the user accepts it.

---

## Reviews — the evidence procedure

A review looks at the code **as it was when the reviewer started**, so its evidence carries that fingerprint, not the one at the time of recording.

1. Right **before** launching the reviewer (or running the UI or fuzz check): measure the fingerprint and keep it
2. Launch the agent. Read its findings and **judge each one** (record them in the findings file; accept, reject or defer)
3. After judging: add a row with the kept fingerprint, result `done`, basis "findings n, accepted n, rejected n"

If the code was fixed after the review started, the evidence is stale for the new code — which is correct; that is the second round.

### Silent Failure Review

Give the `silent-review` agent the changed files and the diff (saved to a file). It counts writers against readers, yardsticks, defaults and duplicate code paths. Anything it marks "to confirm by running" is run by you before judging — the agent cannot execute.

### Reasoning Review — independent, refuted, reproduced

A reviewer of the same model family that has heard the author's explanation misses the same places the author missed.
**When**: structural changes, judging logic, the risky modules of a system seen for the first time. Not for small fixes — it is expensive.

| Step | Who | What, and when it ends |
|---|---|---|
| 1 Bundle | you | In a scratch folder: `target/` (changed code and diff, or a copy of the module), `requirements/` (the spec's what, the E items, source documents), `tests/`, and a request file `0_request`. **No author explanation, no conclusion, no conversation, no "it works"** — confirm by counting the file list |
| 2 Review | `reasoning-review` | Four lenses (purpose ↔ implementation, interaction, scenario and counterexample, gaps in the requirements). Every finding has its kind of basis, reasoning trail, confidence and a way to reproduce it |
| 3 Refute | `reasoning-refute` | Each high or medium finding gets one answer: refuted, not refuted, or partly refuted. **No high or medium finding passes without a refutation attempt.** Give the findings to one agent as a batch |
| 4 Judge | you | For a code-defect finding that was not refuted, **write the reproduction test first** and see it fail before the fix, then accept it. If it cannot be reproduced, keep it as "reasoning, unconfirmed". A refuted finding is rejected with the reason |
| 5 Record | you | In the spec's `## Results`: findings, refuted, not refuted, reproduced, unconfirmed. Findings go into the findings file under `Reasoning Review`; the evidence row follows the procedure above |

### Blind Review

For a high-risk judgement (money, permissions, the interpretation of a rule, whether a requirement is met), before it goes out to the user.
Make a copy folder **outside the repository** with a question file `0_question` (the question and scope — no conclusion), `target/` and `criteria/`, and give the `blind-check` agent only that path.
Afterwards compare the "Files read" of its answer with the paths of its tool calls: staying inside the folder is a promise that has to be checked.

### E2E UI Test

Drive the real screen with whatever browser tool the project or the session has, take screenshots, and compare against the expected results. OQA ships no runner — if no browser tool is available, say so and record `unknown`.

### Fuzz Test (LLM) — bulk input, invariants, and a small model

| Task | Who |
|---|---|
| Write, **in one batch** (about 100), inputs a person would really type and commonly gets wrong, with their expected values — given only the requirements, not the code | a small-model subagent |
| Run them through the code and compare | the project's own test runner (one table-driven test over all the inputs) |
| A mismatch is a **candidate** — the small model's expected value may be wrong. Open the requirements and judge each one | you |

Model calls must not grow with the number of inputs — generate in one batch and let the test runner do the running.

---

## Independent review gate

For work where the user wants a second, independent reading of the finished result. It is on only when the user said so — the spec has

```
## Independent review gate
Independent review gate: on (<date> "<the user's words>")
```

(`off` means off; `on` without quoted user words is unclear and the verdict asks about it).

One round:

1. Measure the fingerprint and make a bundle of **code, spec and tests only** — no author explanation, no conversation, no conclusion
2. Start a **fresh subagent** that has seen nothing of this conversation (the `reasoning-review` agent can serve). It returns findings and an overall answer: approve or reject
3. Give every high or medium finding to `reasoning-refute`
4. For each finding that survives, write a **reproduction test** and see it fail before fixing. Record the findings under `Independent Review Gate`
5. Add the row with the fingerprint from step 1, result `approved` or `rejected`. The approval belongs to the code in the bundle — after a fix a new round is needed

After three rounds without an approval for the code now, the verdict is `NEEDS DECISION`: ask the user whether to run it once more.

**How independent this is.** A subagent of the same model family shares training and blind spots with the author. Withholding the author's explanation removes one source of agreement, not that one. If a reviewer from another vendor or a person is available, give it the same bundle and record its result the same way; if not, say that the gate was run by a same-family model.

---

## The verdict

Measure the fingerprint now. Then write this table into the spec's `## Results`, one row per picked check:

```markdown
### Verdict — <date>, fingerprint <hash>
| check | required | state | latest row |
|---|---|---|---|
| Regression Test | yes | ok | 10:42 pass — 48 passed |
| Mutation Test | yes | failed | 10:55 fail — 2 survived |
| Silent Failure Review | no | stale | 09:30 done (older code) |
```

Then decide, in this order:

| Verdict | When |
|---|---|
| `UNKNOWN` | the fingerprint could not be measured, or a required check's state is `unknown` |
| `INCOMPLETE` | no quoted user approval under `## Approval`; a required check `missing`, `stale` or `failed`; any check `failed`; an open high finding; an open finding under a check |
| `NEEDS DECISION` | an equivalent mutant is declared; a finish-line name is not in the rule table; the gate line is unclear; the gate has run three rounds without approval; there is no uncommitted change left to verify; a changed file that is neither text nor checkable by any check (say which) |
| `DONE` | none of the above |

Write the verdict and every reason under the table. **If it is not `DONE`, do not tell the user the work is complete.**

---

## Baseline — a system seen for the first time

The checks above work on a change. For an unfamiliar repository, or "something is wrong somewhere", take a baseline first:

1. Write the `tests` file and run the whole suite once; record failures and run time
2. With the project's coverage tool if there is one, list files and functions no test runs through
3. Mutate a sample of a few lines per file (in a copy) to see where the tests bite. This is a map, not a verdict — the sample is allowed here and only here
4. Rank modules by risk: low coverage × survived mutants × size at the top. A cell that was not measured reads "not measured", never 0
5. Start reasoning reviews from the top, **module by module** (given everything at once the review turns shallow), with the targets in the `review-scope` reference (next to this file)

Row: `Baseline`, result `done`, basis the ranking's top modules.

---

## Try to break it — before closing with "correct"

Before closing a requirement or a judgement as "satisfied" or "correct", make **several different attempts to break it**. One attempt that did not break it only means that one path holds.

- Choose a **different axis** for each attempt: boundary values, empty values, pressing twice (concurrency), other input shapes (encoding, dates, numbers with separators), exceptions, failure in the middle, permissions, bypass paths
- Make the attempts **in a working copy**, and keep for each what was put in and what came out
- If it breaks, that is a finding (keep it as a reproduction test). If everything holds, write "did not break under these attempts" — not "correct"
- Whether the axes differ matters more than the number of attempts

## The yardstick of a check — checks are wrong too

- **Build the expected value with a different yardstick.** Counting again with the same data and the same query as the code under test always passes
- **Read tables by their headers, and check the number of columns against the header too**
- **Before counting by a state value, count whether that state exists in the fixture.** If no row has the state, the mutants of that branch never bite
- **Keep one happy path.** Testing only the rejection paths does not notice a happy path that always fails
- **Test a failure in the middle.** A "correction" applied once more at the end hides mistakes in the steps before it
- **A large restructuring that must not change behaviour** is not retyped by hand: run the old code, freeze its results, and compare
- **Break it on purpose and confirm it is caught.** If you added a guard, create the situation the guard should catch
- **Look at exit code and pass count together with the failure count.** A run that stopped halfway is not "nothing failed"
- **A mutant that only makes the test time out is not killed** — the test did not bite the rule, it just hung

## Review is measuring, not reading

Reading a long file a few lines at a time yields little; the defects at that layer come out by **measuring** (the `silent-review` agent counts writers against readers).
Write down what was looked at and to which depth (run, read only, not supported) with the table in the `review-scope` reference.

- **Predict the answer before running.** That is what turns into review sense
- **Write down what is right as intended, too.** The next person does not dig through the same place again
- **Write down wrong suspicions, too** — before concluding that something is missing, read that function from its first line
- **Dismiss false positives.** If it cannot be reproduced, do not fix it

---

## Before saying "verified"

- Was it run — not only read
- Compared with what is it called right — is there an assertion
- Is there a part that was not run — and if so, was that stated
- Did the tool really exist — or was it pretended

If any of the four is a no, write **"confirmed up to here, the rest unconfirmed"**, not "verified".
