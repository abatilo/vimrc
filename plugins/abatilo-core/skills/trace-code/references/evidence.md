# Evidence for the method

Read this file when the user asks why a step exists, or how strong the
support for a step is.

The method comes from one literature review of research on how developers
understand and change code. Nobody checked the findings below against the
original papers. Before you repeat a number from this file in another text,
read the original paper, or say that the number is not verified.

The sequence of nine steps is a synthesis. No study tested the nine steps as
one procedure. Most of the studies used Java, students, or small systems, so
the support is weaker for Go, for distributed systems, and for very large
repositories.

| Step | Finding | Source |
|:-----|:--------|:-------|
| 1 | Developers who change code ask a recurring set of questions, and 44 kinds were recorded. | Sillito, Murphy, and De Volder, "Asking and Answering Questions During a Programming Change Task", IEEE TSE 2008. Observation. |
| 2, 4 | The developers who changed an unfamiliar Java program successfully investigated specific concerns and followed structural references. | Robillard and Murphy, "A Study of Program Evolution Involving Scattered Concerns", UBC TR-2003-06. Observation. |
| 2, 4 | About 62% of the files that developers explored were not relevant to the change, and more such files meant longer tasks. | Soh, Khomh, Guéhéneuc, and Antoniol, "Towards Understanding How Developers Spend Their Effort During Maintenance Activities", WCRE 2013. Observation, 2,408 recorded sessions. |
| 3 | Developers with a visualization of execution traces were about 22% faster and 43% more correct on eight comprehension tasks. | Cornelissen, Zaidman, and van Deursen, "A Controlled Experiment for Program Comprehension through Trace Visualization", IEEE TSE 2011. Experiment. |
| 3 | Combining a run with a study of the code structure finds the code of a feature. | Eisenbarth, Koschke, and Simon, "Locating Features in Source Code", IEEE TSE 2003. |
| 5 | Impact predictions from executions alone had precision of about 38% to 50% and recall of about 50% to 56%. | Cai and Santelices, "A Comprehensive Study of the Predictive Accuracy of Dynamic Change-Impact Analysis", Journal of Systems and Software 2015. |
| 6 | In eight open-source projects, the history of earlier commits predicted further places that a change had to edit. | Zimmermann, Weißgerber, Diehl, and Zeller, "Mining Version Histories to Guide Software Changes", IEEE TSE 2005. Observation. The study measured predictions, not the performance of developers. |
| 7 | No experiment supports the rule to put a change where the rule or the state is already owned. It is a design judgment. | None. |
| 8 | None of 12 code smells was linked to more maintenance effort after the analysis accounted for file size and the number of changes. | Sjøberg, Yamashita, Anda, Mockus, and Dybå, "Quantifying the Effect of Code Smells on Maintenance Effort", IEEE TSE 2013. Experiment in industry. |
| 8 | The evidence that links code smells to maintenance effort is weak or inconsistent. | Santos et al., "A Systematic Review on the Code Smell Effect", Journal of Systems and Software 2018. Review. |
| 9 | Tests that ran a refactored method or its callers detected more inserted faults. | Alves, Massoni, and Machado, "Test Coverage of Impacted Code Elements for Detecting Refactoring Faults: An Exploratory Study", Journal of Systems and Software 2017. |
| 9 | Refactorings that move methods in a class hierarchy are followed by bug fixes more often than other refactorings. | Bavota et al., "When Does a Refactoring Induce Bugs? An Empirical Study", SCAM 2012. Observation. |

The names of some authors in this table come from memory and not from the
literature review.
