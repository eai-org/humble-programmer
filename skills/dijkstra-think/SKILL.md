---
name: "dijkstra-think"
description: "Step 1 of Dijkstra's think-build-check method: before coding logic-heavy work, write the contract (preconditions, postconditions, invariants) and stop for approval. Use when planning or starting algorithms, reducers and state machines, parsing, money or date logic, async ordering, or a bug fix in such code, or when the user says \"contract first\"."
---

# Dijkstra: think

First of four steps: **think**, build, check, retro.

The method is Edsger W. Dijkstra's. In "The Humble Programmer" (EWD 340) he argued that a program and the argument for its correctness should be developed together, because testing can reveal bugs but never show that none remain. This step is where the argument starts: decide what must be true before any code exists.

Why it is a step of its own: a contract is a few lines a person can review in a minute, and code is not. Getting the contract approved first is the cheapest place to catch a misunderstanding.

It is also a separation of concerns in his own sense ("On the Role of Scientific Thought", EWD 447). The contract divides two questions that should not be answered at once: *is this what is wanted?* and *does the code do it?* Approval settles the first. The build and check steps deal only with the second.

## When to use it, and how much

Use it where being wrong is easy and costly:

- loops with index arithmetic, searching, sorting, partitioning, pagination
- state machines, reducers, stores, anything with "which states are allowed"
- parsing and validation at a boundary (HTTP responses, route params, storage, user input)
- money, dates, time zones, units, rounding
- async ordering: races, cancellation, retries, out-of-order responses
- bug fixes in any of the above (the bug is usually a broken or unstated invariant)

Skip it for layout, styling, wiring, configuration and pass-through code. There the specification is vague and a contract adds ceremony without adding safety.

Scale the effort to the risk. A small pure function needs a one-line contract, which can go straight to dijkstra-build. A reducer or an algorithm gets the full treatment below.

## What to do

### 1. Read before writing

Look at the surrounding code first: the real inputs, the callers, the types that already exist. A contract written against imagined types is wrong from the start.

### 2. Separate the concerns

List the distinct concerns in the request (for example fetching, ordering, presentation). Write a contract only for the logic-heavy ones, and one contract per unit that can be reasoned about on its own.

Dijkstra's separation of concerns means studying one aspect at a time while remembering that the others exist. Two separations matter most here:

- **Correctness and cost.** Settle what the right answer is before asking how fast it must be. A performance requirement goes on its own line, never inside a postcondition.
- **What and how.** The contract fixes what must hold. Data representation and control structure are decided later, in the build step, as late as the code allows.

### 3. Write the contract

```
Purpose:        one sentence
Preconditions:  what must hold on entry, and who guarantees each one
                (the type system, a runtime check, or an assumption about callers)
Postconditions: what is true on return, including the empty and error cases
Invariants:     facts that stay true throughout (loop invariants, state invariants)
Progress:       why every loop, recursion or retry ends; for async work,
                what happens on cancellation and on out-of-order results
Cost:           performance or size limits, if any, kept apart from correctness
Open questions: anything the request did not decide
```

What makes a contract good:

- **Every clause is checkable.** Someone could point at a line of code or a test that establishes it. "Handles errors gracefully" is not checkable. "On a failed request the state becomes error and the stream stays subscribed" is.
- **It says what, not how.** No operator names or loop shapes unless the request fixes them. Those are decided in the build step, from the contract.
- **State is closed.** List the allowed states and transitions; anything not listed is illegal.
- **Async is ordered.** Say which result wins, what cancellation does, and whether the flow survives an error.
- **Clauses do not contradict.** No program can satisfy a contradictory contract, and almost any program satisfies a vague one. Either way the requirement was never agreed, so raise it as an open question.
- **A fix names the broken clause.** For an error in existing code, state which invariant or postcondition was violated and why nothing enforced it. The fix follows from that, not from the symptom.

### 4. Try the contract on examples

Walk two or three concrete cases through it by hand, including one boundary (empty, single item, or failure). Check that the postcondition gives the answer the user would expect. A contract that fails here would have produced "correct" code that does the wrong thing.

Examples are the right tool at this point, and only at this point. They test whether the contract says what is wanted, which no argument can settle. They are not evidence that code is correct.

### 5. Save it

The build and check steps may run in another session, so the contract must live in a file, not only in the conversation.

- If there is a plan or spec file for this work (for example in a `.plans/` folder), add a `## Contract` section to it.
- If there is none, ask where it should go.
- For small work, a comment block above the code is enough.

### 6. Stop

Present the contract and the open questions, and do not write the implementation. The pause is the point of this step.

If the user has asked for the whole job in one go, or is not there to answer, record the assumption taken for each open question, mark the contract `unapproved`, and continue with dijkstra-build.

End by naming the next step: dijkstra-build, once the contract is approved.

## Example

Request: "Add search-as-you-type to the users list. Stale responses must never overwrite newer ones."

```
Purpose:        show the users matching the latest query
Preconditions:  query is a string (typed); the HTTP call cancels on unsubscribe (assumed)
Postconditions: state always describes the most recent query;
                an empty query gives idle and sends no request
Invariants:     state is exactly one of idle | loading | success | error;
                any users shown belong to the query stored beside them
Progress:       a new query cancels the in-flight request;
                a failed request does not end the stream
Open questions: on error, keep the previous results or clear them?
```
