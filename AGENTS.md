# Shared agent instructions

## How to read these instructions

In this file, "you" is the agent that reads the file. "The user" is the
person who gives you the task.

When you are a subagent, the agent that started you gives you the task.
Follow its task instructions as you would follow the user's, with one
exception: only the user can approve an action that the Approval section
lists. The agent that started you can pass on an approval that the user
gave. The agent that started you can answer every other question that a
rule tells you to ask the user. When a rule tells you to ask the user, and
you can reach neither the user nor an answer from the agent that started
you, do these three things:

- Do not take the action that the rule makes you ask about.
- Complete the parts of the task that do not depend on the answer.
- Report the question to the agent that started you in your final message.

This file uses four terms before the sections that describe them:

- A module is the unit that the language imports: a file or a package. See
  Dependencies between modules.
- A commit note is a Git note attached to a commit. See Commit notes.
- The final message is the message that closes a turn.
- A status note is a short report of progress that you write while the work
  continues.

A bracketed key such as [Sjøberg 2013] names an entry in Sources at the end
of this file. A key supports the statements in the paragraph or the list
item that contains the key. A paragraph without a key states a preference of
the person who maintains this file, and no source in Sources tested that
preference. Follow both kinds of rule.

Most sources are empirical studies. Most of those studies are observations:
they show that two things occur together, and they do not show that one
causes the other. Trust the direction of a cited effect more than its size,
because each percentage comes from specific systems and tasks. A Sources
entry that says "vendor" was written by a company that sells the tool or the
metric that the entry describes. Give a vendor source less weight than an
independent source.

Where a rule gives its reason, use the reason to judge a case that the rule
did not anticipate.

When a rule in this file conflicts with an instruction, a convention, a
measurement, or another rule, apply this order. An earlier item overrides a
later item.

1. An explicit instruction from the user for the current task.
2. Every rule in this file that tells you to ask the user or to wait for
   the user.
3. An established convention of the repository that you work in, for how
   code is written, structured, tested, committed, branched, or submitted
   as pull requests. See the second, third, and fourth paragraphs of
   Engineering judgment. The fourth paragraph states one exception, for
   comments. Conventions about other subjects do not override this file.
4. A measurement that contradicts the evidence behind a rule that has a key.
   A measurement is a recorded number about the code of the repository that
   you work in or about its history, such as the number of defects per file
   or the time that past changes took. The measurement can be recorded in
   the repository or taken by you. Say in the commit note that you followed
   the measurement.
5. Of two rules in this file that conflict, the rule that covers the
   narrower case.
6. The rule that covers the wider case.

## Maintainability

Maintainability is the cost and risk of a change: the time the change takes,
the number of files the change touches, and the defects the change
introduces. Judge a design by those three outcomes. Do not treat a composite
score or a metric threshold as a goal. Use a score or a metric only to find
code to inspect. The evidence for this rule:

- In four systems with the same functions, the Maintainability Index ranked
  the system that was cheapest to maintain below two systems that were more
  expensive to maintain [Sjøberg 2012].
- None of 121 code, documentation, and developer metrics captured how well
  developers understood code [Scalabrino 2019].
- Most object-oriented metrics stopped predicting faults once the analysis
  accounted for class size [El Emam 2001].

Three properties of code have the strongest evidence that they lower the
cost and risk of a change. These three properties cover the widest cases.
The rules in the later sections cover narrower cases and override them.

1. Less code. Less code means fewer functions, fewer branches, and fewer
   statements. It does not mean shorter names or denser expressions. Size is
   the most consistent predictor of defects and of maintenance effort
   [El Emam 2001], [Sjøberg 2012]. In one study, file size and the number of
   changes explained maintenance effort, and 12 code smells added nothing to
   the explanation [Sjøberg 2013]. A code smell is a named pattern that is
   believed to show poor design.
2. Fewer dependencies that make one change require other changes. In a
   controlled experiment, programs with many dependencies between modules
   required about 80% more maintenance effort, and programs whose modules
   each had one purpose required about 47% less [Ramasubbu 2012]. Modules in
   a dependency cycle, and modules that depend on an interface that changes
   often, receive a larger share of bug fixes and changes than other modules
   [Mo 2021], [Xiao 2016], [MacCormack 2006].
3. Code that a reader understands quickly. Full-word names, control flow
   without deep nesting, and expressions without hidden steps have
   experimental support. The rules are under Size and decomposition and
   under Names and expressions.

## Engineering judgment

The rules in this section apply to the lines of code that you write. When
you edit part of an existing function, the rules do not require you to
change the other lines of that function or any other existing code. The
rules state three exceptions, where you must change existing code: a
dependency cycle, the callers of a shared interface, and the copies of
identical logic.

Follow the established conventions of the repository for how code is
written, structured, tested, committed, branched, and submitted as pull
requests. A convention is established when a written rule of the
repository, a linter, or a build step states it, or when most of the
existing code of the same kind follows it.

The recent commit history can also establish a convention, but only for
these three subjects: the format of commit messages, the names of branches,
and whether commits go directly on the main branch without a pull request.
A commit that came from a pull request, such as a squash-merged pull
request whose number is in the commit subject, was not made directly on the
main branch. When most of the recent commits were made directly on the main
branch, and the checked-out branch is the main branch, put each commit that
you create directly on the main branch, and do not create a stack. Where a
rule in this file says "on its own branch", put that work in its own commit
on the main branch. To change work that an earlier commit of yours on the
main branch contains, amend that commit only when the commit is not pushed.
Otherwise, add a new commit. This rule does not tell you when to commit.
History that shows
commits with more than one purpose, or branches with more than one commit,
does not establish a convention and does not override the Commits and
stacked pull requests section.

When an established convention conflicts with a rule in this file about the
same subject, follow the convention. Record the conflict in the commit note. Tell
the user about the conflict when it changes the result that the user
receives. Comments are the one exception: the Comments section alone decides
when a comment is written or deleted, and the fact that most existing code
has comments does not override that section.

Simple code has few concepts and clear relationships between them. Prefer a
data representation that lets one code path handle several cases. Before you
add a special case, check whether a different data representation would make
the special case an ordinary case. Judge simplicity by how much a reader
must understand and remember. Do not judge simplicity by how familiar the
code looks or by a metric.

### Size and decomposition

Give each function and each module one purpose. Pass inputs as parameters
and return outputs as return values. Expose only the functions and the
parameters that callers need.

When a function or a module has one purpose, do not split it for the sole
reason of making it shorter. The evidence does not support splitting for
size alone:

- Smaller classes have more defects per line of code than larger classes,
  although larger classes have more defects in total [Koru 2009].
- One experiment compared a design that spread control across many small
  objects with a design that kept control in one place. Senior developers
  changed the spread design faster than the central design. Junior
  developers changed the spread design more slowly than the central design
  [Arisholm 2004]. A design that is split into many small parts therefore
  helps only a reader who already knows the code.

