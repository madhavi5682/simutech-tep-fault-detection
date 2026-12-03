# Week 1: Python basics and Assignment 1

## 1. Learn the basics (before the assignment)
Work through the Week 1 videos shared by your mentor:
- Python basics (variables, lists, loops, functions)
- NumPy (arrays, `mean`, `std`, `axis=0`)
- Pandas (`read_csv`, `.head()`, `.shape`, selecting columns)
- Matplotlib (`plt.plot`, labels, legends)
- Introduction to the Tennessee Eastman Process

## 2. Assignment 1: Getting to know the TEP data

**Notebook:** [`Assignment1_Data_Basics.ipynb`](Assignment1_Data_Basics.ipynb) (open it in Google Colab)
**Time:** about 2–3 hours  **Deadline:** _ask your mentor_

### What you will do
| Part | Task | Skill |
|------|------|-------|
| 1 | Load `d00.dat` (normal data) and transpose it to 500 rows × 52 columns | Pandas `read_csv`, `.T` |
| 2 | Name the columns `XMEAS_1`…`XMEAS_41` and `XMV_1`…`XMV_11` | list comprehension |
| 3 | Check shape, data types and missing values | `.dtypes`, `.isna()`, `.describe()` |
| 4 | Find the variables that barely change (smallest std) | `.std()`, `.sort_values()` |
| 5 | Compute mean, std, min and max of every variable | NumPy, `axis=0` |
| 6 | Normalise the data with the z-score | NumPy broadcasting |
| 7 | Load `d01_te.dat` (Fault 1), add a `fault` label (0 before row 160, 1 from row 160) and save both tables as CSV | `np.where`, `.to_csv()` |
| ⭐ Bonus | Plot a sensor and mark where the fault starts | Matplotlib `axvline` |

### How it works
- Fill in the blanks `___` in the cells marked **✏️ TODO**. Every task has a **💡 Hint**.
- Run the **✅ Check** cell after each task: it tells you if your answer is right.
- Answer the **🤔 Think** questions in your own words. They matter as much as the code.

### What to submit
1. In Colab: **Runtime > Restart and run all**, and make sure there are no errors.
2. **File > Download > Download .ipynb**.
3. Rename it `Assignment1_YourName.ipynb`.
4. Upload it here: **[Submission link: MENTOR WILL ADD THE GOOGLE FORM / DRIVE LINK HERE]**

### How you will be assessed
| | Points |
|---|---|
| Parts 1–3 (loading, naming, checks) | 30 |
| Parts 4–6 (statistics and normalisation) | 30 |
| Part 7 (labels and CSV files) | 20 |
| Think questions | 20 |
| Bonus plot | +10 |

### Stuck?
1. Read the error message from the bottom up: the last line usually says what is wrong.
2. Check that you ran **all the cells above** (Runtime > Run before).
3. Search the error message on Google; you are rarely the first person to see it.
4. Still stuck after 20 minutes? Ask your mentor or your group. That is completely normal.
