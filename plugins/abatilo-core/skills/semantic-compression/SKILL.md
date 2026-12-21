---
name: semantic-compression
description: >
  Review a working change or a stack of changes for semantic compression,
  impact density, or value density. Trace the affected call trees beyond
  the diff to find simpler ways to support both existing and new behavior.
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

Compare the working version with its base. For a stack, use the combined
diff. If the user specifies one behavior, select only its roots. Identify
the functions, call sites, and registrations that changed behavior. For
data or configuration changes, find the code that consumes the changed
values. Include the old paths that the working version replaces.

For a new function, find where an existing path calls it. Start at that
integration point so that the surrounding logic is also available for
simplification. For a new entry point, start there. Use callers above
these roots to understand how the behavior is triggered.

## Review the affected call trees

Follow the bundled [trace-code skill](../trace-code/SKILL.md) for every
affected call tree. Resolve skill links relative to this `SKILL.md`.
Use the tracing method to gather evidence for one combined review. Reuse
traces that cover the same revisions and behavior.

When the trees contain independent branches and delegation is available
and authorized, assign each branch to a read-only reviewer in parallel.
Give each reviewer its root, the same revisions and requirements, and the
resolved path to the tracing instructions. Otherwise, review the branches
yourself.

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
decisions for comparison across branches.

## Compare the paths

Compare the traces from the leaves back to their common callers.
Could one change in a caller remove work from several branches?
Could a simpler representation handle both old and new cases? Consider
unchanged code anywhere in the affected trees.

Verify proposals against callers, tests, and history. Account for new
state, dependencies, and work in other callers. Reject changes that
weaken checks, hide distinct rules, or move the same complexity elsewhere.

## Arrange and verify the result

For a read-only review, recommend the order below. Distinguish checks you
ran from checks you propose. Stop after the report.

For implementation, choose where each change belongs, make the edits,
and verify behavior along the affected paths. Follow the repository's
rules for approvals, commits, and notes. For GitHub stack operations,
use the bundled [gh-stack skill](../gh-stack/SKILL.md).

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
