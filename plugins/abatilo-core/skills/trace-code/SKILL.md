---
name: trace-code
description: >
  Traces one behavior through an unfamiliar or large codebase and builds a
  small, evidence-backed map of the code that implements it: the entry point,
  the execution path, the state changes, the other callers, the files that
  history shows changing together, and the tests that cover it. Use this skill
  whenever the user asks how something works, where a behavior is implemented,
  where a value is set or validated, what calls a function, what a change will
  affect, where a new feature or a fix belongs, or whether a refactor is safe,
  and before any change to code that you do not already understand. Also use
  for /trace-code and for requests to "trace", "walk through", "follow",
  "map", or "understand" a request, a code path, a job, or a failure.
argument-hint: "[the behavior, question, or planned change to trace]"
---

# Trace code

Understand one behavior of a codebase well enough to explain it or to change
it safely. The method narrows the search in steps: start from one concrete
behavior, find a few places in the code, follow the path, and then check the
path against the rest of the code and against the history.

Do not try to understand the whole system. In recorded work sessions of
developers, most of the files that they opened had nothing to do with the
final change, and the developers who opened more such files took longer. The
goal is a small map that answers the question, not a tour of the repository.

## Choose how much of the method to use

Match the effort to the request, because nine steps are too many for a small
question.

| The request | Steps to do |
|:------------|:------------|
| A question about one function or one value, such as "what calls this?" | 1, 2, 4 |
| "How does this behavior work?" or "where is this implemented?" | 1 to 6 |
| "Where does this change belong?" or "what will this change affect?" | 1 to 7 |
| A change or a refactor that you will make | 1 to 9 |

Steps 1 to 6 only read the repository. They may run tests, and they do not
edit files. When the user asked only a question, stop after the report and do
not edit code.

## The steps

### 1. Turn the task into questions and one scenario

Write down one to three questions that the investigation must answer.
Examples are "where does the program decide that a user may do this?",
"which component owns the retry count?", and "where does this field first
reach the database?".

Then choose one concrete scenario that shows the behavior: one request, one
command, one test, one background job, or one way to reproduce a failure.

The questions decide what is relevant. Without them, every file looks worth
reading. When later steps turn up something interesting that answers none of
the questions, leave it.

### 2. Find two or three starting points

Search for words that come from the task. Good sources of words are
identifiers, error messages, log lines, route or command names, test names,
and configuration keys. A user-visible string is often the fastest way in,
because it appears in few places.

Stop at two or three starting points that do not depend on each other, such
as a handler and a test. Two starting points that lead to the same code
confirm each other. When the vocabulary of the task does not appear in the
code, search for the words that the tests or the documentation use for the
same thing.

### 3. Run the scenario and record the path

When the scenario can run, run it, and record the code that executed. A run
answers "what happened?" directly, and reading alone can only answer "what
can happen?".

Use the cheapest tool that answers the question:

- Run one existing test that covers the scenario, and read its output.
- Run that one test with coverage, and list the lines that it executed.
  Coverage of a single test is a cheap execution trace in almost every
  language.
- Add temporary log lines or use a debugger when the order of events or a
  value matters. Remove the log lines before you finish.
- Use a profiler or an execution tracer only when the question is about
  time, blocking, or concurrency.

For Go commands, and for a behavior that crosses services, read
`references/runtime-tracing.md`.

When the scenario cannot run, for example because it needs infrastructure
that you do not have, say so in the report and build the path by reading the
code from a starting point. Mark that path as read, not observed.

### 4. Build a small map of the task

Record only what the questions need:

- the entry point;
- the calls on the path that matter, in order;
- each place where data or state changes;
- each effect outside the process, such as a write to a database, a message,
  or a call to another service;
- the component that enforces each rule that the questions are about.

Follow a reference only when it helps to answer a question. Give each entry
a `path:line` location, so that the reader can check it.

### 5. Look beyond the path that ran

A run shows only the code that executed in that run. Code that did not
execute is invisible in a trace, and a change can still break it. In one
study, predictions built only from executions found about half of the code
that a change really affected.

For each important entry in the map, read:

- the other callers of the function;
- the other implementations of the interface;
- the branches that the scenario did not take;
- the error paths, the timeouts, and the cancellation paths;
- the other readers and writers of the same data.

Add what matters to the map, and mark it as read, not observed.

### 6. Read the history

Read the history of the files in the map before you decide what a change
must touch. History shows relationships that no reference in the code shows:
a configuration file and its reader, a test fixture and its implementation,
or two parallel implementations that must stay the same.

```bash
git log --oneline -n 20 --follow -- <path>
git log -L :<function>:<path>
git log --format=%H -n 50 -- <path> \
  | xargs -n1 git show --format= --name-only \
  | sort | uniq -c | sort -rn | head -20
```

The third command lists the files that changed most often in the same commits
as `<path>`. For each file that changes together with the map often, decide
whether it belongs in the map. Read one or two earlier commits that made a
change like the planned one, because they show the full set of places that
such a change needs.

Read the commit notes too (`git log --show-notes`). When the history is
missing or has only a few commits, say so and continue.

### 7. Choose where the change belongs, then test the choice

Prefer the component that already enforces the rule or owns the state that
the change is about. Do not choose the first caller that happens to be easy
to reach. This preference is a design judgment and not a research result, so
test it against the evidence from the earlier steps:

- Does the choice make another layer learn about something that it did not
  know before?
- Do the other callers from step 5 get the new behavior, and should they?
- Does the history from step 6 show other files that such a change always
  touches?

When the answers point to a different place, move the change.

### 8. Separate the change from any refactor that enables it

Refactor only where the present structure makes this change, or its
verification, harder in a way that you can name. A count of code smells is
not a reason: the research finds no consistent link between smells and
maintenance effort. State which later change becomes simpler after the
refactor.

Keep the refactor and the change in behavior in separate commits, with the
refactor first. Follow the commit and branch rules of the repository.

### 9. Verify along the map

Verify the change where the map says that the change has an effect. A
passing test suite proves little when no test reaches the changed code.

1. Confirm that tests run the changed code and its important callers from
   step 5, and that they check the results. Add tests where none do.
2. Run the scenario from step 1 again, and compare the path and the result
   with the record from step 3.
3. When the change affects concurrency, ordering, retries, caching, timing,
   or cancellation, check that property directly. Ordinary unit tests often
   say nothing about it.
4. For a behavior that crosses services, check the calls between the
   services and the failure paths, not only the local return values.

## Report

Give the user the map, not a diary of the search. Use this structure, and
leave out a section that has nothing in it:

```markdown
## Answer
<the direct answer to each question from step 1, in a few sentences>

## Path
<the scenario, then the ordered path: entry point, calls, state changes,
outside effects, each with path:line>

## Beyond the observed path
<other callers, implementations, branches, and error paths that matter>

## History
<files that change together with the path, and earlier commits worth reading>

## Where a change belongs
<the recommended place, the reason, and what else must change with it>

## Tests and verification
<which tests reach this code, which gaps exist, what was run and its result>

## Not verified
<what was read but not observed, what could not run, and open questions>
```

State for each claim whether you observed it in a run or read it in the
code. The reader will act on the map, and the difference decides how much
they can trust each line.

Keep the map for the task only. Do not write it to a file in the repository
unless the user asks, because a map of one behavior goes out of date with the
next change.

## Where this method comes from

The steps combine findings from research on how developers understand and
change code. The single steps have support from studies, and the sequence as
a whole has not been tested as one procedure. Step 7 is a design judgment.
For the sources of each step, read `references/evidence.md`.
