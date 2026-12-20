---
name: "dijkstra-retro"
description: "Last step of Dijkstra's think-build-check workflow: look back at finished work, judge the product and the process separately, classify each error as a writing or a thinking error, and turn what was learned into at most three changes to the method. Use after dijkstra-check, at the end of a feature or pull request, after an error escaped, or when the user says \"retro\", \"post-mortem\" or \"what did we learn\"."
---

# Dijkstra: retro

Last of four steps: think, build, check, **retro**.

Dijkstra looked back as a matter of habit. "Notes on Structured Programming" (EWD 249) stops after its worked examples to ask what was achieved, and judges the program and the way it was made as two separate things, his own mistakes included. Decades later he did the same for his whole method in "What led to Notes on Structured Programming" (EWD 1308). He wrote such notes for himself, because otherwise he kept repeating the same arguments.

Why it is a step of its own: think, build and check improve one piece of work. Nothing in them improves the next one. Without this step the same thinking error is made, found and fixed again every time.

## When to use it, and how much

- after dijkstra-check, especially when it found breaches or the contract changed after approval
- at the end of a feature, or before a pull request is merged
- when an error reached review or production in code that went through the workflow
- when asked for a retro or a post-mortem

Scale it to what happened. If the check held, the contract never changed and nothing was found late, three lines are enough: what was gained, and that there is nothing to change. Do not invent lessons to fill the page.

## What to do

### 1. Work from the record

Collect the contract (approved or not, and how it changed), the build report with its "Not proven" section, the check report, the diff, and any plan, decision log or handover file the project keeps.

Work from these, not from a recollection of the session. If a piece is missing (no contract was written, the check was skipped), that is the first finding.

### 2. Look back at the product

These are the questions he asked of his own finished programs. Answer each in a line, and use the check report instead of repeating the check.

- Is the structure a faithful picture of how the problem was understood? Could it be explained to someone from the text alone?
- Could each part be replaced without rewriting the rest? How far does each decision reach?
- Was each abstraction introduced before its representation was fixed?
- Does each loop and transition rest on an invariant the code actually establishes?
- Is anything superfluous?

### 3. Look back at the process, separately

His finding was that the same decisions taken in a different order give a different product. So the path gets its own questions:

- Which decisions were made too early, and what did each one force later?
- Where did the contract change after approval, and what would have shown the gap at the start?
- Where was the argument skipped and replaced by trying things until they worked?
- Was the riskiest part tackled first? Could the approach have been disproved cheaply before the code was written?

### 4. Classify every error

Take each error found at any point: by the argument, by the check, by a test, in review or in use. He separated two kinds, and they need different remedies.

- **Writing error.** The reasoning was right and the text was wrong: a wrong name, a slip in transcribing a correct invariant. The remedy is mechanical: a type, a lint rule, a test.
- **Thinking error.** The reasoning itself was wrong or missing: an invariant never established, a case not considered, a contract clause absent or vague. No mechanical remedy exists. Trace it: which step of the argument was wrong, which clause should have been there, and what would have exposed it sooner.

Record how each error was found. One found by a test or by running the code, and not by the argument, is one the method did not catch.

Call them errors: someone made them. Describe your own as plainly as anyone else's, and do not explain them away with the tool, the deadline or the complexity.

### 5. Draw at most three lessons

A lesson is a change to the method. A resolution to be more careful is not a lesson.

A change can be:

- a clause or line added to the contract conventions
- a type or check that makes the error impossible to write
- a line in `CLAUDE.md`
- an edit to one of the skills
- a rule about order, such as doing the riskiest part first

For each lesson give what happened, why the method allowed it, the change, and where the change will be recorded. Prefer a lesson that would have prevented more than one of the errors. "Nothing to change" is a valid outcome.

### 6. Write it down, and stop

Save the note where the plan for the work lives: a `## Retro` section in the plan or spec file (for example in `.plans/`). If there is none, ask where it should go.

Propose the changes; do not apply them. `CLAUDE.md`, the skills and shared conventions are edited only after approval.

End by naming the next step: applying the approved changes, then dijkstra-think for the next piece of work.

## Report

```
## Retro: <the work>
Record used: <contract (approved | unapproved | none), build report, check report, diff>

## What was gained
- <what worked and should be kept>

## Errors
- <error>  writing | thinking  (found by: argument | check | test | review | use)
  Wrong step:    <the step of the reasoning, or the contract clause>
  Earlier catch: <what would have exposed it sooner>

## Decisions made too early
- <decision> -> <what it forced>

## Lessons (at most three)
1. <what happened> -> <change to the method> -> <where it is recorded>
```

If there is nothing to change, say so in one line in place of the last three sections.

## Example

```
## Retro: cart quantity controls
Record used: contract (approved), build report, check report, diff

## What was gained
- Deriving total with a selector removed a whole class of drift between actions

## Errors
- decrementItem left a line with quantity 0   thinking  (found by: check)
  Wrong step:    the contract said "quantity is a number" and gave no lower bound
  Earlier catch: an example with quantity 1 in the think step
- wrong action name in the effect              writing   (found by: test)
  Wrong step:    none in the reasoning
  Earlier catch: a typed action creator

## Decisions made too early
- storing total in state -> three actions each had to keep it in step

## Lessons (at most three)
1. A numeric field had no range -> every numeric field in state gets its range
   under Invariants -> contract conventions in CLAUDE.md
2. Boundary examples were skipped in think -> always walk the smallest legal value
   through the contract -> dijkstra-think, step 4
```