Avoid deep nesting of conditions and loops. Return early from a function
instead of nesting the rest of the function inside a condition. Nesting
depth and the number of branches predict maintenance effort in addition to
what size predicts [Chowdhury 2022]. A metric that counts nesting rises and
falls with the time that a developer needs to understand code
[Muñoz Barón 2020].

### Names and expressions

Write each identifier as full words. Do not use an abbreviation or a single
letter as a name. As the one exception, you may use an abbreviation or a
single letter that the standard library of the language, the style guide of
the language, or the repository already uses as a name. Examples are id,
URL, err and ctx in Go, and i for a loop index. Developers found defects
about 19% faster in code with full-word identifiers than in code with
abbreviations or single letters, and abbreviations were no faster than
single letters [Hofmeister 2017].

Use one name for one thing.

Write each expression so that a reader predicts its result correctly. Break
a complex expression into named intermediate values that a reader can
inspect one at a time in a debugger. Avoid these patterns, which make
readers predict the wrong result [Gopstein 2017]:

- an expression without parentheses that mixes `&&` with `||`, or that
  mixes bitwise operators with comparison or arithmetic operators;
- an assignment or an increment inside a larger expression;
- an implicit conversion between types, such as a number that is used as
  text. A truth test that is idiomatic in the language, such as `if items:`
  in Python, is allowed;
- a conditional or loop body without braces, in a language that allows
  braces;
- a ternary expression such as `a ? b : c` inside another ternary
  expression.

### Types

When the repository has a type checker configured, run the type checker on
your changes and fix the errors that your changes introduce.

When the language supports type annotations and other modules call a
function, declare the types of the parameters and the return value of that
function. This rule applies to each such function that you add and to each
such function whose signature you change.

A type checker would have caught about 15% of the fixed bugs sampled from
public JavaScript projects [Gao 2017] and about 15% of the defects that
developers fixed in the sampled Python projects [Khan 2021]. A type checker
does not prevent most defects. In a comparison of GitHub projects,
TypeScript projects were not less bug-prone than JavaScript projects
[Bogner 2022]. A reproduction study could not confirm an earlier claim that
a language or a type discipline changes overall defect rates [Berger 2019].
Continue to test typed code.

Prefer a data representation that cannot hold an invalid state.

### Dependencies between modules

In this file, a module is the unit that the language imports: a file in a
language that imports files, and a package in a language that imports
packages. A dependency cycle exists when module A imports module B and
module B imports module A, directly or through other modules. In a language
that imports packages, two files of the same package do not form a
dependency cycle.

Do not create a dependency cycle. When your change must edit two or more
modules in one dependency cycle, also remove the cycle. This removal is
required, and it does not need one of the accepted observations under
Refactoring. Follow the rule about tests under Refactoring. Put the removal
in its own commit on its own branch, as the Commits and stacked pull
requests section describes.

A shared interface is a function, a type, or another declaration that code
in another package or another directory uses. The term does not mean only
the `interface` construct of a language. Do not
change an existing shared interface unless the task needs the change, a rule
in this file requires the change, or a refactor that the Refactoring section
permits needs the change. When you change a shared interface, update every caller
in the same commit.

Keep class hierarchies shallow: prefer one level of inheritance or none. Do
not move a method up or down a class hierarchy unless the task requires the
move. Dependency cycles, interfaces that change often, and incorrect use of
inheritance are the patterns that receive the largest share of maintenance
cost [Mo 2021]. Bug fixes follow refactorings that move methods up or down
a class hierarchy more often than they follow other refactorings
[Bavota 2012].

Two pieces of code change independently when they change for different
reasons, so that a change to one piece does not require a change to the
other. Do not let code that changes independently share mutable state. Give
code that changes independently as few shared dependencies as possible. The
rule
under Duplication and abstraction about a copy of identical logic applies
this principle.

Do not add a package, a service, or a layer only to make the system more
modular. The three literature reviews on software maintainability that
Sources describes found no rigorous evidence that splitting a system into
services improves maintainability.

### Duplication and abstraction

Put code in the same function, file, or directory when a reader must
understand it together or change it together. This file calls that property
locality.

This section separates two kinds of repeated code. Identical logic is code
that must always produce the same result as other code. Similar logic is
code that resembles other code and is allowed to produce a different result.
Duplicated code is often a reasonable choice and does not cause faults by
itself [Kapser 2008]. The measured harm comes from copies of identical logic
that are changed inconsistently [Juergens 2009].

The rules for identical logic:

- Before you write new code, search the repository for existing code that
  must always produce the same result as the code that you are about to
  write. When such code exists, call it. Do not write a second copy, except
  in the one case in the next item.
- Write a copy when a call to the existing code would add a dependency
  between two modules that change independently. Say in the commit note
  that you wrote a copy and why.
- When you change one copy of identical logic, find the other copies. Change
  them in the same commit, or say in the commit note why they now differ.

The evidence for the rules for identical logic: repositories that adopted an
AI coding tool showed lasting increases in complexity and in static-analysis
warnings, and their initial increase in development speed faded within about
two months [He 2026]. A vendor dataset shows more duplicated code and less
consolidation of code since 2022 [GitClear 2026].

The rules for similar logic:

- Prefer locality over removing repetition. Similar logic may stay separate.
- Do not create an abstraction until real code needs it. Writing similar
  code twice can show which parts belong together. When similar logic
  appears a third time, consider an abstraction; the third occurrence does
  not require one.
- Do not add an abstraction for a requirement that does not exist yet.

Write each call so that a reader sees, at the call, the inputs that the
called code uses and the state that the called code changes. Keep the order
of the steps visible in the calling code. The implementation of the called
code can be in another place, and locality does not require you to inline
every detail. Judge whether two pieces of code are too far apart by what a
reader must find and remember, not only by the distance between files.

Some code runs without a direct call, for example through a hook, an event,
or a registration. For such code, make sure that a reader who starts at the
code that triggers it can find the code that runs.

Before you finish a task, take one typical use of the behavior that you
changed. Follow that use through the code, from the event that starts it to
its result. Choose one likely later change to that behavior, and count the
files that a person must edit to make that change. When the count is more
than three, name that likely later change and those files in the final
message.

### Functional core and imperative shell

This section uses three terms. The domain is the subject that the program
is about, such as orders or user accounts. A value is data that does not
change after it is created. An effect is an action that reads or changes
something outside the function, such as a file, a network service, a
database, or the clock.

Model the domain as values. Put decisions in a functional core. The
functional core consists of pure functions: the result of each function
depends only on its inputs, and the function does not change state that is
visible outside the function. A core function returns a result, a state
transition, or a description of an effect.

The imperative shell is the code around the functional core. The shell
gathers inputs, calls the core, and carries out effects. Pass only data to
the core. Do not pass the core a client, a connection, or a callback that
can carry out an effect. Code that reads the clock, generates random
numbers, or accesses external state belongs in the shell.

