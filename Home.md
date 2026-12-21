The repository holds two things. `setup-claude-code.md` is a prompt that installs five rules as `~/.claude/CLAUDE.md`, the file Claude Code loads in every session. `check-claude-code.py` runs the same prompt with and without that file and counts how often the output breaks the rules.

This wiki explains why the rules say what they say, and what is known about writing requests, delegating work to subagents and keeping token use down in Claude Code.

## How to read the pages

Each claim carries one of two labels.

- Measured: someone ran an experiment and published a number. The page gives the source and its date.
- Advice: a vendor or an author recommends it and publishes no measurement.

The Claude Code documentation pages carry no date. They were read on 1 December 2026 with Claude Code 2.1.333, and again on 21 December 2026 with Claude Code 2.1.353. Behaviour that depends on the version can change after that.

## Words used on every page

| Word | Meaning |
|---|---|
| Token | The unit a model reads and writes. A token is a short piece of text, often part of a word. Usage limits and prices count tokens. |
| Context window | Everything the model can see during one request: the instructions, the conversation so far, the files it has read. |
| Session | One conversation with Claude Code, from start until you clear or close it. |
| Instruction file | A `CLAUDE.md` file. Claude Code loads it at the start of a session. |
| Subagent | A second copy of the model that the main conversation starts for one task. It works in its own context window and sends back a summary. |
| Fork | A subagent that starts with a copy of the whole conversation instead of an empty context. |
| Effort | A setting that controls how much the model reasons before it answers. Higher effort uses more tokens. |
| Prompt cache | A copy of the already processed start of a request, kept by the server for a few minutes or an hour. Reading from it costs less than processing the text again. |

## Pages

| Goal | Page | What it covers |
|---|---|---|
| Understand the model | [How a model works](How-a-model-works) | Eight properties of a language model and what each changes in how you work. |
| Write a request | [Writing a request](Writing-a-request) | What a request contains, how to accept or correct a result, and what to leave out. |
| Orchestrate | [Delegating to subagents](Delegating-to-subagents) | When to use more than one agent, the ways Claude Code offers, how to split the work, what to put in a brief and how to check what comes back. |
| Orchestrate | [Review by a second agent](Review-by-a-second-agent) | What a fresh reviewer adds, what is measured about it, and how to run one. |
| Use it efficiently | [Cost](Cost) | Effort, the prompt cache, long sessions, and what an instruction file cannot change. |
| Use it efficiently | [How the instruction file loads](How-the-instruction-file-loads) | Who receives the file, how strictly it is followed, how long it should be, and how to measure a rule. |
| Document a project | [Documenting a project](Documenting-a-project) | Principles for documentation that stays true, the evidence behind them, and what the rules do about documentation. |
| The rules here | [Where rule 1 comes from](Where-rule-1-comes-from) | The writing rules, their sources, and what was left out. |
| The rules here | [Where rule 5 comes from](Where-rule-5-comes-from) | The rule on working with more than one agent, the reason for each paragraph, and what was left out. |
