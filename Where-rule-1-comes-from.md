Rule 1, "How you write", is about 350 words of the instruction file. It says who the model writes for, which characters it may use, and which sentence shapes it should not reach for.

## The chain of sources

1. Wikipedia editors keep a page called "Wikipedia:Signs of AI writing", a catalogue of patterns they see in machine-written submissions.
2. [blader/humanizer](https://github.com/blader/humanizer) turns that catalogue into a Claude Code skill: a list of numbered patterns, each with a before and after example, and a procedure for rewriting a text. It is MIT licensed.
3. Rule 1 is a compressed form of that list. It was last compared with version 5.0.2 of the skill, on 21 December 2026.

The two work differently. Humanizer is a skill file of 408 lines that loads when you invoke it and rewrites a text that already exists. Rule 1 is always in context and applies while the model writes, including to commit messages, code comments and plans.

## What humanizer 5 changed

Version 5.0.0 rebuilt the skill around the reader. Its changelog says: "Protect direct quotes and the writer's voice before checking the 26 patterns. Preserve purposeful dashes. Check the rewrite itself for staged fragments, repetitive paragraphs and generic reactions." Four changes matter for rule 1.

- The skill opens with the reader: "Judge each edit by what it does for the reader."
- The dash pattern no longer bans dashes. It says "Preserve a deliberate pause" and is marked "Weak alone".
- The word list is shorter and says "A single match proves nothing."
- Seven patterns are marked weak alone: dashes, stacked qualifiers, hyphenated pairs, passive voice, overused words, curly quotes, and writing about the document.

The skill file went from 5,433 words in version 4.1.0 to 3,546 in version 5.0.2.

## How rule 1 follows it

Rule 1 went the same way, from about 950 words to about 350.

- It starts from the reader: "Write for one reader who has not seen your work".
- It keeps the patterns humanizer checks first: the contrast that only adds weight, the closing line that restates, the staged run-up, the aphorism, and the reply to an objection nobody raised.
- It keeps the patterns about inflation and vague sources as one positive instruction with an example: "Describe with facts instead of praise".
- It has no word list, and it leaves out stacked qualifiers and hyphenated pairs, which humanizer now marks weak alone.

## Where rule 1 differs from humanizer

| Subject | Humanizer 5.0.2 | Rule 1 |
|---|---|---|
| Dashes, curly quotes and other typographic characters | Weak alone; a deliberate dash stays | Not used, for a reason of the author's own: "Use only characters I can type when I edit the file by hand" |
| Adding facts | "you can add a fact you know to be true even when the draft and supplied sources don't mention it" | "When you do not know something, say so instead of filling the gap with a plausible guess." |
| Repeating a word | Dropped the synonym pattern in version 3.0.0 | "the same word for the same thing" |
| Quotations | Copied exactly, punctuation included | Not mentioned. On these pages a quotation keeps its words, and its punctuation is typed with keyboard characters. |
| Voice, writing samples, editing files | Covered | Left out: they belong to editing a text that exists, and rule 1 applies while writing |

Rule 1 states the reason for its character ban inside the rule. The Fable 5.2 prompting guide recommends that form: "rewrite absolute rules with their scope and reason."

## What is known about the patterns

| Claim | Kind | Source |
|---|---|---|
| Across 284 linguistic features, 30 models and 10 text domains, many indicators of machine-written English proved strongly dependent on context. Measures of lexical richness held up across model families and domains. | measured | El Attar et al., arXiv 2606.04177, 2 June 2026 |
| Across 11 models, 8 genres and 4 decoding strategies, "key linguistic differentiators of LLM-generated text seem robust to generation conditions", among them "prompt settings to nudge them to generate human-like text". Also, "genre exerts a stronger influence on stylistic features than the source itself". | measured | Rallapalli et al., Findings of EMNLP 2026 |
| "Positive examples of the communication style you want tend to be more effective than instructions about what not to do." | advice | Opus 5 prompting guide |
| "Claude Fable 5.2 follows them closely, so a hard limit such as "one instruction per sentence, in 20 words or fewer" can make its prose choppy." | advice | Fable 5.2 prompting guide, on style rules for writing |
| "a prohibition against a failure the model wasn't going to make can *anchor it toward* that failure" | advice | `prompt-audit.md` in the `claude-api` skill |

The two studies say that one marker tells little about who wrote a text, and that a prompt does not make a model's text statistically human. Rule 1 does not try to. The humanizer README states that it does not aim to get past AI detectors, and rule 1 does not mention detectors. Its aim is text that a reader can use and that the author can edit by hand.

The three rows of advice are the reason rule 1 is short and mostly says what to write.

## What was measured

On 21 December 2026 the 950-word rule 1 and the 350-word rule 1 ran side by side, with Claude Code 2.1.353, on `claude-fable-5-2` and `claude-opus-5-5`. Three tasks ran three times per condition: a 400-word blog post, a 300-word product update, and a one-option rename in a scratch project, where the report was scored. To load both versions the same way, the instruction file was appended with `--append-system-prompt-file` while `CLAUDE_CODE_DISABLE_CLAUDE_MDS=1` kept the installed file out.

The table gives marker counts over the nine runs of each condition.

| Model | No instruction file | 950-word rule 1 | 350-word rule 1 |
|---|---|---|---|
| Fable 5.2 | 6 horizontal rules, 3 Title Case headings, 3 staged run-ups, 4 closing offers, 1 em dash | none | 1 list of three bold labels |
| Opus 5.5 | 6 horizontal rules, 3 Title Case headings, 9 bold labels, 3 closing offers | 1 horizontal rule, 1 "X is the Y of Z" | 1 horizontal rule |

These markers were zero in every condition on both models: en dash, curly quote, emoji, the old word list, the "not just X" contrast, the trailing "-ing" clause, "serves as", and arguing with no one. The one-line paragraph pattern is left out of the table: with the instruction file it matched the one-sentence answer that opens a report and the note that gives a word count.

Without an instruction file, both models still put a horizontal rule between a text and the notes after it, give a blog post a Title Case heading, label list items in bold, and end a report with an offer. Both versions of the rule remove those. Each version let one marker through in nine runs on at least one model, so the counts do not separate them.

Three runs per condition is a small sample, the tasks are in English, and the markers cover only part of the rule.

## Other languages

The humanizer maintainer answered a request for multilingual rules with "Humanizer supports English text only". Rule 1 was written from English examples too. For Romanian, the following is the author's reading and has not been measured.

- The sentence shapes carry over: the contrast ("nu doar X, ci și Y"), groups of three, the closing line that restates, the staged opener, and the trailing clause, which in Romanian is a gerund ("subliniind", "asigurând").
- "Name who did it" does not mean writing the subject pronoun every time. Romanian drops it as normal grammar.
- Romanian typographic quotes are a low and a high curly mark. Rule 1 allows only characters typed on a keyboard, so text written under it uses straight quotes in Romanian as well.

## How rule 1 is measured

`check-claude-code.py` counts 19 markers in output produced with and without the instruction file. See [How the instruction file loads](How-the-instruction-file-loads) for how to run it. Two limits matter here. Its word patterns are English, so it says nothing about Romanian output. Its curly quote count would also count correctly typeset Romanian quotes as violations.