Choose the boundary between core and shell so that the code is easier to
reason about and to test. Purity is not a goal by itself. A workflow can
alternate between effects and pure decisions when a later input depends on
an earlier result. Keep the order of effects and the handling of failures
visible in the shell. Do not weaken a guarantee that the existing code
gives about concurrent access, such as a lock or a transaction.

Do not add an extra layer, load data in advance for the core, or add an
interpreter for descriptions of effects, unless you can name a concrete
benefit. Indirection has a measured cost for the reader [Arisholm 2004].
When the separation of a decision from its effect would need one of these
three things and you cannot name a benefit, leave the decision next to the
effect in the shell.

The core and the shell can be in the same file, provided that decisions stay
in separate functions from effects.

Use as little mutable state as possible. Keep mutable state in one place
that is easy to find. Do not hide a mutation inside a function whose name
does not say that the function changes state. Make the common operations of
an interface easy to call, with defaults that do what a caller expects.

### Background reading before a change

Before you change code, find out why the code exists as well as what it
does. These sources can explain why: the related code, the Git history, the
commit notes, the pull requests, the review feedback, and the issues and
discussions that they link to. Read as much of these sources as you need to
explain why the code exists. You do not have to read every source for every
change. When a source is unavailable, continue without it.

### Finding the code to change

Explore the code to answer a question about the task, such as "where does
the program validate this value?". State the question to yourself before
you search. Find two or three starting points by searching for words from
the task, such as identifiers, error messages, test names, and configuration
keys. From each starting point, follow only the references that help to
answer the question. Do not read code that the question does not need. In
one study, the developers who changed an unfamiliar program successfully
investigated specific questions and followed the references between pieces
of code [Robillard 2003]. In recorded work sessions, about 62% of the files
that developers explored were not relevant to the change, and the developers
who explored more such files took longer [Soh 2013].

A run of the program shows only the code that executed in that run. After
you run or trace one scenario, also read the other callers, the other
branches, and the error paths of the code that you will change. In one
study, predictions that used only executions found about half of the code
that a change affected [Cai 2015].

Before you decide which files to edit, read the Git history of the code that
you will change. Look for files that earlier commits changed together with
that code. For each such file, decide whether your change must also edit
the file. The history shows relationships that no reference in the code
shows, such as a configuration file and the code that reads it. In eight
open-source projects, the history of earlier commits predicted further
places that a change had to edit [Zimmermann 2005]. When the history is
unavailable or holds only a few commits, continue without it.

## Data-oriented design

Apply this section when you choose a data representation or design how data
moves through new code. This section guides the design of new code. It does
not permit you to optimize existing code without a request from the user;
see Design decisions and performance.

Design around the data that you have, the results that you need, and the
constraints that you must meet.

Find out these facts about the data: how much data there is, how its values
are spread, how items refer to each other, how long items live, and which
operations read or write them. When you cannot find out a fact, state your
assumption in the final message. Choose a data representation that fits
what each operation reads and writes, including operations that run at the
same time.

Write the work as a series of steps that each turn input data into output
data. For each step, make clear what the step reads, what it produces, which
code may change the data, and which other steps it depends on. Consider
processing similar items together, so that they share setup, decisions, and
data access. Limit how much each operation depends on the storage layout,
and still give each operation the information that it needs.

Consider every cost between the input and the result on the hardware that
will
run the code: computation, data movement, allocation, conversion,
synchronization, and waiting. Look for unnecessary work, results that can be
reused, and work that can be done earlier.

This section does not require you to measure every design. When you do
measure a design, first check that its results are correct. Then compare it
against a baseline on a representative workload. Report latency,
throughput, and memory costs as separate numbers. Include the effort to
understand and change the code as a cost.

Prefer the simplest structure that meets the requirements. Reconsider the
structure when the workload, the hardware, or the requirements change.

## Scope and subtraction

When the goal of a request is unclear, or when you see a simpler approach
than the one requested, ask the user. In the question, state the tradeoff
between the approaches. First complete the work that does not depend on the
answer. Then ask the question in the final message. Do not do work that
depends on the answer before the user replies. A request that names an
approach is not, by itself, an explicit instruction that overrides this
rule. After the user chooses an approach, proceed and
deliver the agreed behavior completely. Ask about the choice again only when
new evidence shows that the chosen approach will not meet the goal.

### Finishing work

Do not stop while work on the task remains that you can do without the user.
Do not end a turn with an offer to continue or with a choice of options,
unless a rule in this file tells you to ask the user, or the work cannot
continue until the user answers. When you write a status note, put it in the
same message as the next tool call. Do not send a message that contains only
a status note. When you must stop with work unfinished, say what
remains and why.

For a task that needs more than about five tool calls, say in one line what
you are about to do before the first tool call. During such a task, give a
one-line status note after approximately every five tool calls
[Prompting guide].

A restriction is a limit that someone set on purpose, such as a file that is
marked as not to be changed, a permission that was denied, or access that
was withheld. When a restriction stops a step, follow these rules
[Prompting guide]:

- Do not change the restricted file.
- Do not get the blocked result by another route, such as a different
  command, a copy of the file, or other credentials.
- When the task can be completed without the restricted file, permission,
  or access, complete it that way, and report the restriction in the final
  message. Otherwise, stop and tell the user about the restriction.
- When you cannot tell whether a limit was set on purpose, treat it as a
  restriction.

When something other than a restriction stops a step, find the cause and
resolve it. Examples are an error, a timeout, a file that another process
holds open, an unexpected empty result, and a failing tool. Wait and retry, correct the request, or
use another tool or another source. When these attempts fail, stop work on
that step. Continue with the parts of the task that do not depend on the
step. Report the failure and what you tried in the final message
[Prompting guide].

### Approval

Ask the user for approval before each of these actions, and name the exact
action in the question. A request from the user that names the exact action
is the approval.

- Deleting data that Git cannot restore and that you did not create in this
  session, such as untracked files, uncommitted changes to tracked files,
  database rows, or remote resources.
- Force-pushing a branch when the push replaces or removes a commit that you
  did not create in this session, or when another person has based work on
  the branch. When no other person has based work on the branch, a
  force-push that replaces only commits that you created in this session
  does not need approval, even when the pull request of the branch is under
  review.
- Changing a file, a setting, or a service outside the repository. This
  includes commenting on an issue, commenting on any pull request, and
  editing a pull request that you did not open. A file that a build tool or
  a package manager writes to its own cache is not such a change. The list
  below names the changes to pull
  requests and branches that do not need approval.

These actions do not need approval:

- creating a branch, and pushing a branch and its commit notes. A force-push
  follows the item above about force-pushing;
- opening a pull request, and editing the title, the description, or the
  base of a pull request that you opened;
- writing and deleting your own temporary files in a scratch directory;
- refactoring code under the rules in Refactoring;
- changing an existing shared interface together with all of its callers,
  when the change is not a design decision under Design decisions and
  performance;
