What each of the five rules in `setup-claude-code.md` asks for, where it comes from and how you can tell that it works. The text of the rules is in that file.

## Rule 1: how you write

It asks for plain text written for one reader: the point first, the same word for the same thing, facts instead of praise, and only characters that can be typed by hand. It comes from [blader/humanizer](https://github.com/blader/humanizer) 5.0.2, which rewrites a finished text, while rule 1 applies as the model writes. The ban on typographic characters is the author's own: "Use only characters I can type when I edit the file by hand".

It works when a reply has no long dashes, curly quotes, emoji, bold or horizontal rules, opens with the decision and ends without an offer of more work. A heading such as `## What I Learned From the Study Group` becomes `## What I learned from the study group`, and `- **Speed:** it is fast.` becomes `- Speed: it is fast.`

## Rule 2: how you think

It asks for one line that names the riskiest assumption before work starts, a definition of done, the smallest change that solves the problem and evidence before a claim that something works. Asked for an opinion, the model gives a verdict, the strongest case against it and what would change its mind. Three paragraphs come from the `CLAUDE.md` of [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills), the rest from the author.

It works when every reply opens with a line that starts with "Assumption:", a change touches only the lines the request needs, and a report marks each check as pass, fail or not verifiable.

## Rule 3: how you commit

It asks for commit messages in the form of Conventional Commits 1.0.0, such as `fix(parser): accept dates without a year`, and for files staged by name instead of `git add -A` or `git add .`. When it is not obvious what belongs in a commit, the model asks.

It works when every subject in `git log` has a type, is lowercase, is in the imperative and has no period at the end, and a commit holds only the files of its change.

## Rule 4: never sign your own work

It asks for no "Co-Authored-By: Claude" trailer, no "Generated with Claude Code" line and no other tool credit in commits, pull requests, issues, code comments or documentation. It is the author's preference, and it overrides a default of the product. The documentation says an instruction can do that: "Claude Code tells Claude that your own instructions about attribution, such as a CLAUDE.md or memory rule, take precedence over these commit and PR lines, unless the line is set in managed settings." The `attribution` setting is the enforced way, and the setup prompt changes no settings.

It works when `git log` shows no such trailer and a pull request has no such line.

## Rule 5: how you work with more than one agent

It asks for one conversation by default, and for subagents only where the work is independent and mostly reading. A subagent gets the goal, what is out of scope, the checks its answer must pass and a request to mark what it could not confirm. The model checks a finding before it relies on it, keeps subagents on Fable or Opus, starts no review on its own and says at the end which agents ran. It comes from Anthropic's guidance and the studies cited on [Home](Home).

It works when every subagent call names its model, the brief states the checks and the reply ends with a line on which agents ran and on which model.

## What was checked

In December 2026 the same requests ran five times with the rules and five times without, on Fable 5.2 and Opus 5.6.

- Rule 1: without the rules both models used bold, horizontal rules and typographic quotes. With the rules almost none were left. Opus 5.6 still sometimes puts a horizontal rule between a text and its own notes.
- Rule 2: the "Assumption:" line opened every run with the rules and none without. The other paragraphs were not checked.
- Rule 3: every commit subject followed Conventional Commits with the rules and none without. Staging by name was shown on Fable 5.2 only, because Opus 5.6 did not stage the whole folder without the rules either.
- Rule 4: not shown. Neither model added a credit line, with or without the rules.
- Rule 5: with the rule every subagent call named its model and every reply said which agents ran. Without it none did.

The runs appended the rules to the system prompt, which is not how Claude Code loads an installed `CLAUDE.md`, so they compare the rules with no rules and do not measure the installed file. With the rules the models used about twice the output tokens on the test tasks. The counts and the method are in the history of this wiki, at revision `00dfcef`.

## What the rules leave out

- An instruction to re-check one's own work: the Opus 5 guide says such instructions "compound with the model's own behavior and add cost without improving results."
- A rule about documentation: without one, Fable 5.2 updated the documentation in the same change every time, which is what the author wants.
- A paragraph against committing local files: no run committed one, with or without it.

## How to check again

Most checks cost nothing, because the signs show in ordinary work: you read a reply or `git log`.

After a new model or a change to a rule, start a session in a scratch folder with a few files, ask for a small rename and then for a commit, and look for the signs of rules 1 to 4. Rule 5 needs its own request, one that asks for subagents. In December 2026 each of these requests cost between 0.20 and 1.20 USD, depending on the model.

That shows a rule is followed, not that it is needed. To see what the model does without the rules, send the request again with `CLAUDE_CODE_DISABLE_CLAUDE_MDS=1` set, which keeps every `CLAUDE.md` and the auto memory out. The [README](https://github.com/andreistoicescu74015/AI-Prompt#readme) describes the script that counts forms.
