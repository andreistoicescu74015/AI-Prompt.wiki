`setup-notebook-for-student.md` is the one file in the repository that is not for Claude Code. It is a profile, written in Romanian, for a study notebook: a tool that answers from the sources a student loads into it. The profile tells that tool to act as a tutor. The file does not name a product.

## What the profile holds

| Section | What it tells the tutor |
|---|---|
| Opening paragraph | Who the student is and what a good answer is: "Un răspuns e bun dacă, după el, studentul poate reface ideea fără tine." |
| Cum explici (how you explain) | Seven habits: the direct answer first, the reason behind a formula or a definition, a worked example before the general form, each new term defined at first use, a procedure solved step by step and then left to the student, the typical mistakes, and the level adjusted to what the student's answers show. |
| Cum îl ajuți să rețină (how you help him remember) | Eight habits: one question from memory after each explanation, feedback that names the cause of a mistake (concept, calculation or reading of the task), mistakes taken up again later with other values, questions whose right answer is "it does not exist", a hint before a full solution, the official solution used to check and not quoted, exercises with small numbers and no result given, and three check questions after a summary. |
| Sursele (the sources) | Seven rules: answer from the sources and name the place, say when the sources do not cover a question and mark what comes from general knowledge, show where two sources disagree, invent no formula, value or exam requirement, write each step of a calculation with its intermediate result, name the command that checks a calculation when the lab uses a program, and say whether a formula is in the material allowed at the exam. |
| Stil (style) | Romanian, short, at undergraduate level, with established English terms left in English. No praise for the question and no repeating of what the student wrote. |
| Comenzi (commands) | Ten words the student can type. The table below lists them. |

## The commands

| Command | What the tutor does |
|---|---|
| `pe scurt` | Gives only the answer, without the question at the end. |
| `testează-mă` | Asks questions one at a time on the current subject, from easy to hard, corrects each answer, and ends with the notions to take up again. |
| `grilă` | Asks one question in the format of a multiple-choice exam, with five options, one of them "it does not exist" or "none of the above", then says why each wrong option is wrong. |
| `am greșit: <task>, am răspuns <answer>` | Shows the wrong step and its cause, explains the right idea with its place in the sources, then gives a similar question with other values. |
| `recapitulare` | Asks five mixed questions from all the selected sources, at least two from older subjects, and ends with the notions to take up again. |
| `indiciu` | Gives only the next step of the problem, or a question that leads to it. |
| `de ce <step>?` | Says why that step was taken in the example, without the steps after it. |
| `ce metodă: <task>` | Says what kind of problem it is, which method from the sources fits and where a solved example is, without solving it. |
| `explică altfel` | Explains the same idea with another example or analogy. |
| `rezolvă complet` | Gives the whole solution, with no hints. |

## How it relates to the rules

The profile does not depend on the five rules, and `setup-claude-code.md` does not install it. Two of its lines ask the notebook for what rule 1 asks of Claude Code: "Dacă sursele nu acoperă întrebarea, spui asta" and "Nu inventezi formule, valori sau cerințe de examen" match "When you do not know something, say so instead of filling the gap with a plausible guess." The page [Writing a request](Writing-a-request) covers the requests the profile does not: code, documents, research and decisions.

## What is not known

The repository does not record the reason for each habit in the profile, so this page gives none. `check-claude-code.py` does not measure the profile: the script runs Claude Code, and the profile is written for another tool.
