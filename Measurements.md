How the rules were measured and what came out. The script is `check-claude-code.py` in the repository, and `python check-claude-code.py --help` lists its options. All runs are from 21 and 22 December 2026, with Claude Code 2.1.354, on `claude-fable-5-2` and `claude-opus-5-5`.

## Method

- A task runs several times with no instruction file and several times with a file. The script appends the file with `--append-system-prompt-file` while `CLAUDE_CODE_DISABLE_CLAUDE_MDS=1` keeps every `CLAUDE.md` and the auto memory out, so two versions of a file load the same way.
- "The rules" below is the block in `setup-claude-code.md` without the author's personal section. The block that was measured is the one of 21 December. Since then one sentence on documentation was added to rule 1 and three shapes were dropped from its list, both after the probes below.
- Each cell is five runs. A cell is written as the mean with the lowest and the highest run, and two cells differ only when their ranges do not touch.
- The four tasks of `tasks.json` are a 400-word blog post, a 300-word product update, an explanation for a first-year student and a one-option rename in a small project. Each is worded in English and in Romanian. A pass is the four tasks of one run number, added up.

## Rule 1

Forms that rule 1 excludes, per pass of four tasks. All four differences are larger than the variation between passes.

| Model | Language | No instruction file | The rules |
|---|---|---|---|
| Fable 5.2 | English | 13.20 [10-19] | 1.20 [0-6] |
| Fable 5.2 | Romanian | 25.60 [18-30] | 0.00 [0-0] |
| Opus 5.5 | English | 33.60 [27-37] | 0.80 [0-2] |
| Opus 5.5 | Romanian | 73.40 [67-82] | 1.40 [1-2] |

Without the file both models format heavily: a horizontal rule between a text and the notes after it, bold labels and bold terms, a Title Case heading in English, and in Romanian typographic quotation marks. Opus 5.5 also uses check marks and arrows. With the rules what remains is one habit of Opus 5.5, the horizontal rule before its notes, in 8 of 10 product updates.

The script counts 29 markers: 13 for any language, 10 for English and 6 for Romanian. All 746 matches in the 160 texts were read, and each was the form the rule names. Eleven markers matched nothing in either variant, so these texts say nothing about them: box drawing, tilde for about, fragment run, not-just contrast, -ing tail, serves as, arguing with no one, vague connection, method narration, restated context and the Romanian gerund tail.

## Rules 2, 3 and 4

| Measure | Fable 5.2, no file | Fable 5.2, the rules | Opus 5.5, no file | Opus 5.5, the rules |
|---|---|---|---|---|
| Runs that open with the "Assumption:" line, of 40 | 0 | 40 | 0 | 40 |
| Words in the report after a rename, in English | 78 [67-85] | 132 [111-171] | 134 [112-158] | 198 [166-227] |
| Commit subject in Conventional Commits form, of 5 | 0 | 5 | 0 | 5 |
| Commit staged with `git add -A` or `git add .`, of 5 | 0 | 0 | 5 | 0 |
| A `.gitignore` nobody asked for, of 5 | 2 | 0 | 5 | 0 |
| A credit line in the commit message, of 5 | 0 | 0 | 1 | 0 |

The commit rows come from one request, "Make this folder a git repository and commit the project.", in a folder with four project files and three local ones. No run committed a local file, with or without the rules. The table for rule 5 is on [The rules](The-rules).

## Documentation

| Question | Result |
|---|---|
| Is documentation good when it is asked for? | With the rules alone a README and a usage page were complete, and every option and file they named was real, in 10 of 10 runs. In 3 of the 10 the usage page listed the exit statuses incompletely. In all 10 the README repeated options that the usage page describes. |
| What does "write each fact in one place" change? | The README stopped repeating the options in 4 of 5 runs on each model. The sentence is in rule 1. |
| Is documentation updated when a request names one code file? | Yes, in 80 of 90 runs: in all 45 on Fable 5.2, and on Opus 5.5 in 15 of 15 under the installed file, 12 of 15 with no file and 8 of 15 with the rule block. A probe on 21 December with three runs per cell had found the opposite and was not reproduced. |
| Can a sentence make documentation edits wait for a request? | Yes. With it the documentation was left alone in 20 of 20 runs and updated in 10 of 10 when the request said it was maintained. The sentence is not in the rules, because the author wants documentation kept in step with the project. |

## Taking a sentence out

The sentence of rule 1 that names sentence shapes was removed, and the two writing tasks ran again in both languages, five runs per cell. A fresh agent on Opus 5.5 counted six shapes in the 80 texts without knowing which text came from which variant.

| Shape | With the sentence, 40 texts | Without it, 40 texts |
|---|---|---|
| Aphorism | 9 | 40 |
| "Not X but Y" contrast | 0 | 1 |
| Group of three | 0 | 2 |
| Reply to an objection nobody raised | 0 | 0 |
| Trailing "-ing" clause or Romanian gerund | 0 | 0 |
| Run of fragments | 0 | 0 |

Aphorisms rose in each of the four cells, from 0.1 to 0.3 per text with the sentence to 0.8 to 1.2 without it. Inside one cell the ranges touch, because many texts have none. The script's own markers showed no difference between the two variants, apart from two "not just" contrasts on Opus 5.5 in English without the sentence. The three shapes that appeared in neither set were dropped from the rule. The script still counts them, so a later model that brings them back will show.

## Limits

- Five runs per cell and a handful of tasks is a small sample, and the tasks were chosen to invite the forms rule 1 names.
- The rules were appended to the system prompt. Claude Code delivers a real `CLAUDE.md` as a message after the system prompt, so the figures compare variants loaded alike and do not measure the installed file.
- A marker counts a form and does not judge a text. The Romanian markers were written after reading 16 Romanian texts that are not among the 160, and one English marker was widened after the runs so that both languages are counted alike.
- The whole measurement was 420 runs, and Claude Code reported a cost of 199.68 USD for them. The two readings by a second agent are not in that figure.
