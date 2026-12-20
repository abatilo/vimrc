---
name: semantic-compression
description: >
  Review a working feature or pull request stack for semantic compression,
  impact density, or value density. Recursively trace the affected call
  trees, including existing code outside the diff. Find simpler ways to
  preserve the old behavior and deliver the feature together.
---

# Semantic compression

Start when the feature works. Ask which code the system can now do
without. A larger diff or more pull requests can be worthwhile if the
merged system has less code to maintain. A review can end without edits.

For a review request, work read-only. For an implementation task, apply
only changes that the task and repository rules permit.

## Establish the behavior

Keep the base before the feature and the first working version available.
Protect uncommitted work. Identify the required results, errors, effects,
and ordering from the request, tests, and observed behavior. Pick inputs
that differ in one important respect and should produce different results.
Handle any conflict with a requirement as a separate defect.

## Find the roots

Use the combined diff of the stack to locate affected files. If the user
specifies one behavior, select only the roots for that behavior. Identify
the functions, call sites, and registrations that changed behavior. For
data or configuration changes, find the code that consumes the changed
values. Include the old paths that the working version replaces.

For a new function, find where an existing path calls it. Start at that
integration point so that the surrounding logic is also available for
simplification. For a new entry point, start there. Use callers above
these roots to understand how the behavior is triggered.

## Review the affected call trees

Use `trace-code` for every affected call tree. Reuse existing traces
that cover the same revisions and behavior.

When the trees contain independent branches and delegation is available
and authorized, assign each branch to a read-only reviewer in parallel.
Give reviewers the same revisions and requirements. Otherwise, review
the branches yourself.

Each reviewer should explain how the assigned behavior works and what
could make it simpler. Follow calls recursively from the assigned root
through unchanged code, callbacks, interface implementations, and events
to the leaves or external boundaries. Reuse shared paths while recording
different caller requirements. Stop at a repeated call in the same context.
Check other callers of shared code for compatibility without expanding
the review to their unrelated paths.

Return a concise account of the following, with source locations.

- Explain where the existing and new cases make decisions, change state,
  produce effects, or fail. Distinguish observed behavior from what you
  inferred by reading code. Flag unresolved calls.
- Identify facts the program could derive and decisions or sequences that
  several paths must keep in agreement. Explain which differences matter
  to callers and why.
- For each proposed simplification, name the code it would replace, a
  concrete edit it would make easier, and a test that could disprove it.

Even when no local simplification helps, report the behavior and shared
decisions so the lead agent can compare them across branches.

## Compare the paths

The lead agent compares the traces from the leaves back to their common
callers. Could one change in a caller remove work from several branches?
Could a simpler representation handle both old and new cases? Consider
unchanged code anywhere in the affected trees.

Verify proposals against callers, tests, and history. Account for new
state, dependencies, and work in other callers. Reject changes that
weaken checks, hide distinct rules, or move the same complexity elsewhere.

## Arrange and verify the result

For a read-only review, recommend the order below. Distinguish checks you
ran from checks you propose. Stop after the report.

For implementation, the lead agent chooses where each change belongs,
makes the edits, and verifies behavior along the affected paths. Use
`gh-stack` for stack operations. Follow the rules for approvals, commits,
and notes.

1. If existing behavior lacks tests that would catch a regression in the
   proposed refactor, add those tests first and run them on the base.
2. If a simplification of existing code works without the new feature,
   put it below the feature that uses it. Compare the refactor with its
   parent on existing behavior.
3. Rebuild the feature on that foundation. Fold simplifications specific
   to new code into the commits that introduce it. Test each layer.
4. Compare the rebuilt feature with the first working version on the same
   inputs. Check both against the requirements. Investigate each difference
   and correct or drop the candidate if it breaks required behavior.

Report which decisions or state the merged system no longer needs, what
stayed distinct, and what you verified. When size matters, compare the final
repository with the pre-feature base. Separately compare it with the first
working version. Keep review effort separate from the code left to maintain.
