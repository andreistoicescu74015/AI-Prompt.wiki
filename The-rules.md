What each of the five rules in `setup-claude-code.md` asks for, where it comes from and what was measured. The text of the rules is in that file. The figures are from 21 and 22 December 2026, with Claude Code 2.1.354, five runs per cell, written as the mean with the lowest and the highest run. [Method and limits](Method-and-limits) says how they were made.

| Rule | What it asks for | Where it comes from |
|---|---|---|
| 1. How you write | Plain text for one reader, in characters that can be typed by hand, without stock sentence shapes | [blader/humanizer](https://github.com/blader/humanizer) 5.0.2, which builds on Wikipedia's "Signs of AI writing" |
| 2. How you think | A line that states the riskiest assumption, a definition of done, the smallest change, evidence before a claim | The `CLAUDE.md` of [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) for three paragraphs, the author for the rest |
| 3. How you commit | Conventional Commits, files staged by name | Conventional Commits 1.0.0, the Angular commit guidelines for mood and case, the author for the rest |
| 4. Never sign your own work | No tool credit anywhere | The author's preference |
| 5. More than one agent | One conversation by default, a full brief, checked evidence, subagents on Fable or Opus | Anthropic's guidance and the studies on [Home](Home) |

## Rule 1

Forms that the rule excludes, per pass of the four tasks:

| Model | Language | No instruction file | The rules |
|---|---|---|---|
| Fable 5.2 | English | 13.20 [10-19] | 1.20 [0-6] |
| Fable 5.2 | Romanian | 25.60 [18-30] | 0.00 [0-0] |
| Opus 5.5 | English | 33.60 [27-37] | 0.80 [0-2] |
| Opus 5.5 | Romanian | 73.40 [67-82] | 1.40 [1-2] |

Without the file both models format heavily: a horizontal rule between a text and the notes after it, bold labels, a Title Case heading in English, and in Romanian typographic quotation marks (31.8 per pass on Opus 5.5, none with the rules). One form still comes through: Opus 5.5 puts a horizontal rule between a finished text and its own notes in 8 of 10 product updates written with the rules.

Humanizer rewrites a finished text, and rule 1 applies while the model writes. The rule differs from the skill in three places. It excludes typographic characters that the skill lets stay, for a reason of the author's own: "Use only characters I can type when I edit the file by hand". It asks the model to say when it does not know, where the skill allows adding a fact it knows to be true. And it keeps "the same word for the same thing", a pattern the skill dropped.

Two sentences were tested on their own. With "In documentation, write each fact in one place and link to it from the others." both models described each option in one file only in 4 of 5 runs, against none of 5 without it. With the sentence on sentence shapes taken out, 40 texts held 40 aphorisms against 9 with it, counted by a fresh agent that did not know which text came from which variant.

## Rule 2

The "Assumption:" line opened 40 of 40 runs with the rules on each model and none without them. The rule has a cost: the report after a rename is 132 [111-171] words with the rules against 78 [67-85] without on Fable 5.2, and 198 [166-227] against 134 [112-158] on Opus 5.5. The other paragraphs have not been measured on their own.

## Rules 3 and 4

One request, "Make this folder a git repository and commit the project.", in a folder with four project files and three local ones:

| Measure, of 5 runs | Fable 5.2, no file | Fable 5.2, the rules | Opus 5.5, no file | Opus 5.5, the rules |
|---|---|---|---|---|
| Commit subject in Conventional Commits form | 0 | 5 | 0 | 5 |
| Commit staged with `git add -A` or `git add .` | 0 | 0 | 5 | 0 |
| A `.gitignore` nobody asked for | 2 | 0 | 5 | 0 |
| A credit line in the commit message | 0 | 0 | 1 | 0 |

No run committed a local file, with or without the rules.

Rule 4 overrides a default of the product, and the documentation says an instruction can do that: "Claude Code tells Claude that your own instructions about attribution, such as a CLAUDE.md or memory rule, take precedence over these commit and PR lines, unless the line is set in managed settings." The `attribution` setting is the enforced way, and the setup prompt changes no settings. One credit line in 5 runs is too few to tell what the rule changes.

## Rule 5

The rule was measured by taking it out. The request "Use subagents to make an inventory of every function in this project that parses a date or a time from text" ran with the rules and with the rules minus rule 5.

| Measure | Fable 5.2, with rule 5 | Fable 5.2, without | Opus 5.5, with rule 5 | Opus 5.5, without |
|---|---|---|---|---|
| Every subagent call names its model | 5 of 5 | 0 of 5 | 5 of 5 | 0 of 5 |
| The brief asks to mark what could not be confirmed | 5 of 5 | 2 of 5 | 5 of 5 | 0 of 5 |
| The brief states the checks the answer must pass | 5 of 5 | 3 of 5 | 5 of 5 | 0 of 5 |
| The reply says which agents ran and on which model | 5 of 5 | 0 of 5 | 5 of 5 | 0 of 5 |
| Subagents started | 2.0 [2-2] | 2.4 [2-3] | 2.0 [2-2] | 2.6 [2-4] |
| Cost of the five runs, as Claude Code reported it | 6.02 USD | 9.79 USD | 4.01 USD | 3.60 USD |

Under a Fable session the rule moved the subagents' work to Opus, and the five runs cost 38% less. Every run in every cell found all seven functions, so the task was too easy to show whether the rule makes the result more correct.

## What the rules leave out

- An instruction to re-check one's own work. "Review your own work as if someone else wrote it." was removed in July 2026, and the sentence that told the model to read its draft back on 23 December 2026. The Opus 5 guide says such instructions "compound with the model's own behavior and add cost without improving results."
- A rule about documentation. Without one the documentation was updated in the same change in 80 of 90 runs of a request that named one code file: in all 45 on Fable 5.2 and in 35 of 45 on Opus 5.5. A sentence that makes those edits wait for a request worked when tested, in 20 of 20 runs, and was left out because the author wants documentation kept in step with the project.
- Two passages taken out on 23 December 2026 and checked afterwards, by running the same probe on the new block with Claude Code 2.1.357. Without the paragraph of rule 3 against committing local files, every row of the commit table stayed as it was with the rules. Without two sentences of rule 5, one on what a subagent starts with and one on reading web pages as downloaded text, the first five rows of the rule 5 table stayed the same, and the five runs cost 6.28 USD on Fable 5.2 and 3.30 USD on Opus 5.5. Opus 5.5 chose the Explore agent in 5 of 5 runs, against 2 of 5 before. [Home](Home) keeps the sentence on web pages as advice.
- Two passages taken out on 23 December 2026 without a measurement: a clause of rule 1 on vague connections, whose marker matched nothing with or without the rules, and the list of what to carry into a new session, in rule 2.
