A subagent is a second copy of the model that the main conversation starts for one task. It works in its own context window and sends back a report. This page covers when to use more than one agent, the ways Claude Code offers to do it, and how to split the work and check what comes back. Review by a second agent has [its own page](Review-by-a-second-agent).

## One conversation or several

One conversation is the default. The Claude Code docs keep work in the main conversation when "The task needs frequent back-and-forth or iterative refinement", when "Multiple phases share significant context, such as planning, implementation, and testing", when the change is quick, or when "Latency matters". They hand it to a subagent when "The work is self-contained and can return a summary". Anthropic's post "Which Claude model should you build with?" (9 November 2026) gives the short form for multi-agent work: "Skip it for one chain of dependent steps or for work that fits in one context window."

The measurements point the same way.

| Claim | Kind | Source |
|---|---|---|
| On coding tasks, parallel subagents raised hidden-test pass rates by about 1 to 5 points at up to 3.8 times the cost of a single agent, and did not lead at equal cost. With Opus 5.5 the gain was 4.7 points at 3.1 times the cost on one of the two benchmarks, and on the other the multi-agent setup "does not end higher". With GPT-5.6 Sol, two runs of the same setup on a task differed by about 7 points on average. | measured, preprint | Lyu et al., arXiv 2611.33893, 25 November 2026 |
| Switching subagent concurrency on in three coding agents changed task success by between -11.9 and +2.3 points and multiplied token use by 1.41 to 3.31. For Claude Code the pass rate fell by 24.0 points on SWE-bench Verified and rose by 14.3 on a long-horizon benchmark. Runtime rose in 14 of 15 combinations. | measured, preprint | Li et al., arXiv 2610.10263, 7 October 2026 |
| On pairs of coding tasks that contradict each other, two Opus 4.8 agents working in parallel passed both in 16% of cases, against 62% for the single-agent baseline. One sequential hand-off brought it to 54%. | measured, preprint | Mediratta et al., arXiv 2611.00314, 30 October 2026 |
| On multi-hop reasoning at equal thinking budget, single agents "consistently match or outperform" multi-agent systems. | measured, preprint | Tran and Kiela, arXiv 2604.02460, 2 April 2026 |
| "The primary benefit of parallelization is thoroughness, not speed." | advice | Anthropic, "Building multi-agent systems: when and how to use them", 23 January 2026 |

Several agents pay when the pieces are independent and the material is larger than one context: research across many sources, an inventory across many files, a long task that splits cleanly. The docs' own signal is a side task that "would flood your main conversation with search results, logs, or file contents you won't reference again".

## The ways to run more than one agent

| Option | What it is | Use it when | Limits |
|---|---|---|---|
| Subagent | A fresh context for one task. It starts in the background and returns only its final report. | The work is self-contained and its output is long. | 64 at a time by default, or 32 on a machine with 4 GB of memory or less (Claude Code 2.1.349 or later; earlier versions could allow as few as 20). Three layers deep. It cannot ask you a question. |
| Fork, `/subtask` | A subagent that inherits the whole conversation. | "any other subagent would need too much background to be useful" | Same model as the session, and "A fork can't spawn further forks." It has seen the reasoning, so it does not give the fresh read a reviewer needs (an inference from the docs). |
| Continuing a subagent | Ask Claude to resume one that finished. "Resumed subagents retain their full conversation history". | A follow-up to work a subagent already did. | The Explore and Plan agents "can finish without giving Claude an ID to resume them with." |
| Subagent in a worktree | A subagent that edits a separate copy of the repository. Ask Claude to "use worktrees for your agents". | Agents must edit in parallel. | You still merge the result and test it. |
| Second session | Another terminal, or `claude -w <name>` for one in its own worktree. | An independent review, or an unrelated task. | Nothing returns on its own: you paste the findings into the first session, or ask the second one to send them with cross-session messaging. |
| Dynamic workflow | A script that runs many subagents. It starts when you ask for one or run a saved or bundled workflow command. With `/effort ultracode`, Claude plans a workflow "for every substantive task in the session". | "A job outgrows a handful of subagents, or you want findings verified against each other" | No input from you while it runs. Up to 16 agents at a time by default, fewer on a machine with few CPUs, and 1,000 per run. |
| Agent teams | Sessions that message each other under a lead. | Workers must discuss and coordinate. | "Agent teams are experimental and disabled by default", and turning them on needs an environment variable. About 7 times the tokens of a standard session in plan mode. |

All quotes in the table are from the Claude Code docs.

## How to split the work

- Split along context, and keep a change with its tests. Anthropic's January 2026 article: "Work should only be split when context can be truly isolated". In one of its experiments, agents split by role (planner, implementer, tester, reviewer) "spent more tokens on coordination than on actual work" (observed).
- Keep writing to one agent where you can. The third row of the first table is the measured cost of two writers. Separate files do not settle it: in one study of agent pull requests, 47.3% of conflicts happened although the agents had written disjoint sets of files (measured, preprint; Subramanian et al., arXiv 2610.04779). After parallel edits, run the tests on the merged result.
- Start few. The Opus 5 guide: "If one subagent can complete the task, use one rather than several". Anthropic's research system used one agent for a simple lookup, "2-4 subagents with 10-15 calls each" for a comparison, and more than ten only for complex research (2025, Claude 4 models). Its signal for delegating at all, from an April 2026 article, is a task that needs "exploring ten or more files, or involves three or more independent pieces of work" (advice).
- Give each agent its own slice. Without clear task descriptions, Anthropic saw that "agents duplicate work, leave gaps" (observed).