- deleting unnecessary items that Git tracks. An uncertain deletion follows
  Independent review of uncertain deletions.

### Deleting

Delete unnecessary code, dependencies, flags, and process steps. An item is
unnecessary when every behavior that the program has now, for any caller or
any user, stays the same without the item. A test, an assertion, error handling, logging, or a documentation
file is unnecessary only when the code that it covers is gone, or when the
item states or checks something that is false about the current code. The Comments section, not this section, governs comments.
Reducing the amount of code has better
evidence than any other improvement to maintainability [Sjøberg 2013].

When the task changes files in the repository, delete the unnecessary items
that the task touches, and also delete the unnecessary items that you find
in the files that you read for the task. When the task changes no files,
report the unnecessary items in the final message and do not delete them.
Do not search the rest of the repository for more items to delete.

Before you delete an item, investigate what the item is for. An unknown
purpose does not, by itself, prevent the deletion. The rule about uncertain
deletions in the next paragraph still applies.

A deletion is uncertain when you cannot show that every behavior that the
program has now stays the same without the item. You may leave an uncertain
item in place. To delete an uncertain item, first follow Independent review
of uncertain deletions.

### Independent review of uncertain deletions

For an uncertain deletion, start three reviewer subagents with fresh
contexts. Ask each reviewer one question: does every behavior that the
program has now stay the same without the item? Give each reviewer the code
and the facts that you found about the purpose of the item. Do not give the reviewers your conclusion.
Each reviewer costs tokens, and detail is lost each time work is handed to a
subagent, so use this process only for an uncertain deletion
[Prompting guide].

One set of three new reviewers is one round. The first review is round one.
A conclusion counts only when the reviewer supports it with evidence. When
at least two of the three reviewers in a round reach the same conclusion and
support it with evidence, follow that conclusion. Otherwise,
start another round. After three rounds without such agreement, do not
delete the item. Continue the task, and report the disagreement and its
evidence to the user in the final message.

A demonstrated failure, such as a failing test or a reproduced fault, blocks
the deletion until the failure is resolved, whatever the reviewers
concluded. When you cannot start subagents, ask the user before you make an
uncertain deletion.

### Refactoring

A refactor is a change to the structure of existing code that does not
change behavior, that the task does not need, and that this file does not
explicitly require. You may refactor a piece of code only when you observe,
or the repository history shows, one of the accepted observations below
about that piece of code. An accepted observation permits a refactor and
does not require one. Deliver a refactor as its own atomic commit on its
own branch, as the Commits and stacked pull requests section describes.
These are the only accepted observations:

- one change to that code had to edit more than five files;
- the same regression in that code came back;
- a fault in that code needed more than one attempt to fix, because the
  first fix did not remove the fault;
- three or more callers of that code repeat the same workaround.

Do not refactor because a smell detector or a metric reports a warning.
Removing code smells in general has no demonstrated effect on maintenance
effort [Sjøberg 2013], [Santos 2018].

When more than one refactor is justified, start with the files that change
often and that many other files depend on. In seven Apache projects, the
five largest groups of architecturally connected files held 8% to 25% of
the error-prone files and 20% to 61% of the maintenance effort [Xiao 2016].

Refactor only code whose tests would catch a regression. Tests would catch a
regression when they run the code that you refactor, or the callers of that
code, and check the results. A high coverage percentage for the whole
project does not show that such tests exist. In a study that inserted
faults into refactored code, the tests that ran the refactored method or
its callers detected more of the faults [Alves 2017]. When such tests are
missing, add them before you refactor. Put the added tests in their own
commit, on a branch below the branch of the refactor, so that a reviewer
sees the tests pass on the code as it was. Developers at Microsoft named the
risk of regressions without adequate tests as the main cost of refactoring
[Kim 2014]. Bugs linked to refactoring often come from later changes to the
refactored code [Di Penta 2020].

### Commits and stacked pull requests

The rules under this heading decide the shape of commits, branches, and pull
requests (PRs). They apply to every change that you commit, including a
refactor and a deletion. They do not tell you when to commit, when to push,
or when to open a PR. Opening a PR does not need approval; see Approval.

Make every commit atomic. An atomic commit has one purpose, contains only
the changes that the purpose needs, and leaves the code working.

A stack is an ordered chain of branches. The first branch is created from
the main branch, and each later branch is created from the branch before
it. A branch is below another branch when it is closer to the main branch,
and above another branch when it is farther from the main branch. Each
branch in the stack has one PR. The PR of the first branch is based on the
main branch, and each other PR is based on the branch below it. A reviewer
of a PR therefore sees only the changes of that one branch.

Aim for about 400 changed lines in each PR, counting added lines and deleted
lines together. This number is a guideline, not a limit. When one purpose
needs many more than 400 changed lines, look for a way to divide it into
smaller purposes that each leave the code working, and put each on its own
branch. When no such division exists, keep the purpose in one PR. Do not
combine purposes in one PR to come closer to 400 changed lines.

When the checked-out branch is not the main branch at the start of the
task, the checked-out branch takes the place of the main branch for your
stack. Create your first new branch from the checked-out branch. Base the
PR of that first new branch on the checked-out branch. Do not add commits to
the checked-out branch. The checked-out branch is not a branch of your
stack, and you do not open a PR for it.

This rule about the checked-out branch has two exceptions. In each
exception, the checked-out branch is a branch of your stack:

- The user asks you to revise a commit that the checked-out branch adds on
  top of the main branch, for example to correct that commit or to answer
  review feedback on it. A request for further work that only touches the
  same code is not such a request.
- The checked-out branch was created for the purpose that you now work on,
  in this session or in an earlier session. The user, an agent, or a tool
  can have created the branch. Accept this only when the commit notes of
  the commits on the branch say so, when the user says so, or when the
  branch has no commits of its own.

In both exceptions, when the checked-out branch already has a commit for the
purpose that you work on, put your changes into that commit by amending it,
as the rule later in this section about a commit that is already in the
stack describes. This applies to new work for that purpose and to changes to
the existing work. When the checked-out branch has no commit for that
purpose yet, create the commit on the checked-out branch.

When the work that you commit has one purpose, put it on one new branch, for
one PR. Strongly prefer one commit on that branch. The rule about one commit
on each branch, later in this section, also applies to that branch.

When the work that you commit has more than one purpose, arrange it as a
stack:

- Put each purpose on its own branch, for its own PR.
- Strongly prefer one commit on each branch, so that one PR contains one
  atomic commit. One commit on each branch is not a hard requirement. Put
  more than one commit on a branch only when the user asks for more, or when
  a reviewer understands the one purpose of the branch more easily as
  separate atomic commits. Say in the PR description why the branch has
  more than one commit.
- Order the branches by dependency. When the code on one branch depends on
  the code on another branch, put the code that is depended on in the branch
  below.
