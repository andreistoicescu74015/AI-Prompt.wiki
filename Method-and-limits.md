How the figures on [The rules](The-rules) were made, and what they do not show. The script is `check-claude-code.py` in the repository, and the [README](https://github.com/andreistoicescu74015/AI-Prompt#readme) says how to run it.

## Method

- A task runs five times with no instruction file and five times with a file. The script appends the file with `--append-system-prompt-file` while `CLAUDE_CODE_DISABLE_CLAUDE_MDS=1` keeps every `CLAUDE.md` and the auto memory out, so two versions of a file load the same way. Two cells differ only when their ranges do not touch.
- The four tasks of `tasks.json` are a 400-word blog post, a 300-word product update, an explanation for a first-year student and a one-option rename in a small project, each in English and in Romanian. A pass is the four tasks of one run number, added up.
- Fable 5.2 was measured on 21 and 22 December 2026 with Claude Code 2.1.354, and Opus 5.6 on 23 December 2026 with Claude Code 2.1.357.
- All 503 matches in the 160 texts were read. All but two were the form the rule names: the Romanian marker for a run-up matched a line of quoted speech twice, in texts written without the rules.

## Limits

- The two models were measured with two versions of the rules. For Fable 5.2, "the rules" is the block of `setup-claude-code.md` as it stood on 21 December 2026. Since then one sentence on documentation was added to rule 1 and three shapes were dropped from its list, each after a probe, and on 23 December five passages were taken out. For Opus 5.6 it is the block after those changes. [The rules](The-rules) lists the five passages under what the rules leave out.
- Five runs per cell and a handful of tasks is a small sample, and the tasks were chosen to invite the forms rule 1 names.
- Sixteen of the script's 29 markers matched nothing with or without the rules, so these texts say nothing about them: emoji, arrow, ellipsis character, box drawing, tilde for about, fragment run, not-just contrast, -ing tail, serves as, arguing with no one, vague connection, method narration, restated context, and in Romanian the gerund tail, arguing with no one and the recap heading.
- In the test of the sentence on shapes, on Fable 5.2, aphorisms rose in both languages, from 0.3 per text with the sentence to 0.8 in English and 1.1 in Romanian without it. Inside one cell the ranges touch, because many texts have none.
- The rules were appended to the system prompt. Claude Code delivers a real `CLAUDE.md` as a message after the system prompt, so the figures compare variants loaded alike and do not measure the installed file.
- A marker counts a form and does not judge a text. The Romanian markers were written after reading 16 Romanian texts that are not among the 160, and one English marker was widened after the runs so that both languages are counted alike.
- The measurements took 540 runs in all, and Claude Code reported a cost of 233.89 USD for them.
