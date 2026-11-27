---
name: explain-pr
description: Explain a pull request (or the current branch) in plain language, with diagrams where they help, so the reader understands what changed, why, and how it works without reading the code. Use when the user asks to explain, walk through, or help them understand a PR, branch, or diff, or types /explain-pr.
---

# Explain a PR

Give the reader a real understanding of a change: what problem it solves, what behaves differently afterwards, and how the new code achieves it. The reader should come away able to explain the change to a colleague, and know exactly where to look if they want to read code.

This is not a review. Do not judge the change unless something is genuinely surprising or risky, and then only in the "Worth noticing" section.

## 1. Gather

1. Identify the target: a PR number or URL (`gh pr view <n> --json title,body,author,baseRefName,headRefName,files,commits,comments,reviews`), or, with no argument, the current branch against its merge-base with `origin/main`.
2. Read the full diff (`gh pr diff <n>` or `git diff <base>...HEAD`).
3. Read the PR description, commit messages, and review comments. If the description or branch name references a Linear issue, read it for the motivation.
4. Read the surrounding code the diff depends on: callers of changed functions, the types they use, the entry point the change is reached from. You need to understand the system *before* the change to explain what changed.
5. Sort the changed files into: the **core** of the change, **supporting** changes (wiring, config, migrations), and **mechanical** changes (renames, generated code, formatting, snapshot updates). Most of the explanation is about the core.

## 2. Understand before writing

Before writing anything, make sure you can answer:
- What could the system not do, or did wrong, before this change?
- What is the smallest concrete example that shows the difference (a request, a user action, a record)?
- What path does that example take through the code after the change, step by step?
- What new concepts (types, tables, flags, services) does the change introduce, and what is each one *for*?

If you cannot answer one of these from the code and the PR text, say so in the explanation rather than guessing. Always distinguish what the PR states from what you inferred.

## 3. Write the explanation

Use these sections, skipping any that would be empty.

### TL;DR
One or two sentences a non-specialist could follow.

### Why
The problem or need behind the change, from the PR, issue, or commits. If the motivation is not written down anywhere, say so and give your best inference, labelled as such.

### Before and after
What behaves differently, described from the outside: what a user, an API client, or another service observes. A small table works well here when there are several differences.

### How it works
Walk through the change by following one concrete example through the system, in the order things happen at runtime, not in the order of the diff. Introduce each new concept the first time the example meets it, with a one-line definition of what it is for.

Use a diagram when the change involves any of:
- a flow across several components or services (sequence diagram),
- a change in which component talks to which, or where something lives (box-and-arrow before/after),
- states and transitions (state diagram),
- a change in the shape of data (before/after of the record or payload).

One good diagram beats several. A diagram must show the real components and calls from this code, with their real names, not a generic picture. Highlight what is new or changed.

### Key pieces
The handful of files or types that make up the core, each with one line saying what it does in this change. Then one line summarising the supporting and mechanical changes so the reader knows they can skip them.

### Worth noticing
Only if there is something: migrations or data backfills, feature flags, backwards-compatibility concerns, behaviour that changes for existing users, surprising decisions, open questions from the review comments, and anything the PR leaves for later.

### If you want to read the code
A short, ordered reading path: which file and function to open first, and what to look for in each.

## 4. Style

- Plain language. Define any jargon or domain term the first time it appears; do not assume the reader knows the codebase.
- Concrete over abstract: real names, real example values, real file paths (`path:line`).
- Short code excerpts only when a few lines say it better than prose; never paste large chunks of the diff.
- Scale the length to the change: a small bug fix needs a TL;DR, a before/after, and a pointer to the fix, not every section.

## 5. Output

- Small or simple changes: answer in the terminal, with ASCII diagrams if needed.
- Changes that need more than one diagram, or a diagram too complex for ASCII: build an HTML Artifact page (load the `artifact-diagramming` skill and follow the Artifact tool's instructions), with the diagrams as inline SVG, and give a short TL;DR plus the link in the terminal.

After the explanation, offer to go deeper on any part, or to answer questions about it.