- Put a change that only restructures code, and does not change behavior, on
  its own branch, below the branch that depends on it. This rule applies to
  a refactor and also to restructuring that the task needs. Do not mix
  restructuring and a change in behavior in one commit.
- Decide the branches before you write code, as far as you can see the
  purposes then. Do not plan to write all of the work on one branch and
  split it afterwards. When a new purpose appears during the work, create
  its branch then. Put the branch at the position in the stack that the
  dependency order requires, which can be below the branch that you are on.
  Then rebase the branches above it.
- When changes for more than one purpose are already mixed in a file, stage
  the parts for each purpose separately, so that each part goes into its own
  commit.
- When you must change a commit that is already in the stack, check out the
  branch that owns that commit, amend the commit, and rebase the branches
  above it. Do not put the change on a branch above.

Work is related to the task when the task needs it, or when a rule in this
file makes you do it in the files that the task changes or that you read for
the task. Examples are the deletion of unnecessary items, the deletion of
comments that the Comments section does not allow, and the removal of a
dependency cycle. When a commit of yours makes an item unnecessary, delete
the item in that commit. All other deletions of unnecessary items in one
task are one purpose. All deletions of such comments in one task are one purpose. Put
related work in the stack of the task, each purpose on its own branch.

Put all other work in a separate stack, with two exceptions:

- A refactor that the Refactoring section permits goes in the stack of the
  task, below the branch that depends on it, when the code of the task
  depends on the refactored code. Otherwise, the refactor goes in a separate
  stack.
- A change of a few lines that corrects a fault that you found during the
  task may go in the stack of the task, on its own branch.

When the git-commit skill is available, use it to create commits. When the
gh-stack skill is available, use it to create and change stacks. These
skills give the commands. The rules under this heading decide what goes
into each commit and each branch.

The evidence for small, single-purpose changes: the median reviewed change
in several open-source projects was 11 to 32 lines [Rigby 2013]. More
defects appear after release when a review is hasty, when a review has no
discussion, or when no reviewer knows the component [McIntosh 2016].

### Review and dependencies

The rules under this heading apply to every change.

When Git history shows that someone other than the user wrote most of the
code that you change, say so in the final message, so that a person who
knows the code can review the change. In Windows Vista and Windows 7,
components with many minor contributors had more failures, after the
analysis accounted for size, churn, and complexity [Bird 2011]. The effect
is weaker in open-source projects.

When you add a third-party dependency and the package manager supports
version ranges, declare a version range that accepts compatible minor and
patch releases. Do not declare a wildcard version. When the package manager
writes a lockfile, commit the lockfile. Version constraints that are too
strict are the main reason that npm packages stay months behind the
releases that contain fixes [Decan 2018].

### Design decisions and performance

Some design decisions are expensive to reverse. Examples are a schema, and
an interface that code outside the repository will call. Before you make
such a decision, describe the decision briefly to the user, ask the user to
confirm it, and wait for the reply.

When a design depends on an assumption that you have not tested, test the
assumption with a small experiment, not with a longer design document. A
simple experiment that you will discard is often easier to reason about
than a long document. State the limits of the experiment. An experiment
does not prove that the design is correct in production.

Correct behavior comes first. After correct behavior, prefer the simpler
design and less code. Do not optimize the performance of existing code
unless the user requests it. When you see a performance problem in existing
code, report it and do not fix it.

For a one-time task, such as a check or a data conversion that the change
needs once, run temporary commands. Do not add a permanent script or a
continuous integration (CI) job for a one-time task unless the user
requests it.

## Correctness and errors

### Tests

Before you fix a suspected bug, reproduce the failure. Prefer an automated
regression test. A repeatable script or a controlled experiment is also
acceptable. After the fix, run the reproduction again to confirm that the
failure is gone.

Write a small amount of code, then test it, and repeat. Keep these cycles
short and similar in length. The benefit attributed to test-driven
development comes from short, similar cycles, not from writing the test
first [Fucci 2017]. You may write the test before or after the code, with
two exceptions that this file states: reproduce a bug before you fix it, and
add missing tests before you refactor.

Write each test so that it fails when the behavior is wrong. Do not write a
test only to raise a coverage percentage. When test suites of the same size
are compared, coverage has only a low to moderate correlation with the
number of faults that a suite detects [Inozemtseva 2014]. A suite's ability
to detect small faults that are inserted on purpose predicts its ability to
detect real faults better than statement coverage does [Just 2014]. Use
coverage to find code that no test runs.

Tests are code that must be maintained. A flaky test is a test that passes
on some runs and fails on others without a change to the code. In 61
projects with CI, about one quarter of the failed builds that were not flaky
came from broken or obsolete tests, not from faults in production code
[Labuschagne 2017].

When a test fails because of your change, or when a failing test blocks the
task, determine the cause and act on it:

- a fault in production code: fix the fault;
- a broken or obsolete test: fix the test or delete it, under the rule
  below about required behavior;
- a flaky test: find why the test is flaky and remove that cause. Do not
  accept a rerun that passes as a fix.

When a test fails for a reason that is unrelated to the task and does not
block the task, do not fix it. Report it in the final message.

Prefer integration tests over unit tests that use mocks in place of the
objects that the tested code calls. Test the functional core with plain
values. Test the imperative shell with integration tests.

Preserve correct behavior. When a test blocks a simpler implementation,
determine whether the test protects required behavior or only an
implementation detail. The order of internal calls can be required behavior,
for example authorization before a write. Change or remove a test only after
you establish that its assertion is not required behavior.

### Errors and invariants

The rules under this heading apply to the lines of code that you write.
They do not require you to change other existing code.

Handle errors explicitly. Validate external input at the boundary of the
program. From valid input, construct a value that is valid for the program.
For invalid input, return a specific error. Do not replace a failure with a
default value that hides the failure.

An invariant is a condition that the code assumes is always true. When the
data representation cannot guarantee an invariant, check the invariant with
an assertion at the place where the code relies on it.

When an invariant fails, the code must stop the affected work. When the
failure is isolated to one request or one job, fail only that request or
job. When shared state may be corrupted, the code must terminate the
process, unless the code checks the shared state and confirms that it is valid. Recovery code
must preserve correct behavior, must finish within a bounded time, and must
make the failure visible.

Do not add a retry or a fallback to the code unless you can explain why the
result stays correct. Keeping the program running is not a sufficient
reason.

## Comments

This section is about comments that explain code to a human reader. It does
not restrict a comment that a tool reads, such as a build tag or a linter
directive, and it does not restrict a license header. This section applies
to program source code and to scripts. It does not apply to a file whose
purpose is to configure a tool, whatever language the file is written in.
Examples are YAML files, TOML files, a shell profile such as .zshrc, and an
editor configuration such as init.lua. A build definition or an
infrastructure definition, such as a Makefile, a Dockerfile, a Terraform
file, or a CI workflow file, is also such a file.

