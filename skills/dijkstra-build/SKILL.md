---
name: "dijkstra-build"
description: "Step 2 of Dijkstra's think-build-check method: implement from an approved contract by pushing it into the types, deriving the code from it, writing tests from it and reporting what is not proven. Use after dijkstra-think, or when asked to implement or fix logic against a contract, invariants or pre/postconditions."
---

# Dijkstra: build

Second of four steps: think, **build**, check, retro.

The method is Edsger W. Dijkstra's ("The Humble Programmer", EWD 340): let the correctness argument and the program grow together. In this step the contract decides the code. Details are derived, not guessed and then tested into shape.

The principle to keep in mind is humility: write only code a reader can follow from the contract, and avoid clever tricks.

## Start from the contract

- **Find it.** Look for a `## Contract` section in the plan or spec file for this work (for example in `.plans/`), a comment block above the code, or a contract given in the request.
- **Small work:** a one-line contract is enough. Write it as a comment and proceed.
- **No contract, and the work is not small:** write one first, in the form dijkstra-think uses (purpose, preconditions, postconditions, invariants, progress, cost, open questions), and get it approved before coding.
- **Open questions still unresolved:** ask, or state the assumption you are taking.

Never change the contract silently. If implementing shows it is wrong or incomplete, update it where it is saved and say what changed and why. Do not weaken it to match what the code happens to do.

## 1. Push the contract into the types

Anything the compiler can check should not be left to a comment, because the compiler re-checks it on every change and a comment does not.

- Model alternatives as a discriminated union, not as independent booleans or nullable fields that can contradict each other.
- Parse at the boundary: turn `unknown` into a precise type once, so inner code cannot receive invalid data. Use branded types for values that have been validated (a non-empty string, a positive amount).
- Handle unions exhaustively with a `never` check, so a new case fails compilation until every branch deals with it.
- Give each invariant one owner: a factory or a pure transition function. Callers should not each re-enforce it.
- Prefer `readonly` inputs so the contract cannot be broken by mutation elsewhere.

## 2. Derive the code

**Outline the argument first.** Before writing the body, say in two or three lines how the postcondition will follow: which invariant, what makes progress, what is true at exit. Then choose the structure that makes that argument shortest. This was Dijkstra's order: decide what a convincing proof would look like, then write the program that fits it.

**Refine in small steps.** Write the top level in terms of operations you wish you had, give each a name and a one-line guarantee, then refine them one at a time ("Notes on Structured Programming", EWD 249).

- Decide as little as possible at each step. Put off the data representation until the code that needs it forces the choice.
- Let each unit hide one decision, so that decision can be changed without touching the rest.
- Reason about a called function from its guarantee, not by tracing its body. If its guarantee cannot be stated, fix that first.

**Then, for each loop or state transition:**

- Establish the invariant before the loop or the first transition.
- Make each branch preserve it.
- Make each step move towards termination.
- On exit, the invariant plus the exit condition should give the postcondition directly.

Let the contract decide the details (`<` or `<=`, `mid` or `mid + 1`, `switchMap` or `concatMap`). If a detail is not decided by the contract, the contract is incomplete: fix it there, not by trial and error.

If the argument becomes long or needs many cases, treat that as a sign that the design is too complicated. Simplify the code; do not stretch the argument.

Prefer plain structure that reads top to bottom. Leave the contract in the code as short comments at the point where each fact matters (the invariant above its loop), not as a block of documentation.

## 3. Check each branch as you go

For each path ask: is the precondition available here, is the invariant preserved, is the postcondition reached? Then walk the boundaries: empty input, a single element, the maximum, duplicates, `null` and `undefined`, the error path, and a second call arriving before the first finishes.

If a branch cannot be justified, change the code.

When a test fails or an error turns up, do not adjust the code until the test passes. Find the step in the argument that was wrong, correct the reasoning, and then correct the code. A program with one known error is wrong, not almost right.

After any change, redo the argument for the whole unit. In a discrete system a one-character edit can change everything, so a small edit is not a small risk.

## 4. Derive the tests from the contract

Tests cover what the argument cannot: a wrong contract and a misbehaving environment.

- one test for each clause of the postcondition
- boundary cases taken from the preconditions
- property-based tests for invariants, if the repository already has a library for them (do not add a dependency without asking)
- a runtime check for any precondition that types cannot express and that crosses a trust boundary

## What to report

```
## Contract
<the final contract, with any change from the approved one called out>

## How the code satisfies it
- <postcondition or invariant> -> <where it is established and why it holds>

## Not proven
- <assumptions about callers, behaviour left to tests, anything unchecked>
```

The "Not proven" section is the most useful part for the reader, and the humble part of the method. Never leave it out to make the result look more certain than it is.

End by naming the next step: dijkstra-check, ideally in a fresh session or by a separate agent, so the code is not reviewed by its own author.

## Notes for Angular, signals and RxJS

- **View state:** one discriminated union (`idle | loading | success | error`) in a single signal or store slice. Derive everything else with `computed`; do not keep a second copy that can drift.
- **Single writer:** each piece of state has one place that writes it. Put the allowed transitions in pure functions.
- **Async ordering:** the operator follows from the contract. Latest wins is `switchMap`; all in order is `concatMap`; ignore while busy is `exhaustMap`; independent is `mergeMap`.
- **Stream lifetime:** catch errors on the inner observable when the outer stream must survive, and make teardown on destroy explicit.
- **Boundaries:** parse HTTP responses, route params and storage values where they enter; do not cast them.

## Example of the expected level of detail

```ts
// Pre:  xs is sorted ascending
// Post: returns the first index i where xs[i] >= target (xs.length if none)
function lowerBound(xs: readonly number[], target: number): number {
  let lo = 0;
  let hi = xs.length;
  // Invariant: everything before lo is < target,
  //            everything from hi onward is >= target
  while (lo < hi) {                       // hi - lo shrinks each pass
    const mid = lo + Math.floor((hi - lo) / 2);
    if (xs[mid] < target) lo = mid + 1;   // xs[0..mid] are all < target
    else hi = mid;                        // xs[mid..] are all >= target
  }
  return lo;                              // lo === hi, so the invariant gives Post
}
```

```
## How the code satisfies it
- Post -> at exit lo === hi, and the invariant says everything before lo is < target
  and everything from lo onward is >= target
- Termination -> hi - lo strictly decreases each pass because lo <= mid < hi

## Not proven
- That callers pass a sorted array (assumed; not checked at runtime)
```
