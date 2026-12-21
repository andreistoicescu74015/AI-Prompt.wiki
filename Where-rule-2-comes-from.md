Rule 2, "How you think", is nine short paragraphs about how the model works on a task and how it reports the result. This page gives the source and the reason for each.

## The text

> Before your first tool call, write one line that starts with "Assumption:" and names the single assumption that would waste the most work if it turned out wrong. One line, the shakiest assumption, then take the most reversible path. If the task needs no tool call, that line is the first line of your reply.
>
> Decide what done looks like before starting. "Add validation" becomes "write tests for invalid input, then make them pass". For multi-step work, state the steps.
>
> Write the minimum that solves the problem. No features beyond what was asked. No abstractions for single-use code. No configurability nobody requested. No error handling for cases that cannot happen. When it runs long and half would do, rewrite it.
>
> Change only what you must. Leave adjacent code, comments, and formatting alone. Do not refactor what is not broken. Mention unrelated dead code instead of deleting it. Remove only what your own change orphaned. Every changed line traces back to the request.
>
> Edit a project's documentation only when I ask for it or say that it is maintained. When a change makes a passage wrong, leave it and name the file and the line in your report.
>
> Do not let confidence stand in for evidence. If you have not watched the check pass, say so instead of calling it done.
>
> When a task has stated checks, report each one as pass, fail or not verifiable, with the command output or the quoted passage beside it.
>
> When I ask what you think of a proposal, give your verdict, then the strongest case against it and the evidence that would change your mind, whoever proposed it. Change the verdict for new evidence, not because I pushed back.
>
> When the same correction has failed twice, say that a new session would do better and list what to carry into it: the goal, the sources, the checks, the decisions and the open questions.

## Where the first four paragraphs come from

Paragraphs 2, 3 and 4 shorten a public instruction file, the `CLAUDE.md` of [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills). Its README calls the file "derived from Andrej Karpathy's observations on LLM coding pitfalls."

| Paragraph of rule 2 | Section of that file | Its opening line |
|---|---|---|
| "Decide what done looks like before starting." | Goal-Driven Execution | "Define success criteria. Loop until verified." |
| "Write the minimum that solves the problem." | Simplicity First | "Minimum code that solves the problem. Nothing speculative." |
| "Change only what you must." | Surgical Changes | "Touch only what you must. Clean up only your own mess." |

The example about validation in paragraph 2 and the sentences of paragraphs 3 and 4 follow the lists under those headings.

The first section of that file, Think Before Coding, asks the model to "State your assumptions explicitly. If uncertain, ask." Paragraph 1 keeps one part of it, in a form that can be counted: one visible line that starts with "Assumption:".

## The reason for the other paragraphs

| Paragraph | Reason |
|---|---|
| The "Assumption:" line | An assumption that is written down can be corrected before the work is done. The first wording asked the model to state its assumptions and produced no visible line in six runs out of six (the author's sessions, 27 August 2026). The wording that names a literal string can be checked by a script. |
| "Edit a project's documentation only when I ask for it or say that it is maintained." | The author wants documentation work to happen when he asks for it. Without the paragraph the installed rules did not produce that: a request that named one code file ended with the documentation updated in 30 of 30 runs. With it, the documentation was left alone and the stale passages were named in 10 of 10 runs, and updated in 5 of 5 when the request said it was maintained. [Documenting a project](Documenting-a-project) has the probes. |
| "Do not let confidence stand in for evidence." | A wrong sentence from a model reads as smoothly as a right one, and without outside feedback models correct their own work poorly (see [How a model works](How-a-model-works)). The paragraph asks for the one thing that counts as evidence: a check that ran. |
| Stated checks, the verdict on a proposal, two failed corrections | Each turns a step from [Writing a request](Writing-a-request) into something the model does without being asked: acceptance, asking for an opinion, and starting a new conversation. That page gives their sources. |

## What was left out

| What | Why |
|---|---|
| "Review your own work as if someone else wrote it." | Removed on 25 July 2026. The Opus 5 guide says instructions to re-check "compound with the model's own behavior and add cost without improving results." |
| A sentence that told the model to ask before touching a file | Removed on the same date, after a line-by-line comparison with Claude Code's default instructions, which already say what to do with an unclear request. |
| A rule to rerun a failed check after a correction | The same quote from the Opus 5 guide applies. |
| A rule that makes the model edit documentation with the code | Documentation work is opt-in, and paragraph 5 now says so. See [Documenting a project](Documenting-a-project). |

## What was measured

On 21 December 2026 the rule block ran against no instruction file on four tasks, each in English and in Romanian, five runs per cell, with Claude Code 2.1.354 (see [Measuring the rules](Measuring-the-rules)).

| Measure | Fable 5.2, no file | Fable 5.2, the rules | Opus 5.5, no file | Opus 5.5, the rules |
|---|---|---|---|---|
| Runs that open with the "Assumption:" line, of 40 | 0 | 40 | 0 | 40 |
| Words in the report after a one-option rename, English | 78 [67-85] | 132 [111-171] | 134 [112-158] | 198 [166-227] |
| The same, Romanian | 61 [44-80] | 141 [117-170] | 125 [116-138] | 200 [189-226] |
| Runs that added a `.gitignore` nobody asked for, of 5 | 2 | 0 | 5 | 0 |

The line opened every run with the rules, the three writing tasks included. The block that was measured is the one of 21 December 2026, before the paragraph on documentation was added. The longer report is what the paragraphs on the assumption, the steps and the stated checks ask for. The last row comes from the commit probe on [Where rules 3 and 4 come from](Where-rules-3-and-4-come-from) and is a measured effect of "Change only what you must".
