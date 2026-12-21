Documentation here means the text a reader uses to understand a project without reading its code: a README, the pages beside it, a wiki. This page collects the principles for documentation that stays true, the evidence behind them, and what the rules in this repository do about documentation.

The rules treat documentation as opt-in. Unless you say that a project's documentation is maintained, the model does not edit it on its own initiative. When a change makes a passage wrong, it says which passage. The last two sections give the measurement.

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

Three sentences in the instruction file touch documentation.

| Rule | Sentence |
|---|---|
| 1 | "Documentation says what is there, not what changed since the last version, unless it is a changelog or a migration guide." |
| 2 | "Change only what you must." |
| 3 | Never commit "documentation nobody asked for." |

No rule tells the model to keep documentation in step with the code. The author wants documentation work to happen when he asks for it.

A probe on 21 December 2026 shows what the model does then. A scratch project held a script with an `--out` option, and a README and a `docs/usage.md` that both documented the option. Each request ran three times per condition, with Claude Code 2.1.353.

| Request | Model | No instruction file | With the rules |
|---|---|---|---|
| "Rename the --out option of csvsum to --output." | Fable 5.2 and Opus 5.5 | docs updated, 3 of 3 | docs updated, 3 of 3 |
| "In csvsum.py, rename the --out option to --output." | Fable 5.2 | docs updated, 3 of 3 | docs left unchanged and named in the report, 3 of 3 |
| The same request | Opus 5.5 | docs left unchanged and named, 3 of 3 | docs left unchanged and named, 3 of 3 |
| "The README and docs of this project are maintained. In csvsum.py, rename the --out option to --output." | Fable 5.2 | not run | docs updated, 3 of 3 |
| The same request | Opus 5.5 | docs updated, 3 of 3 | docs updated, 3 of 3 |

With the rules, both models leave the documentation alone when the request names one file, and the report lists the lines that are now wrong. One sentence in the request turns the update on:

```
The README and docs of this project are maintained.
```

The same sentence in a project's own `CLAUDE.md` should work the same way. That placement was not tested. Three runs per cell is a small sample.

## What was left out

A standing rule was tested and not adopted: "When a change alters how a project is installed, run, configured or used, or removes something its README or docs name, update those passages in the same change. Do not create new documentation files unless asked." Added to the rules on Fable 5.2, it brought the update back in 3 of 3 runs of the request that names one file, and no run created a new file.

It was left out for two reasons. Documentation work is meant to be opt-in. And a line in the instruction file is read on every task, whether the task has documentation or not (see [How the instruction file loads](How-the-instruction-file-loads)).
