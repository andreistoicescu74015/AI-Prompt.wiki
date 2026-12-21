Claude Code sends the whole context with every request: the system prompt, the instruction files, every earlier message and tool result, and the new message. The costs page puts it this way: "a one-line question in a session that has been open all day still draws usage for the whole conversation."

All quotes are from the Claude Code documentation unless the sentence or the row names another source.

## Effort

Effort controls how much the model reasons before it answers. Reasoning is billed as output tokens.

| Level | What the docs say it is for |
|---|---|
| `low` | "Quick exchanges where you review each result, such as brainstorming, a first sketch, or a small change like a rename" |
| `medium` | The default on Fable 5.2, Opus 5.5 and later, Sonnet 5.5 and later, and Haiku 5.5. "Day-to-day engineering work with a clear scope, such as implementing a new feature, on Opus and Sonnet models that default to this level." |
| `high` | "Work where verification matters or edge cases are likely, such as fixing a bug in an existing codebase" |
| `xhigh` | "Deeper reasoning at higher token spend" |
| `max` | "may show diminishing returns and is prone to overthinking, so test before adopting it broadly" |

Claude Code saves the level per model, under `modelSettings` in the user settings file. A level typed after `/effort` becomes the saved default for that model. Pressing `s` in the `/effort` slider applies a level to the current session only (Claude Code 2.1.257 or later). `max` applies to the current session only, unless it is set through the `CLAUDE_CODE_EFFORT_LEVEL` environment variable. The defaults differ by product: for Fable 5.2, Claude Code starts at `medium` and the API at `high`.

What Anthropic reports from its own tests:

| Claim | Source |
|---|---|
| On a subset of SWE-bench Pro, Opus 5.5 solved 87.4% of tasks at `low` for 0.11 USD per task, 92.8% at `medium` for 0.21 USD, 95.3% at `high` for 0.29 USD and 96.7% at `xhigh` for 0.74 USD. The `xhigh` score is from a single run. | Anthropic, "Optimizing for cost and intelligence" |
| On DeepResearch Bench II, Fable 5.2 scored 54.5% at `low` for 1.49 USD per task, 55.0% at `medium` for 2.16 USD and 57.7% at `high` for 4.82 USD. | same page |
| One prompt sent to Opus 5.5 three times per level used 468 to 495 output tokens at `low`, 540 to 569 at `medium`, 450 to 578 at `high`, 655 to 722 at `xhigh` and 3,352 to 6,835 at `max`. "One run at `high` used less thinking than any run at `medium`." | Anthropic, "Comparing effort levels" |
| "You get most of the capability gain when using `high` effort." The step from `medium` to `high` "raised scores on most of the coding and knowledge-work evaluations that Anthropic tracks". | Fable 5.2 prompting guide |
| "Above `high`, gains are uneven and task-dependent." `xhigh` "raised scores slightly on Anthropic's internal coding evaluations and used many more tokens." | Fable 5.2 prompting guide |
| Opus 5.5 at `medium` "matches or exceeds Claude Opus 5 at `high` on coding and knowledge-work evaluations". Level names do not mean the same amount of thinking on different models. | Opus 5.5 prompting guide |
| Lower levels tend to make fewer tool calls. At `high` and above the model "thinks before almost every reply, including a reply to a greeting." | Anthropic effort page; Fable 5.2 prompting guide |
| "Effort has little effect on the length of assistant turn responses." | Fable 5.2 prompting guide |

The first three rows are measurements by the vendor on two benchmarks and one prompt. They do not give a general ratio between levels: the same page says the scores and costs "are not comparable between the two benchmarks".

Anthropic's effort page advises, for Fable 5.2, to "Start with `high`" and to "Step up to `xhigh` for your hardest long-running coding and agentic work, where you've measured a gain." The opposite policy is to stay at `xhigh` and step down only where a test shows quality holds. The figures above show what one step cost on one benchmark: from `high` to `xhigh`, Opus 5.5 gained 1.4 points on the SWE-bench Pro subset at about two and a half times the cost per task. They do not settle the choice for another kind of task. Either way the test is the same, an effort sweep on your own tasks, with the score and the token count for each level.

## The prompt cache

The server keeps the processed start of your last request. When the next request begins with the same text, that part is read from the cache at a lower rate.

How long the cache lasts:

| Request | On a subscription, within plan usage | On usage credits, an API key or a cloud provider |
|---|---|---|
| Main conversation | one hour | five minutes |
| Subagents, workflows, forks, compaction | five minutes | five minutes |

Either lifetime can be set to `5m` or `1h` with the `promptCacheTtl` and `subagentPromptCacheTtl` settings (Claude Code 2.1.242 or later). The one-hour cache "charges a higher rate for cache writes".

What empties it:

- Switching model. "Each model has its own cache. Switching with `/model` means the next request reads the entire conversation history with no cache hits, even though the content is identical."
- Changing effort, on most models. On Fable 5.1 and later, Opus 5.5 and later, Sonnet 5.5 and later, and Haiku 5.5, with an API key or a subscription, changing effort keeps the cache. On Amazon Bedrock, Google Cloud's Agent Platform or a Claude apps gateway, keeping it needs Claude Code 2.1.347 or later.
- A break longer than the cache lifetime.

The docs' advice: "Pick your model and effort level at the top of a session".

A subagent builds a cache of its own and does not read the parent's. A fork does read the parent's, because it starts from the same conversation.

## Long sessions

The costs page says "A session that has been open for hours can use far more of your plan limits than your activity suggests", and lists the reasons. Those that apply to most sessions:

- Long context: every request carries the whole history.
- Cache misses: the first message after a long break reprocesses everything.
- Subagents and workflows: each one sends its own requests on top of the main conversation's.
- Compaction: "`/compact` reads the conversation it summarizes, so compacting a large context is itself a large request. When you want a fresh start instead of continuity, `/clear` costs nothing".

The advice that follows: "Use `/clear` to start fresh when switching to unrelated work."

## What an instruction file can and cannot change

`CLAUDE.md` is text in the context. It can tell the main conversation which model and effort level to pass when it starts a subagent, and when to start one. Whether the model does so is not guaranteed; see [How the instruction file loads](How-the-instruction-file-loads).

The savings that cost no quality are the ones on this page that do not touch effort or model: keep one model and one effort level for the whole session, clear between unrelated tasks, and do not let the model start review agents on its own. The last one is measured; see [Review by a second agent](Review-by-a-second-agent).

It cannot change the model or the effort of the main conversation, the cache lifetime, or the length of the session. Those are set with `/model`, `/effort`, the settings file, and `/clear`.

The file has a cost of its own: it is part of every request. The docs' advice is to "keep CLAUDE.md under 200 lines by including only essentials."

## How to see where the tokens go

- `/usage` shows the session's token use, the share of input read from cache, and, on a subscription plan, how much of recent usage came from subagents.
- `/context` shows what fills the context window now.
