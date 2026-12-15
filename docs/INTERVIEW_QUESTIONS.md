# 50 Interview Questions and Answers

Questions an interviewer or examiner may ask about this project, with answers based on the code and results in this repository. See the [README](../README.md) for the overview.

**Sections:** [Overview](#a-project-overview-1-8) · [Text matching](#b-information-retrieval-9-19) · [Spectrum and formulas](#c-spectrum-based-fault-localization-20-30) · [Filter and tie-breaking](#d-combining-the-two-31-37) · [Evaluation](#e-evaluation-38-43) · [Engineering and reflection](#f-engineering-and-reflection-44-50) · [Numbers to remember](#numbers-to-remember)

---

## A. Project overview (1-8)

### 1. Explain your project in one minute.

When a program fails, a developer has to find the faulty line among thousands. My project ranks lines by how suspicious they are, using two clues. The bug report's words show which files are related, and the tests show which lines ran when the program failed.

I rebuilt a 2023 research method called ISBL that combines these clues and ran it on three real Apache Commons Lang bugs. I then compared 12 text models and 11 scoring formulas. Better word weighting found the right file every time, and using the report to break ties improved the line ranking on two of the three bugs.

### 2. What problem does bug localization solve?

It reduces the amount of code a developer reads before finding a fault. The output is a ranked list, so a good method places the faulty line near the top. It does not fix the bug or prove that a line is wrong.

### 3. What was the aim of the project?

There were four aims: rebuild the paper's method, measure it honestly on real bugs, explain why it succeeds or fails, and test improvements. The third turned out to be the most valuable, because it showed that ties, not text matching, limit the line ranking on these bugs.

### 4. What is ISBL, and what are its steps?

ISBL is the method from *Statement-level Software Bug Localization based on Information Retrieval and Spectrum* (IEEE SMC 2023).

1. Rank source files by similarity to the bug report.
2. Keep the top k% of files.
3. Remove all other files' lines from the test coverage data, then remove tests that no longer cover anything.
4. Score the remaining lines with Ochiai or DStar and rank them.

### 5. Why use both the bug report and the tests?

They are different kinds of evidence. The report describes the *topic* of the failure but rarely names a line. The tests give line-level *behaviour* but cannot separate lines that always run together. Each can supply something the other lacks.

### 6. What is the hidden concept behind the project?

Both halves perform the same calculation. Text matching is a cosine between a report vector and a file vector. Ochiai is a cosine between "which tests ran this line" and "which tests failed".

The deeper lesson is that a formula cannot create information. Lines with the same coverage counts always tie, whatever the formula. Only new evidence, such as the report's words, can separate them.

### 7. Did you reproduce the paper's results?

No. I rebuilt the method and it works end to end, but I ran 3 bugs and the paper uses 373. I also used my own text models in place of the paper's BugLocator and Gharibi filters. My results explain the method's behaviour on three bugs; they neither confirm nor contradict the paper's averages.

### 8. What is your own contribution, beyond the paper?

- A comparison of 12 text models in 23 configurations, with an explanation of why raw word counts fail.
- A false-exclusion analysis, showing when the filter throws the buggy file away.
- A tie-breaker that uses the report's words only for exactly tied lines.
- Reporting of worst, average and best rank, so ties are visible.
- A faster coverage runner, and a script that prepares Defects4J Lang bugs on Windows.

---

## B. Information retrieval (9-19)

### 9. How is bug localization an information retrieval problem?

The bug report is the query and the source files are the documents. The system ranks files by relevance to the report, as a search engine ranks pages.

### 10. How do you preprocess the text?

The baseline lowercases the text, extracts words of two or more characters, and removes Java keywords and common English words. Optional steps split identifiers such as `createNumber`, stem words, remove the Apache licence header and remove stack-trace lines from the report.

### 11. What is cosine similarity, and why use it?

It measures the angle between two vectors:

```
cos(a, b) = (a · b) / (|a| × |b|)
```

With word weights that are never negative, it lies between 0 and 1. Dividing by the lengths means a long file does not win simply by containing more words.

### 12. What is TF-IDF?

TF-IDF multiplies how often a word appears in a document (TF) by how rare it is across all documents (IDF). A typical IDF is `log(N / df)`, where N is the number of files and df is the number containing the word. "Locale" gets a high weight in this project, while "string" gets a low one.

### 13. Why did the paper's raw word-count cosine perform poorly?

It treats every word as equally informative, so common words dominate. On Lang-1, 91% of the top file's score came from words found in more than half of the files, and "not" alone gave 69%. That file, `Validate.java`, was wrong. The correct file ranked 8th. With TF-IDF it ranked 1st.

### 14. How do you know your cosine implementation is correct?

I compared it with scikit-learn and SciPy on all three bugs. The largest difference was about 1e-16, which is floating-point rounding, and the rankings were identical. I also tested its properties: it is symmetric, gives 1 for identical vectors and 0 for an empty vector, and ignores scaling. That showed the weakness was the weighting, not the arithmetic.

### 15. What is BM25, and how does it differ from TF-IDF?

BM25 also rewards rare words, with two changes. Repeated words give diminishing returns, controlled by `k1` (1.2 here), and long documents are penalised, controlled by `b` (0.75 here). On Lang-2 it ranked the buggy file 8th, while TF-IDF ranked it 1st. That is one bug, so it does not show that TF-IDF is better in general.

### 16. What is rVSM?

It is the revised Vector Space Model from BugLocator. It uses logarithmic term frequency and IDF in a cosine, then multiplies by a factor that favours larger files, because larger files tend to contain more bugs. I implemented this formula but not BugLocator's use of similar past bugs, because I had no bug history.

### 17. What happened with the stack trace in Lang-2?

The report contains 49 stack-trace lines from an unrelated project, which add words such as "org", "apache" and "maven". Removing them improved most models: raw counts moved from 23rd to 10th, and TF-IDF with splitting and stemming from 5th to 1st.

Stack traces are not always noise. A trace naming the project's own classes can be strong evidence, so a better approach would keep those lines and drop the foreign ones.

### 18. Do identifier splitting and stemming always help?

No. On Lang-2 they moved TF-IDF from 1st to 5th and BM25 from 8th to 26th. Splitting creates more matches, including false ones when the report is noisy. Preprocessing should be tested, not assumed to help.

### 19. Would embeddings or a large language model do better?

Possibly, when the report and code use different words for the same idea, because TF-IDF needs shared words. On these three bugs TF-IDF already ranks the file 1st, so there is no room to show an improvement at file level. I would test embeddings on harder bugs and compare them with TF-IDF, which is cheap, deterministic and easy to explain.

---

## C. Spectrum-based fault localization (20-30)

### 20. What is a program spectrum?

It is a record of which lines each test executed, together with each test's pass or fail result. It can be seen as a matrix with tests as rows and lines as columns.

### 21. What do ef, ep, nf and np mean?

For one line:

- `ef`: failing tests that ran it
- `ep`: passing tests that ran it
- `nf`: failing tests that did not run it
- `np`: passing tests that did not run it

High `ef` and low `ep` make a line suspicious.

### 22. Explain Ochiai with an example.

```
Ochiai = ef / sqrt((ef + nf) × (ef + ep))
```

In Lang-1, the buggy lines have `ef = 1`, `nf = 0` and `ep = 3`. The score is 1 / sqrt(1 × 4) = 0.5, the highest in the program. The score falls as more passing tests run the line.

### 23. Why is Ochiai the same as cosine similarity?

Represent a line by a vector with 1 for each test that ran it, and the failures by a vector with 1 for each failing test. The dot product is `ef`. The vector lengths are `sqrt(ef + ep)` and `sqrt(ef + nf)`. Dividing gives exactly the Ochiai formula. I checked this numerically for every covered line of the three bugs.

### 24. What is DStar, and what happens when its denominator is zero?

`DStar = ef^star / (ep + nf)`. I used an exponent of 2, which is an assumption because the paper's formula is unclear. If a line is run by every failing test and no passing test, the denominator is zero. My code returns infinity, meaning most suspicious, or 0 if `ef` is also zero.

### 25. Why did ten formulas give the same rank?

All three bugs have exactly one failing test. Lines run by it have `ef = 1` and `nf = 0`, so they differ only in `ep`. Ochiai becomes `1 / sqrt(1 + ep)` and DStar becomes `1 / ep`. Both fall as `ep` grows, so they give the same order. With several failing tests the formulas could differ.

### 26. Why was Wong2 so much worse?

Wong2 is `ef - ep`, with no normalisation. A buggy line with `ef = 1` and `ep = 3` scores -2. A line never run by the failing test but run by one passing test scores -1, which is higher. On Lang-1, 710 such irrelevant lines score at least as high as the buggy ones.

### 27. Why do ties happen?

Lines in the same straight-line block run together, so every test gives them the same counts. On Lang-1, six lines have identical counts, so every formula gives them the same score. Only five distinct score values exist across 981 lines.

### 28. How do you handle ties?

I report three ranks for the best-placed buggy line: the worst, average and best positions its tie allows. For Lang-1 these are 6, 3.5 and 1. The headline metrics use the worst case. Reporting only the best case would make the same ranking look perfect.

### 29. How does the method handle missing code?

Coverage can only score lines that exist. For these *omission* bugs I use the first line after the gap as the answer. Lang-2 and Lang-3 are examples. The line is a reasonable place to point a developer, but it is a convention, and another choice could change the rank.

### 30. Can a correct line rank above the buggy one?

Yes. The score measures association with failure, not cause. On Lang-2, the line that throws the exception scores 0.71 and the buggy location scores 0.41, because the throwing line is run by fewer passing tests. It shows the symptom of the bug, not the cause.

---

## D. Combining the two (31-37)

### 31. How does the file filter change the line scores?

It does not change them while the failing tests remain. Any test that covers a kept line also remains, so that line's `ef` and `ep` are the same, and so is its Ochiai score. The filter only removes competing lines. I confirmed that no surviving line's Ochiai score changed on the three bugs, using two text models at k = 10% and 50%.

### 32. Why did ISBL not beat plain Ochiai here?

Every line tied with or above the buggy line is in the buggy file itself. The filter must keep that file, so all the competitors remain. ISBL can improve a rank only when some of them are in a file that the filter removes.

### 33. Is the filter useless, then?

No. With TF-IDF at k = 10% it removed about 47% of the lines without losing a bug. That leaves less to score and display, and could help on bugs with competitors in other files. On these three bugs it simply did not improve the rank.

### 34. How do you choose k?

It is a trade-off. A small k removes more code but risks losing the buggy file. With raw counts, k = 10% lost 2 of 3 bugs, while k = 25% and 50% lost none. With TF-IDF, 10% was safe on all three. I used 50% as the main setting because the paper recommends it. In practice I would choose k on separate bugs, favouring safety.

### 35. What happens if the filter removes the buggy file?

The method fails on that bug, because later steps never see the line. This is called false exclusion. I count such a bug as not found instead of leaving it out of the average, which would hide the failure. One safeguard is to push low-ranked files down the list without deleting them.

### 36. How does your tie-breaker work?

Lines are sorted first by their spectrum score. Only when two scores are exactly equal does the code compare a text score: the total IDF weight of words shared by the line and the bug report. On Lang-1, `int hexDigits = ...` shares "hex" and "digits" with the report, so it moves above lines such as `break;`.

The average rank improved from 3.5 to 2 on Lang-1 and Lang-3. On Lang-2 it did not change, because the tied lines share no words with the report.

### 37. Why not add the two scores with weights?

I tested that. The blend using file and line text gave average ranks of 2, 6 and 5, against 3.5, 3 and 3.5 for Ochiai: better on one bug and worse on two. A blend lets weak text evidence override strong test evidence. The tie-breaker can act only where the tests have no preference.

---

## E. Evaluation (38-43)

### 38. Where does the correct answer come from? Is there data leakage?

It comes from the developers' real fix, stored as a Defects4J patch. The lines that the fix changed are the buggy lines. The ranking code never uses them; they are read only for grading.

One realistic caveat is that the failing test was written with the fix. The method assumes someone has already written a test that reproduces the bug.

### 39. Explain TOP@N, MRR and EXAM.

- **TOP@N:** the number of bugs with a buggy line in the first N positions.
- **MRR:** the average of 1/rank. Ranks 1, 2 and 4 give (1 + 0.5 + 0.25) / 3 = 0.583.
- **EXAM:** the share of lines read before reaching the bug. Lower is better.

TOP@N is closest to what developers experience, because few people read a long list.

### 40. Why can EXAM be misleading?

It depends on program size. On Lang-1, reading six lines of 981 gives 0.6%, but with the full test suite the same six lines of about 11,100 give 0.05%. The developer's effort is identical. Filtering also changes the denominator, so my experiment tables use the same denominator for every method.

### 41. Are your results statistically significant?

No, and I do not claim that they are. With three bugs, even three wins out of three could not reach the usual 5% level in a two-sided Wilcoxon test, where the smallest possible p-value is 0.25. The code calculates confidence intervals and p-values, but they become useful only with many more bugs.

### 42. Did you tune on the test data?

The settings of the text models and formulas were fixed in advance. However, I highlighted the tie-breaker after seeing 12 hybrid variants on the same three bugs, which is selection bias. I treat it as a hypothesis to be confirmed on bugs not used to choose it.

### 43. What are the main threats to validity?

- **Generalisation:** three bugs from one Java library, two of them in the same file.
- **Ground truth:** changed lines are not always the only faulty lines, and omission bugs need a convention.
- **Reconstruction:** the paper leaves out details such as tie handling, so I made assumptions.
- **Tooling:** JaCoCo replaces the original coverage tool, so line counts may differ.

---

## F. Engineering and reflection (44-50)

### 44. What is Defects4J, and why use it?

It is a collection of real, reproducible Java bugs. Each has a buggy version, a fixed version and at least one test that exposes the bug. Real bugs are more convincing than artificial ones, and it is widely used in this research area.

### 45. How did you collect coverage for each test?

I wrote a Java program that runs JUnit tests with the JaCoCo agent. It resets the coverage data before each test, then saves the lines covered and the result after it. Normal coverage reports combine all tests, which would not give the `ef` and `ep` counts.

### 46. What was the bottleneck, and how did you fix it?

Coverage collection took 98% of the time, and 97.7% of that was JaCoCo analysing every class after every test. I changed it to analyse only classes the test actually executed. The JVM coverage step for Lang-1 fell from about 9.5 to 1.2 seconds, roughly 8 times faster, with identical coverage. I measured before optimising, so I fixed the right part.

### 47. What was the hardest practical problem?

Building old bugs on Windows. Defects4J's repository download for Lang is no longer available, and its commit IDs do not match GitHub's. My script searches the Apache history for a commit where the Defects4J patch applies cleanly, then builds it with Java 8. It accepts a bug only if the documented failing test really fails.

### 48. How did you test the code, and did testing reveal a mistake?

There are 104 unit tests, covering formulas, zero denominators, ties, metrics, patch reading and comparison with scikit-learn.

The most useful lesson came from checking a surprising result. An early full-suite run showed ISBL clearly beating DStar. The cause was 17 false failures, from abstract test classes and differences in Java version and locale. After I counted only documented failing tests, the improvement disappeared. I now check unexpectedly good results first.

### 49. Would this work in a real company?

As an assistant, yes, under certain conditions. It needs a reproducing test, per-test coverage and a useful report. It could run in continuous integration and suggest a few lines when a test fails. Flaky tests, the cost of coverage and vague reports would be the main obstacles. I would show developers the evidence for each suggestion as well as its rank.

### 50. What would you do next, and what did you learn?

Next, I would run the remaining Lang bugs and other projects, test the unchanged tie-breaker on them, add BugLocator's bug history, and try generating tests that separate tied lines.

I learned three things. Understand why a method fails before making it more complex. Better information is worth more than a cleverer formula. And state the limits of the evidence clearly: three bugs can explain a mechanism, but they cannot prove a general improvement.

---

## Numbers to remember

| Item | Value |
|---|---|
| Bugs tested / bugs in the paper | 3 / 373 |
| Source files per bug | 108 |
| Text models / configurations / formulas | 12 / 23 / 11 |
| Buggy file rank, raw counts (Lang-1, 2, 3) | 8, 23, 16 |
| Buggy file rank, TF-IDF or rVSM | 1, 1, 1 |
| Bugs lost at k = 10%, raw counts / TF-IDF | 2 of 3 / 0 of 3 |
| Average line rank, Ochiai or ISBL | 3.5, 3, 3.5 |
| Average line rank with tie-breaker | 2, 3, 2 |
| Lang-1 tie | 6 lines, 3 of them buggy |
| Coverage speed-up | About 8 times |
| Unit tests | 104 |
