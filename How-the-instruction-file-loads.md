`~/.claude/CLAUDE.md` is a text file of instructions. Claude Code reads it when a session starts and places it in the context window before your first message. A project can have its own `CLAUDE.md` as well. Claude Code joins all of them together, and the file closest to the folder you started in is read last.

## Who receives it

| Reader | Gets `CLAUDE.md` | Gets the project memory |
|---|---|---|
| Main conversation | yes | yes, the first 200 lines or 25 KB of `MEMORY.md` |
| General-purpose subagent | yes | not on the documented list; observed once with the index in its context |
| Explore, Plan and `web-fetch` subagents | no | not on the documented list; an Explore subagent was observed once without it |
| Fork | yes, it copies the parent conversation | not stated |

The sub-agents page says "Explore and Plan start without your CLAUDE.md files and the git status snapshot to keep research fast and inexpensive", and of the `CLAUDE.md` files that "The built-in Explore, Plan, and `web-fetch` agents skip this." A subagent whose definition sets `omitClaudeMd` skips them as well. The same page lists what a subagent starts with, and auto memory is not on the list. [Auto memory](Auto-memory) gives that list and the observation that differs from it.

Two things follow. A fact that lives only in the project memory should be written into the task: the docs do not promise that it reaches a subagent, and the index holds one line per note. A rule in `CLAUDE.md` reaches general-purpose subagents, and they read "I" and "me" in that file as if the agent that called them were the user. The documentation gives one way to reach Explore and Plan: "restate it in the prompt you give Claude when delegating."

## How strictly it is followed

The file is advice to the model. The memory page says "Claude treats CLAUDE.md files as context, not enforced configuration", and "there's no guarantee of strict compliance, especially for vague or conflicting instructions." When two instructions contradict each other, "Claude may pick one arbitrarily." The same page says where the text goes: "CLAUDE.md content is delivered as a user message after the system prompt, not as part of the system prompt itself."

A rule that must hold every time belongs in a mechanism Claude Code enforces, such as a permission rule in the settings file.

## How long it should be

| Claim | Kind | Source |
|---|---|---|
| "target under 200 lines per CLAUDE.md file. Longer files consume more context and reduce adherence." | advice | Claude Code docs, memory page |
| "every line in it takes a little of Claude's attention on every task, whether it's relevant or not." | advice | Claude Code docs, best practices |
| With 500 keyword instructions in one prompt, the best of 20 models followed 68% of them, and models favoured the instructions that came first. | measured | Jaroslawicz et al., "How Many Instructions Can LLMs Follow at Once?", arXiv 2507.11538, 15 July 2025 |
| Repository context files did not generally raise the task success of coding agents and raised cost by over 20% on average. The agents did follow the instructions in the files. | measured | Gloaguen et al., "Evaluating AGENTS.md", arXiv 2602.11988, 12 February 2026 |

The two studies measure different things from a personal rules file. The first counts simple keyword instructions in a report-writing task. The second tests files that describe a repository. Both point the same way as the advice: each added line has a cost, so a line stays only if it changes what the model does.

## How to word a rule

All of this is advice from Anthropic's guides.

- State the scope and the reason. The Fable 5.2 guide says the model "treats an instruction that contains 'never' as absolute", and recommends to "rewrite absolute rules with their scope and reason."
- Do not add emphasis. The best practices page says "piling on emphasis mostly makes Claude over-apply the rule."
- Show what you want. The Opus 5 guide says "Positive examples of the communication style you want tend to be more effective than instructions about what not to do."
- Avoid hard numeric limits on style. The Fable 5.2 guide says a limit such as "one instruction per sentence, in 20 words or fewer" can make the prose choppy.
- Delete a caution when its reason no longer holds.

## How the setup prompt installs the rules

`setup-claude-code.md` is a prompt in two steps, given to Claude Code once.

