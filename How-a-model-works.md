Eight properties of a language model explain most of the advice on the other pages. Each section gives the property, its source, and what it changes in how you work.

## It predicts the next token

Anthropic's glossary says models like Claude "are pretrained to predict the next word, given the previous context of text in the document." The unit is the token, which "can correspond to words, subwords, characters".

What it changes: the answer is a likely continuation of what you wrote. A vague request gets the most common answer to requests like it. See [Writing a request](Writing-a-request).

## It knows only what is in the context window

The glossary calls the context window a "working memory", separate from the data the model was trained on. The Claude Code docs add that "The model doesn't remember anything between requests, so Claude Code re-sends the full context".

What it changes: your conventions, yesterday's decision and the file you have open do not exist for the model unless they are in the context. Every request reads the whole context again, and that is where the cost comes from. See [How the instruction file loads](How-the-instruction-file-loads) and [Cost](Cost).

## More context is not better

Anthropic's context window page says "more context isn't automatically better." Two measurements agree. With 500 instructions in one prompt, the best of 20 models followed 68% (Jaroslawicz et al., arXiv 2507.11538). When one instruction arrived spread over several turns, performance fell by 39% on average (Laban et al., arXiv 2505.06120).

What it changes: keep the instruction file short, give one complete brief, and clear the session between unrelated tasks.

## Fluent is not correct

Anthropic's guide on hallucinations opens with: "Even the most advanced language models, such as Claude, can sometimes generate text that is factually incorrect or inconsistent with the given context." The wrong sentence reads as smoothly as the right one.

What it changes: say what the model should do when a fact is missing. The guide's first strategy is to "Allow Claude to say 'I don't know'", and its next two are to ask for direct quotes and for a source for each claim. Verify yourself whatever the result depends on.

## It tends to agree with you

Told the same conflict from either side, the 11 models in one study told both sides they were not in the wrong in 48% of cases (measured; Cheng et al., arXiv 2505.13995).

What it changes: when you want a judgment, leave out whose idea it is and ask for the strongest case against it.

## It checks its own work poorly without outside evidence

Without external feedback, models struggle to correct their own reasoning (measured on 2023 models; Huang et al., arXiv 2310.01798). The mistakes of different models grow more alike as the models get stronger (measured; Goel et al., arXiv 2502.04313).

What it changes: a test that ran, a total you recomputed or a source you opened counts as a check. A second answer from the same model counts for little. See [Delegating to subagents](Delegating-to-subagents) for review by a second agent.

## The same input can give different output

The glossary says "Even with temperature set to 0, the results will not be fully deterministic, and identical inputs might produce different outputs".

What it changes: judge a prompt or a rule over several runs. `check-claude-code.py` runs each condition several times for this reason.

## How much it reasons is a setting

Effort controls how much the model thinks and how many tool calls it makes. Anthropic's effort page says "Effort is a behavioral signal, not a strict token budget."

What it changes: effort is the main trade between quality, time and tokens. See [Cost](Cost).
