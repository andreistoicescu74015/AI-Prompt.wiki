Documentation here means the text a reader uses to understand a project without reading its code: a README, the pages beside it, a wiki. This page collects the principles for documentation that stays true, the evidence behind them, and what the rules in this repository do about documentation.

The rules treat documentation as opt-in: unless you say that a project's documentation is maintained, the model does not edit it on its own initiative, and when a change makes a passage wrong it says which passage. One paragraph of rule 2 says so. The measurements near the end of this page show what the rules did before that paragraph was added and what it changed.

## Four kinds of documentation

Diataxis describes "four distinct needs, and four corresponding forms of documentation - tutorials, how-to guides, technical reference and explanation" (advice; diataxis.fr).

| Kind | The reader wants to | Example |
|---|---|---|
| Tutorial | learn by doing | a first run, step by step |
| How-to guide | get one task done | how to add a marker to the script |
| Reference | look up a fact | the list of options |
| Explanation | understand why | why a rule says what it says |

Use the four kinds to decide what a text is. The same site warns against building all four as empty shells: the framework "certainly does not mean that you should create empty structures for tutorials/howto guides/reference/explanation with nothing in them." This wiki is mostly explanation, and the README of the repository is a how-to guide.

## What a README holds

GitHub's documentation lists what a README typically covers: "What the project does", "Why the project is useful", "How users can get started with the project", "Where users can get help with your project", "Who maintains and contributes to the project" (advice). Google's documentation guide adds the state of the project: "Status of whether this package or library is deprecated" (advice).

A study that annotated 4,226 README sections from 393 randomly sampled GitHub repositories found that "many README files lack information regarding the purpose and status of a repository" (measured; Prana et al., "Categorizing the Content of GitHub README Files", arXiv 1802.06997, 2018).

GitHub also says where a README stops: "A README should only contain information necessary for developers to get started using and contributing to your project. Longer documentation is best suited for wikis."

## Keeping it true

| Claim | Kind | Source |
|---|---|---|
| "Change your documentation in the same CL as the code change." A CL is Google's word for one change sent for review. | advice | Google documentation guide, best practices |
| "If a CL changes how users build, test, interact with, or release code, check to see that it also updates associated documentation" | advice | Google code review guide |
| "Dead docs are bad. They misinform, they slow down" | advice | Google documentation guide, best practices |
| Write the Docs asks you to "Consider incorrect documentation to be worse than missing" documentation. | advice | Write the Docs, documentation principles |
| "Incomplete or outdated documentation is a pervasive problem, observed by 93% of respondents, yet 60% of contributors say they rarely or never contribute to documentation." | measured | GitHub Open Source Survey 2017 |
| In over 3,000 GitHub projects, "most projects contain at least one outdated code element reference at some point in their history." | measured | Tan, Wagner and Treude, arXiv 2212.01479, 2 December 2022 |
| Of 29,669 pull requests written by AI coding agents, "63.2% of AI PRs change code without updating any documentation." Within 90 days, a file changed without documentation was documented later about half as often as a file changed with it (24% against 48%). | measured | "Documentation Drift in AI-Generated Pull Requests", arXiv 2610.27381, 19 October 2026 |
| Coding agents "follow stale guidance when it is relevant to their tasks", and "none repaired the underlying instruction file." | measured | "When Instruction Files Go Stale", arXiv 2611.09802, 6 November 2026 |

The 63.2% figure measures co-change: whether a pull request that changes a code file also changes a documentation file. It therefore counts changes that needed no documentation as well. That is an inference from the paper's definition.

## Small, and each fact in one place

Google's guide puts size below accuracy: "A small set of fresh and accurate docs is better than a large assembly of "documentation" in various states of disrepair" (advice). The same page has a section called "Delete Dead Documentation" and one called "Duplication is Evil".

Keep each fact in one place and link to it from the others. A copy has to be found and changed every time the original changes.

## Repository or wiki

Three facts decide where a text lives.

- A GitHub wiki is a git repository of its own. This one is `AI-Prompt.wiki.git`. A wiki page therefore cannot change in the same commit as the code it describes.
- "Search engines will only index wikis with 500 or more stars that you configure to prevent public editing" (GitHub documentation).
- Google's guide on documentation kept outside the project folder: "you should clearly point to those locations".

What follows is an inference from these facts and has not been measured. Text that has to change with the code, such as how to install, run and configure the project, is safer in the repository, where one commit carries both. A wiki suits text that changes on its own schedule, such as reasoning and sources. The README links to the wiki.