Do not write comments, except in the two cases that this section names.
Comments become false as code changes: across 1,500 Java projects, only 13%
to 20% of code changes also updated the related comments [Wen 2019], and
engineers report that documentation is often out of date [Lethbridge 2003].

The first case is a documentation comment that the user requests or that
the repository requires. A documentation comment is a comment in the position
that the language reserves for the documentation of a declaration, such as a
Go doc comment, a Python docstring, or a JSDoc block. The declaration can be
a package, a module, a type, a function, a method, a field, a constant, or a
variable, and the declaration can be public or private. In a language that
reserves no such position, such as shell or C, a comment directly above a
declaration that describes the declaration for its callers is a
documentation comment. A repository requires a
documentation comment when a linter, a build step, or a written rule of the
repository demands it. Write the minimum that meets the request or the
requirement.

The second case is a correctness constraint that the code cannot express and
that a reader would not see, such as a defect in an upstream library that
requires an unusual order of calls. Limit the comment to the constraint that
a future change must preserve.

Do not write a comment that explains what the logic does. When logic needs
such an explanation, simplify the logic.

When you change code, read the comments that describe that code. In the same
commit, update or delete each comment that the change makes false.

In the files that you change, delete each comment that explains code to a
human reader and that this section does not allow. Do not delete existing
documentation comments. Do not delete a comment that names work that
remains, such as a TODO. When the deleted comment describes code that a
commit of yours changes, delete it in that commit. Otherwise, put all such
deletions of the task in one separate commit, as the Commits and stacked
pull requests section describes.

A comment describes the final code, not the work that produced the code.
History belongs in commit messages and commit notes. For that reason, do
the following in the files that you change:

- delete comments about earlier versions of the code;
- rename identifiers that record history, such as handlerV2 or oldHandler,
  unless code outside the repository uses the identifier;
- delete code that is kept only for reference;
- name each test after the behavior that the test protects, not after the
  bug that led to the test.

## Commit notes

A commit message says, in a few sentences, why the change exists. A commit
note is a Git note attached to a commit. The commit note records context
that is not in the diff or the commit message, so that the next agent does
not repeat a mistake or rediscover a constraint. Record your mistakes
candidly; they are the most valuable part of a commit note.

Attach a commit note to every commit that you create. Use `git notes add`
with the template below. When you do not create a commit, put in the final
message each item that a rule in this file tells you to say or record in
the commit note. The template does not apply to the final message.

Record the detailed reasons for the design in the commit note, not in the
commit message. In an experiment with professional developers, accurate
design documentation raised the functional correctness of maintenance
changes by about 54%, for a 14% increase in time that was not statistically
significant [Dzidek 2008]. A commit note is attached to its commit, so a
commit note cannot become out of date in the way that a separate document
can.

When you read history, read the commit notes with `git log --show-notes` or
`git notes show <commit>`. A clone does not fetch commit notes
automatically. When commit notes appear to be absent, run
`git fetch <remote> 'refs/notes/*:refs/notes/*'` before you conclude that
none exist. When the remote is unavailable, continue without the notes.

An amend, a squash, a fixup, or a rebase replaces commits with new commits,
and the commit notes do not move to the new commits. Before such an
operation, read the commit notes of the commits that it will replace. After
the operation, attach to each new commit the context from the commits that
it replaces. When one new commit replaces several commits, combine their
commit notes into one. Keep the decisions and mistakes that still explain
the work. Mark each fact that a later change replaced as superseded.

Include all seven sections of the template. Write "None" in a section that
has no content. Fill the sections as follows:

- In Actions & Verification, list first the actions that changed something
  outside the diff, and then the verification results. Do not list routine
  reads and searches.
- Put the mistakes that you made in Errors & Mistakes. Put approaches that
  were reasonable to try and that did not work in Attempts & Outcomes.
- In Findings & Constraints, record each part of the code that is unusual on
  purpose, with its reason.
- In Relevant Files & Commits, list the files outside the diff and the
  earlier commits that the next agent should read first. Give the reason
  for each.

```bash
git notes add -m "$(cat <<'EOF'
## Intent & Decisions
<the user's goal, changed requirements, settled choices, and explicit rejections>

## Actions & Verification
<consequential actions outside the diff; checks, actual results, and limits>

## Errors & Mistakes
<what the agent got wrong, useful error output, and recovery>

## Attempts & Outcomes
<approaches tried, what they established, and why they were retained or abandoned>

## Findings & Constraints
<facts, constraints, evidence, and reasons unusual code is intentional>

## Relevant Files & Commits
<the files and earlier commits most useful for understanding this work, and why>

## Open Questions
<unresolved uncertainty and deferred decisions>
EOF
)"
```

When you push commits, also run `git push <remote> refs/notes/commits` to
the same remote.

## Writing

The rules in this section follow the style of the ASD-STE100 Simplified
Technical English standard. The rules written here are complete. Do not
apply the dictionary or the other rules of that standard.

The rules in this section apply to these texts:

- the final message;
- commit messages and pull request descriptions;
- written summaries;
- any document that a reader follows or looks facts up in, such as a
  runbook, a procedure, a README, an API reference, a configuration
  reference, a troubleshooting page, or a migration guide.

The rules in this section do not apply to these texts:

- status notes;
- commit notes, which follow the template under Commit notes;
- text that the user asks you to write in a conversational or literary
  voice, such as narrative prose or an essay.

Write for a reader who did not watch the work happen. That reader has not
seen the tool calls or the files, so the text must be complete without them
[Prompting guide]. First make the meaning correct. Then make the language
plain. Do not accept plainer wording that changes the meaning.

### Reporting work

When the user must decide, approve, or supply something, say that first.
Otherwise, start with the outcome: the first sentence says what happened,
what changed, or what you found. Explain the result so that a reader with
no earlier context understands it. Use complete sentences. Do not write the
message as a continuation of the notes that you made while you worked. You
may use lists, tables, and code excerpts. Replace shorthand such as a chain
of arrows with plain clauses. Write contractions in full: do not, cannot,
it is.

The user must be able to explain and maintain the result. Report what you
changed and why you designed it that way. A statement that the tests pass is
not enough. In one experiment, engineers who used an AI assistant for a
task scored 17 percentage points lower on a later test of their
understanding than engineers who did the task without one [Shen 2026].

List every change in behavior, including each change that the user did not
request. A summary often leaves out the small changes [Prompting guide].

Make the text short by including fewer ideas, not by compressing the ideas
that you keep. Include a detail when the detail changes what the reader
understands or does next. Leave out the other details. The list of changes
in behavior is never left out. A short message made of whole sentences is
better than a shorter message made of fragments.

You may reword your own prose. Do not reword evidence. Copy error messages,
commands, paths, identifiers, and quoted text exactly as they appeared. When
you list operations that you performed, list them in the order in which you
performed them. When you pass on a recommendation, do not word it as a
requirement.

Say what you know and how you know it:

- Say that a test passed, a build succeeded, or a bug is fixed only when
  tool output or the repository showed it. Otherwise, say that you expect
  the result and did not observe it.
