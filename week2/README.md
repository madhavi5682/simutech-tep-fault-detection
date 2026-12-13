# Week 2: Statistics for Process Data

## Learning material
Go through the Week 2 slides shared by your mentor before starting the assignment. The assignment
follows the slides section by section, using the same TEP examples.

## Assignment 2: Statistics and Detection Metrics

The assignment is the notebook [Assignment2_data_preprocessing.ipynb](Assignment2_data_preprocessing.ipynb). Open it in Google Colab using the button at the top of the notebook.

| Section | What you practise | Questions |
|---|---|---|
| 0. Loading the data | given, just run it | — |
| 1. Describing one variable | mean, median, variance, standard deviation, histogram, empirical rule, skewness, IQR, outliers | 1–9 |
| 2. Comparing normal and faulty data | baseline, mean shift, variance ratio, controlled vs manipulated variable, z-score | 10–17 |
| 3. Correlation | correlation r, correlation matrix, scatter plot | 18–20 |
| 4. Scoring a detector | TP, FP, TN, FN, false alarm rate, missed detection rate | 21–23 |

How it works (same as Assignment 1):
- Each question has a comment with a hint that shows the Pandas method to use. Most answers are one or two lines.
- Each coding question has a check cell below it that prints "Question n passed" when the answer is correct.
- 23 questions: 17 with automatic checks, 4 plots (add a title and axis labels) and 2 short written answers.

**Deadline:** 19 December 2026

### Submission
1. Select Runtime > Restart and run all, and make sure every check passes.
2. Download the notebook (File > Download > Download .ipynb).
3. Name the file `Assignment2_YourName.ipynb`.
4. Submit using the link shared by your mentor: [Assignment 2 submission form](https://docs.google.com/forms/d/e/1FAIpQLSfTY-C1G6HAvix1C4sSY9dQYMvNsPaZ5XPkCMPTkwBhLeh5Yw/viewform?usp=publish-editor)

### Stuck?
- `NameError` means a cell above was not run. Use Runtime > Run before.
- A check fails by a tiny amount: use the Pandas `.var()` / `.std()`, not the NumPy versions.
- Read the last line of an error message first, and share the full message when you ask for help.
