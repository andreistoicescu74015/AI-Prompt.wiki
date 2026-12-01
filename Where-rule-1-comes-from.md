Rule 1, "How you write", is about 875 words of the instruction file. It asks the model to avoid the habits that make text read as machine output: decorative punctuation, claims of importance, vague sources, stock sentence shapes, and text about the text.

## The chain of sources

1. Wikipedia editors keep a page called "Wikipedia:Signs of AI writing", a catalogue of patterns they see in machine-written submissions.
2. [blader/humanizer](https://github.com/blader/humanizer) turns that catalogue into a Claude Code skill: a list of numbered patterns, each with a before and after example, and a procedure for rewriting a text. It is MIT licensed. Its changelog records that version 3.0.0 "Realigned with the current Wikipedia article".
3. Rule 1 is a compressed form of that list. The history of this repository has two commits that name the version each time: "align rule 1 with humanizer 3.0.0" and "align rule 1 with humanizer 3.1.0".

The two work differently. Humanizer is a skill file of 504 lines, about 34 KB, that loads when you invoke it and rewrites a text that already exists. Rule 1 is always in context and applies while the model writes, including to commit messages, code comments and plans.

## What rule 1 did not take from later versions

Version 4.0.0 of humanizer reversed one of its own rules. Its changelog says: "The skill no longer forbids adding facts. Where the text is generic, it now adds a specific detail it knows to be true." An issue on the repository objected that this drops the rule against fabrication, and it was closed as not planned.

Rule 1 keeps the opposite instruction: "When you do not know something, say so rather than filling the gap with a plausible guess." The two conflict, so the 4.0.0 change was not taken.

Rule 1 also keeps one pattern humanizer removed. Version 3.0.0 dropped synonym cycling, which according to its changelog Wikipedia now lists as a human habit or as historical. Rule 1 still says to repeat a word rather than cycle through synonyms.

Three things humanizer has and rule 1 lacks are in the [open proposal](Open-proposal): the closing offer of more work, the last line that restates the verdict, and the instruction to fix a flagged sentence by restating its point.

## What is known about the patterns

| Claim | Kind | Source |
|---|---|---|
| Across 284 linguistic features, 30 models and 10 text domains, many indicators of machine-written English proved strongly dependent on context. Measures of lexical richness held up across model families and domains. | measured | El Attar et al., arXiv 2606.04177, 2 June 2026 |
| "Positive examples of the communication style you want tend to be more effective than instructions about what not to do." | advice | Opus 5 prompting guide |
| A hard limit such as "one instruction per sentence, in 20 words or fewer" can make the prose choppy. | advice | Fable 5.2 prompting guide |

The first row means that one marker says little about who wrote a text. Rule 1 says each mechanical marker "is binary, costs nothing to avoid, and marks the text on its own". The study supports the first two reasons more than the third. The humanizer README states that it does not aim to get past AI detectors, and rule 1 does not mention detectors.

Rule 1 fits the second and third rows: most of its bans come with an example of the plain version, and it sets no word or sentence counts.

## Other languages

The humanizer maintainer answered a request for multilingual rules with "Humanizer supports English text only". Rule 1 was written from English examples too. For Romanian, the following is the author's reading and has not been measured.

- The sentence shapes carry over: the contrast ("nu doar X, ci și Y"), groups of three, the closing line that restates, the staged opener, and the trailing clause, which in Romanian is a gerund ("subliniind", "asigurând").
- The word list does not carry over. Romanian has its own words that sell.
- The hyphen rule does not apply, because Romanian hyphens are grammatical ("într-o", "s-a").
- "Name the actor" does not mean writing the subject pronoun every time. Romanian drops it as normal grammar.
- Romanian typographic quotes are a low and a high curly mark. Rule 1 bans curly quotes, so text written under it uses straight quotes in Romanian as well.

## How rule 1 is measured

`check-claude-code.py` counts 17 markers in output produced with and without the instruction file. See [How the instruction file loads](How-the-instruction-file-loads) for how to run it. Two limits matter here. Its word patterns are English, so it says nothing about Romanian output. Its curly quote count would also count correctly typeset Romanian quotes as violations.
