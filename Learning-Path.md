# Learn at your own pace

There is no prerequisite programming knowledge or required speed. For each step: read, predict output, run, change one value, then explain the change in your own words.

| Step | Question | Practice |
| --- | --- | --- |
| 1 | What is a program and how do I run it? | [Quick Start](Quick-Start) |
| 2 | How do I remember a value? | `sona learn variables` |
| 3 | How do I choose an action? | `sona learn conditions` |
| 4 | How do I repeat work? | `sona learn loops` |
| 5 | How do I reuse instructions? | `sona learn functions` |
| 6 | How do I group values? | `sona learn collections` |
| 7 | How do I use existing helpers? | `sona learn modules` |
| 8 | How do I read or write a file? | `sona learn files` |
| 9 | How do I inspect evidence and policy? | [Proof and Guardian](Proof-and-Guardian) |

`sona learn run loops --no-profile` runs a lesson without profile state. Without that flag, successful practice can record topic familiarity in project-local `.sona/learning.json`. A practice pass is not a claim of mastery. [Learning and Examples](Learning-and-Examples) explains exactly what is stored.

## Choose explanation detail

`sona why SONA-RUNTIME-003 --mode guided` gives meaning, explanation, next step, example, and related concepts. `balanced` is shorter; `expert` is compact. These are presentation choices, not ability labels. Change them whenever you want. Deterministic explanations need no AI or internet.

## A manageable first project

Make a fruit calculator: store quantities, add them, print the total, then add a condition for a large total. Use [Language Tutorial](Language-Tutorial). Build one working piece before adding the next.

If you learn by doing, start with `sona examples run calculator` and inspect its [source](https://github.com/Bryantad/Sona/blob/a3dae3e53dfb32c13e902ba929cca49429e2551d/examples/calculator.sona). If you prefer definitions, use [Glossary](Glossary) and [Language Reference](Language-Reference).

## When you get stuck

Read the first diagnostic, check its line number, make one correction, and retry. Ask `sona why` about its identifier. Keep a working copy before experimenting. An error describes what the tool could not process; it is not a judgment about you. See [Troubleshooting](Troubleshooting).
