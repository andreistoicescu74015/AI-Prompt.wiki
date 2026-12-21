A request to a model works like a specification handed to a colleague who has seen nothing of your project. This page describes what to put in it, what to do with the answer, and what to leave out.

The four letters of CORT (context, objective, requirements, target output) come from a prompt engineering module in Roweb's training on software development with AI. The acceptance criteria, the rule for missing information and the steps after the answer come from Viorel Spinu's course on working with AI (version 5.0, 11 July 2026, lessons 3 to 15). The evidence tables come from the papers and vendor guides named in them.

For studying from course material, the tutor profile in `setup-notebook-for-student.md` has its own commands. This page covers the rest: code, documents, research and decisions.

## At a glance

```
before          1 context  2 objective  3 requirements  4 form  5 checks  6 missing information
small request   only 2 and 5
large task      the gaps and assumptions, an approved spec, then the work in stages
after           7 acceptance  8 targeted correction  9 new conversation
an opinion      no author, for and against, the strongest objection
```

## Before you send

| Part | What you write | Question to check it |
|---|---|---|
| 1. Context | Who uses the result and what exists already. For code: the files, the conventions, what must stay untouched. | What would a new colleague ask before starting? |
| 2. Objective | One sentence, phrased as a result: "the function passes the tests", where "look at the function" names no result. | What does finished look like? |
| 3. Requirements | The limits that change the result, with the reason when it is not obvious. | What would the model not guess? |
| 4. Form | What you receive: only code, a table, numbered steps, a file. | What will you do with it next? |
| 5. Checks | What you verify at the end, as things you can see: a test that passes, a total that adds up, a source you can open. | How would you find out it is wrong? |
| 6. Missing information | What the model does when it lacks a fact: it asks, or it writes "missing". | What must it not invent? |

An example:

```
Context: a numerical methods lab notebook with NumPy. We write the LU factorisation by hand, without SciPy.
Objective: lu_pivot(A) returns P, L, U with P A = L U.
Requirements: NumPy only, no np.linalg inside the function. One-line comments, only where they explain why.
Form: the cell with the function, then the test cell. No text around them.
Accept if: on three random 5x5 matrices and on one with a zero in the top left corner, the norm of
P A - L U is under 1e-12, and L has 1 on the diagonal.
Missing information: if the task statement leaves something open, ask before you write.
```

For a small request, the objective and one check are enough. Add the rest when the answer comes back different from what you wanted, and add exactly what was missing. A request sent again unchanged makes the model guess again. The shortcut of two parts is the author's own and appears in neither course.

In Claude Code, part of steps 1, 3 and 6 is written once, in `CLAUDE.md`. The request then carries the objective, the checks and the files it is about.

## A large task

Give the whole brief in the first message. Laban et al. simulated more than 200,000 conversations and found that when the same instruction arrived spread over several turns, performance fell by 39% on average across six generation tasks (measured; "LLMs Get Lost In Multi-Turn Conversation", arXiv 2505.06120, 9 May 2025). The figure describes their experiment, with their tasks and models.

Before the work starts, ask for the gaps:

```
Before you begin, say what information you lack and which part of the result each item would change.
Where you can continue without me, write the assumption. Do not start the work.
```

Answer the items that change the result and approve the assumptions. If the model asks about every detail, ask for the questions grouped by the part of the result each one changes. Then ask for the specification:

```
Write the specification in five lines: what you deliver and for whom, from which sources, by which
checks I verify it, how you mark missing information, which assumptions I have to approve.
Wait for my confirmation.
```

The Claude Code best practices page gives the same advice for large features: have the model interview you, write a spec, then start a fresh session to build it.

Split the execution into stages only where one stage needs the result of the one before. Between stages, verify something you can see.

For work that runs over several sessions, keep one file with the approved decisions and have the model update it after each approved step, with the reason for each change. Spinu's lesson 14 calls this file a source of truth and uses it to keep a long story consistent. The Claude Code best practices page uses `SPEC.md` the same way: a fresh session builds from it, "so the build begins with a clean context and a written definition of done."

