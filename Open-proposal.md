Written on 1 December 2026. None of this is in `setup-claude-code.md` or in the installed file yet. The page lists each proposed change with its reason, so that each one can be accepted or dropped separately.

## Why change the file at all

1. The project memory does not reach subagents, and each project has its own memory. A preference that holds in every project has to be learned again in each one unless it is in the global file. See [How the instruction file loads](How-the-instruction-file-loads).
2. Claude Code's built-in guidance already tells the model when to delegate and what a brief contains. It leaves the model and the effort level of a subagent to the instruction file. See [Delegating to subagents](Delegating-to-subagents).
3. Rule 1 follows humanizer 3.1.0, and two later patterns are worth adding. See [Where rule 1 comes from](Where-rule-1-comes-from).

## Changes to rule 1

In "Mechanical, never":

> In prose, no ellipsis character, box-drawing or check marks, no multiplication, plus-minus, middle dot or section signs, and no tilde standing for "about". Where a dash would go, use a comma, a colon, parentheses or a new sentence.

Reason: these are characters the author cannot type when editing a file by hand. The second sentence says what replaces a dash, which the rule left open. Humanizer gives the same list: "Replace each dash with a period, comma, colon, or parentheses, or rewrite the sentence."

In "Write the thing, not about the thing":

> End on the content: no closing offer of more work and no last line that restates the verdict.

Reason: humanizer lists closing offers such as "Want me to...?" and "Should I continue?" among the leftovers of a chat, and its unreleased changelog adds the closing verdict that restates the paragraph. Rule 1 has neither.

In "Then check it":

> Fix a flagged sentence by restating its point, not by swapping the flagged word.

Reason: step 4 of the humanizer procedure, "State each point directly instead of patching flagged phrases one at a time."

## Changes to rule 2

> When a task has stated checks, report each one as pass, fail or not verifiable, with the command output or the quoted passage beside it.

Reason: the acceptance step of a [request](Writing-a-request), turned into something the model does without being asked.

> When I ask what you think of a proposal, give your verdict, then the strongest case against it and the evidence that would change your mind, whoever proposed it. Change the verdict for new evidence, not because I pushed back.

Reason: the sycophancy measurements on the same page. The limit applies here too: the ELEPHANT paper found existing mitigations limited in effect.

> When the same correction has failed twice, say that a new session would do better and list what to carry into it: the goal, the sources, the checks, the decisions and the open questions.

Reason: the Claude Code best practices advice to clear after two failed corrections, and the cost of long sessions on the [Cost](Cost) page. The model cannot clear a session, so the rule asks it to say when one would help.

## Change to rule 3

The sentence about breaking changes stays. After it, replace "The body says what and why; the diff already says how." with:

> Otherwise the message is one line: add a body only when I ask for one or the change would be misread without it.

Reason: the author's practice in several projects is a single line. This changes an existing rule, so it is listed apart from the additions.

## New rule 5

> ## 5. How you delegate
>
> If you are a subagent, your reader is the agent that called you: do not start agents of your own, and skip what this file says about talking to me.
>
> A subagent sees none of this conversation and none of the project memory, and the Explore and Plan agents do not load this file. Besides the goal and the scope, a brief states the checks the answer must pass, what to do when information is missing (say it is missing), any rule from this file or fact from memory the work depends on, and a length for the reply.
>
> On every Agent call that is not a fork, set `model` and `effort`: `opus` at `medium` for search, extraction and inventory, `opus` at `high` for work that needs judgment. Planning, synthesis and the verdict stay with you.
>
> Start a review agent only when I ask for one. Run it on a top model other than the one the session runs on (`opus` from a Fable session, `fable` from an Opus session), give it the criteria and the artifact without your conclusion, and ask for each problem with the quoted evidence. Check against the source every finding that would change the result.
>
> After a run with more than one agent, say how many ran, on which models and how many tokens each used.

| Sentence | Reason |
|---|---|
| "If you are a subagent" | General-purpose subagents load this file. Without the sentence they read "I" as their caller and may start reviewers of their own. |
| What a brief states | The four items Claude Code's built-in guidance does not ask for. The goal and the scope are already covered there. |
| `model` and `effort` on every call | A session at a high effort level otherwise passes that level, or an unknown one, to each subagent. One research run of six subagents used about 1.0 million tokens. |
| Review only on request | The Opus 5 guide advises against using subagents to re-check your own work. The Fable 5.2 guide reports that at the `xhigh` and `max` effort levels the model used subagents to review its own work unasked. |
| A different model, no conclusion, quoted evidence | The review measurements on the delegation page. |
| Report agents, models and tokens | In Claude Code 2.1.333 the token count of a background subagent arrives in the main conversation with its result. Without the rule the user has to look the numbers up. |

## A personal section

The public file holds rules that suit anyone. A second section, kept only in the installed file, holds what is true of one person and one machine: the language for chat and for files, how explanations should be pitched, which decisions the model takes alone, what may leave the machine, how private folders are kept out of git, and the pitfalls of the tools on that machine.

The reason is the first finding above: these facts were being saved again in one project after another, and none of them reached a subagent.

Each machine fact carries the date it was checked. A fact about installed tools stops being true after one install.

## Left out

| What | Why |
|---|---|
| When to delegate, and the basic content of a brief | Claude Code's built-in guidance already says both. |
| "Rerun the check that failed" | The Opus 5 guide says instructions to re-check "compound with the model's own behavior and add cost without improving results." |
| A list of Romanian words that sell | The script measures English only, so the effect of the list could not be checked. |
| Cutting the redundant sentences in rule 1 | By one estimate about 150 words repeat a neighbour. A cut should follow a measurement with `check-claude-code.py`, before and after. |
| Humanizer 4.0.0's permission to add details | It conflicts with the rule to say when something is not known. |

## What cannot be checked yet

The script measures rule 1 and literal strings. It cannot tell whether a brief was complete or whether the model chose the right subagent model. The check for rule 5 is reading a transcript: every Agent call that is not a fork names a model and an effort level, and the reply after a multi-agent run states the token totals.

## Open decisions

1. Whether the commit rule changes to one line.
2. Which model runs search and extraction subagents. The proposal says `opus` at `medium`. `sonnet` would use fewer tokens.
3. Whether review stays on request only. The alternative is an automatic review before a large deliverable, which adds roughly one subagent run each time.
