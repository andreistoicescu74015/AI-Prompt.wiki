A subagent is a second copy of the model that the main conversation starts for one task. It reads files and runs searches in its own context window, then sends back a summary. The main conversation keeps the summary and never sees the files.

## What a subagent sees

The sub-agents page says a subagent "doesn't see your conversation history, the skills you've already invoked, or the files Claude has already read." It starts from the task message the main conversation writes, plus the `CLAUDE.md` files. The Explore and Plan agent types start without `CLAUDE.md`. The project memory reaches none of them. A fork is the exception: it copies the whole conversation.

So the task message is the only place for anything the subagent needs from the conversation or from memory.

## What it costs

| Claim | Kind | Source |
|---|---|---|
| In Anthropic's research system, agents used about 4 times the tokens of a chat interaction, and multi-agent systems about 15 times. | measured | Anthropic, "How we built our multi-agent research system", 13 June 2025 |
| In the same system, token use alone explained 80% of the variance in performance. | measured | same post |
| Agent teams use approximately 7 times the tokens of a standard session when teammates run in plan mode. | figure from the docs, method not given | Claude Code docs, costs page |
| One research run in Claude Code: five research subagents and one review subagent, all on Opus 5.5, used between 96,000 and 222,000 tokens each, about 1.0 million in total. | measured, one run | the author's own session, 1 December 2026 |

The first two rows describe a web research product from 2025, and the third describes agent teams, which are a different feature from subagents. The costs page gives no figure for ordinary subagents against a single conversation. What the docs do say is that "The subagent's own requests still draw on your usage."

## When it pays

- The best practices page (advice): "You get parallelism or a fresh pair of eyes out of it, but not a smarter answer."
- The Opus 5 guide (advice): delegation "is worthwhile for genuinely independent, sizeable tracks of work, but it multiplies cost and time when applied to small tasks", and "Do not delegate work you can finish yourself in a handful of tool calls".
- Anthropic's research system post (advice from their own runs): "most coding tasks involve fewer truly parallelizable tasks than research".
- Kim et al. compared one agent with four multi-agent designs across 260 configurations. Against the single agent, the change ranged from +80.8% on a financial reasoning task that splits into parts to -70.0% on sequential planning (measured; "Towards a Science of Scaling Agent Systems", arXiv 2512.08296, 9 December 2025, revised 8 April 2026).

The pattern in all four: delegate work that is independent and large, or that would fill the main context with material of which only the conclusion is needed. Keep work where each step depends on the last in one conversation.

## The brief

Anthropic's research system post lists what a brief needs: "Each subagent needs an objective, an output format, guidance on the tools and sources to use, and clear task boundaries." The Fable 5.2 guide adds the reader to write for: "an intelligent but low-context reader."

The parts of a [request](Writing-a-request) apply here as well. Two of them are easy to forget when the reader is a model: the checks the answer must pass, and what to do when information is missing.

A rule from `CLAUDE.md` that an Explore or Plan agent must follow has to be repeated in the brief, and so does any fact from memory.

## Model and effort

Each call that starts a subagent can name a model and an effort level.

- Model. "On an Agent tool call, the parameter takes a model alias, not a full model ID or `inherit`." The aliases are `fable`, `opus`, `sonnet` and `haiku`.
- Effort. "When you ask Claude to run a non-fork subagent at a specific effort level, it can also pass an `effort` parameter for that invocation." The main conversation sets it only when you ask, in the request or in `CLAUDE.md`.
- Forks keep the parent's model.
- With no instruction, a subagent on the session's model runs at the session's effort level. For a subagent on another model the docs say "that level doesn't apply" and do not say on that line which level it gets.

Advice on choosing: the costs page says "For simple subagent tasks, specify `model: haiku`". The Fable 5.2 guide says low effort suits "intelligent and fast subagents", and that "subagents can account for a large part of what a session costs, so check which model your subagents use by default."

## Review by a second agent

The best practices page recommends a reviewer in a fresh context because "It isn't swayed by the reasoning that produced the code." The measurements show where this fails.

| Claim | Kind | Source |
|---|---|---|
| One false note attributed to an authority overturned up to 40% of a tool-using judge's correct verdicts, although the judge had collected the decisive evidence. | measured | Brown et al., "Grounded but Not Immune", arXiv 2611.05662, 3 November 2026 |
| Judge models score models similar to themselves more favourably, and the mistakes of models grow more alike as capability rises. | measured | Goel et al., "Great Models Think Alike and this Undermines AI Oversight", arXiv 2502.04313, 6 February 2025 |
| With majority voting, more calls raise performance on easy questions and lower it on hard ones. | measured | Chen et al., "Are More LLM Calls All You Need?", arXiv 2403.02419, 4 March 2024 |
| Without external feedback, models struggle to correct their own reasoning, and performance sometimes drops after self-correction. | measured, 2023 models | Huang et al., "Large Language Models Cannot Self-Correct Reasoning Yet", arXiv 2310.01798, 3 October 2023 |
| "A reviewer that's asked to find problems will always find something." | advice | Claude Code docs, best practices |
| "do not use subagents to verify or double-check your own work." | advice | Opus 5 prompting guide |

What follows for practice:

1. Give the reviewer the criteria and the thing to review, and leave out your own conclusion. The first row is the reason.
2. Use a different model from the one that wrote the work when you can. The second row is the reason.
3. Ask for each problem with the quoted evidence, then check against the source the findings that would change the result. Agreement between two agents is weak evidence, by rows two and three.
4. Use review for a decision or a document where a second reading is worth its tokens, and skip it as a routine re-check.

One run as an example: a reviewer on Opus 5.5 was given the proposed rule text and eight criteria, with no reasoning attached. It returned 13 gaps. Checking them against the files confirmed most of them, including two that would have changed behaviour in every session: a rule against characters that cannot be typed also banned Romanian diacritics, and a subagent reading the file would have started subagents of its own.

## Workflows

A dynamic workflow is "a JavaScript script that orchestrates many subagents at once." Claude writes the script, and a runtime runs it in the background. The docs suggest it "when a task needs more agents than one conversation can coordinate, or when you want the orchestration codified as a script you can read and rerun."

- A workflow starts only when you ask for one, in your own words or with the keyword `ultracode`.
- The size guideline is advice to the model: `small` is fewer than 5 agents, `medium` fewer than 10, `large` fewer than 50.
- Claude Code shows a warning when a run schedules more than 25 agents or its projected total passes 1.5 million tokens. The warning does not stop the run.
- A run can hold at most 1,000 agents.
