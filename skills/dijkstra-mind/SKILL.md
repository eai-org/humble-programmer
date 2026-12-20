---
name: "dijkstra-mind"
description: "The mindset behind Dijkstra's think-build-check method: simplicity, separation of concerns, no cleverness, honest limits. Use at the start of design or coding work, when choosing between approaches, simplifying, refactoring or naming things, or when the user says \"Dijkstra mind\" or \"think like Dijkstra\". Also points to dijkstra-think, dijkstra-build and dijkstra-check."
---

# Dijkstra: mind

The attitude behind the four steps (think, build, check, retro), and the part that applies to all code, including the layout, wiring and glue work where the contract steps are skipped.

It comes from Edsger W. Dijkstra: "The Humble Programmer" (EWD 340), "Notes on Structured Programming" (EWD 249), "On the Role of Scientific Thought" (EWD 447), his letter on the goto statement (EWD 215) and "On the Cruelty of Really Teaching Computing Science" (EWD 1036). The four steps are a practical workflow built on those ideas; he did not prescribe them in this form. His starting point: the difficulty of programming lies in the limits of the human mind, not of the machine. So the scarce resource is the reader's attention, and every decision should spend as little of it as possible.

That matters more when code is cheap to produce. The question is no longer whether something can be written, but whether a person can still understand and verify it.

## The principles, as questions

Each principle is stated as a question to ask and what to do when the answer is no.

### 1. Humility

*Could someone who has never seen this follow it in one reading?*

If not, make the units smaller. Each function, component or module should have a purpose that fits in one sentence. If the sentence needs "and", split the unit.

### 2. Simplicity first

*What could be removed with the behaviour unchanged?*

Prefer the solution with fewer concepts, states and branches. Do not add options, configuration or layers nobody asked for. Reliability depends on simplicity, so a simpler design is the safer one, not the lazier one. Count the cases a reader must consider: every extra branch, state or flag adds to the effort of being sure.

### 3. Separation of concerns

*Which different concerns are mixed in this one place?*

Name them (fetching, ordering, validation, presentation, performance) and deal with one at a time, without forgetting that the others exist. The separations he named himself are the most useful: what is wanted from whether the code does it, and correct from fast. Settle each in its own step, so each can be reasoned about alone.

### 4. No cleverness

*Would a reader have to run this to believe it?*

If so, write it plainly. If the clever form is truly needed, state the fact that justifies it right beside it.

Prefer the plain, common subset of the language and framework. A dense one-liner or a rarely used operator is cleverness too. The tools we choose shape how we think, and feature-rich ones invite tricks.

### 5. The text should mirror the execution

*Can the runtime order be followed by reading top to bottom?*

We read static code but must reason about a running process, so keep the gap small. Watch for scattered callbacks, state changed from several places, and effects whose order is implicit.

### 6. Abstraction is for precision

*Does this abstraction let the reader stop thinking about what is underneath, and can its guarantee be stated exactly?*

A good abstraction is a level where one can be exact. If it leaks or is vague, sharpen it or remove it. Do not abstract on the first use.

Each level should be understandable without looking below it, through an interface narrow enough to state in a few lines. An interface says what is guaranteed, not how the data is stored.

### 7. One decision at a time

*If this decision changed, how many places would have to change with it?*

Decide as little as possible at each step, and put off what can wait, above all the data representation. Let each unit hide one decision, so that it can be replaced alone. A decision assumed in many places was made too early or shared too widely.

### 8. Precise language

*Does each name say what the thing is?*

Name things for what they are and guarantee. When describing code, state what holds and what is returned, not what the code "tries" or "wants" to do.

Call a defect an error, not a bug: it did not creep in, someone made it. Code with a known error is wrong, not almost right.

### 9. Honest limits

*What here is assumed, and what is only tested?*

Say it. Never present "the tests pass" as "this is correct". List assumptions and anything unchecked. Trying a few cases, in a test or in your head, shows nothing about the cases not tried; reason from the text of the code.

## How to apply this

- **Choosing between approaches:** first drop any you could not argue correct, however attractive. Having fewer candidates is a gain. Among the rest, prefer the one whose correctness is easiest to argue, and say in one line why.
- **Apply quietly.** Let the principles shape the work. Mention one only when it decided something or when flagging a problem. Do not quote Dijkstra at the user.
- **Stay in scope.** The principles are not a licence to refactor beyond the request. If nearby code breaks them, flag it and leave it alone unless asked.
- **Push back when it matters.** If a request leads somewhere unmanageable (a fifth boolean flag on a component, a second copy of the same state), say so and offer the simpler shape before building it.

## Which step comes next

| Situation | Use |
|---|---|
| About to start logic-heavy work (algorithm, reducer, parsing, money or dates, async ordering) | dijkstra-think |
| A contract is approved, or the unit is small enough for a one-line contract | dijkstra-build |
| Reviewing code, or asked whether something is correct | dijkstra-check |
| The work is finished, or an error got through | dijkstra-retro |
| Anything else | these principles alone |

## Before calling any change finished

1. Can each new unit's purpose be said in one sentence?
2. Is there anything that could be deleted?
3. Is any concern mixed with another?
4. Is there a step a reader would have to run to believe?
5. Have the assumptions and the unproven parts been stated?
6. Could each decision be changed in one place?
