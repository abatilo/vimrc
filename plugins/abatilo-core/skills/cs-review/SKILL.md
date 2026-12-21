---
name: cs-review
description: >
  Review code style and design in a change or file. Use for questions about
  purity, where effects belong, how far code is from what triggers it, or
  state hidden in flags and status fields. Verify and merge findings from
  three focused reviews.
---

# Code style review

Review design. Leave general correctness checks to a separate review.
Keep the review read-only. Make edits only if the user requests them.

## 1. Resolve the target

Use the target in the user's request or skill arguments. When the user
omits the target, review the current branch and working tree.

| Target | Commands |
|:--|:--|
| Pull request | Read the diff and description, for example with `gh pr diff <n>` and `gh pr view <n>` |
| Branch | `git diff <base>...<branch>` |
| Commit SHA | `git show <sha>` |
| `staged` | `git diff --cached` |
| Path | `git diff <base> -- <path>`; when the path has no changes, review the file as it is |
| Current branch and working tree | `git diff <base>...HEAD` and `git diff HEAD` together |

When a command needs a base, use the merge base of the target branch and
the default branch, for example `git merge-base HEAD origin/HEAD` for the
current branch. Use the local default branch if there is no remote.

Check the diff and list the changed files. If the diff is empty, stop
and tell the user unless they requested a file review. Read and cite the
target revision, including the index for staged changes.

## 2. Review each principle

Use all three reviewer guides. Resolve the links relative to this
`SKILL.md` in the installed plugin.

- [fcis-reviewer](../../agents/fcis-reviewer.md) checks Functional Core,
  Imperative Shell (FCIS).
- [locality-reviewer](../../agents/locality-reviewer.md) checks Locality
  of Behaviour.
- [state-machine-reviewer](../../agents/state-machine-reviewer.md) checks
  for implicit state machines that should be explicit.

When delegation is available and authorized, start the three reviews in
parallel. Use the plugin's registered reviewers by name when available.
For a general-purpose reviewer, pass the absolute path to its guide.
When working alone, apply each guide yourself in a separate pass. In both
cases, follow the Markdown body and ignore the tool and model metadata.

Give each reviewer the same context and let them read the diff directly.

```
Review target: <target as the user gave it>
Diff or file: <the exact commands or source from step 1>
Changed files: <list>
Context: <PR title and description, or the latest commit subjects>
```

## 3. Verify every finding

For each finding:

1. Read the cited lines. For locality findings, also read the cited source
   lines. For state machine findings, also read the cited writers.
2. Confirm that the code matches the evidence and that the rule applies.
3. Drop the finding when the code does not match or the suggestion would
   break behavior. For a diff, also drop problems the change did not
   introduce or extend.

When recommendations conflict, prefer a design where the shell calls a
well-named core function with explicit arguments. An explicit state
machine is a pure transition function in the core. The shell performs
the effects it returns.

## 4. Report

Write the report for a reader who has not read the changed code and does
not know the three principles. Each finding must make sense on its own,
without the diff open. Write the explanations as prose paragraphs, not as
field lists. Do not use the agents' rule ids or distance labels without
saying in words what they mean.

Start with a short paragraph that says how many findings survived and
which one matters most, and why.

Then give each finding its own section, `must-fix` first, then
`should-fix`, then `consider`. Merge findings from several agents that name
the same code into one section that explains every principle involved.
Write each section in this order:

1. A heading that states the problem in plain words, followed by the
   severity.
2. A paragraph that orients the reader: the file, the function or type,
   what it does, and what role it plays in the change.
3. The current code as a fenced code block with a language tag. Put the
   reference `path:start-end` on the line above the block. Copy the lines
   from the file you read in step 3, not from the agent output, so that
   the code and the line numbers are exact. Include enough surrounding
   lines that the snippet reads on its own. When the problem spans several
   places, such as a locality source or the writers of a state field, show
   each place in its own block with its own reference.
4. A paragraph that teaches the principle and applies it: what the
   principle asks for, which part of the current code breaks it, and what
   that costs in practice, such as a test that needs a fake client, a
   reader who would draw the wrong conclusion, or an invalid state that the
   code can reach.
5. The proposed code as a fenced code block. Show the new signatures and
   the call site that uses them. When the block leaves out details, say so
   in the sentence before it.
6. A paragraph that walks through the change: what moved where, why the
   new shape follows the principle, and what the change makes easier to
   test or read. Name any tradeoff, such as a pattern that the rest of the
   repository uses.

After the findings, give the FCIS effect inventory and the state inventory
for the changed units as tables. End with the findings you dropped in step
3, one sentence each, that say what the agent claimed and why the claim
did not hold.
