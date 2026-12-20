# humble-programmer

Dijkstra's discipline for AI-assisted coding, packaged as five Claude skills: **think**, **build**, **check**, **retro**, and the mindset behind them.

> "…the programmer should let correctness proof and program grow hand in hand."
>
> Edsger W. Dijkstra, [The Humble Programmer](https://www.cs.utexas.edu/~EWD/transcriptions/EWD03xx/EWD340.html) (1972)

## Why

Coding agents produce code faster than anyone can verify it. Passing tests do not close that gap: a test can show that an error exists, but no number of tests shows that none remain.

Edsger W. Dijkstra made that argument in his 1972 Turing Award lecture, "The Humble Programmer", and drew two conclusions from it:

- Develop the program and the argument for its correctness together, so the argument shapes the code.
- Write only programs a human can fully understand, because the limit is the size of our heads, not the speed of our machines.

These skills turn those ideas into a workflow for Claude. You agree on a short contract, Claude derives the code from it, and the result is checked against it clause by clause. The contract is a few lines you can review in a minute. The code is then judged against something you approved, not against the fact that it ran. A short retro at the end turns each error into a change to the method, so the next piece of work starts from a better place.

## The workflow

```mermaid
flowchart LR
    T["dijkstra-think<br/>write the contract"] --> A{"you approve"}
    A --> B["dijkstra-build<br/>derive code and tests"]
    B --> C["dijkstra-check<br/>review against the contract"]
    C -- "breach found" --> B
    C -- "contract was wrong" --> T
    C -- "work finished" --> R["dijkstra-retro<br/>learn from the errors"]
    R -. "changes to the method" .-> T
```

`dijkstra-mind` applies throughout, and on its own for work that needs no contract.

| Skill | Use it when | It produces |
|---|---|---|
| `dijkstra-mind` | Starting design or coding work, choosing between approaches, simplifying, naming | Nine principles applied as questions, and a pointer to the right step |
| `dijkstra-think` | Planning logic-heavy work | A contract and its open questions. Then it stops for your approval |
| `dijkstra-build` | A contract is approved | Types, code and tests derived from the contract, and a "Not proven" report |
| `dijkstra-check` | Reviewing any code, with or without a contract | A verdict, an argument per clause, and each breach with an input that triggers it |
| `dijkstra-retro` | The work is finished, or an error got through | Each error classed as a writing or thinking error, and at most three changes to the method |

"Logic-heavy" means work where being wrong is easy and costly: algorithms, reducers and state machines, parsing at a boundary, money and date logic, async ordering, and bug fixes in any of those.

## What a run looks like

**You:** "Add search-as-you-type to the users list. Stale responses must never overwrite newer ones."

**`dijkstra-think`** writes the contract and stops:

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

**You** answer the open question and approve.

**`dijkstra-build`** outlines the argument, pushes the contract into the types, writes the code and tests, and reports:

```
## How the code satisfies it
- Latest query wins -> switchMap unsubscribes from the previous request
- One state at a time -> SearchState is a union, so loading and error cannot coexist

## Not proven
- That the HTTP call really cancels on unsubscribe (assumed, not checked here)
```

**`dijkstra-check`**, ideally in a fresh session, accounts for every clause:

```
## Verdict
holds | breaches found | cannot tell

## Argument
- <clause> -> <why it holds, from the code> | breached | not established

## Breaches
<path>:<line>  breaks "<clause>"
  Trigger: <input or sequence of events>
  Result:  <what happens instead>
```

A verdict of `holds` needs an argument for every clause. If a clause was only spot-checked, the verdict is `cannot tell`.

**`dijkstra-retro`** closes the loop once the work is done:

```
## Errors
- <error>  writing | thinking  (found by: argument | check | test | review | use)
  Wrong step:    <the step of the reasoning, or the contract clause>
  Earlier catch: <what would have exposed it sooner>

## Lessons (at most three)
1. <what happened> -> <change to the method> -> <where it is recorded>
```

A writing error (right reasoning, wrong text) gets a mechanical remedy such as a type or a test. A thinking error means the reasoning was wrong, so the remedy is a change to how the work is done. "Be more careful" does not count as a lesson.

## Install

### Claude Code

Install the repository as a plugin:

```text
/plugin install eai-org/humble-programmer
```

This needs Claude Code v2.1.337 or later. The skills then appear with the plugin name as a prefix, for example `/humble-programmer:dijkstra-think`.

To use them without the prefix, copy the skill folders instead:

```bash
git clone https://github.com/eai-org/humble-programmer.git
cp -r humble-programmer/skills/* ~/.claude/skills/     # for you, in every project
# or
cp -r humble-programmer/skills/* .claude/skills/       # for everyone in one repository
```

They are then available as `/dijkstra-think`, `/dijkstra-build`, `/dijkstra-check`, `/dijkstra-retro` and `/dijkstra-mind`.

To try the plugin for one session without installing it:

```bash
claude --plugin-dir ./humble-programmer
```

### Claude on the web and desktop

Download this repository as a ZIP, open the Plugins page, choose "Add" and then "Upload plugin". A ZIP of a single skill folder works the same way.

## Use

Claude loads each skill by itself when a request matches its description, so in most cases you just describe the work:

- "Add cursor pagination to the orders store. Loading the next page twice must not duplicate rows."
- "Search results sometimes show the previous query's users. Find and fix it."
- "Review `cart.reducer.ts` for correctness before I merge."

You can also call a step by name, with the slash command or by saying "contract first", "Dijkstra mind" or "think like Dijkstra".

Requests such as "make the header sticky" should not trigger the contract steps. They add ceremony there without adding safety.

## Conventions

- **Where the contract lives.** The steps may run in different sessions, so the contract is saved in a file: a `## Contract` section in the plan or spec for the work (for example in a `.plans/` folder). For small work, a comment block above the code is enough.
- **Unattended runs.** If nobody is there to approve, `dijkstra-think` records its assumptions, marks the contract `unapproved` and continues.
- **Honest reports.** `dijkstra-build` always ends with "Not proven". `dijkstra-check` lists suspicions it could not turn into a concrete trigger under "Could not confirm", separately from breaches.
- **Report, then repair.** `dijkstra-check` changes nothing unless you ask.
- **Lessons are proposed, not applied.** `dijkstra-retro` saves its note in a `## Retro` section beside the contract and proposes changes to `CLAUDE.md`, the skills or your conventions. It edits none of them without your approval.

## Optional: always-on principles

The skills load on demand. If you want the core principles present in every session, add this to your `CLAUDE.md`:

```markdown
## The humble programmer

- Write only code a reader can fully understand. Avoid clever tricks.
- Deal with one concern at a time, so each can be reasoned about alone.
- Decide what must be true before writing code that makes it true.
- Say what is not proven. Passing tests do not show the code is right.
```

## Scope and limits

- **This is not formal verification.** It asks for a contract a person can review and an argument a reader can follow, not machine-checked proofs.
- **It pays where logic is dense.** For layout, wiring and configuration the specification is vague, and the contract steps should be skipped.
- **Tests still matter.** An argument shows that the code matches the contract. Tests catch a wrong contract and a misbehaving environment.
- **The workflow is ours, not his.** Think, build, check, retro is a practical arrangement of Dijkstra's ideas. He never prescribed these steps, and he considered checking a finished program the weaker route. That is why a breach found by `dijkstra-check` sends the work back to the reasoning, not to a patch.
- **The stack notes are specific.** `dijkstra-build` and `dijkstra-check` include notes for TypeScript, Angular, signals and RxJS. The method is general; replace those sections for another stack.

## Repository layout

```
.claude-plugin/
  plugin.json
skills/
  dijkstra-mind/SKILL.md
  dijkstra-think/SKILL.md
  dijkstra-build/SKILL.md
  dijkstra-check/SKILL.md
  dijkstra-retro/SKILL.md
README.md
```

## Sources

The skills are based on these texts, all free to read in the [E. W. Dijkstra Archive](https://www.cs.utexas.edu/~EWD/) at the University of Texas. The texts themselves are not included in this repository.

- [The Humble Programmer](https://www.cs.utexas.edu/~EWD/transcriptions/EWD03xx/EWD340.html) (EWD 340, 1972)
- [Notes on Structured Programming](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD249/EWD249.html) (EWD 249, 1970)
- [On the Role of Scientific Thought](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD447.html) (EWD 447, 1974)
- [A Case against the GO TO Statement](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD215.html) (EWD 215, 1968)
- [On the Cruelty of Really Teaching Computing Science](https://www.cs.utexas.edu/~EWD/transcriptions/EWD10xx/EWD1036.html) (EWD 1036, 1988)
- [What led to "Notes on Structured Programming"](https://www.cs.utexas.edu/~EWD/transcriptions/EWD13xx/EWD1308.html) (EWD 1308)