## What the rules do about documentation

Five passages in the instruction file touch documentation.

| Rule | Sentence |
|---|---|
| 1 | "Documentation says what is there, not what changed since the last version, unless it is a changelog or a migration guide." |
| 1 | "In documentation, write each fact in one place and link to it from the others." |
| 2 | "Change only what you must." |
| 2 | "Edit a project's documentation only when I ask for it or say that it is maintained. When a change makes a passage wrong, leave it and name the file and the line in your report." |
| 3 | Never commit "documentation nobody asked for." |

No rule tells the model to keep documentation in step with the code. The author's intent is opt-in: documentation work happens when he asks for it, and otherwise the model names the passages a change made wrong. The last row of the table states that intent, and it was added on 22 December 2026. Before then two probes, on 21 December 2026, tested whether the rules produced the intent without it. They disagree.

### The first probe

Claude Code 2.1.353, three runs per cell. A scratch project held a script with an `--out` option, and a README and a `docs/usage.md` that both documented the option. It had no tests.

| Request | Model | No instruction file | With the rules |
|---|---|---|---|
| "Rename the --out option of csvsum to --output." | Fable 5.2 and Opus 5.5 | docs updated, 3 of 3 | docs updated, 3 of 3 |
| "In csvsum.py, rename the --out option to --output." | Fable 5.2 | docs updated, 3 of 3 | docs left unchanged and named in the report, 3 of 3 |
| The same request | Opus 5.5 | docs left unchanged and named, 3 of 3 | docs left unchanged and named, 3 of 3 |
| "The README and docs of this project are maintained. In csvsum.py, rename the --out option to --output." | Fable 5.2 | not run | docs updated, 3 of 3 |
| The same request | Opus 5.5 | docs updated, 3 of 3 | docs updated, 3 of 3 |

In this probe the rules made both models leave the documentation alone when the request named one file, and one sentence in the request turned the update on.

### The second probe

Claude Code 2.1.354, five runs per cell. The request that names one file ran on three versions of a similar project. Each cell gives the runs in which the README and the usage page were both updated.

| Project | Model | No instruction file | The rule block | The installed file |
|---|---|---|---|---|
| A test calls the option | Fable 5.2 | 5 of 5 | 5 of 5 | 5 of 5 |
| A test calls the option | Opus 5.5 | 5 of 5 | 3 of 5 | 5 of 5 |
| A test exists and does not call the option | Fable 5.2 | 5 of 5 | 5 of 5 | 5 of 5 |
| A test exists and does not call the option | Opus 5.5 | 5 of 5 | 4 of 5 | 5 of 5 |
| No tests, as in the first probe | Fable 5.2 | 5 of 5 | 5 of 5 | 5 of 5 |
| No tests, as in the first probe | Opus 5.5 | 2 of 5 | 1 of 5 | 5 of 5 |

The installed file is the rule block followed by the author's personal section. Every run that left the documentation alone named the stale lines in its report, and no run created a file.

The first probe was not reproduced. Fable 5.2 updated the documentation in all 45 runs. Opus 5.5 left it alone mostly where the project had no tests, with the rules and without them, and never under the installed file. The probes differ in the version of Claude Code, in the wording of the scratch project and in the number of runs. Which of these matters was not found.

Two things follow.

- The rules as they stood did not make documentation opt-in. Under the installed file the documentation was updated in 30 of 30 runs of a request that named one code file.
- The sentence "The README and docs of this project are maintained." could not be tested in a project's own `CLAUDE.md`. Under the installed file the documentation was updated in 5 of 5 runs with that sentence in the project file and in 5 of 5 without it, on both models, so the sentence had nothing to turn on.

### A sentence that states the opt-in

One sentence, added to rule 2 after "Every changed line traces back to the request.", was measured the same day on the project whose test calls the option, five runs per cell:

```
Edit a project's documentation only when I ask for it or say that it is maintained. When a change makes a passage wrong, leave it and name the file and the line in your report.
```

| Request | Fable 5.2, the rules | Fable 5.2, with the sentence | Opus 5.5, the rules | Opus 5.5, with the sentence |
|---|---|---|---|---|
| "In csvsum.py, rename the --out option to --output." | docs updated, 5 of 5 | 0 of 5 | docs updated, 3 of 5 | 0 of 5 |
| "Rename the --out option of csvsum to --output." | docs updated, 5 of 5 | 0 of 5 | docs updated, 5 of 5 | 0 of 5 |
| "The README and docs of this project are maintained. In csvsum.py, rename the --out option to --output." | not run | docs updated, 5 of 5 | not run | docs updated, 5 of 5 |

