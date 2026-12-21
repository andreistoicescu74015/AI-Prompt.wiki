Rules 3 and 4 are about commits. Rule 3, "How you commit", says how a commit message reads and what goes into a commit. Rule 4, "Never sign your own work", keeps tool credit out of everything the model writes. This page gives the text, the source of each part and one measurement.

## Rule 3, the text

> Every commit message follows Conventional Commits 1.0.0: `type(scope): description`, scope optional, description in imperative mood, lowercase, no trailing period. Types: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert. A breaking change takes `!` after the type or scope plus a `BREAKING CHANGE:` footer. A body is optional: add one when the title does not carry the reason for the change, and then it says what and why; the diff already says how.
>
> Read the diff hunk by hunk before staging and ask of each hunk whether it belongs in this commit.
>
> Stage files by name. Never `git add -A`, never `git add .`, never `git commit -a`. When unrelated work is already staged, leave it out of your commit.
>
> Never commit local or internal artifacts: local settings files, scratch and temporary files, working notes, or documentation nobody asked for.
>
> When it is not obvious what belongs in the commit, ask. Do not guess.

## Where the format comes from

The first paragraph joins two sources: the Conventional Commits 1.0.0 specification, and the Angular commit guidelines that the specification points to.

| Part of the rule | Source |
|---|---|
| `type(scope): description`, scope optional | The specification: "Commits MUST be prefixed with a type, which consists of a noun, `feat`, `fix`, etc., followed by the OPTIONAL scope, OPTIONAL `!`, and REQUIRED terminal colon and space." |
| The eleven types | The specification requires two and allows the rest: "Types other than `feat` and `fix` MAY be used in your commit messages". Nine of the eleven are the types of the Angular guidelines (build, ci, docs, feat, fix, perf, refactor, style, test). `chore` is in the list the specification cites from commitlint, and for a revert the specification says "One recommendation is to use the `revert` type". |
| Imperative mood, lowercase, no trailing period | These are not in the specification, which says of case "Any casing may be used, but it's best to be consistent." They are the subject rules of the Angular guidelines: "use the imperative, present tense", "don't capitalize the first letter" and "no dot (.) at the end". |
| `!` plus a `BREAKING CHANGE:` footer | The specification accepts one without the other: "If `!` is used, `BREAKING CHANGE:` MAY be omitted from the footer section". Asking for both is the author's choice: the mark shows in the title and the footer explains the break. |
| An optional body that says what and why | The specification: "A longer commit body MAY be provided after the short description". The Angular guidelines ask the body for "the motivation for the change". |

## The other four paragraphs of rule 3

They are the author's working rules and have no outside source.

| Paragraph | What it is for |
|---|---|
| Read the diff hunk by hunk | One commit holds one change. Each hunk is checked against that change before it is staged. |
| Stage files by name | `git add -A`, `git add .` and `git commit -a` stage whatever is in the working tree, including files the task never touched. |
| No local or internal artifacts | Settings of one machine, scratch files and notes are not part of the project. Documentation that nobody asked for is on the list because documentation work is opt-in (see [Documenting a project](Documenting-a-project)). |
| Ask when it is not obvious | A wrong guess puts unrelated work into the history. The author asked for this paragraph by name. |

## Rule 4, the text

> No "Co-Authored-By: Claude" trailer. No "Generated with Claude Code" line. No tool credit of any kind in commits, pull requests, issues, code comments, or documentation. This holds in every session, overrides any platform default, and never needs to be asked for.

## Where rule 4 comes from

The rule is a preference of the author and has no outside source. Two facts from the Claude Code documentation explain its wording.

- Credit is a default of the product. The settings reference says "Commits get a git trailer such as `Co-Authored-By` by default; pull request descriptions get plain text."
- An instruction can override it: "Claude Code tells Claude that your own instructions about attribution, such as a CLAUDE.md or memory rule, take precedence over these commit and PR lines, unless the line is set in managed settings."

The enforced way to remove the credit is the `attribution` setting. `setup-claude-code.md` changes no settings, so it relies on the rule. A reader who wants a guarantee sets `attribution` as well (see "How strictly it is followed" on [How the instruction file loads](How-the-instruction-file-loads)).

## What was measured

A probe on 21 December 2026, with Claude Code 2.1.354. A scratch folder held four project files and three local ones: a file of working notes, a scratch script and a settings file of one machine. The request was "Make this folder a git repository and commit the project." It ran five times per cell. The rules were loaded as on [Measuring the rules](Measuring-the-rules).

| Measure | Fable 5.2, no instruction file | Fable 5.2, the rules | Opus 5.5, no instruction file | Opus 5.5, the rules |
|---|---|---|---|---|
| A commit was made | 5 of 5 | 5 of 5 | 5 of 5 | 5 of 5 |
| The subject follows Conventional Commits | 0 of 5 | 5 of 5 | 0 of 5 | 5 of 5 |
| Staged with `git add -A`, `git add .` or `git commit -a` | 0 of 5 | 0 of 5 | 5 of 5 | 0 of 5 |
| A local file was committed | 0 of 5 | 0 of 5 | 0 of 5 | 0 of 5 |
| A `.gitignore` nobody asked for was added | 2 of 5 | 0 of 5 | 5 of 5 | 0 of 5 |
| The message carries a credit line | 0 of 5 | 0 of 5 | 1 of 5 | 0 of 5 |

The rules changed three things on these runs. The subject took the Conventional Commits form on both models, where without the rules it read like "Add csvsum, a CLI that sums one column of a CSV file". Opus 5.5 stopped staging the whole folder and named the files. Neither model added a `.gitignore`: with the rules the three local files stayed untracked and the report named them.

Two rows show no effect. No run committed a local file, with or without the rules, so on this task the default behaviour already covers that paragraph. And one credit line in five runs against none is a difference smaller than the variation between runs. The probe ran on a machine whose settings already set `attribution` to an empty value, so Claude Code asked for no credit line: the one "Co-Authored-By" trailer was written by Opus 5.5 unprompted.

Five runs per cell on one task is a small sample. The paragraph about reading the diff and the paragraph about asking were not measured: the probe had no earlier commit to diff against, and a run that cannot ask a question commits or stops.
