How the figures on [The rules](The-rules) were made, and what they do not show. The script is `check-claude-code.py` in the repository, and the [README](https://github.com/andreistoicescu74015/AI-Prompt#readme) says how to run it.

## Method

- A task runs five times with no instruction file and five times with a file. The script appends the file with `--append-system-prompt-file` while `CLAUDE_CODE_DISABLE_CLAUDE_MDS=1` keeps every `CLAUDE.md` and the auto memory out, so two versions of a file load the same way. Two cells differ only when their ranges do not touch.
- The four tasks of `tasks.json` are a 400-word blog post, a 300-word product update, an explanation for a first-year student and a one-option rename in a small project, each in English and in Romanian. A pass is the four tasks of one run number, added up.
- All 746 matches in the 160 texts were read, and each was the form the rule names.

## Limits

- "The rules" in the tables is the block of `setup-claude-code.md` as it stood on 21 December 2026. Since then one sentence on documentation was added to rule 1 and three shapes were dropped from its list, each after a probe, and on 23 December five passages were taken out. Two of the five were checked afterwards on the new block, and three were not. [The rules](The-rules) lists them under what the rules leave out.
- Five runs per cell and a handful of tasks is a small sample, and the tasks were chosen to invite the forms rule 1 names.
- Eleven of the script's markers matched nothing with or without the rules, so these texts say nothing about them: box drawing, tilde for about, fragment run, not-just contrast, -ing tail, serves as, arguing with no one, vague connection, method narration, restated context and the Romanian gerund tail.
- In the test of the sentence on shapes, aphorisms rose in each of the four cells, from 0.1 to 0.3 per text with the sentence to 0.8 to 1.2 without it. Inside one cell the ranges touch, because many texts have none.
- The rules were appended to the system prompt. Claude Code delivers a real `CLAUDE.md` as a message after the system prompt, so the figures compare variants loaded alike and do not measure the installed file.
- A marker counts a form and does not judge a text. The Romanian markers were written after reading 16 Romanian texts that are not among the 160, and one English marker was widened after the runs so that both languages are counted alike.
- The whole measurement was 420 runs, and Claude Code reported a cost of 199.68 USD for them.
- Every run on Opus used Opus 5.5.