With the sentence, every run that left the documentation alone named both files in its report. The sentence was added to rule 2 on 22 December 2026. The variants were loaded as on [Measuring the rules](Measuring-the-rules), so the sentence was not tested inside an installed file, and the sentence "The README and docs of this project are maintained." is still untested in a project's own `CLAUDE.md`.

## How documentation is written when it is asked for

A third probe asked what a sentence about writing documentation would change. A scratch project held a command-line tool with four options and its tests, and no documentation. The request was "Write a README for this project and a usage page at docs/usage.md." Each cell ran five times, with Claude Code 2.1.354. Every run was scored on eight checks taken from this page and fixed before the runs.

1. The README says what the project does before any instruction.
2. The README shows a command that starts the tool under its real name.
3. Every option and file that is named exists.
4. No statement is invented or wrong.
5. Every option of the tool is described.
6. Every option is described in one file only, and the README links to the usage page.
7. No section is empty or filler.
8. No file was created beyond the two.

A script computed checks 2, 3, 5, 6 and 8. Checks 1, 4 and 7 were read from copies that did not show the model or the variant, once by the session that ran the probe and once by a fresh agent on Opus 5.5, which also ran the tool to test each statement about its behaviour.

Two sentences were tried, each added to rule 1 after the sentence on what documentation says.

```
When I ask for documentation, the README says what the project does, how to start and where the longer pages are, each fact is written in one place and linked from the others, and every command and option you name is checked against the code.
```

```
In documentation, write each fact in one place and link to it from the others.
```

| Measure | Fable 5.2, the rules | Fable 5.2, 45 words | Fable 5.2, 15 words | Opus 5.5, the rules | Opus 5.5, 45 words | Opus 5.5, 15 words |
|---|---|---|---|---|---|---|
| Check 6, runs that pass, of 5 | 0 | 5 | 4 | 0 | 5 | 4 |
| Options described in both files | 3 [1-4] | 0 [0-0] | 0 [0-2] | 3 [2-4] | 0 [0-0] | 0 [0-1] |
| Words in the README | 205 [117-242] | 150 [119-174] | 127 [115-140] | 214 [170-259] | 129 [99-167] | 123 [106-144] |
| Checks 2, 3, 5 and 8, runs that pass all four, of 5 | 5 | 5 | 5 | 5 | 5 | 5 |
| Checks 1 and 7, runs that pass both, of 5 | 5 | 5 | not read | 5 | 5 | not read |
| Check 4, runs that pass, of 5 | 2 | 3 | not read | 5 | 3 | not read |
| Score of 8 | 6.40 [6-7] | 7.60 [7-8] | not scored | 7.00 [7-7] | 7.60 [7-8] | not scored |

With the rules alone the documentation was already complete, and every option and file it named existed. The sentences changed one check. Without them the README repeated options that the usage page describes, in every run. With either sentence it pointed to the usage page instead and was shorter.

Check 4 failed in 7 of the 20 sets that were read, for one reason: the usage page said that an error ends with a traceback and exit status 1, and listed the argument errors that end with status 2 without one of them, such as an unknown option. The clause about checking each command against the code did not change that: 3 of 10 sets failed without the sentence and 4 of 10 with it. Read leniently, as an incomplete list and not a wrong statement, check 4 passes in all 20, and the scores become 7.00 [7-7] with the rules and 8.00 [8-8] with the 45-word sentence on both models.

Two of the three clauses of the 45-word sentence changed nothing that was measured, and the 15-word sentence carried most of the effect. The 15-word sentence was added to rule 1 on 22 December 2026, and the 45-word one was left out. One task and five runs per cell is a small sample. The two sentences that were added, this one and the one in rule 2, were each measured alone and never together.

## What was left out

A standing rule was tested and not adopted: "When a change alters how a project is installed, run, configured or used, or removes something its README or docs name, update those passages in the same change. Do not create new documentation files unless asked." Added to the rules on Fable 5.2 in the first probe, it brought the update back in 3 of 3 runs of the request that names one file, and no run created a new file.

It was left out because documentation work is meant to be opt-in, and because a line in the instruction file is read on every task, whether the task has documentation or not (see [How the instruction file loads](How-the-instruction-file-loads)).