## The brief

A subagent "doesn't see your conversation history, the skills you've already invoked, or the files Claude has already read." It gets `CLAUDE.md`, except the built-in Explore, Plan and `web-fetch` agents. Auto memory is not on the documented list of what it starts with. In one session on Claude Code 2.1.354 a general-purpose subagent held the memory index and the user's own messages to the main conversation, and none of the main conversation's replies or tool results (observed, one run; see [Auto memory](Auto-memory)). The brief is the place for everything the main conversation worked out.

Anthropic's list of what a brief needs: "Each subagent needs an objective, an output format, guidance on the tools and sources to use, and clear task boundaries." The parts of a [request](Writing-a-request) apply as well, above all the checks the answer must pass and what to do when information is missing. Anthropic's post on Opus 5.5 adds one line worth copying into a brief: "Mark anything you couldn't confirm, and say where you looked".

No study outside Anthropic was found that tests how detailed a brief should be.

## What comes back

"The parent doesn't see the subagent's intermediate tool calls or outputs, only that final result." A report is a summary, and an Anthropic article of October 2026 calls it "a lossy summary". Three habits follow.

1. Check the evidence before using a finding the result depends on. Anthropic's post on Opus 5.5: "When a subagent reports back, check its evidence before you accept it." In a taxonomy built on more than 1,600 traces from multi-agent systems, verification that was missing, incomplete or wrong was one of the three groups of failures (measured; Cemri et al., arXiv 2503.13657).
2. Ask for a short report, and for long output written to a file with the path in the report. The docs: "Ask for short summaries back, so twenty results don't fill your context anyway." Anthropic's research system had subagents "pass lightweight references back to the coordinator" (observed, 2025).
3. Read a web page that matters as text. When you are signed in with a claude.ai account (Claude Code 2.1.287 or later), a separate subagent reads web pages, and "By default, the `web-fetch` subagent runs on the model that the `haiku` model alias points to." Asking Claude to download the page with `curl` puts the text itself in front of the main model.

## Model and effort

Each call that starts a subagent can name a model alias (`fable`, `opus`, `sonnet`, `haiku`) and, for a subagent that is not a fork, an effort level. With neither named, a general-purpose subagent runs on the session's model. Under a Fable session the Explore agent runs on Opus when you connect with a Claude subscription, a Console account or an LLM gateway, and stays on Fable on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, Claude Platform on AWS or a Claude apps gateway. In one session on Fable 5.2 with `xhigh` saved for Opus 5.5 in the settings file, six Opus subagents all ran at `xhigh` (observed, Claude Code 2.1.333).

| Claim | Kind | Source |
|---|---|---|
| On a defect search over about 22 million tokens of source code, "an Opus 5.5 lead over Sonnet 5.5 workers, up to 25 at a time, cost about a third less than Opus 5.5 alone at its default effort. It scored about the same." | measured by the vendor, one benchmark | Anthropic, "Which Claude model should you build with?", 9 November 2026 |
| "Keep code edits and judgment calls on the main model". | advice | same article |
| Above `high`, the gain from more effort is small on coding and uneven elsewhere. The quotes are on the [Cost](Cost) page. | vendor test, no figures | Fable 5.2 prompting guide |
| Lower effort levels tend to make fewer tool calls, and "The model is more likely to stop early at lower effort levels." | vendor description | Anthropic effort page; Fable 5.2 prompting guide |

The first row is the one published measurement of cheaper workers found for this page. It covers bulk search through material far larger than one context, and it compares against one model at default effort, with no comparison against Opus workers. [Rule 5](Where-rule-5-comes-from) keeps subagents on Fable or Opus at their saved effort level. Anthropic's advice for changing that is to "Run an effort sweep on your own evals".

## What it costs

| Claim | Kind | Source |
|---|---|---|
| "multi-agent implementations typically use 3-10x more tokens than single-agent approaches for equivalent tasks." | measured by the vendor | Anthropic, January 2026 article |
| In Anthropic's research system, agents used about 4 times the tokens of a chat interaction, and multi-agent systems about 15 times. | measured by the vendor | Anthropic, "How we built our multi-agent research system", 13 June 2025 |
| One research run in Claude Code: three subagents on Opus 5.5 at `xhigh`, each reading dozens of pages, used 249,000 to 392,000 tokens each. | measured, one run | the author's own session, 1 December 2026 |

The first table on this page carries the other half: what the extra tokens bought in each study.

## Workflows

A dynamic workflow is "a JavaScript script that orchestrates many subagents at once." Claude writes the script, and a runtime runs it in the background.

- The size guideline is advice to the model: `small` is fewer than 5 agents, `medium` fewer than 10, `large` fewer than 50.
- Claude Code shows a warning when a run schedules more than 25 agents or its projected total passes 1.5 million tokens. The warning does not stop the run.
- Anthropic's June 2026 post on workflows: "most traditional coding tasks do not need a panel of 5 reviewers."