- Step 1 writes the rules into `~/.claude/CLAUDE.md`. If the file does not exist, the prompt creates it from its block. If it exists, the prompt replaces, section by section, whatever covers the same ground as one of the five rules: "Do not keep both, and do not blend the two into a hybrid." Everything else stays: "Content unrelated to these five rules stays exactly as it is."
- The step ends with a check: the file has one top-level heading and each of the five sections once, and the sections that match the rules are compared with the block, because "if they came out noticeably longer, you merged where you should have replaced".
- Step 2 has the model state that no commit or pull request will carry a credit line, adopt the rules in the session that is already open, and report which sections it replaced, which it added and what it left alone.

The prompt changes no settings and installs no skills.

## A personal section

`setup-claude-code.md` installs rules that suit anyone. Facts about one person and one machine go in a section of their own below the rules, kept only in the installed file: the language for chat and for files, which decisions the model takes alone, what may leave the machine, and the pitfalls of the tools installed. The setup prompt leaves such a section untouched when it runs again.

The table above is the reason to keep these facts in the global file. The project memory is separate for each project and reaches no subagent, so a fact saved there has to be learned again elsewhere.

Give each machine fact the date it was checked. A fact about installed tools stops being true after one install.

## When an edit takes effect

Claude Code reads the file at session start and keeps it in memory. After you edit it, run `/clear` or `/compact`, or restart, to load the new version.

## How to see what loaded

`/context` lists what is in the context window, including which `CLAUDE.md` and memory files loaded. `/memory` opens those files.

## How to audit the file

Claude Code has an audit for instruction files. `/doctor prompt-audit` looks for "instructions written for older models, references to files or commands that don't exist, and files that contradict each other" (memory page; Claude Code 2.1.283 or later). It reports findings with proposed edits and changes nothing until you ask. To audit the global file, name it: `/doctor prompt-audit ~/.claude/CLAUDE.md`.

The audit follows a guide that ships with Claude Code, `prompt-audit.md` in the `claude-api` skill. All of this is advice from that guide.

- Its question for each line is "could the model already know this?"
- It keeps what only the author knows: conventions, the quality bar, the reasons behind constraints. It also keeps a prohibition when the failure it prevents still happens on the model in use.
- It treats as leftovers from older models: emphasis in capitals, "think step by step", "double-check your work" with no named check, and lists of banned phrases.
- It does not accept the model's own opinion as proof: "Asking the model whether it needs an instruction is not a measurement." It asks for one change measured at a time, on real tasks, and for a new audit at every model release.

The audit ran on the installed file on 21 December 2026, with Claude Code 2.1.353 on Fable 5.2. Its signals for emphasis in capitals, reasoning scaffolds, numeric limits, retired model names and standing delegation matched nothing, and rules 3, 4 and 5 had no findings. One finding came with a proposed edit: the list of sentence shapes in rule 1, which the audit reads as prohibitions against failures the models no longer show. The list stays, because the installed text is the text that was measured (see [Where rule 1 comes from](Where-rule-1-comes-from)).

The best practices page gives a shorter test for a line you are about to add: "Could it find this by reading the code?" and "Would it actually go and look?" "If both are yes, leave it out." Under "What you can stop doing" the same page lists habits that current models no longer need: adding IMPORTANT or capitals, writing "think hard" or "be thorough", telling the model to keep going, and describing the architecture in the file.

## How to measure a rule

`check-claude-code.py` runs a set of tasks several times per variant of the instruction file and counts markers of rule 1 in each text. A variant that scores the same as no file changes nothing: the default behaviour already covers the rule, or the rule never fires. `--expect` checks a rule that requires a literal string, such as the "Assumption:" line of rule 2.

[Measuring the rules](Measuring-the-rules) has the method, the 29 markers with the precision of each, and the results of 21 December 2026 on `claude-fable-5-2` and `claude-opus-5-5`, in English and in Romanian. One of its results concerns the file as a whole: with the rules, a report after a one-option rename is 54 to 80 words longer on both models, because rule 2 asks for an assumption line, the steps and the checks.

The script cannot measure rules about behaviour, such as how a subagent is briefed.
