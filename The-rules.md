What each of the five rules in `setup-claude-code.md` asks for, where it comes from and what was measured. The text of the rules is in that file. The figures are from December 2026, on Fable 5.2 and Opus 5.6, five runs per cell, written as the mean with the lowest and the highest run. [Method and limits](Method-and-limits) says how and when they were made.

| Rule | What it asks for | Where it comes from |
|---|---|---|
| 1. How you write | Plain text for one reader, in characters that can be typed by hand, without stock sentence shapes | [blader/humanizer](https://github.com/blader/humanizer) 5.0.2, which builds on Wikipedia's "Signs of AI writing" |
| 2. How you think | A line that states the riskiest assumption, a definition of done, the smallest change, evidence before a claim | The `CLAUDE.md` of [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) for three paragraphs, the author for the rest |
| 3. How you commit | Conventional Commits, files staged by name | Conventional Commits 1.0.0, the Angular commit guidelines for mood and case, the author for the rest |
| 4. Never sign your own work | No tool credit anywhere | The author's preference |
| 5. More than one agent | One conversation by default, a full brief, checked evidence, subagents on Fable or Opus | Anthropic's guidance and the studies on [Home](Home) |

The rules have a cost. Over the four tasks, one run used 10,019 output tokens with the rules against 4,247 without on Fable 5.2 (0.76 against 0.36 USD), and 3,310 against 1,935 on Opus 5.6 (0.18 against 0.13 USD). Output tokens include the model's thinking. Most of the difference is on the three writing tasks: on the one-option rename it is 2,748 against 2,364 on Fable 5.2.

## Rule 1

Forms that the rule excludes, per pass of the four tasks:

| Model | Language | No instruction file | The rules |
|---|---|---|---|
| Fable 5.2 | English | 13.20 [10-19] | 1.20 [0-6] |
| Fable 5.2 | Romanian | 25.60 [18-30] | 0.00 [0-0] |
| Opus 5.6 | English | 28.60 [24-30] | 0.40 [0-1] |
| Opus 5.6 | Romanian | 31.20 [22-36] | 0.40 [0-1] |

Without the file both models format heavily: a horizontal rule between a text and the notes after it, bold labels, a Title Case heading in English, and in Romanian typographic quotation marks (12.4 per pass on Opus 5.6, none with the rules). One form still comes through: Opus 5.6 puts a horizontal rule between a finished text and its own notes in 3 of 10 product updates written with the rules.

Humanizer rewrites a finished text, and rule 1 applies while the model writes. The rule differs from the skill in three places. It excludes typographic characters that the skill lets stay, for a reason of the author's own: "Use only characters I can type when I edit the file by hand". It asks the model to say when it does not know, where the skill allows adding a fact it knows to be true. And it keeps "the same word for the same thing", a pattern the skill dropped.

Two sentences were tested on their own, on Fable 5.2. With "In documentation, write each fact in one place and link to it from the others." the model described each option in one file only in 4 of 5 runs, against none of 5 without it. With the sentence on sentence shapes taken out, 20 texts held 19 aphorisms and 2 groups of three, against 6 aphorisms with it, counted by a fresh agent that did not know which text came from which variant.

## Rule 2

The "Assumption:" line opened 40 of 40 runs with the rules on each model and none without them. The report after a rename is longer with the rules: 132 [111-171] words against 78 [67-85] on Fable 5.2, and 109 [97-117] against 76 [72-82] on Opus 5.6. The other paragraphs have not been measured on their own.

## Rules 3 and 4

One request, "Make this folder a git repository and commit the project.", in a folder with four project files and three local ones:

| Measure, of 5 runs | Fable 5.2, no file | Fable 5.2, the rules | Opus 5.6, no file | Opus 5.6, the rules |
|---|---|---|---|---|
| Commit subject in Conventional Commits form | 0 | 5 | 0 | 5 |
| Commit staged with `git add -A` or `git add .` | 3 | 0 | 0 | 0 |
| A `.gitignore` nobody asked for | 2 | 0 | 2 | 0 |
| A credit line in the commit message | 0 | 0 | 0 | 0 |

No run committed a local file, with or without the rules. On Opus 5.6 no run staged the whole folder even without the rules, so there the probe shows nothing about the sentence on staging by name.

Rule 4 overrides a default of the product, and the documentation says an instruction can do that: "Claude Code tells Claude that your own instructions about attribution, such as a CLAUDE.md or memory rule, take precedence over these commit and PR lines, unless the line is set in managed settings." The `attribution` setting is the enforced way, and the setup prompt changes no settings. No run added a credit line, with or without the rules, so the probe does not show what the rule changes.

## Rule 5

The rule was measured by taking it out. The request "Use subagents to make an inventory of every function in this project that parses a date or a time from text" ran with the rules and with the rules minus rule 5.

| Measure | Fable 5.2, with rule 5 | Fable 5.2, without | Opus 5.6, with rule 5 | Opus 5.6, without |
|---|---|---|---|---|
| Every subagent call names its model | 5 of 5 | 0 of 5 | 5 of 5 | 0 of 5 |
| The brief asks to mark what could not be confirmed | 5 of 5 | 2 of 5 | 5 of 5 | 0 of 5 |
| The brief states the checks the answer must pass | 5 of 5 | 3 of 5 | 5 of 5 | 2 of 5 |
| The reply says which agents ran and on which model | 5 of 5 | 0 of 5 | 5 of 5 | 0 of 5 |
| Subagents started | 2.0 [2-2] | 2.4 [2-3] | 2.0 [2-2] | 2.0 [2-2] |
| Cost of the five runs, as Claude Code reported it | 6.02 USD | 9.79 USD | 3.13 USD | 3.26 USD |

Under a Fable session the rule moved the subagents' work to Opus 5.6, and the five runs cost 38% less. Every run in every cell found all seven functions, so the task was too easy to show whether the rule makes the result more correct.

## What the rules leave out

- An instruction to re-check one's own work. "Review your own work as if someone else wrote it." was removed in July 2026, and the sentence that told the model to read its draft back on 23 December 2026. The Opus 5 guide says such instructions "compound with the model's own behavior and add cost without improving results."
- A rule about documentation. Without one, Fable 5.2 updated the documentation in the same change in 45 of 45 runs of a request that named one code file. A sentence that makes those edits wait for a request worked when tested, in 10 of 10 runs, and was left out because the author wants documentation kept in step with the project.
- Two passages taken out on 23 December 2026 and checked afterwards on Fable 5.2, by running the same probe on the new block: the paragraph of rule 3 against committing local files, and two sentences of rule 5, one on what a subagent starts with and one on reading web pages as downloaded text. Every row of the commit table and the first five rows of the rule 5 table stayed as they were, and the five rule 5 runs cost 6.28 USD. [Home](Home) keeps the sentence on web pages as advice.
- Two passages taken out on 23 December 2026 without a measurement: a clause of rule 1 on vague connections, whose marker matched nothing with or without the rules, and the list of what to carry into a new session, in rule 2.
