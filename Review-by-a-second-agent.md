A review by a second agent means giving finished work to an agent that did not produce it. The Claude Code docs give the reason: "A fresh reviewer does help, because it hasn't seen your reasoning". The measurements show how much it helps and where it fails.

## What is measured

| Claim | Kind | Source |
|---|---|---|
| On 30 artifacts (code, technical documents, presentation scripts) with 150 injected errors, a review in a fresh session found more than a second review in the same session (F1 28.6% against 21.7%). It was not significantly ahead of a single same-session review (27.1%). | measured, preprint, one author, one model | Song, arXiv 2603.12123, March 2026 |
| A second round of review raised recall slightly and produced 62% more false positives. Precision fell from 0.30 to 0.20. | measured, preprint, one author | Song, arXiv 2603.16244, March 2026 |
| On olympiad mathematics, a reviewer from another model family raised final accuracy from 52 to 64 percent. The same model reviewing itself rejected 35 percent of its own correct answers, against 2 percent for the other family. | measured, preprint, one author, 100 problems | Tanveer, arXiv 2609.04270, September 2026 |
| On 116 coding tasks, Opus 4.7 reviewing GPT-5.5 drafts raised the pass rate from 71.6% to 89.7%. GPT-5.5 reviewing Opus 4.7 drafts lowered it from 91.4% to 82.8%. | measured, workshop paper, one model pair | Xiang et al., arXiv 2607.21656, July 2026 |
| One false note attributed to an authority overturned up to 40% of a tool-using judge's correct verdicts, although the judge had collected the decisive evidence. | measured, preprint | Brown et al., arXiv 2611.05662, 3 November 2026 |
| Judge models score models similar to themselves more favourably, and the mistakes of models grow more alike as capability rises. | measured | Goel et al., arXiv 2502.04313, 6 February 2025 |
| With majority voting, more calls raise performance on easy questions and lower it on hard ones. | measured | Chen et al., arXiv 2403.02419, 4 March 2024 |
| Without external feedback, models struggle to correct their own reasoning, and performance sometimes drops after self-correction. | measured, 2023 models | Huang et al., arXiv 2310.01798, 3 October 2023 |
| An instruction not to launch reviewer subagents unless the user asked "cut session cost by about a third, with no change in quality", on coding tasks at `max` effort. | measured by the vendor, Sonnet 5.5 | Sonnet 5.5 prompting guide |

Most of the first four rows are small studies, and the errors in the first were injected by the author. They agree on the direction and should not be read for their exact numbers.

## What the vendors advise

- "A verifier told only to check whether output is good, with no further criteria, will rubber-stamp the generator's output." (Anthropic, "Multi-agent coordination patterns: Five approaches and when to use them", 10 April 2026)
- "A reviewer that's asked to find problems will always find something." (Claude Code docs, best practices)
- "do not use subagents to verify or double-check your own work." (Opus 5 prompting guide)
- "A second session also works as an independent reviewer." (Claude Code docs, best practices)
- At `xhigh` and `max`, Fable 5.2 was seen using subagents "to review its own work" without being asked (Fable 5.2 prompting guide).

## What follows for practice

1. Use a fresh context. A fork or the same conversation has already seen the reasoning.
2. Give the reviewer the criteria and the work, and leave out your own conclusion. The fifth row and the first quote are the reasons: a reviewer with a hint follows the hint, and a reviewer without criteria approves.
3. Run one round. The second row is the measured cost of a second one.
4. Use a strong reviewer, and a different model from the author when two strong ones are available. The third row favours a different family. The fourth shows that a weaker reviewer can make the work worse.
5. Ask for each problem with the quoted evidence, then check against the source the findings that would change the result. A reviewer always returns something, and some of it is wrong.
6. Start a review when you want one. The last row is the one measured case of reviews a model starts on its own.
7. Where a test can decide, run the test. A model's opinion of the work is weaker evidence than a check that ran.

## One run as an example

A reviewer on Opus 5.5 was given a draft of rule text and eight criteria, with no reasoning attached. It returned 13 gaps. Checking them against the files confirmed most of them, including two that would have changed behaviour in every session: a rule against characters that cannot be typed also banned Romanian diacritics, and a subagent reading the file would have started subagents of its own.
