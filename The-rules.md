The five rules that `setup-claude-code.md` installs, with the source of each and what was measured. The text of the rules is in that file and is not repeated here. The figures are from 21 and 22 December 2026, with Claude Code 2.1.354 on Fable 5.2 and Opus 5.5. [Measurements](Measurements) has the method and the tables.

| Rule | What it asks for | Where it comes from | What was measured |
|---|---|---|---|
| 1. How you write | Plain text for one reader, in characters that can be typed by hand, without stock sentence shapes | [blader/humanizer](https://github.com/blader/humanizer) 5.0.2, which builds on Wikipedia's "Signs of AI writing" | Forms the rule excludes fell from 13.2 to 1.2 per pass of four tasks on Fable 5.2 in English and from 73.4 to 1.4 on Opus 5.5 in Romanian |
| 2. How you think | A line that states the riskiest assumption, a definition of done, the smallest change, evidence before a claim | The `CLAUDE.md` of [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) for three paragraphs | The "Assumption:" line opened 80 of 80 runs with the rules and none of 80 without |
| 3. How you commit | Conventional Commits, files staged by name, no local artifacts | Conventional Commits 1.0.0 and the Angular commit guidelines | The subject took that form in 5 of 5 runs with the rules and in none of 5 without, on both models |
| 4. Never sign your own work | No tool credit anywhere | The author's preference | One credit line in 5 runs on Opus 5.5 without the rules, none in 10 runs with them: too few to tell |
| 5. More than one agent | One conversation by default, a full brief, checked evidence, subagents on Fable or Opus | Anthropic's guidance and the studies on [Working with Claude Code](Working-with-Claude-Code) | With the rule every subagent call named its model and the report said which agents ran, in 5 of 5 runs; without it, in none |

## Rule 1

Humanizer is a skill that rewrites a finished text. Rule 1 is always in context and applies while the model writes. It follows the skill in starting from the reader and in the shapes it names. It differs in three places.

| Subject | Humanizer 5.0.2 | Rule 1 |
|---|---|---|
| Dashes, curly quotes and other typographic characters | "Weak alone", and a deliberate dash stays | Not used, for a reason of the author's own: "Use only characters I can type when I edit the file by hand" |
| Adding facts | "you can add a fact you know to be true even when the draft and supplied sources don't mention it" | "When you do not know something, say so instead of filling the gap with a plausible guess." |
| Repeating a word | Dropped the pattern | "the same word for the same thing" |

One sentence does not come from humanizer: "In documentation, write each fact in one place and link to it from the others." Asked for a README and a usage page, both models described each option in one file only in 4 of 5 runs with the sentence and in none of 5 without it.

The sentence that names sentence shapes lists three: a group of three, the "not just X" contrast and the aphorism. It used to list six. With the whole sentence taken out, 40 texts held 40 aphorisms against 9 with it. A reply to an objection nobody raised, a trailing "-ing" clause and a run of fragments appeared in neither set, so those three were dropped.

The rule works in Romanian as it does in English. The largest single difference there is typographic quotation marks: without the rules Opus 5.5 used 31.8 per pass of four tasks, and with them none.

One form still comes through. Opus 5.5 puts a horizontal rule between a finished text and its own notes about it, in 8 of 10 product updates written with the rules.

## Rule 2

The paragraphs on a definition of done, on minimal code and on minimal changes shorten three sections of the source file: "Define success criteria. Loop until verified.", "Minimum code that solves the problem. Nothing speculative." and "Touch only what you must. Clean up only your own mess."

The last three paragraphs make the model do without being asked what a careful user asks for: report each stated check with its evidence, give a verdict with the strongest case against it, and say when a new session would do better.

The rule has a cost that was measured. A report after a one-option rename is 54 to 80 words longer with the rules, on both models, because of the assumption line, the steps and the checks.

One sentence was removed in July 2026, "Review your own work as if someone else wrote it." The Opus 5 guide says instructions to re-check "compound with the model's own behavior and add cost without improving results."

## Rules 3 and 4

| Part of rule 3 | Source |
|---|---|
| `type(scope): description` | The specification: "Commits MUST be prefixed with a type, which consists of a noun, `feat`, `fix`, etc., followed by the OPTIONAL scope, OPTIONAL `!`, and REQUIRED terminal colon and space." |
| Imperative mood, lowercase, no trailing period | The Angular guidelines: "use the imperative, present tense", "don't capitalize the first letter" and "no dot (.) at the end". The specification itself says "Any casing may be used, but it's best to be consistent." |
| The other paragraphs | The author's working rules: read the diff, stage by name, leave local files out, ask when it is not obvious |

In the commit probe Opus 5.5 staged the whole folder in 5 of 5 runs without the rules and named the files in 5 of 5 with them. No run committed a local file in either case, so the default behaviour already covers that paragraph.

Rule 4 overrides a default of the product: "Commits get a git trailer such as `Co-Authored-By` by default; pull request descriptions get plain text." The documentation says an instruction can do that: "Claude Code tells Claude that your own instructions about attribution, such as a CLAUDE.md or memory rule, take precedence over these commit and PR lines, unless the line is set in managed settings." The `attribution` setting is the enforced way, and the setup prompt changes no settings.

## Rule 5

The rule was measured by taking it out. The same request, "Use subagents to make an inventory of every function in this project that parses a date or a time from text", ran five times per cell with the rules and with the rules minus rule 5.

| Measure | Fable 5.2, with rule 5 | Fable 5.2, without | Opus 5.5, with rule 5 | Opus 5.5, without |
|---|---|---|---|---|
| Every subagent call names its model | 5 of 5 | 0 of 5 | 5 of 5 | 0 of 5 |
| The brief asks to mark what could not be confirmed | 5 of 5 | 2 of 5 | 5 of 5 | 0 of 5 |
| The brief states the checks the answer must pass | 5 of 5 | 3 of 5 | 5 of 5 | 0 of 5 |
| The reply says which agents ran and on which model | 5 of 5 | 0 of 5 | 5 of 5 | 0 of 5 |
| Subagents started | 2.0 [2-2] | 2.4 [2-3] | 2.0 [2-2] | 2.6 [2-4] |
| Cost of the five runs, as Claude Code reported it | 6.02 USD | 9.79 USD | 4.01 USD | 3.60 USD |

Under a Fable session the rule moved the subagents' work to Opus, and the five runs cost 38% less. Every run in every cell found all seven functions, so the task was too easy to show whether the rule makes the result more correct.

The third paragraph of the rule opens with "A subagent starts with none of this conversation and none of the project memory". On Claude Code 2.1.354 that is stricter than what one general-purpose subagent was seen to hold: the user's own messages and the memory index, and none of the main conversation's replies. The instruction that follows does not depend on it.

## What the rules leave out

- A rule about keeping documentation in step with the code. Without any such rule the documentation was updated in the same change in 80 of 90 runs of a request that named one code file, and the report said so. The ten exceptions were all on Opus 5.5, seven of them in a project with no tests.
- A rule that makes documentation edits wait for a request. It worked when tested: the documentation was left alone in 20 of 20 runs and updated in 10 of 10 when the request said it was maintained. It was left out because the author wants documentation kept in step with the project.
- A longer sentence on what a README holds and on checking each command against the code. Two of its three clauses changed nothing that was measured.