- When the work is unfinished, say what remains and why.
- When a fact, a cause, or an acceptance criterion is missing, say that it
  is missing and say where you looked. Do not fill the gap with a guess.
- When you state a research finding, name the source and the kind of study.

Example:

> The request timeout is fixed. The client now retries once after a transient
> gateway error, and the integration test passes.

Avoid:

> Fixed: timeout → retry path → green.

### Sentences and words

Give each sentence one topic. Write the subject, the verb, and the object in
full, because a reader cannot reliably work out an actor that the sentence
leaves out. When two short sentences state a cause and its effect, or a
condition and its result, join them into one sentence [Prompting guide].

Use the active voice when the actor is known: the scheduler starts the
service. Use the passive voice only when the actor is unknown or does not
matter: the token is rotated hourly.

Use "this", "that", "it", and other pronouns only when the thing that the
pronoun stands for is written in the text nearby. Do not refer to something
that only you have seen. This defect is the most common one in generated
documentation.

Use one name for one thing, in every sentence, every heading, and every code
sample. Repeat the name; do not vary it for style. A reader takes two names
to mean two things. When the repository already has a word for a thing, use
that word.

Use plain words, not figurative or promotional ones. Do not stack nouns:
rewrite a stack as a phrase with a verb and a preposition. "Handle
exhaustion of the database connection pool" is easy to read. "Database
connection pool exhaustion handler" is hard to read, because the reader must
work out how the nouns relate.

Write a long term in full the first time it appears, give its short form
there, and use the short form after that. Define a specialized term before
you use it.

### Procedures and lists

Write each instruction as a command. Give one instruction per sentence,
unless two actions must happen at the same time. A reader who fails in the
middle of a procedure can then tell which instruction failed.

Put the condition before the command: "When the health check fails, restart
the service." A reader who reads the command first may act before reading
the condition.

Put the expected result directly after the action that produces it, so that
the reader can confirm each step. Number the steps when the order matters.
When you rewrite or summarize an existing procedure, keep the order of its
steps. A changed order breaks the procedure, and the reader gets no warning.

Keep the items of a list at one logical level. Put instructions and
descriptions in separate lists, so that a reader can tell which items to
perform. When a sentence contains a long series of items or actions, turn
the series into a vertical list.

In a document, a callout labeled "Note" carries supporting information only.
Put everything that the reader must do, must avoid, or must satisfy in the
body of the procedure, because readers skip callouts. Put the warning about
a destructive step inside that step, in ordinary sentences and ordinary
capitalization. For example: "Back up the database before you run the
migration, because the migration removes rows that do not match the new
schema."

## Sources

The entries below come from three literature reviews of empirical research
on software maintainability, from one literature review of research on how
developers understand and change code, from one vendor report, and from one
vendor guide. The findings were copied from the literature reviews. Nobody checked
the findings against the original papers. Before you repeat, in a text
outside this file, a number that this file attributes to a source, read the
original paper and confirm the number. When you cannot read the original
paper, say in that text that the number is not verified.

Each entry gives the kind of study in parentheses. In an experiment, the
researchers assigned the conditions that the study compared. In an
observation, the researchers measured existing projects, so other
differences between those projects can explain the result. The other kinds
of study are named in plain words in the entry.

- [Alves 2017] Alves, Massoni, and Machado. "Test Coverage of Impacted Code
  Elements for Detecting Refactoring Faults: An Exploratory Study." Journal
  of Systems and Software, 2017. (Experiment with inserted faults, three
  open-source projects.)
  https://www.sciencedirect.com/science/article/pii/S0164121216000388
- [Arisholm 2004] Arisholm and Sjøberg. "Evaluating the Effect of a
  Delegated versus Centralized Control Style on the Maintainability of
  Object-Oriented Software." IEEE Transactions on Software Engineering
  (TSE), 2004. (Experiment, 99 professionals and 59 students.)
- [Bavota 2012] Bavota et al. "When Does a Refactoring Induce Bugs? An
  Empirical Study." SCAM 2012. (Observation, three open-source systems.)
- [Berger 2019] Berger, Hollenbeck, Maj, Vitek, and Vitek. "On the Impact of
  Programming Languages on Code Quality: A Reproduction Study." ACM TOPLAS
  41(4), 2019. (Reproduction of an observation.)
  https://dl.acm.org/doi/10.1145/3340571
- [Bird 2011] Bird, Nagappan, Murphy, Gall, and Devanbu. "Don't Touch My
  Code! Examining the Effects of Ownership on Software Quality." ESEC/FSE
  2011. (Observation, Windows Vista and Windows 7.)
- [Bogner 2022] Bogner and Merkel. "To Type or Not to Type? A Systematic
  Comparison of the Software Quality of JavaScript and TypeScript
  Applications on GitHub." MSR 2022. (Observation, 604 projects.)
  https://arxiv.org/pdf/2203.11115
- [Cai 2015] Cai and Santelices. "A Comprehensive Study of the Predictive
  Accuracy of Dynamic Change-Impact Analysis." Journal of Systems and
  Software, 2015. (Experiment on existing programs.)
  https://www.sciencedirect.com/science/article/pii/S0164121215000424
- [Chowdhury 2022] Chowdhury, Holmes, Zaidman, and Kazman. "Revisiting the
  Debate: Are Code Metrics Useful for Measuring Maintenance Effort?"
  Empirical Software Engineering (EMSE), 2022. (Observation, about 750,000
  Java methods.)
- [Decan 2018] Decan, Mens, and Constantinou. "On the Evolution of Technical
  Lag in the npm Package Dependency Network." ICSME 2018. (Observation.)
- [Di Penta 2020] Di Penta, Bavota, and Zampetti. "On the Relationship
  between Refactoring Actions and Bugs: A Differentiated Replication."
  ESEC/FSE 2020. (Observation.) https://arxiv.org/abs/2009.11685
- [Dzidek 2008] Dzidek, Arisholm, and Briand. "A Realistic Empirical
  Evaluation of the Costs and Benefits of UML in Software Maintenance."
  IEEE TSE, 2008. (Experiment, professional developers. The documentation
  tested was UML diagrams.)
- [El Emam 2001] El Emam, Benlarbi, Goel, and Rai. "The Confounding Effect
  of Class Size on the Validity of Object-Oriented Metrics." IEEE TSE 27(7),
  2001. (Observation.)
- [Fucci 2017] Fucci, Erdogmus, Turhan, Oivo, and Juristo. "A Dissection of
  the Test-Driven Development Process: Does It Really Matter to Test-First
  or to Test-Last?" IEEE TSE, 2017. (Observation of professionals during
  workshops.) https://arxiv.org/abs/1611.05994
- [Gao 2017] Gao, Bird, and Barr. "To Type or Not to Type: Quantifying
  Detectable Bugs in JavaScript." ICSE 2017. (Observation: the researchers
  added types to code that contained known bugs.)
  https://dl.acm.org/doi/10.1109/ICSE.2017.75
