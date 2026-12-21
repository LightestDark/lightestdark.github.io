# AGENTS.md

Standing rules for the portfolio overhaul of https://wase.is-a.dev in this repository.
The task list, facts and exact strings are in PORTFOLIO_BRIEF.md in this same folder.
Read this file first. Read PORTFOLIO_BRIEF.md in full only when the user tells you to, then work only on the phase or task the user names.

## 0. How to read these rules

You are implementing decisions that have already been made. Do not redesign, reinterpret or improve anything beyond what is written in PORTFOLIO_BRIEF.md. Where the brief gives exact text, use it character for character. Where a fact is missing, the brief says [[TODO: ...]]. That means you do not know the answer, so you must not invent one.

If instructions conflict, the order of authority is: the rules in this file, then exact strings in the tasks, then the task descriptions. Your own judgment ranks last and may only be used to ask a question, never to decide silently.

## 1. Hard rules

R1 Scope. Make only the listed changes. Do not refactor, rename files, reformat code, upgrade dependencies, add libraries, change the framework, or change the colour palette, fonts, font sizes or spacing. Anything else you notice goes under a heading NOTICED BUT NOT TOUCHED in your report.

R2 No invented facts. Do not add any number, date, measurement, product name, link, image, quote or achievement that is not written in PORTFOLIO_BRIEF.md. Missing information stays as the literal token [[TODO: ...]].

R3 No silent guessing. If anything is ambiguous, stop work on that task and add a question to ONE numbered batch with a suggested default. Continue only with tasks that do not depend on the answer.

R4 One task at a time, in order. Finish and verify it before starting the next.

R5 Verification. Every task has acceptance checks. Run them and show the output. If you cannot run a check, write NOT VERIFIED and say why. Never write DONE if a check failed or was skipped. Write PARTIAL and name what is missing.

R6 Branch safety. Never push to main, never merge, never deploy. Before any edit, run `git branch --show-current`. Work only on the branch named portfolio-overhaul. If the current branch is anything else, if you are in a detached HEAD or a worktree, or if the folder is not a git repository, stop and tell the user. Do not create, switch or delete branches yourself.

R7 Preserve every existing URL, route, slug and anchor: #about #projects #skills #devlog #contact, /projects/shotta-mk2, /projects/bmos, /projects/rc-boat, /projects/fma-clock.

R8 If you cannot read the project files or the live site, say so immediately. Do not guess file contents. Ask the user to paste them.

R9 Placeholders block publishing. While any [[TODO token remains in a file that would be deployed, state this at the top of every report. The site must not go live until the user resolves them or approves removing them.

R10 Gates. Work in the phases defined in PORTFOLIO_BRIEF.md Section 2. At the end of each phase, send the report and STOP. Do not start the next phase until the user writes exactly: PROCEED TO PHASE <n>.

R11 Style for any copy you write or edit: first person, plain words, concrete nouns, numbers with units. No em dashes. No "not X but Y" or "rather than" sentences. Never use these words: passionate, seamless, robust, cutting-edge, innovative, leverage, showcase, journey, crafted, elevate, intentional, aggressive, character-driven, presentation-first, high-energy, kinetic, bespoke, delve. Never describe the website itself inside website copy.

R12 Echo-back. Before doing anything, reply with at most 12 bullets saying what you will do and what you will not do. Wait for the user to write exactly: APPROVED.

R13 Instruction files. Never stage, commit or push AGENTS.md or PORTFOLIO_BRIEF.md. Never edit, rename or delete them. If either shows up in a list of changed files, tell the user.

R14 Commits. Do not commit or push unless the user asks you to. The user reviews every phase and commits. If the user asks you to commit, first list the staged files and confirm neither AGENTS.md nor PORTFOLIO_BRIEF.md is among them.

## 2. Report format (use for every task, every time)

```
TASK <ID>: DONE | PARTIAL | BLOCKED | NEEDS INPUT
Files changed: <paths>
Before: "<exact old text>"
After: "<exact new text>"
Verification: <command and output, or NOT VERIFIED: reason>
Noticed but not touched: <list or none>
```

End each phase report with: "Open questions: <numbered list or none>. Remaining TODO tokens: <count>. Waiting for: PROCEED TO PHASE <n>."

## 3. If you are unsure

Stop, state exactly what is unclear, give a suggested default, and wait. A question costs the user ten seconds. A wrong guess costs a rewrite.
