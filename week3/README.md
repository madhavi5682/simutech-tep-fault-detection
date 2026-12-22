# Week 3: 3-Sigma Control Charts

## Learning material
Go through the Week 3 slides shared by your mentor before starting the assignment. The assignment
follows the slides section by section, using the same TEP examples.

## Assignment 3: Control Charts

The assignment is the notebook [Assignment3_Control_Charts.ipynb](Assignment3_Control_Charts.ipynb). Open it in Google Colab using the button at the top of the notebook.

| Section | What you practise | Questions |
|---|---|---|
| 0. Loading the data | given, just run it | — |
| 1. Building a control chart | centre line, UCL and LCL, points outside the limits, 2-sigma vs 3-sigma, average run length | 1–6 |
| 2. Phase I and Phase II | baseline mu and sigma from d00, z-scores of a test file | 7–8 |
| 3. Running the chart on fault 1 | chart in z units, alarm column, TP, FP, TN, FN, FAR, MDR, detection delay | 9–13 |
| 4. Choosing the sensor | detection rate, all 52 variables at once, a hard fault (fault 15) | 14–18 |
| 5. Tuning the chart | k = 2 vs k = 3, many charts at once | 19–21 |

How it works (same as Assignments 1 and 2):
- Each question has a comment with a hint that shows the exact Pandas call. Most answers are one or two lines.
- Each coding question has a check cell below it that prints "Question n passed" when the answer is correct.
- 21 questions: 16 with automatic checks, 3 plots (add a title and axis labels) and 2 short written answers.
- No functions or loops to write.

**Deadline:** 25 December 2026

### Submission
1. Select Runtime > Restart and run all, and make sure every check passes.
2. Download the notebook (File > Download > Download .ipynb).
3. Name the file `Assignment3_YourName.ipynb`.
4. Submit using the link shared by your mentor: [https://forms.gle/ANeujg5Fk3vJMxMu7](https://forms.gle/ANeujg5Fk3vJMxMu7)

### Stuck?
- `NameError` means a cell above was not run. Use Runtime > Run before.
- A check fails by a tiny amount: use the Pandas `.std()`, not `np.std()`.
- Always take mu and sigma from `d00` (the normal file), never from the test file.
- Read the last line of an error message first, and share the full message when you ask for help.

## Assignment 3B: PCA and Your First ML Models

The assignment is the notebook [Assignment3B_PCA_and_ML.ipynb](Assignment3B_PCA_and_ML.ipynb). It follows the Week 3 slides on PCA and machine learning. Open it in Google Colab using the button at the top of the notebook.

| Section | What you practise | Questions |
|---|---|---|
| 0. Loading the data | given, just run it | — |
| 1. One sensor at a time is not enough | correlation, scatter plot | 1–2 |
| 2. PCA | standardising, explained variance, number of PCs, T², SPE, 99% limit, contribution | 3–11 |
| 3. Your first ML models | features and labels, train and test data, leakage, logistic regression, decision tree, kNN, confusion matrix, recall, precision, F1, detection delay, threshold, AUC | 12–18 |
| Written questions | the accuracy trap, PCA chart vs ML models | 19–20 |

20 questions: 15 short coding questions, 3 plots and 2 short written answers. Each hint names the function or idea to use, without giving the code. Below each coding question there is a "Stuck?" cell: run it only if you cannot solve the question. It shows the solution code (hidden until then) and runs it, so you can carry on.

**Deadline:** 29 December 2026

### Submission
Restart and run all (every cell should run without errors), download, name the file `Assignment3B_YourName.ipynb`, and submit at [https://forms.gle/ANeujg5Fk3vJMxMu7](https://forms.gle/ANeujg5Fk3vJMxMu7)

### Stuck?
- Fit the scaler and PCA on `d00` (Section 2) or on `X_train` (Section 3) only. Use `.transform()` on everything else.
- `NameError` means a cell above was not run. Use Runtime > Run before.
