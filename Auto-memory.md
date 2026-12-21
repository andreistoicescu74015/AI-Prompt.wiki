Claude Code carries knowledge from one session to the next in two ways: instruction files that you write, and auto memory, notes that Claude writes itself. This page is about auto memory: where it lives, what loads, who receives it, when it has to be managed by hand, and what is measured about memory in agents.

Quotes are from the Claude Code documentation unless the sentence or the row names another source. The pages were read on 21 December 2026, when the published changelog ended at Claude Code 2.1.353.

## Two kinds of memory

The memory page compares them in a table.

| | Instruction files (`CLAUDE.md`) | Auto memory |
|---|---|---|
| Who writes it | "You" | "Claude" |
| What it contains | "Instructions and rules" | "Learnings and patterns" |
| Scope | "Project, user, or org" | "Per repository, shared across worktrees" |
| Loaded into | "Every session" | Sessions with auto memory on, "up to the first 200 lines or 25KB" of `MEMORY.md` |

Both are advice to the model: "Claude treats CLAUDE.md files and auto memory as context. They aren't enforced configuration." Since Claude Code 2.1.348 the two differ in weight. The changelog says `MEMORY.md` "is no longer presented to Claude as instructions it must follow exactly; put strict rules in `CLAUDE.md`".

The Claude API has a feature with a similar name, the memory tool. It is a different mechanism: "The memory tool operates client-side: Claude requests file operations, and your application runs them." Nothing on this page applies to it.

## Where it lives and what loads

- "Each project gets its own memory directory at `~/.claude/projects/<project>/memory/`." The project is the git repository, "so all worktrees and subdirectories within the same repo share one auto memory directory."
- "The directory contains a `MEMORY.md` index and one topic file per memory". Each topic file records its kind in a `type` field: user, feedback, project or reference.
- "While auto memory is on, the first 200 lines or 25KB of `MEMORY.md`, whichever comes first, load at session start."
- "Claude Code doesn't load topic files such as `user_role.md` or `feedback_testing.md` at startup. Claude reads them on demand using its standard file tools when it needs the information."
- After a compaction the docs list auto memory as "Reloaded from disk", and `/clear` keeps it.
- Claude Code stamps each memory file with the time it was written: "The timestamp shows how current the fact is, both to you and to Claude when it reads the memory back."

The index is the only part that is in the context of every session. The docs' example session counts 680 tokens for `MEMORY.md` and says its counts "are illustrative and vary with your CLAUDE.md size, MCP servers, and file lengths." No measured figure was found.

## Who receives it

| Reader | What the documentation says | Observed on Claude Code 2.1.354 |
|---|---|---|
| Main conversation | The start of `MEMORY.md` loads at session start. | The index was in context. |
| Subagent that is not a fork | The list of what such a subagent starts with names the system prompt, the task message, the `CLAUDE.md` files, the git status and preloaded skills. Auto memory is not on the list. | A general-purpose subagent quoted the first lines of the project's `MEMORY.md` from its own context, word for word. An Explore subagent had neither `MEMORY.md` nor `CLAUDE.md`. |
| Fork | "a fork sees the same system prompt, tools, model, and message history as its parent conversation". No sentence names auto memory. | Not tested. |
| Subagent whose definition has a `memory` field | "Each subagent reads and writes its own `MEMORY.md`, separate from your main session's auto memory in `~/.claude/projects/`." | Not tested. |

The observations come from one session, one run for each agent type, and each was read from the subagent's own answer. The quoted lines matched the file. The same general-purpose subagent also held the user's own messages to the main conversation, copied in as background, and none of the main conversation's replies or tool results.

Even where the index reaches a subagent, it is a list of one-line pointers, and the topic files load only when an agent opens them. A fact the work depends on therefore still belongs in the brief (an inference). The docs give the same advice for rules: "restate it in the prompt you give Claude when delegating."

## When Claude writes

- "Claude doesn't save something every session. It decides what's worth remembering based on whether the information would be useful in a future conversation."
- "Claude skips anything it can derive from the codebase, such as architecture, file paths, or debugging fixes. It also skips anything your CLAUDE.md files already say."
- It writes without asking. In the permissions table a file edit needs approval "except files such as Claude Code's own plan and auto memory files".
- A request to remember something goes to auto memory. To put it in the instruction file, name that file in the request, or "edit the file yourself via `/memory`."
- A remembered permission changes what Claude does. Since Claude Code 2.1.345 Claude acts on "a go-ahead that you asked it to remember" without asking each time. The changelog's example is a standing instruction to push after each commit.

## When it needs managing by hand

Most of the time it does not. Claude decides what to save, writes it, and is reminded by Claude Code to keep the index short. The docs give no schedule for reviewing memory. Five situations need you.