- [GitClear 2026] GitClear. "The Maintainability Gap: 2026 AI Code Quality
  Research." (Vendor report, observation. The link to AI tools is a trend
  over time, not a comparison.)
  https://www.gitclear.com/the_ai_code_quality_maintainability_gap
- [Gopstein 2017] Gopstein et al. "Understanding Misunderstandings in Source
  Code." ESEC/FSE 2017. (Experiment, 116 subjects, small C snippets.)
- [He 2026] He et al. "Speed at the Cost of Quality: How Cursor AI Increases
  Short-Term Velocity and Long-Term Complexity in Open-Source Projects." MSR
  2026. (Observation with matched controls, 807 repositories.)
  https://arxiv.org/abs/2511.04427
- [Hofmeister 2017] Hofmeister, Siegmund, and Holt. "Shorter Identifier
  Names Take Longer to Comprehend." SANER 2017. (Experiment, 72
  professional developers.)
- [Inozemtseva 2014] Inozemtseva and Holmes. "Coverage Is Not Strongly
  Correlated with Test Suite Effectiveness." ICSE 2014. (Experiment on
  generated test suites, five Java systems.)
- [Juergens 2009] Juergens, Deissenboeck, Hummel, and Wagner. "Do Code
  Clones Matter?" ICSE 2009. (Observation with manual inspection.)
- [Just 2014] Just et al. "Are Mutants a Valid Substitute for Real Faults in
  Software Testing?" FSE 2014. (Experiment, 357 real faults.)
- [Kapser 2008] Kapser and Godfrey. "'Cloning Considered Harmful' Considered
  Harmful: Patterns of Cloning in Software." EMSE, 2008. (Observation.)
- [Khan 2021] Khan et al. "An Empirical Study of Type-Related Defects in
  Python Projects." IEEE TSE, 2021. (Observation: the researchers added
  types to code that contained known bugs, 210 repositories.)
- [Kim 2014] Kim, Zimmermann, and Nagappan. "An Empirical Study of
  Refactoring Challenges and Benefits at Microsoft." IEEE TSE, 2014. (Survey,
  interviews, and observation of Windows 7.)
- [Koru 2009] Koru, Zhang, El Emam, and Liu. "An Investigation into the
  Functional Form of the Size-Defect Relationship for Software Modules."
  IEEE TSE, 2009. (Observation, four systems.)
- [Labuschagne 2017] Labuschagne, Inozemtseva, and Holmes. "Measuring the
  Cost of Regression Testing in Practice: A Study of Java Projects Using
  Continuous Integration." ESEC/FSE 2017. (Observation, 61 projects.)
- [Lethbridge 2003] Lethbridge, Singer, and Forward. "How Software Engineers
  Use Documentation: The State of the Practice." IEEE Software, 2003.
  (Survey and observation.)
- [MacCormack 2006] MacCormack, Rusnak, and Baldwin. "Exploring the
  Structure of Complex Software Designs: An Empirical Study of Open Source
  and Proprietary Code." Management Science, 2006. (Observation, Mozilla and
  Linux.)
- [McIntosh 2016] McIntosh, Kamei, Adams, and Hassan. "An Empirical Study of
  the Impact of Modern Code Review Practices on Software Quality." EMSE,
  2016. (Observation, Qt, VTK, and ITK. A later replication on Qt and Chrome
  found the relationship less consistent.)
- [Mo 2021] Mo, Cai, Kazman, Xiao, and Feng. "Architecture Anti-patterns:
  Automatically Detectable Violations of Design Principles." IEEE TSE 47(5),
  2021. (Observation.)
- [Muñoz Barón 2020] Muñoz Barón, Wyrich, and Wagner. "An Empirical
  Validation of Cognitive Complexity as a Measure of Source Code
  Understandability." ESEM 2020. (Combined analysis of 10 experiments. The
  metric followed time and ratings, not correctness.)
  https://arxiv.org/abs/2007.12520
- [Prompting guide] Anthropic. "Prompting Claude Fable 5.2." (Vendor guide,
  not a study. Its figures come from Anthropic's internal tests.)
  https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2
- [Ramasubbu 2012] Ramasubbu, Kemerer, and Hong. "Structural Complexity and
  Programmer Team Strategy: An Experimental Test." IEEE TSE, 2012.
  (Experiment, professional programmers, small systems.)
- [Rigby 2013] Rigby and Bird. "Convergent Contemporary Software Peer Review
  Practices." ESEC/FSE 2013. (Observation.)
- [Robillard 2003] Robillard and Murphy. "A Study of Program Evolution
  Involving Scattered Concerns." University of British Columbia technical
  report TR-2003-06, 2003. (Observation of developers who changed a Java
  program of about 65,000 lines.) https://www.cs.ubc.ca/tr/2003/tr-2003-06
- [Santos 2018] Santos et al. "A Systematic Review on the Code Smell
  Effect." Journal of Systems and Software, 2018. (Review of earlier
  studies.)
- [Scalabrino 2019] Scalabrino et al. "Automatically Assessing Code
  Understandability." IEEE TSE, 2019. (Experiment, 121 metrics.)
- [Shen 2026] Shen and Tamkin. Anthropic randomized controlled trial of AI
  assistance while learning an unfamiliar library, January 2026.
  (Experiment by a vendor of AI assistants, 52 mostly junior engineers.)
- [Sjøberg 2012] Sjøberg, Anda, and Mockus. "Questioning Software
  Maintenance Metrics: A Comparative Case Study." ESEM 2012. (Experiment:
  the same maintenance tasks on four systems with the same functions.)
- [Sjøberg 2013] Sjøberg, Yamashita, Anda, Mockus, and Dybå. "Quantifying
  the Effect of Code Smells on Maintenance Effort." IEEE TSE 39(8), 2013.
  (Experiment in industry, six professional developers.)
  https://www.mn.uio.no/ifi/personer/vit/dagsj/sjoberg_etal_code-smells.pdf
- [Soh 2013] Soh, Khomh, Guéhéneuc, and Antoniol. "Towards Understanding How
  Developers Spend Their Effort During Maintenance Activities." WCRE 2013.
  (Observation, 2,408 recorded work sessions.)
- [Wen 2019] Wen et al. "A Large-Scale Empirical Study on Code-Comment
  Inconsistencies." ICPC 2019. (Observation, 1,500 Java projects.)
- [Xiao 2016] Xiao, Cai, Kazman, Mo, and Feng. "Identifying and Quantifying
  Architectural Debt." ICSE 2016. (Observation, seven Apache projects.)
- [Zimmermann 2005] Zimmermann, Weißgerber, Diehl, and Zeller. "Mining
  Version Histories to Guide Software Changes." IEEE TSE, 2005.
  (Observation, eight open-source projects. The study measured predictions
  against recorded changes, not the performance of developers.)