Give an example when a rule is easier to show than to describe: a tone, a structure, a classification. Start without one. Add one when you see what the model missed, and say what to take from it, because the model can treat any detail of the example as a rule (Spinu's course, lesson 7). Anthropic's prompting guide starts from the other end and recommends three to five examples for best results. Both are advice, and neither comes with a measurement.

## After the answer

Acceptance. Each check gets a verdict with its evidence next to it:

```
Compare the result with the checks. For each one: the evidence, then pass, fail or cannot verify.
Do not change anything yet.
```

Verify the evidence that matters yourself: run the test, redo the sum, open the passage. Two identical answers can repeat the same mistake. The model prepares the acceptance and you give the verdict.

Correction. Name the place, the deviation, the right value and what stays:

```
In <place>, <what is wrong>. The correct value is <value>, from <source>. Fix this and what depends on it.
Keep the rest unchanged. Then check the failed item again.
```

Correct one deviation at a time. When a correction makes the result drift, go back to the last version you approved and correct from there. Spinu's lessons 13 and 15 give the reason for a series of images: a drifted frame used as the new base carries its error into every later frame. In Claude Code, `/rewind` "roll[s] the code, the conversation, or both back to an earlier prompt" (best practices page).

A new conversation. Start one when the goal has changed, when two rules contradict each other, when the model keeps returning to the same wrong assumption, or when it is no longer clear which version you approved. Carry over the goal, the sources, the checks, the approved decisions and the questions still open. The Claude Code best practices page gives a concrete trigger (advice): "after two failed corrections run `/clear` and write a better prompt instead of a third."

## Asking for an opinion

Do not say the idea is yours. Ask in one message for the case for and against, then the strongest objection:

```
Evaluate this proposal: <the proposal>. Give the arguments for and against, each with the evidence
to check. Which is the strongest objection, and what evidence would weaken it?
```

| Claim | Kind | Source |
|---|---|---|
| Given the same moral conflict told from either side, the 11 models tested told both sides they were not in the wrong in 48% of cases. | measured | Cheng et al., "ELEPHANT", arXiv 2505.13995, 20 May 2025 |
| Five AI assistants consistently showed sycophancy, answers that match the user's beliefs over truthful ones, across four free-form text-generation tasks. | measured | Sharma et al., "Towards Understanding Sycophancy in Language Models", arXiv 2310.13548, 20 October 2023 |
| "existing mitigation strategies for sycophancy are limited in effectiveness" | measured | Cheng et al., same paper |

The last row sets the limit of this section: wording the question neutrally removes one cue, and the paper found the existing mitigations limited.

## What to leave out

| What | Why |
|---|---|
| A title: "you are a senior programmer" | A title adds no facts. On graduate-level questions, an expert persona matched to the subject had no significant effect on accuracy for five of the six models tested (measured; Basil et al., arXiv 2512.05858, 5 December 2025). A sentence that states the responsibility does change behaviour: in Anthropic's tests, "You are the owner and long-term maintainer of this codebase" raised the share of runs that consolidated duplicated code from under 10 percent to about 75 percent (measured; Fable 5.2 prompting guide). |
| A magic phrase: "take a deep breath and work step by step" | The gain was measured on PaLM 2 in 2023: 80.2% on GSM8K against 71.8% for "Let's think step by step" (measured; Yang et al., "Large Language Models as Optimizers", arXiv 2309.03409, 7 September 2023). For reasoning models OpenAI's guide says "Keep prompts clear and direct" and "Avoid chain-of-thought prompts" (advice). Test the effect on the model you use. |
| A request to write out its reasoning: "show all your reasoning" | Ask for a short explanation of the result. Roweb's module advises "Ask AI to explain its choices", which works in that short form. For the full reasoning, the Fable 5.2 guide says: "If your prompts, skills, or tool descriptions ask the model to write out its reasoning in the response, remove those instructions." Such a request can be declined with the refusal category `reasoning_extraction` (documented behaviour). |
| All the context you have | Relevant, ordered context helps. Duplicates and outdated material take attention away from it (advice, Spinu's course). Roweb's module says the opposite, "More context always produces better, more predictable results." The Claude Code best practices page sides with Spinu: every line of an instruction file "takes a little of Claude's attention on *every* task, whether it's relevant or not." |
| The requirements spread over several messages | See the 39% figure above. Give one complete brief, then split only the execution. |

## What rule 2 asks of the model

Three paragraphs in rule 2 of the instruction file turn steps from this page into things the model does without being asked. [Where rule 2 comes from](Where-rule-2-comes-from) covers the whole rule.

| Rule 2 says | Step on this page |
|---|---|
| "When a task has stated checks, report each one as pass, fail or not verifiable, with the command output or the quoted passage beside it." | Acceptance |
| "When I ask what you think of a proposal, give your verdict, then the strongest case against it and the evidence that would change your mind, whoever proposed it. Change the verdict for new evidence, not because I pushed back." | Asking for an opinion |
| "When the same correction has failed twice, say that a new session would do better and list what to carry into it: the goal, the sources, the checks, the decisions and the open questions." | A new conversation |

The rule does not tell the model to rerun a failed check after a correction. The Opus 5 guide says instructions to re-check "compound with the model's own behavior and add cost without improving results."
