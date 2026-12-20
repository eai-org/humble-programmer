---
name: "dijkstra-check"
description: "Step 3 of Dijkstra's think-build-check method, also usable alone: review code for correctness against its contract, reconstructing the contract if none exists, and report each breach by file and line with an input that triggers it. Use for reviews of logic-heavy code or pull requests, \"is this correct?\" questions, or after dijkstra-build."
---

# Dijkstra: check

Third of four steps: think, build, **check**, retro. It also works alone, on code that was never written with the method.

The method is Edsger W. Dijkstra's ("The Humble Programmer", EWD 340). His point was that passing tests cannot show a program is right; only an argument a reader can follow can. This step asks whether that argument exists and whether the code actually matches it.

Why it is a step of its own: the author of a piece of code shares its assumptions. A check carries weight when it starts from the contract and the code alone.

Dijkstra regarded checking afterwards as the weaker route: an argument built together with the code is far easier than one recovered from finished code. So when this step finds a breach, the remedy is to go back to the reasoning, not to patch the symptom.

## Set up

- **Find the contract.** Look for a `## Contract` section in the plan or spec file for this work (for example in `.plans/`), or a comment block above the code.
- **If there is none, reconstruct it** from the code, its types, its callers and its tests. State it and mark it `reconstructed`, because the author may have meant something else.
- **Fix the scope:** the diff or the files named, and nothing more.
- **Be independent.** If you wrote this code earlier in the same session, say so in the report. Where the work can be handed to a fresh agent, give it only the contract and the code.
- **Report, do not repair.** Change nothing in this step unless asked. Offer fixes after the report.

## What to check

1. **The contract itself.** Is every clause checkable? Do any clauses contradict each other? Are the empty and error cases covered? Does the code do anything the contract does not mention?
2. **Each branch.** Is the precondition available here, is the invariant preserved, is the postcondition reached? Reason about each called function from what it guarantees, not by tracing into it. A callee whose guarantee cannot be stated is itself a finding.
3. **Boundaries.** Empty input, a single element, the maximum, duplicates, `null` and `undefined`, the error path, and a second call arriving before the first finishes.
4. **Progress.** Does every loop, recursion and retry end? For async work: ordering, cancellation, survival after an error, teardown.
5. **Enforcement.** For each invariant, what enforces it: the types, a runtime check, a single owner, or only convention?
6. **Cleverness.** Any step a reader cannot justify from the contract without running the code.
7. **Tests.** Does each postcondition clause have a test? Do the tests check the contract, or only mirror the implementation?

Report something as a breach only when you can give a concrete input or sequence of events that triggers it. If you suspect a problem but cannot construct one, put it under "Could not confirm". This keeps the report trustworthy: every breach listed is real.

A verdict of `holds` needs an argument for every clause, taken from the text of the code. Trying inputs can find a breach but can never show that there is none. If a clause was only spot-checked, or its argument could not be completed, mark it `not established` and give the verdict `cannot tell`.

## Report

```
## Contract (given | reconstructed)
<the contract the code was checked against>

## Verdict
holds | breaches found | cannot tell

## Argument
- <clause> -> <why it holds, from the code> | breached | not established

## Breaches
<path>:<line>  breaks "<clause>"
  Trigger: <input or sequence of events>
  Result:  <what happens instead>

## Held only by convention
<path>:<line>  "<invariant>" - nothing enforces it; smallest change that would

## Could not confirm
- <suspicions without a trigger>

## Not checked
- <what was out of scope or could not be read>
```

Leave out style remarks. The review is about whether the code is right and whether a reader can tell.

Do not describe code as "almost correct" or "mostly working". If a clause is breached, the code is wrong for that clause; say which one.

End by naming the next step. If there are breaches, that is dijkstra-build to fix the code, or dijkstra-think if the contract itself is wrong. When the work is finished, the last step is dijkstra-retro.

## What to look for in Angular, signals and RxJS

- booleans or nullable fields that can contradict each other, where a union was needed
- the same state stored twice, where one copy should be derived with `computed`
- more than one place writing the same piece of state
- casts at a boundary (`as Foo` on an HTTP response, route param or storage value) with no parsing
- an operator that does not match the ordering the contract needs (`mergeMap` where the latest must win)
- `catchError` on the outer stream, which ends it after the first failure
- subscriptions with no teardown on destroy
- a `switch` over a union with no `never` check

## Example of a finding

```
## Contract (reconstructed)
quantity >= 1 for every line; total equals the sum of line totals

## Verdict
breaches found

## Argument
- quantity >= 1 -> breached
- total equals the sum of line totals -> holds: each of the three actions that change a line
  also recomputes total

## Breaches
cart.reducer.ts:42  breaks "quantity >= 1"
  Trigger: decrementItem on a line with quantity 1
  Result:  the line stays with quantity 0 instead of being removed

## Held only by convention
cart.reducer.ts:67  "total equals the sum of line totals" - total is stored and
  updated in three actions; derive it with a selector instead
```
