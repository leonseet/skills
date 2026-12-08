---
name: fan-out
description: Send one brief to every favourite model in T3 Code as parallel subagents, then consolidate their reports and continue.
argument-hint: "[question or task; defaults to the one on the table]"
disable-model-invocation: true
---

Fan one **brief** out to a **panel**: one child agent per favourite model in T3 Code, each answering the same brief independently. You are the judge: consolidate the panel's reports, then continue this thread's work with the result.

## 1. Write the brief

The brief is everything a child sees. Write it once; every child gets the same text. It holds:

- **The question**: the argument, or the question on the table, plus what a finished answer looks like.
- **The facts**: what a newcomer to this thread needs: paths, versions, constraints, and what is already ruled out with the evidence that ruled it out. State facts and leave every open conclusion open, so each child reaches its own.
- **The workspace rule**: the project checkout is read-only reference. To verify a claim by running code (trying a library, running code found online), work in a fresh directory from `mktemp -d` and report its path.
- **The report shape**:
  - **Answer**: the conclusion, in a few sentences.
  - **Evidence**: each claim with its source (URL, `file:line`) or the code run and its output.
  - **Confidence**: how sure, and what would change it.
  - **Not determined**: what stayed open, and why.

Done when a reader with none of this thread could answer from the brief alone.

## 2. Fan out

Call `orchestrator_capabilities`. The panel is every model marked `favorite: true`, your own model included: a fresh child is not anchored on this thread the way you are.

Start one child per panel model in a single turn, the brief verbatim as its whole task. The panel is only ever favourites: when a model cannot start, name it to the user and carry on with the rest. With fewer than two children running, tell the user and stop.

Each child runs at the effort this table gives its model, set through whichever option `orchestrator_capabilities` lists as that model's effort (`effort`, `reasoningEffort`, `reasoning_effort`, `thought_level`). A favourite missing from the table runs at its model's default.

| Model | Effort |
| --- | --- |
| `gpt-6.2-astra` | medium |
| `claude-fable-5-2` | medium |
| `gemini-4-neon` | medium |
| `grok-4.7` | high |

Done when every started child has reported or failed.

## 3. Consolidate

Place every claim from every report in one group, attributed to its models:

- **Agreed**: every child supports it.
- **Disputed**: children differ. Settle each by checking the evidence yourself: open the source, rerun the experiment. A majority is not evidence. What you cannot settle stays marked open.
- **Singular**: one child alone found it. Verify it before relying on it.

Give the user the consolidated view: your verdict first, then the three groups.

Done when every claim is placed, and every disputed claim is settled or marked open.

## 4. Continue

Resume the work this thread was doing, using the verdict. When the fan-out was the whole request, the consolidated view is the reply.
