What is worth doing when you work with Claude Code, each with the evidence behind it. A claim is marked measured when someone published a number, and advice when a vendor or an author recommends it without one. Quotes are from the Claude Code documentation unless a source is named. The sources were read on 21 December 2026 with Claude Code 2.1.354, and what depends on the version can change.

## The request

- Give the whole brief in the first message: the objective as a result, the limits that change it, and the checks you will use. When the same instruction arrived spread over several turns, performance fell by 39% on average (measured; Laban et al., arXiv 2505.06120).
- For a large task, ask for the gaps and a short specification first, then build in a fresh session from the written specification, "so the build begins with a clean context and a written definition of done" (advice).
- When two corrections have failed, start again: "after two failed corrections run `/clear` and write a better prompt instead of a third" (advice).
- When you want a judgment, leave out whose idea it is and ask for the strongest objection. Told the same conflict from either side, 11 models told both sides they were not in the wrong in 48% of cases (measured; Cheng et al., arXiv 2505.13995).
- Leave out the title. An expert persona matched to the subject had no significant effect on accuracy for five of six models (measured; Basil et al., arXiv 2512.05858).

## The instruction file

- Keep it short: "target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence" (advice). The reason given: "every line in it takes a little of Claude's attention on every task, whether it's relevant or not."
- It is advice to the model: "Claude treats CLAUDE.md files as context, not enforced configuration". A rule that must hold every time belongs in a setting or a hook.
- A line stays only while it changes what the model does. [Measurements](Measurements) shows how the rules here were checked.
- After an edit, run `/clear` or restart. `/context` shows which files loaded, and `/doctor prompt-audit ~/.claude/CLAUDE.md` audits the file.
- Facts about your machine go in a personal section of the global file, each with the date it was checked. The setup prompt leaves that section alone.

## Memory

- Auto memory is a set of notes that Claude writes itself. The index loads in every session of the same repository: "the first 200 lines or 25KB of `MEMORY.md`, whichever comes first". The notes themselves load when Claude opens them.
- A note is weaker than a rule. Since Claude Code 2.1.348 `MEMORY.md` "is no longer presented to Claude as instructions it must follow exactly; put strict rules in `CLAUDE.md`".
- It mostly runs itself. Step in when a fact changes, because "an incorrect note can be carried into every session" (advice; Anthropic, "The components of agent memory"). `/memory` opens the notes, and they are plain files you can edit or delete.
- More memory is not better. An agent that stored every past run fell from a success rate of 67.53 to 55.48, and one that stored only verified runs rose to 70.95 (measured, agents that do not write code; Xiong et al., arXiv 2505.16067).

## Subagents

- One conversation is the default. On coding tasks, parallel subagents raised pass rates by about 1 to 5 points at up to 3.8 times the cost (measured, preprint; Lyu et al., arXiv 2611.33893). Two agents editing the same code passed 16% of cases against 62% for one agent (measured, preprint; Mediratta et al., arXiv 2611.00314).
- Use them for work that is independent, mostly reading, and larger than one context.
- The brief carries everything the main conversation worked out: the goal, what is out of scope, the checks, and the form of the reply. One line is worth copying into it: "Mark anything you couldn't confirm, and say where you looked" (advice; Anthropic's post on Opus 5.5).
- Check a finding before you rely on it: "When a subagent reports back, check its evidence before you accept it" (advice; same post).
- A subagent does not get the main conversation's replies or tool results. The built-in Explore, Plan and `web-fetch` agents also skip `CLAUDE.md`. In one session on Claude Code 2.1.354 a general-purpose subagent held the memory index and the user's own messages (observed, one run).
- Read a web page that matters as downloaded text: "By default, the `web-fetch` subagent runs on the model that the `haiku` model alias points to."

## Review

- A fresh reviewer finds more than a second look in the same session: F1 of 28.6% against 21.7% (measured, preprint, one author; Song, arXiv 2603.12123). A second round of review added 62% more false positives (measured, preprint; Song, arXiv 2603.16244).
- Give the reviewer the criteria and the work, and keep your conclusion to yourself. One false note attributed to an authority overturned up to 40% of a judge's correct verdicts (measured, preprint; Brown et al., arXiv 2611.05662).
- Start reviews yourself. An instruction not to launch reviewer subagents unasked "cut session cost by about a third, with no change in quality" (measured by the vendor; Sonnet 5.5 prompting guide).

## Cost

- Every request carries the whole conversation: "a one-line question in a session that has been open all day still draws usage for the whole conversation." Clear between unrelated tasks, and split a long job into sessions.
- "Pick your model and effort level at the top of a session". Each model has its own cache, so a switch makes the next request read the whole history again.
- Most of the gain from effort comes early: "You get most of the capability gain when using `high` effort" (advice; Fable 5.2 prompting guide). On a subset of SWE-bench Pro, Opus 5.5 solved 92.8% of tasks at `medium` for 0.21 USD per task, 95.3% at `high` for 0.29 USD and 96.7% at `xhigh` for 0.74 USD (measured by the vendor; Anthropic, "Optimizing for cost and intelligence").
