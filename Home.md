The repository holds two things. `setup-claude-code.md` is a prompt that installs a set of rules as `~/.claude/CLAUDE.md`, the file Claude Code loads in every session. `check-claude-code.py` runs the same prompt with and without that file and counts how often the output breaks the rules.

This wiki explains why the rules say what they say, and what is known about writing requests, delegating work to subagents and keeping token use down in Claude Code.

## How to read the pages

Each claim carries one of two labels.

- Measured: someone ran an experiment and published a number. The page gives the source and its date.
- Advice: a vendor or an author recommends it and publishes no measurement.

The Claude Code documentation pages carry no date. They were read on 1 December 2026, with Claude Code 2.1.333. Behaviour that depends on the version can change after that.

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

1. [How the instruction file loads](How-the-instruction-file-loads): who receives it, how strictly it is followed, how long it should be, and how to measure a rule.
2. [Writing a request](Writing-a-request): what a request contains, how to accept or correct a result, and what to leave out.
3. [Delegating to subagents](Delegating-to-subagents): what a subagent sees, what it costs, when it pays, and how review by a second agent fails.
4. [Cost](Cost): effort, the prompt cache, long sessions, and what an instruction file cannot change.
5. [Where rule 1 comes from](Where-rule-1-comes-from): the writing rules, their sources, and what was left out.
6. [Open proposal](Open-proposal): changes to the rules that are written and not yet applied.
