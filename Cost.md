Claude Code sends the whole context with every request: the system prompt, the instruction files, every earlier message and tool result, and the new message. The costs page puts it this way: "a one-line question in a session that has been open all day still draws usage for the whole conversation."

All quotes are from the Claude Code documentation unless a row says otherwise.

## Effort

Effort controls how much the model reasons before it answers. Reasoning is billed as output tokens.

| Level | What the docs say it is for |
|---|---|
| `low` | "Quick exchanges where you review each result, such as brainstorming, a first sketch, or a small change like a rename" |
| `medium` | The default on Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5. On Opus 5.5 and Sonnet 5.5, "it fits day-to-day engineering work with a clear scope, such as implementing a new feature." |
| `high` | "Work where verification matters or edge cases are likely, such as fixing a bug in an existing codebase." |
| `xhigh` | "Deeper reasoning at higher token spend." |
| `max` | "may show diminishing returns and is prone to overthinking, so test before adopting it broadly" |

The docs give no number for how many more tokens one level uses than another. The Fable 5.2 prompting guide says `xhigh` "is for your hardest long-running coding and agentic work where you've measured a gain" (advice).

Claude Code saves the level per model, under `modelSettings` in the user settings file. `/effort` changes it for the session.

## The prompt cache

The server keeps the processed start of your last request. When the next request begins with the same text, that part is read from the cache at a lower rate.

How long the cache lasts:

| Request | On a subscription, within plan usage | On usage credits, an API key or a cloud provider |
|---|---|---|
| Main conversation | one hour | five minutes |
| Subagents, workflows, forks, compaction | five minutes | five minutes |

What empties it:

- Switching model. "Each model has its own cache. Switching with `/model` means the next request reads the entire conversation history with no cache hits, even though the content is identical."
- Changing effort, on most models. On Fable 5.1 and later, Opus 5.5, Sonnet 5.5 and Haiku 5.5, with an API key or a subscription, changing effort keeps the cache.
- A break longer than the cache lifetime.

The docs' advice: "Pick your model and effort level at the top of a session".

A subagent builds a cache of its own and does not read the parent's. A fork does read the parent's, because it starts from the same conversation.

## Long sessions

The costs page lists why "a session that has been open for hours can use far more of your plan limits than your activity suggests". The reasons that apply to most sessions:

- Long context: every request carries the whole history.
- Cache misses: the first message after a long break reprocesses everything.
- Subagents and workflows: each one sends its own requests on top of the main conversation's.
- Compaction: "`/compact` reads the conversation it summarizes, so compacting a large context is itself a large request. When you want a fresh start instead of continuity, `/clear` costs nothing".

The advice that follows: "Use `/clear` to start fresh when switching to unrelated work."

## What an instruction file can and cannot change

`CLAUDE.md` is text in the context. It can ask the main conversation to name a cheaper model or a lower effort level when it starts a subagent, and to delegate less. Whether the model does so is not guaranteed; see [How the instruction file loads](How-the-instruction-file-loads).

It cannot change the model or the effort of the main conversation, the cache lifetime, or the length of the session. Those are set with `/model`, `/effort`, the settings file, and `/clear`.

The file has a cost of its own: it is part of every request. The docs' advice is to "keep CLAUDE.md under 200 lines by including only essentials."

## How to see where the tokens go

- `/usage` shows the session's token use, the share of input read from cache, and, on a subscription plan, how much of recent usage came from subagents.
- `/context` shows what fills the context window now.
- `/workflows` shows the token use of each agent in a workflow run.
