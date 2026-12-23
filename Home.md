What is worth doing when you work with Claude Code, in the order you meet it. The [README](https://github.com/andreistoicescu74015/AI-Prompt#readme) says how to install the rules and run the script, [The rules](The-rules) says what each rule asks for and what was measured, and [Method and limits](Method-and-limits) says how. Quotes are from the Claude Code documentation unless a source is named.

## Before you send

- Give the whole brief in the first message: the result you want, the limits and the checks. Spread over several turns, the same instruction did 39% worse on average (measured; Laban et al., arXiv 2505.06120).
- For a judgment, leave out whose idea it is and ask for the strongest objection. Told the same conflict from either side, 11 models told both sides they were not in the wrong in 48% of cases (measured; Cheng et al., arXiv 2505.13995).
- Leave out the title. An expert persona matched to the subject had no significant effect on accuracy for five of six models (measured; Basil et al., arXiv 2512.05858).
- "Pick your model and effort level at the top of a session": each model has its own cache, so a switch makes the next request read the whole history again.

## While it works

- One conversation is the default. On coding tasks, parallel subagents raised pass rates by about 1 to 5 points at up to 3.8 times the cost (measured, preprint; Lyu et al., arXiv 2611.33893). Two agents editing the same code passed 16% of cases against 62% for one agent (measured, preprint; Mediratta et al., arXiv 2611.00314).
- Use subagents for work that is independent and mostly reading. A fresh subagent gets none of the main conversation's replies, so the brief carries the goal, the limits, the checks and one more line: "Mark anything you couldn't confirm, and say where you looked" (advice; Anthropic's post on Opus 5.5).
- Clear between unrelated tasks: "a one-line question in a session that has been open all day still draws usage for the whole conversation."

## When it comes back

- Check a subagent's finding before you rely on it, and read a web page that matters as downloaded text: "By default, the `web-fetch` subagent runs on the model that the `haiku` model alias points to."
- A fresh reviewer finds more than a second look in the same session: F1 of 28.6% against 21.7% (measured, preprint, one author; Song, arXiv 2603.12123). A second round of review added 62% more false positives (measured, preprint; Song, arXiv 2603.16244).
- Give the reviewer the criteria and the work, and keep your conclusion to yourself. One false note attributed to an authority overturned up to 40% of a judge's correct verdicts (measured, preprint; Brown et al., arXiv 2611.05662).
- Start reviews yourself. An instruction not to launch reviewer subagents unasked "cut session cost by about a third, with no change in quality" (measured by the vendor; Sonnet 5.5 prompting guide).
- When two corrections have failed, start again: "after two failed corrections run `/clear` and write a better prompt instead of a third" (advice).

## Keeping the setup healthy

- Keep the instruction file short, and keep a line only while it changes what the model does: "target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence" (advice).
- A rule that must hold every time belongs in a setting or a hook: "Claude treats CLAUDE.md files as context, not enforced configuration".
- After an edit, run `/clear` or restart. `/context` shows which files loaded, and `/doctor prompt-audit ~/.claude/CLAUDE.md` audits the file.
- Correct or delete a memory note when a fact changes, because "an incorrect note can be carried into every session" (advice; Anthropic, "The components of agent memory"). `/memory` opens the notes.
