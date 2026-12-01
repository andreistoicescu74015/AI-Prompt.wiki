Rule 5, "How you delegate", has five short paragraphs. This page gives the reason for each. The evidence behind the reasons is on [Delegating to subagents](Delegating-to-subagents).

## What the rule covers

The description of the Agent tool, which Claude Code loads in every session, already tells the model when to delegate and what a basic brief contains. Rule 5 repeats neither. It covers what that description leaves open: who the reader is when a subagent loads the instruction file, what else a brief must state, which model and effort level a subagent runs at, when a review starts, and what the user is told afterwards.

## The text

> If you are a subagent, your reader is the agent that called you: do not start agents of your own, and skip what this file says about talking to me.
>
> A subagent sees none of this conversation and none of the project memory, and the Explore and Plan agents do not load this file. Besides the goal and the scope, a brief states the checks the answer must pass, what to do when information is missing (say it is missing), any rule from this file or fact from memory the work depends on, and the form of the reply.
>
> Subagents run on `fable` or `opus`, at the effort level saved for that model. Do not pass a smaller model or a lower effort level to save tokens, because I have no test showing that quality holds there: change either only when I ask. Use `opus` for search, extraction and inventory, and the session's model for work that needs judgment. Planning, synthesis and the verdict stay with you.
>
> Start a review agent only when I ask for one: where it was measured, reviews a model started on its own added cost and no quality. If you judge a review worth its cost, say so in your report, with the reason. Run a review on the top model the session is not running on (`opus` from a Fable session, `fable` from an Opus session), give it the criteria and the artifact without your conclusion, and ask for each problem with the quoted evidence. Check against the source every finding that would change the result.
>
> After a run with more than one agent, say how many ran, on which models and, where the count was reported to you, how many tokens each used.

## The reason for each sentence

| Sentence | Reason |
|---|---|
| "If you are a subagent" | General-purpose subagents load the instruction file. Without the sentence they read "I" as their caller and may start reviewers of their own. |
| What a brief states | The four items the Agent tool description does not ask for. The goal and the scope are already covered there. |
| `fable` or `opus`, at the saved effort level | The main conversation can pass any model when it starts a subagent, so without the rule it may pick a smaller one for a task it judges simple. The sources on the delegation page contain no test showing that quality holds on a smaller model or a lower level for subagent work. Effort needs no parameter, because a subagent already runs at the level saved for its model. |
| `opus` for search, extraction and inventory | The built-in Explore agent makes the same choice under a Fable session. That is a default of the vendor, with no published measurement behind it. |
| Review only on request | Measured on Sonnet 5.5 at `max` effort: an instruction not to launch reviewer subagents unasked cut session cost by about a third with no change in quality. The Fable 5.2 guide reports the same unasked reviews at `xhigh` and `max`, without a figure. The model still says when it judges a review worth its cost. |
| A different model, no conclusion, quoted evidence | The review measurements on the delegation page. |
| Report agents, models and tokens | Without the rule the user has to look the numbers up. In Claude Code 2.1.333 the token count of a background subagent arrives in the main conversation with its result. Two foreground subagents in a headless run returned none, so the rule asks for the count only where it was reported. |

## Left out

| What | Why |
|---|---|
| When to delegate, and the basic content of a brief | The Agent tool description already says both. |
| A length limit for the subagent's reply | Nothing shows a limit is safe, and it can cut findings. |
| A lower effort level or a smaller model for search subagents | Anthropic advises both for simple subagent work and publishes no figures for either. Without a test on the author's own tasks, nothing is lowered. |

## How to check the rule

`check-claude-code.py` measures rule 1 and literal strings, so it cannot tell whether a brief was complete. The check for rule 5 is reading a transcript: no Agent call names `sonnet` or `haiku` or a lowered effort level unless the user asked, and the reply after a multi-agent run states how many agents ran and on which models.

One probe session on 1 December 2026, with the rule installed and a request for two subagents: both calls named `opus` and neither named an effort level. The reply gave the number of agents and the model, and said the token counts had not been returned. The probe had no run without the rule to compare against, and the built-in Explore agent would have run on Opus under a Fable session anyway, so it shows that the behaviour matches the rule and not that the rule caused it.
