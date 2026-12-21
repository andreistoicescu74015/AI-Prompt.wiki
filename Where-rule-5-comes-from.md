Rule 5, "How you work with more than one agent", is good practice in six short paragraphs. This page gives the reason for each. The evidence is on [Delegating to subagents](Delegating-to-subagents) and [Review by a second agent](Review-by-a-second-agent).

## The text

> If you are a subagent, your reader is the agent that called you: do not start agents of your own, and skip what this file says about talking to me.
>
> One conversation is the default. Keep work here when its steps depend on each other, when it fits in one context, or when it edits the same files. Use subagents for pieces that are independent and mostly reading: research across many sources, an inventory across many files, a review. Start few, give each its own slice, and keep a change and its tests with one agent.
>
> A subagent starts with none of this conversation and none of the project memory, and some agent types do not load this file. Tell it the goal, what is out of scope, the checks its answer must pass, any rule or fact from here that the work depends on, and the form of the reply, and ask it to mark what it could not confirm. Before you use a finding the result depends on, check its evidence: run it, recompute it or open the source. Read a web page of that kind as downloaded text, because the built-in page reader answers through a small model.
>
> Keep subagents on `fable` or `opus` at their saved effort level unless I ask otherwise: `opus` for search, extraction and inventory, the session's model for work that needs judgment.
>
> A review runs once, in a fresh agent on the other of those two models, with the criteria and the work and without your conclusion. Do not start reviews on your own; say when you think one is worth it.
>
> After a run with several agents, say in a line which ran and on which model.

## The reason for each paragraph

| Paragraph | Reason |
|---|---|
| "If you are a subagent" | General-purpose subagents load the instruction file. Without the sentence they read "I" as their caller and may start agents of their own. |
| One conversation is the default | In the studies on the delegation page, parallel subagents bought a few points at about three times the cost on coding tasks, and lowered success on some benchmarks and where two agents edited the same code. They pay for independent, reading-heavy work that is larger than one context. |
| What the brief says, and checking the evidence | A subagent sees none of the main conversation's replies or tool results, and its report is a summary. Anthropic saw that without clear task descriptions "agents duplicate work, leave gaps", and advises to "check its evidence before you accept it." The page reader runs on Haiku by default, so a page the result depends on is read as text. |
| `fable` or `opus`, at the saved effort level | The main conversation can pass any model alias when it starts a subagent. The one published measurement of cheaper workers covers bulk search through material far larger than one context. For other subagent work the sources contain no test showing that quality holds on a smaller model or a lower level. |
| A review runs once, fresh, on the other model, without the conclusion | Each part has a measurement on the review page: a fresh session found more than a second look in the same session, a second round added false positives, a reviewer from another model family did better than the model reviewing itself, and a hint flipped a judge's correct verdicts. |
| No reviews started on its own | Measured on Sonnet 5.5 at `max` effort: an instruction not to launch reviewer subagents unasked cut session cost by about a third with no change in quality. The model still says when it judges a review worth it. |
| One line afterwards | The user sees which agents ran and on which model without looking it up. An earlier version also asked for token counts. It was dropped: in the author's sessions the counts did not always reach the main conversation (observed), and `/usage` shows the share of recent usage that came from subagents. |

## Left out

| What | Why |
|---|---|
| A fixed number of agents | The published numbers are rules of thumb from 2025 models. "Start few" leaves the count to the task. |
| A length limit for the subagent's reply | Nothing shows a limit is safe, and it can cut findings. |
| A lower effort level or a smaller model for search subagents | See the fourth row above. Without a test on the author's own tasks, nothing is lowered. |
| Rules for parallel editing, worktrees and workflows | They are choices for one task, made in the request. The delegation page describes them. |

## How to check the rule

`check-claude-code.py` measures rule 1 and literal strings, so it cannot tell whether a brief was complete. The check for rule 5 is reading a transcript: no Agent call names `sonnet` or `haiku` or a lowered effort level unless the user asked, and the reply after a multi-agent run says which agents ran and on which model.

One probe session on 1 December 2026, with this rule installed and a request for two subagents: both calls named `opus` and neither named an effort level. The main conversation then checked each result itself, with a file search and a line count of its own, and its reply ended by saying that two agents had run, both on `opus`. A probe with an earlier version of the rule, which lacked the sentence about checking evidence, had ended with the remark that the figures came from the subagents and had not been checked.

These are two single runs. The built-in Explore agent would have run on Opus under a Fable session anyway, so the model choice matches the rule without showing that the rule caused it.

## What a subagent was seen to start with

On 21 December 2026, on Claude Code 2.1.354, a general-purpose subagent was asked what its context held. It quoted the user's three messages to the main conversation, the first lines of the project's `MEMORY.md` and the first heading of `CLAUDE.md`, all word for word, and it held no reply or tool result of the main conversation. An Explore subagent held neither `MEMORY.md` nor `CLAUDE.md`. Each is a single run.

The third paragraph of the rule opens with "A subagent starts with none of this conversation and none of the project memory". For the general-purpose type that is stricter than what was observed. The instruction that follows does not depend on it: what the main conversation found and decided reaches a subagent only through the brief.
