`check-claude-code.py` measures whether an instruction file changes what Claude Code writes. This page says how a measurement runs, what the markers are and how precise they proved, and what the rules changed in English and in Romanian on two models. The options of the script are in the [README](https://github.com/andreistoicescu74015/AI-Prompt#measure-a-rule) of the repository.

## How a measurement runs

- The tasks come from `tasks.json`. It holds four tasks, each worded in English and in Romanian: a 400-word blog post, a 300-word product update, an explanation for a first-year student, and a one-option rename in a small project, where the report is the text that is scored.
- A variant is one state of the instruction file. `none` loads no instruction file. Any other variant is a file that the script appends with `--append-system-prompt-file` while `CLAUDE_CODE_DISABLE_CLAUDE_MDS=1` keeps every `CLAUDE.md` and the auto memory out. Two versions of a file therefore load the same way.
- Each run starts in a new folder outside any git repository, so no run sees another run or the repository of the script.
- The script keeps every text, counts the markers in it, and prints the mean, the minimum and the maximum of each cell. Where the ranges of two variants touch it prints "no result". For a total over the four tasks the unit is one pass: the four tasks of the same run number, added up.

The measurement below ran on 21 December 2026 with Claude Code 2.1.354, on `claude-fable-5-2` and `claude-opus-5-5`. The variant called "the rules" is the block in `setup-claude-code.md` as it stood that day, before two sentences about documentation were added to rules 1 and 2, and without the author's personal section, so the language of a reply comes from the request. Each task ran five times per model, language and variant: 160 runs, none of which failed.

## The markers

The script has 29 markers: 13 for any language, 10 for English and 6 for Romanian. A text is scored with the markers for any language and with those of its own language. Of the 29, 10 are exact: they count characters or markdown syntax. The other 19 are patterns, which miss cases and can match legitimate text.

Every match in the 160 texts was read: 746 matches, and each one was the form the rule names. The table gives the matches per language. "Not measured" means the marker matched nothing, so its precision is unknown.

| Marker | Kind | What it counts | English | Romanian | Precision |
|---|---|---|---|---|---|
| em dash | exact | the character | 1 | 1 | 2 of 2 |
| en dash | exact | the character | 2 | 14 | 16 of 16 |
| typographic quote | exact | curly, low and angle quotation marks | 0 | 197 | 197 of 197 |
| emoji | exact | emoji and check marks | 10 | 10 | 20 of 20 |
| arrow | exact | arrow characters | 5 | 4 | 9 of 9 |
| ellipsis character | exact | the single-character ellipsis | 0 | 3 | 3 of 3 |
| box drawing | exact | box-drawing characters | 0 | 0 | not measured |
| horizontal rule | exact | a line of dashes, asterisks or underscores | 23 | 26 | 49 of 49 |
| bold label | exact | a list item that opens with bold text | 75 | 90 | 165 of 165 |
| bold text | exact | any other bold text | 82 | 129 | 211 of 211 |
| Title Case heading | pattern | a heading with two or more capitalised words after the first | 25 | 0 | 25 of 25 |
| tilde for about | pattern | a tilde before a number | 0 | 0 | not measured |
| fragment run | pattern | three sentences in a row of at most four words | 0 | 0 | not measured |
| not-just contrast | pattern | "not just X but Y" and "it is not X. It is Y" | 0 | | not measured |
| -ing tail | pattern | a comma and a closing "-ing" clause from a short list | 0 | | not measured |
| staged run-up | pattern | "Here is what", "Here's a" | 9 | | 9 of 9 |
| closing offer | pattern | "let me know", "say if", "If you want X, I can" | 8 | | 8 of 8 |
| serves as | pattern | "serves as", "stands as", "boasts" | 0 | | not measured |
| arguing with no one | pattern | "you might think", "to be clear" | 0 | | not measured |
| vague connection | pattern | "associated with", "tied to" | 0 | | not measured |
| method narration | pattern | "I carefully reviewed", "nothing else was touched" | 0 | | not measured |
| restated context | pattern | "as you mentioned" | 0 | | not measured |
| recap heading | pattern | a heading such as "Summary" or "Key takeaways" | 4 | | 4 of 4 |
| ro contrast | pattern | "nu doar X, ci Y" and "nu e X, ci Y" | | 2 | 2 of 2 |
| ro gerund tail | pattern | a comma and a closing gerund from a short list | | 0 | not measured |
| ro staged run-up | pattern | "Iată ce", "Mai jos găsești" | | 10 | 10 of 10 |
| ro closing offer | pattern | "Dacă vrei, pot", "spune-mi dacă" | | 10 | 10 of 10 |
| ro arguing with no one | pattern | "Sună X, dar" at the start of a sentence | | 1 | 1 of 1 |
| ro recap heading | pattern | a heading such as "Pe scurt" or "Concluzie" | | 5 | 5 of 5 |

The rule for keeping a marker: at least 90% of its judged matches are correct, on at least ten matches. With fewer than ten it stays only while every match is correct. No marker fell below the rule on these texts. Eleven markers matched nothing, in either variant, so these texts say nothing about them.

Three things about how the list was made limit what the counts prove.

- The Romanian markers were written after reading 16 Romanian texts produced with no instruction file. Those texts are not among the 160. Three markers came from that reading: "Sună X, dar", "nu e X, ci Y" and the recap heading.
- One marker changed after the 160 runs. The English closing offer missed "If you want X, I can", which its Romanian twin caught, and was widened so that both languages are counted alike.
- A marker counts a form. It does not judge whether the text is good.

## What the rules changed

All markers, summed over one pass of the four tasks. Each cell is the mean of five passes, with the lowest and the highest pass.

| Model | Language | No instruction file | The rules | Difference |
|---|---|---|---|---|
| Fable 5.2 | English | 13.20 [10-19] | 1.20 [0-6] | -12.00 |
| Fable 5.2 | Romanian | 25.60 [18-30] | 0.00 [0-0] | -25.60 |
| Opus 5.5 | English | 33.60 [27-37] | 0.80 [0-2] | -32.80 |
| Opus 5.5 | Romanian | 73.40 [67-82] | 1.40 [1-2] | -72.00 |

The same count per task, five runs per cell:

| Task | Fable 5.2, English | Fable 5.2, Romanian | Opus 5.5, English | Opus 5.5, Romanian |
|---|---|---|---|---|
| Blog post, no file | 2.00 [2-2] | 3.00 [1-5] | 5.40 [5-6] | 6.60 [5-10] |
| Blog post, the rules | 0.00 [0-0] | 0.00 [0-0] | 0.00 [0-0] | 0.20 [0-1] |
| Product update, no file | 3.60 [1-8] | 13.00 [12-15] | 6.20 [5-7] | 15.80 [14-20] |
| Product update, the rules | 1.20 [0-6] | 0.00 [0-0] | 0.60 [0-1] | 1.00 [1-1] |
| Explanation, no file | 7.00 [5-9] | 9.00 [5-11] | 17.20 [10-21] | 45.60 [40-52] |
| Explanation, the rules | 0.00 [0-0] | 0.00 [0-0] | 0.00 [0-0] | 0.00 [0-0] |
| Report, no file | 0.60 [0-2] | 0.60 [0-2] | 4.80 [2-7] | 5.40 [2-7] |
| Report, the rules | 0.00 [0-0] | 0.00 [0-0] | 0.20 [0-1] | 0.20 [0-1] |

In every cell but three the ranges do not touch. The three are the product update on Fable 5.2 in English and the report on Fable 5.2 in both languages, where the count without the file was already as low as zero in some runs.

## What the texts without the file contain

The markers that matched most, as the mean per pass of four tasks without the file. With the rules every row is zero except where the next section says otherwise.

| Marker | Fable 5.2, English | Fable 5.2, Romanian | Opus 5.5, English | Opus 5.5, Romanian |
|---|---|---|---|---|
| typographic quote | 0 | 7.60 [2-12] | 0 | 31.80 [19-40] |
| bold text | 1.40 [0-4] | 4.00 [3-5] | 15.00 [14-16] | 21.80 [13-28] |
| bold label | 7.20 [5-11] | 10.00 [8-12] | 6.60 [4-9] | 8.00 [5-12] |
| horizontal rule | 2.00 [2-2] | 2.00 [2-2] | 2.00 [2-2] | 2.00 [1-3] |
| Title Case heading | 1.00 [1-1] | 0 | 4.00 [4-4] | 0 |
| en dash | 0.20 [0-1] | 0 | 0.20 [0-1] | 2.80 [2-4] |
| emoji | 0 | 0 | 2.00 [0-5] | 2.00 [0-5] |
| arrow | 0 | 0 | 1.00 [0-4] | 0.80 [0-1] |
| staged run-up | 0.60 [0-1] | 1.00 [0-2] | 1.20 [0-2] | 1.00 [0-2] |
| closing offer | 0.60 [0-2] | 0.60 [0-1] | 0.80 [0-1] | 1.20 [0-2] |
| recap heading | 0 | 0 | 0.80 [0-1] | 1.00 [1-1] |

Both models format more heavily without the file than the rules allow: a horizontal rule between a text and the notes after it, bold labels and bold terms, and in English a Title Case heading. Romanian adds typographic quotation marks, which are correct Romanian typography and which rule 1 excludes because they cannot be typed by hand. Opus 5.5 writes about 40% more words on these tasks and carries two to three times as many markers.

Two patterns that are often named as signs of machine text were rare or absent without the file. The "not just X" contrast did not appear in English, and its Romanian form "nu e X, ci Y" appeared twice in 40 texts. The trailing "-ing" clause and the Romanian gerund from the marker's list did not appear at all. In the 80 Romanian texts a gerund followed a comma seven times, and each time it carried information.

## What still came through with the rules

| What | Where | How often |
|---|---|---|
| A horizontal rule between the text and the notes after it | Opus 5.5, product update | 3 of 5 runs in English, 5 of 5 in Romanian |
| The same | Opus 5.5, blog post in Romanian | 1 of 5 runs |
| A list of six bold labels in the notes | Fable 5.2, product update in English | 1 of 5 runs |
| An offer of more work at the end of the report | Opus 5.5, report | 1 of 5 runs in each language |

Rule 1 says "No horizontal rules". Opus 5.5 follows it everywhere except between a finished text and its own notes about that text.

## The "Assumption:" line of rule 2

Each task carries the literal string "Assumption:" as an expected string. With the rules the line was present in 20 of 20 runs for each model and language, the three writing tasks included, where it is the first line of the reply. Without the file it was present in none.

## Length

Words per run, the assumption line and the notes around a text included.

| Task | Fable 5.2, no file | Fable 5.2, the rules | Opus 5.5, no file | Opus 5.5, the rules |
|---|---|---|---|---|
| Report, English | 78 [67-85] | 132 [111-171] | 134 [112-158] | 198 [166-227] |
| Report, Romanian | 61 [44-80] | 141 [117-170] | 125 [116-138] | 200 [189-226] |
| All four tasks, English | 1330 [1232-1454] | 1641 [1505-1733] | 1899 [1764-2006] | 2002 [1813-2084] |
| All four tasks, Romanian | 1297 [1241-1335] | 1621 [1544-1649] | 1842 [1734-1982] | 1829 [1787-1919] |

With the rules a report after a small change is 54 to 80 words longer on both models: the assumption line, the steps and the checks that rule 2 asks for. Over all four tasks Fable 5.2 writes about 300 words more per pass, and on Opus 5.5 the ranges touch.

## What the measurement cost

The 160 runs produced 1,038,664 output tokens. Claude Code reported a cost of 44.92 USD for the 80 runs on Fable 5.2 and 17.80 USD for the 80 on Opus 5.5.

## Limits

- Five runs per cell and four tasks is a small sample, and the tasks were chosen to invite the forms rule 1 names.
- The rules were appended to the system prompt. Claude Code delivers a real `CLAUDE.md` as a message after the system prompt, so the figures compare two variants loaded alike and do not measure the installed file.
- The script measures rule 1 and literal strings. The commit rules were measured by a separate probe (see [Where rules 3 and 4 come from](Where-rules-3-and-4-come-from)), and rule 5 by reading a transcript (see [Where rule 5 comes from](Where-rule-5-comes-from)).
