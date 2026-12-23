What is worth doing when you work with Claude Code, in the order you meet it. The [README](https://github.com/andreistoicescu74015/AI-Prompt#readme) says how to install the rules, and [The rules](The-rules) says what each rule asks for and how you can tell that it works. Quotes are from the Claude Code documentation unless a source is named.

## Before you send

- Give the whole brief in the first message: the result you want, the limits and the checks. An instruction spread over several turns did worse (Laban et al., [arXiv 2505.06120](https://arxiv.org/abs/2505.06120)).
- For a judgment, leave out whose idea it is and ask for the strongest objection. Models told both sides of the same conflict that they were not in the wrong in about half of the cases (Cheng et al., [arXiv 2505.13995](https://arxiv.org/abs/2505.13995)).
- Leave out the title: an expert persona did not make most models more accurate (Basil et al., [arXiv 2512.05858](https://arxiv.org/abs/2512.05858)).
- "Pick your model and effort level at the top of a session": each model has its own cache, so a switch makes the next request read the whole history again.

## While it works

- One conversation is the default. Parallel subagents raised pass rates a little, at up to several times the cost (Lyu et al., [arXiv 2611.33893](https://arxiv.org/abs/2611.33893)), and two agents editing the same code passed far fewer cases than one (Mediratta et al., [arXiv 2611.00314](https://arxiv.org/abs/2611.00314)).
- Use subagents for work that is independent and mostly reading. A subagent gets none of the conversation, so the brief carries the goal, the limits, the checks and one more line: "Mark anything you couldn't confirm, and say where you looked" (Addy Osmani, claude.dev blog).
- Clear between unrelated tasks: "a one-line question in a session that has been open all day still draws usage for the whole conversation."

## When it comes back

- Check a subagent's finding before you rely on it, and read a web page that matters as downloaded text: "By default, the `web-fetch` subagent runs on the model that the `haiku` model alias points to."
- Ask a fresh agent for a review, and ask once. It finds more than a second look in the same session (Song, [arXiv 2603.12123](https://arxiv.org/abs/2603.12123)), and a second round adds false positives (Song, [arXiv 2603.16244](https://arxiv.org/abs/2603.16244)).
- Give the reviewer the criteria and the work, and keep your conclusion to yourself. One false note attributed to an authority overturned many of a judge's correct verdicts (Brown et al., [arXiv 2611.05662](https://arxiv.org/abs/2611.05662)).
- Start reviews yourself. An instruction not to launch reviewer subagents unasked "cut session cost by about a third, with no change in quality" (Sonnet 5.5 prompting guide).
- When two corrections have failed, start again: "after two failed corrections run `/clear` and write a better prompt instead of a third".

## Keeping the setup healthy

- Keep the instruction file short, and keep a line only while it changes what the model does: "target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence".
- A rule that must hold every time belongs in a setting or a hook: "Claude treats CLAUDE.md files as context, not enforced configuration".
- After an edit, run `/clear` or restart. `/context` shows which files loaded, and `/doctor prompt-audit ~/.claude/CLAUDE.md` audits the file.
- Correct or delete a memory note when a fact changes, because "an incorrect note can be carried into every session" (Anthropic, "The components of agent memory"). `/memory` opens the notes.