| Situation | What to do | Why |
|---|---|---|
| A fact must hold every time. | Put it in `CLAUDE.md`. For an action that must never happen, use a hook. | `MEMORY.md` is context that Claude may not follow. "To block an action regardless of what Claude decides, use a PreToolUse hook instead." |
| A fact has changed: a tool was removed, a decision was reversed. | Correct or delete the note. `/memory` has an option to open the memory folder, and "Auto memory files are plain markdown you can edit or delete at any time." | Later sessions trust the note. Anthropic: "an incorrect note can be carried into every session." |
| The index grows past its limit. | Ask Claude to rewrite it: "keep one line per entry, move detail into topic files, and merge or drop stale entries". | "everything past the limit is dropped on the next load", and the error goes to Claude, "so you may notice it only in the transcript." |
| A subagent needs the fact. | Write it in the brief. | The table above. |
| You gave a standing go-ahead and no longer want it. | Delete that note. | Claude acts on it without asking. |

Two things do not cover memory. `/doctor prompt-audit` audits instruction files, rules, skills, commands, subagents and output styles, and its documented scope does not list auto memory. And the docs do not say what happens when a note contradicts `CLAUDE.md`. For two instructions that contradict each other the memory page says only that "Claude may pick one arbitrarily."

The controls:

| Control | What it does |
|---|---|
| `/memory` | Opens the instruction files, turns auto memory on or off, and opens what Claude saved. |
| `/context` | Shows what is in the context window, "including which CLAUDE.md and auto memory files loaded." |
| `autoMemoryEnabled` | A settings key. "When `false`, Claude doesn't read from or write to the auto memory directory." It can be set for one project. |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | An environment variable. `1` turns auto memory off for the session, and `0` forces it on. |
| `autoMemoryDirectory` | A settings key that moves the store. "The value must be an absolute path or start with `~/`." |
| `CLAUDE_CODE_DISABLE_CLAUDE_MDS` | An environment variable that keeps instruction files and auto memory out of the context. `check-claude-code.py` sets it for every variant except `installed`. |

## What is measured

No published study measures Claude Code's auto memory. The one benchmark found that runs Claude Code switched it off: "built-in persistent memory is disabled in all conditions." The rows below are about memory in other agents. They show a direction and give no number for this product.

| Claim | Kind | Source |
|---|---|---|
| A model that saved everything did worse than one that saved little. In one game run each, Sonnet 3.7 "wrote 413 memory files across 225 folders and earned one badge", and Fable 5 "wrote nine files in two folders, plus a single top-level file called global.md, and earned four badges." | measured by the vendor, one run per model | Anthropic, "The components of agent memory", 6 November 2026 |
| One wrong note left in place kept sending the agent back: "In the run with the uncorrected note, Claude dropped back onto that earlier route three times." With the note corrected, it went on. | measured by the vendor, one run | same article |
| A maintained wiki beside a search tool raised a score "from 54% to 61% as that wiki grew, compared with 53% when it had access to the search tool alone." | measured by the vendor | same article |
| Storing every past run lowered an agent's success rate from 67.53 to 55.48. Storing only the runs a person had verified raised it to 70.95. | measured, agents that do not write code | Xiong et al., arXiv 2505.16067, 21 May 2025 |
| On repository tasks that needed improvement, "Resolved rises from 35.3% for NoMem to 39.6% with FullTraj and up to 42.6% with memory systems." On tasks the agent already solved, memory built from noisy history did more harm than good: "Harm exceeds Rescue under Noisy (3.7% vs. 3.2%)". | measured, preprint | Chen et al., MemDev-Bench, arXiv 2610.27524, 20 October 2026 |
| "eleven of twelve solver and system pairings fail to exceed the matched memory-off baseline." | measured, preprint | Fan et al., VibeMemBench, arXiv 2609.23570, 20 September 2026 |
| Where later tasks needed facts from earlier sessions, an agent with no memory passed 21 of 180, one with a verbatim record of events 82, and one with a curated memory 83. | measured, preprint, one author | Singh, DreamBench-SWE, arXiv 2608.20664, 21 August 2026 |
| Asked to notice that a stored memory was no longer valid, the best model tested reached 55.2% accuracy. | measured, preprint, personal-assistant tasks | Chao et al., STALE, arXiv 2605.06527, 7 May 2026 |

What follows is an inference from these rows. A short memory of checked facts helps, a long or unchecked one can hurt, and a wrong note costs more than a missing one, because later sessions act on it.

## Where this meets the rules here

- The installed file keeps facts about the machine in a personal section, each with the date it was checked (see [How the instruction file loads](How-the-instruction-file-loads)). Auto memory is separate for each repository, so a fact saved there in one project is not known in the next.
- Rule 5 says a subagent starts with "none of the project memory". The documented startup list agrees, and the observation above shows the index reaching a general-purpose subagent. The instruction that follows in the rule, to put in the brief "any rule or fact from here that the work depends on", holds in both cases.
