# Finding the Buggy Line: Bug Localization with Information Retrieval and Test Spectra

Given a **bug report** and a **failing test**, this project ranks the lines of a Java program by how likely each one is to contain the bug.

It rebuilds, from the paper's text, the ISBL method of *"Statement-level Software Bug Localization based on Information Retrieval and Spectrum"* (Li, Yue, Lan, Cui; IEEE SMC 2023). It then examines where the method succeeds, where it cannot help, and what can be improved. Everything runs on real bugs from [Defects4J](https://github.com/rjust/defects4j).

> **Scope.** The full pipeline runs on **three real bugs** (Defects4J Lang-1, Lang-2, Lang-3). The paper evaluates 373 bugs, so its headline numbers are **not** reproduced here. The results below explain how the method behaves on these bugs; they are not statistical proof.

**Contents:** [Aim](#1-aim-and-purpose) · [Findings](#2-key-findings) · [How it works](#3-how-it-works) · [The hidden concept](#4-the-hidden-concept) · [Work done](#5-what-was-built) · [Results](#6-results) · [How to run](#7-how-to-run-it) · [Repository layout](#8-repository-layout) · [Limitations](#9-limitations-and-differences-from-the-paper) · [Glossary](#10-glossary) · [Interview Q&A](docs/INTERVIEW_QUESTIONS.md)

---

## 1. Aim and purpose

**The problem.** When software fails, a developer may have thousands of lines to search. Reading them in a good order saves time.

**Two clues are usually available:**

| Clue | What it tells us | Weakness |
|---|---|---|
| The bug report (text) | Which **files** are about the same topic | Says little about the exact line |
| The tests (which lines ran, and pass or fail) | Which **lines** are linked to the failure | Many lines run together and look identical |

**The project set out to:**

1. Rebuild the paper's method, which uses the text clue to filter files and then the test clue to rank lines.
2. Measure it honestly on real bugs, including how ties are counted.
3. Explain *why* it works or fails, not only report a score.
4. Test improvements: better text matching, more scoring formulas, and using the report to break ties.

## 2. Key findings

1. **The weighting of words matters more than the similarity formula.** The paper's raw word-count cosine ranks the buggy file 8th, 23rd and 16th of 108. TF-IDF and rVSM with the same preprocessing rank it **1st on all three bugs**.
2. **A weak file filter can discard the bug.** Keeping the top 10% of files, raw word counts lose the buggy file on **2 of 3 bugs**. TF-IDF keeps it on all three while removing about 47% of the candidate lines.
3. **The file filter did not improve the line ranking on these bugs.** Every line tied with or ranked above the buggy line is in the same file as the bug, so removing other files cannot help.
4. **Changing the scoring formula did not help either.** Ten of eleven formulas give the buggy line the same rank, and the eleventh (Wong2) is far worse.
5. **New information breaks ties; new arithmetic does not.** Using the report's words only to order tied lines improves the average rank from **3.5 to 2** on Lang-1 and Lang-3. Lang-2 does not change.
6. **Coverage collection was the bottleneck** (98% of run time). Analysing only the classes each test executed made the JVM coverage step about **8 times faster** on Lang-1, with identical coverage.

## 3. How it works

```mermaid
flowchart TD
    R["Bug report<br/>(Jira title + description)"] --> A
    S["Buggy source code<br/>(108 Java files)"] --> A
    T["Project tests<br/>(at least one fails)"] --> B
    A["<b>A. Rank files by text similarity</b><br/>ir.py, ir_models.py"] --> K["Keep the top k% of files"]
    B["<b>B. Record the lines each test runs</b><br/>CoverageRunner.java + JaCoCo"] --> SP["Spectrum: ef, ep, nf, np per line<br/>spectrum.py"]
    K --> RD["Reduce the spectrum to the kept files"]
    SP --> RD
    RD --> C["<b>C. Score each line</b><br/>Ochiai, DStar and 9 others<br/>sfl.py"]
    C --> H["Extension: break exact ties with report words<br/>hybrid.py"]
    H --> D["<b>D. Compare with the real fix</b><br/>metrics.py, diagnostics.py"]
```

**Step A: text.** The report and each source file become word vectors, and files are ranked by similarity to the report.

**Step B: tests.** Each test runs separately under JaCoCo. For every line, four numbers are counted:

| | Test ran the line | Test did not run it |
|---|---|---|
| **Failing tests** | `ef` | `nf` |
| **Passing tests** | `ep` | `np` |

**Step C: score.** A line run by failing tests and by few passing tests is suspicious:

```
Ochiai = ef / sqrt((ef + nf) * (ef + ep))          DStar = ef^2 / (ep + nf)
```

**Step D: evaluation.** The *answer key* is the set of lines changed by the developers' real fix. It is used only for grading and never by the ranking.

### Worked example: Lang-1

`NumberUtils.createNumber("0x80000000")` crashes with a `NumberFormatException`. The code counts hex digits to choose between `int` and `long`, but this eight-digit value is too large for an `int`.

- The buggy lines are 467, 468 and 471 of `NumberUtils.java`.
- One failing test and three passing tests run those lines: `ef = 1`, `ep = 3`, `nf = 0`.
- Ochiai = 1 / sqrt(1 × 4) = **0.50**, the highest score in the program.
- Lines 462, 463 and 474 are run by the same four tests and also score 0.50, which creates a **six-way tie**.

The buggy line could therefore be read 1st or 6th. That tie, rather than the text matching, limits the result.

## 4. The hidden concept

The pipeline looks like two unrelated techniques joined together. Four ideas connect them and explain every result in this project.

**1. Both halves are the same calculation.** Text matching uses the cosine between a report vector and a file vector. Ochiai is also a cosine: between "which tests ran this line" and "which tests failed". Both steps ask how closely a candidate's pattern matches the evidence of the failure. This was checked on every covered line of all three bugs, and the values agree exactly.

**2. The method is a funnel, and only the first stage can lose the answer.** The cheap text stage must keep the buggy file, and the precise test stage then orders the lines. If the first stage drops the file, nothing later can recover it. It should be judged on *never losing the bug*, not on ranking it first.

**3. Filtering removes competitors; it does not change scores.** While the failing tests stay in the spectrum, each surviving line keeps exactly the same Ochiai score. The filter can only help when a line at or above the bug's position is in a *different* file. That never happens on these three bugs, which explains why ISBL equals plain Ochiai here.

**4. A formula cannot create information.** Every formula sees only `(ef, ep, nf, np)`, so two lines with the same four numbers always tie. Breaking the tie needs evidence from elsewhere, such as the report's words or a more specific test. This is why the tie-breaker helps and the extra formulas do not.

With a single failing test, as in all three bugs, lines run by that test differ only in `ep`. Most formulas then reduce to "fewer passing tests is more suspicious", so they agree.

## 5. What was built

| Area | Work done | Code |
|---|---|---|
| Baseline | ISBL rebuilt from the paper: file ranking, top-k filter, spectrum reduction, Ochiai and DStar | `isbl/baseline/` |
| Coverage | Per-test line coverage runner for JUnit and JaCoCo | `isbl/baseline/java/CoverageRunner.java` |
| Text models | 12 models, including TF-IDF, BM25, rVSM, a language model, LSI, a BLUiR-style model and rank fusion, in 23 fixed configurations | `isbl/baseline/ir_models.py` |
| Scoring | 11 spectrum formulas | `isbl/baseline/sfl.py` |
| Tie-breaking | Hybrid rankings that use the bug report; our extension, not in the paper | `isbl/baseline/hybrid.py` |
| Evaluation | TOP@N, MRR, MAP, nDCG, EXAM, wasted effort, and three tie rules | `isbl/evaluation/` |
| Verification | Cosine checked against scikit-learn and SciPy; 104 unit tests | `scripts/run/cosine_audit.py`, `tests/` |
| Data preparation | Builds a Defects4J Lang bug on Windows without the Defects4J command line | `scripts/bugs/prepare_lang_bug.py` |
| Reporting | CSV, JSON and Excel output, plus a timing breakdown | `results/`, `scripts/run/` |

## 6. Results

### 6.1 The three bugs

| Bug | Problem | Buggy lines | Tests | Lines in spectrum |
|---|---|---|---|---|
| Lang-1 ([LANG-747](https://issues.apache.org/jira/browse/LANG-747)) | Wrong condition for large hex numbers | `NumberUtils.java` 467, 468, 471 | 173 | 981 |
| Lang-2 ([LANG-879](https://issues.apache.org/jira/browse/LANG-879)) | Missing check for an unsupported locale format | `LocaleUtils.java` 92 | 14 | 208 |
| Lang-3 ([LANG-693](https://issues.apache.org/jira/browse/LANG-693)) | Missing precision checks for decimals | `NumberUtils.java` 593, 597, 601, 605 | 172 | 979 |

Lang-2 and Lang-3 are *omission* bugs, where code is missing. The line just after the gap is used as the answer.

### 6.2 Finding the file

Rank of the buggy file among 108 (1 is best):

| Text model | Lang-1 | Lang-2 | Lang-3 | MRR |
|---|---|---|---|---|
| Raw word-count cosine (the paper) | 8 | 23 | 16 | 0.077 |
| BM25 | 1 | 8 | 1 | 0.708 |
| **TF-IDF** | **1** | **1** | **1** | **1.000** |
| **rVSM** (from BugLocator) | **1** | **1** | **1** | **1.000** |

All rows use the paper's preprocessing, which removes Java keywords and stop words. Raw counts fail because common words dominate: on Lang-1, 91% of the top (wrong) file's score comes from words found in more than half of all files.

More processing is not always better. On Lang-2, splitting identifiers and stemming moved TF-IDF from 1st to 5th, because the report contains 49 stack-trace lines from an unrelated project. Removing those lines restored 1st place.

![Rank of the buggy file for each text model, Lang-1 and Lang-2](docs/images/fig_file_rank.png)

### 6.3 Is the filter safe?

| Text model | Bugs lost, k = 10% | Bugs lost, k = 25% | Bugs lost, k = 50% | Lines removed, k = 10% / 25% / 50% |
|---|---|---|---|---|
| Raw word-count cosine (the paper) | **2 of 3** | 0 | 0 | 62%* / 19% / 5% |
| TF-IDF | 0 | 0 | 0 | 47% / 24% / 14% |
| rVSM | 0 | 0 | 0 | 44% / 27% / 15% |

\* Inflated, because the buggy files were among those removed.

### 6.4 Finding the line

Best-ranked buggy line, shown as *worst / average / best* position within its tie:

| Method | Lang-1 | Lang-2 | Lang-3 |
|---|---|---|---|
| Ochiai or DStar | 6 / 3.5 / 1 | 4 / 3 / 2 | 5 / 3.5 / 2 |
| ISBL (paper), k = 50% | 6 / 3.5 / 1 | 4 / 3 / 2 | 5 / 3.5 / 2 |
| **Ochiai + report words to break ties** | **2 / 2 / 2** | 4 / 3 / 2 | **2 / 2 / 2** |

Counting ties pessimistically, the number of bugs with a buggy line in the top 3 rises from 0 to 2 of 3.

- **Not a guaranteed first place.** On Lang-1 the tie-breaker puts a non-buggy line first, so the *best* case moves from 1 to 2.
- **No effect on Lang-2.** The tied lines share no words with the report.
- **Needs confirmation.** This tie-breaker was the best of 12 variants tried on these same three bugs.

![Rank range of the buggy line before and after tie-breaking, Lang-1 and Lang-2](docs/images/fig_ties.png)

Using the full Lang-1 test suite (2,273 tests, about 11,100 lines), the filter removes 40.6% of lines and the buggy line's rank stays 6 / 3.5 / 1.

Every configuration and metric is in [docs/experiments.md](docs/experiments.md) and [results/experiments/](results/experiments/).

## 7. How to run it

### Option A: quick check (no Java needed)

This runs the 104 unit tests. You need Git and Python 3.12. In PowerShell:

```powershell
git clone https://github.com/prasu-baran/bug-localization.git
cd bug-localization
py -3.12 -m venv envs\modern312
envs\modern312\Scripts\python -m pip install -r requirements\modern.txt -r requirements\development.txt
envs\modern312\Scripts\python -m pytest -q tests
```

Expected: `104 passed`. The saved results can be opened straight from `results/`.

### Option B: full pipeline on real bugs (Windows)

The scripts are written for **Windows**. You need:

- Git for Windows, which includes Git Bash
- Python 3.12
- Maven 3.9 on the `PATH`
- An internet connection

Run every step in **Git Bash**, from the repository root, after completing Option A.

**1. Get Java 8.** Download the Temurin JDK 8 `.zip` for Windows x64 from [adoptium.net](https://adoptium.net/temurin/releases/?version=8). Extract it so that `tools/jdk8u504-b01/bin/java.exe` exists. If your build number differs, rename the folder to `jdk8u504-b01`.

**2. Get the bug data and the program under test.**

```bash
git clone https://github.com/rjust/defects4j.git && git -C defects4j checkout v1.4.0
git clone https://github.com/apache/commons-lang.git work-lang
```

**3. Activate the tools.** Repeat this step in every new terminal.

```bash
source scripts/setup/env.sh
source envs/modern312/Scripts/activate
```

**4. Build the coverage runner.**

```bash
mvn -q -f scripts/setup/jacoco-pom.xml dependency:copy-dependencies -DoutputDirectory="$(pwd -W)/tools/jacoco"
mkdir -p tools/runner
javac -cp "tools/jacoco/*" -d tools/runner isbl/baseline/java/CoverageRunner.java
```

**5. Prepare Lang-1.**

```bash
bash scripts/run/smoke_lang1.sh
(cd work-lang && mvn -q dependency:build-classpath -Dmdep.outputFile=../data/cp.txt)
```

The first command should report `Tests run: 82, Errors: 1` and `BUILD FAILURE`. **That is correct:** the failing test, `TestLang747`, is the bug we are looking for.

**6. Run the pipeline.**

```bash
python -m isbl.baseline.pipeline configs/lang1_k50.json --explain
```

You should see `buggy file IR rank=8/108` and a rank of `6/3.5/1` for each method.

**7. Run all experiments on the three bugs.** Step 6 must have been run once first.

```bash
python scripts/bugs/prepare_lang_bug.py 2 3     # one time, about 1 minute
python scripts/run/run_experiments.py           # under 1 minute
```

### Other commands

| Command | Purpose |
|---|---|
| `python -m isbl.baseline.pipeline configs/lang1_k50_alltests.json` | Lang-1 with the full test suite |
| `python -m isbl.baseline.pipeline configs/lang1_tfidf_sublinear.json` | Lang-1 with TF-IDF |
| `python -m isbl.baseline.pipeline configs/bugs/Lang-2.json --explain` | Another bug, with details |
| `python scripts/run/sweep_k.py configs/lang1_k50.json` | Compare k from 10% to 90% |
| `python scripts/run/cosine_audit.py` | Check the cosine and explain the file scores |
| `python scripts/run/build_excel_experiments.py` | Build the Excel workbook |

Add `--recollect` to a pipeline command to run the Java tests again instead of using saved coverage. Runs overwrite the matching files in `results/`.

### Troubleshooting

| Problem | Fix |
|---|---|
| `env.sh` reports a missing directory | The JDK is not at `tools/jdk8u504-b01` (step 1) |
| JaCoCo class or jar not found | Check that `tools/jacoco` contains the jars; `-DoutputDirectory` must be an absolute path, as in step 4 |
| `data/cp.txt` not found | Run the second command of step 5 |
| Lang-2 or Lang-3 files not found | Run `prepare_lang_bug.py 2 3` (step 7) |
| One file rank differs from the saved results (9 and 10) | Expected for BM25 with stemming on Lang-2. The saved results used Python 3.7 with an older stemmer (`requirements/legacy.txt`) |
| The full suite shows one line more or less | Expected. One Lang class is tested with threads, so its coverage can vary slightly |

## 8. Repository layout

```
isbl/baseline/       pipeline, text models, spectrum, formulas, ranking, tie-breaking
isbl/evaluation/     metrics and diagnostics
isbl/experiments/    runs all configurations on the three bugs
configs/             one JSON file per experiment
data/bug_reports/    the three Jira reports
scripts/             setup, bug preparation, experiments, Excel and PDF builders
tests/               104 unit tests
results/             saved CSV, JSON and Excel results
docs/                detailed reports and interview questions
```

Created during setup and not committed: `envs/`, `tools/`, `defects4j/`, `work-lang/`, `work/`, and the rest of `data/`.

**Further reading**

- [docs/REPORT.md](docs/REPORT.md): illustrated report with every metric explained
- [docs/experiments.md](docs/experiments.md): all experiments and caveats
- [docs/literature.md](docs/literature.md): papers consulted
- [docs/INTERVIEW_QUESTIONS.md](docs/INTERVIEW_QUESTIONS.md): 50 questions and answers about this project

## 9. Limitations and differences from the paper

- **Three bugs from one project.** The results are indications. No significance is claimed.
- **Different file filters.** The paper uses BugLocator and Gharibi. This project uses its own text models; its rVSM follows BugLocator's main formula, without the history of similar bugs.
- **Assumptions where the paper gives no detail:** how ties are counted, the DStar exponent (2), the stop-word list, and no identifier splitting in the baseline.
- **Different tooling.** JaCoCo and Maven replace Defects4J's own tools. Its command line was not used, because its Lang repository download is no longer available.
- **Excluded test.** `TypeUtilsTest` is left out because Java 8 cannot compile it.
- **Tie-breaking is experimental.** It is available in the experiment runner, not in the standard pipeline command.

**Next steps:** run the remaining Lang bugs and other projects, confirm the tie-breaker on bugs it was not chosen on, choose k automatically, and try semantic embeddings for the text stage.

## 10. Glossary

| Term | Meaning |
|---|---|
| **Information retrieval (IR)** | Ranking documents, here source files, by relevance to a query, here the bug report |
| **TF-IDF** | Word weighting that favours words frequent in one file but rare across files |
| **Spectrum** | Which lines each test ran, plus whether the test passed |
| **SFL / SBFL** | Spectrum-based fault localization: scoring lines from the spectrum |
| **k** | The share of top-ranked files that are kept |
| **Tie** | Lines with exactly the same score |
| **TOP@N** | Number of bugs with a buggy line in the first N positions |
| **MRR** | Average of 1 / rank; 1.0 is perfect |
| **EXAM** | Share of the ranked lines read before reaching the bug; lower is better |

## 11. References

- Li, Yue, Lan, Cui. *Statement-level Software Bug Localization based on Information Retrieval and Spectrum.* IEEE SMC, 2023.
- Zhou, Zhang, Lo. [*Where Should the Bugs Be Fixed?*](https://doi.org/10.1109/ICSE.2012.6227210) (BugLocator). ICSE, 2012.
- Le, Oentaryo, Lo. [*Information Retrieval and Spectrum Based Bug Localization: Better Together.*](https://doi.org/10.1145/2786805.2786880) FSE, 2015.
- [Defects4J](https://github.com/rjust/defects4j) v1.4.0, [Apache Commons Lang](https://github.com/apache/commons-lang), [JaCoCo](https://www.jacoco.org/jacoco/) 0.8.12.
