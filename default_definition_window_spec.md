# Build Prompt: Default Definition and Performance Window

Build **one stand-alone Jupyter notebook**, `default_definition_window.ipynb` (in the repository root), that answers one question for a behavioural score (B-score):

> Which default trigger (DPD 60+ or DPD 90+) and which performance window (6, 12, 18 or 24 months) should be used?

The trigger is chosen first, from how many accounts cure. The window is chosen second, from how many bads it captures. No model is fitted.

## 1. How to Work

1. Read this file and the repository first. Do the data check in Section 3, report, and **stop**. Do not write the notebook until LengYi says go.
2. Follow this method only. Do not add other methods, thresholds or sensitivity runs.
3. If the data contradicts this file, stop, report and wait. Never invent a column or a proxy.
4. Do not change the constants in Section 4 after seeing results.
5. When the notebook is finished, run it end to end from a fresh kernel, save it with all outputs, say it is ready and wait. LengYi opens it in the editor. Do not produce an HTML preview.
6. Run `git status` before any commit. Never commit data or credentials.
7. Reply to LengYi in Thai. Notebook text, code and comments are in English.

## 2. Data

- **Location:** Cloudflare R2, `ds-data/processed/behaviour_factors/`. The file is expected to be `behaviour_factors.parquet`; list the folder to confirm. If the repository has `src/data_io.py`, use its `load_data`. Read only; never write to this folder.
- **Grain:** one row per account per month. One account has many rows.
- **Period:** month-end data from 31 January 2014 to 29 February 2020, 74 months, with no missing months.
- **Product:** one product, so no segmentation.
- **DPD:** values above 180 are almost absent. Only 60+ and 90+ are tested.

## 3. Data Check (Do This First, Then Stop)

Report:

1. The account ID, month and DPD columns, with sample rows. If there is no DPD column, or DPD is in buckets without edges at 60 and 90, stop.
2. Whether account and month are unique together, and whether the period and the absence of gaps match Section 2, both overall and within each account.
3. The DPD distribution and missing values.
4. **What happens after 90+.** Is the first month at 90+ present in the data? Do accounts have rows after it?
5. **How accounts leave the data.** For accounts whose last row is before February 2020, count the last DPD as 0, 1 to 59, 60 to 89, and 90+. A large 60 to 89 group suggests that the 90+ month was cut out, so bads would look like closed accounts.
6. Any existing default or target flag. Do not use it.

## 4. Constants

| Constant | Value | Meaning |
|:--|:--|:--|
| `TRIGGERS` | `[60, 90]` | Candidate default triggers |
| `WINDOWS` | `[6, 12, 18, 24]` | Candidate windows in months |
| `FOLLOW_UP` | `36` | Follow-up for every starting row; the denominator of capture, not a candidate window |
| `CURE_MONTHS` | `12` | Months followed after first reaching 60+ |
| `CURE_MAX` | `0.30` | Highest cure rate at which 60+ is accepted |
| `CAPTURE_MIN` | `0.80` | Minimum capture for a window |
| `CI_LEVEL` | `0.95` | Confidence level, two-sided |
| `N_BOOTSTRAP` | `1000` | Bootstrap resamples |
| `SEED` | `42` | Random seed |

## 5. Method

### Step 1: Choose the Trigger

Each account counts **once**, at the first month it moves to DPD 60+ from a month below 60.

- Exclude accounts already at 60+ in their first row, because the start is unknown.
- Keep first touches up to February 2019, so that 12 months of follow-up are available.

Classify each account by **what happens first** from the touch month to 12 months after it:

| Outcome | Definition |
|:--|:--|
| Rolled to 90+ | DPD reaches 90+, including a direct jump in the touch month |
| Cured | DPD returns to 0 at a month end |
| Left the data | Rows end before either of the above |
| Still delinquent | None of the above after 12 months |

The cure rate is cured accounts divided by all accounts in this step.

**Rule:** cure rate $\leq$ `CURE_MAX` selects **60+**; otherwise select **90+**.

**Test 1:** compute the Wilson confidence interval of the cure rate at `CI_LEVEL`. Each account counts once, so the accounts are treated as independent. If 60+ is selected, it is confirmed when the upper bound is at or below `CURE_MAX`; if 90+ is selected, when the lower bound is above `CURE_MAX`. The interval covers sampling error only, not the unknown outcome of accounts that left the data.

Show the count and share of each outcome, and plot the cumulative share cured and rolled by month since the touch.

### Step 2: Build the Default Flags

Run this for each trigger $d$ separately. **Every account-month row is its own starting point.**

A row at month $t$ is a starting row if:

- $t$ is between January 2014 and February 2017, so that 36 months of data follow it, and
- the account has not reached DPD $\geq d$ in month $t$ or any earlier month.

Once an account reaches the trigger, all of its later rows are dropped, even if it cures.

For each starting row, count the months from $t$ to the first month with DPD $\geq d$. The flag for window $w$ is 1 if that number is between 1 and $w$, otherwise 0. Build it for 6, 12, 18, 24 and 36 months.

**Incomplete follow-up:**

| Reason | Treatment |
|:--|:--|
| The data ends (February 2020) | Drop the row, even if the account is already known to default. Keeping only known bads would inflate the bad rate |
| The account leaves the data earlier | Keep the row. It is good unless the trigger was reached before leaving |

Report the accounts and rows removed by each rule, including accounts opened from March 2017 onwards, which provide no starting rows.

**Worked example.** An account opens in January 2014 and first reaches 60+ in month 10. Reproduce this table with the notebook's function on a small example and check it with `assert`.

| Row | Months to trigger | 6 | 12 | 18 | 24 |
|:--|:--|:--|:--|:--|:--|
| Month 1 | 9 | 0 | 1 | 1 | 1 |
| Month 3 | 7 | 0 | 1 | 1 | 1 |
| Month 5 | 5 | 1 | 1 | 1 | 1 |
| Month 9 | 1 | 1 | 1 | 1 | 1 |
| Month 10 | – | Dropped | Dropped | Dropped | Dropped |

### Step 3: Choose the Window

$$\text{Capture}(w) = \frac{\text{bad rows within } w \text{ months}}{\text{bad rows within 36 months}}$$

**Rule:** for the trigger selected in Step 1, choose the **shortest** window with capture $\geq$ `CAPTURE_MIN`. If none reaches it, choose 24 and state that capture is incomplete.

**Test 2:** bootstrap the capture `N_BOOTSTRAP` times and take the percentile interval at `CI_LEVEL`. **Resample accounts, not rows**, taking all starting rows of a sampled account together, and use the same resample for all windows. The selected window is confirmed when its lower bound is at or above `CAPTURE_MIN` and the upper bound of the next shorter window is below `CAPTURE_MIN`. Do not use row-level chi-square or t-tests, because rows of one account are not independent.

The tests do not change the selection. If a test is not met, keep the answer from the rule and state clearly that it is not statistically confirmed.

Plot a histogram of the bootstrap captures for the selected window and the next shorter one, with `CAPTURE_MIN` and the confidence intervals marked.

Calculate the results for both triggers, but apply the rule only to the selected one.

Plot the cumulative bad rate for months 1 to 36 for both triggers, with the four windows marked. State whether the line is flattening by month 36; if it is still rising clearly, every capture figure is overstated.

### Step 4: Check Stability

Repeat the capture calculation for the selected trigger by calendar year of the starting row: 2014, 2015 and 2016. January and February 2017 stay in the overall result but are not shown as a year.

Show the window each year would select with the Test 2 confidence interval of its capture, and plot capture by window for the three years. If the years disagree, keep the overall answer and state the disagreement clearly.

### Step 5: Conclusion

One table with a row for each trigger and window (8 rows): starting rows, bad rows, distinct bad accounts, bad rate, capture, capture confidence interval, selected. One default event appears in many rows, so always show distinct accounts next to rows.

Add a second table with one row per test: value, confidence interval, criterion and pass or fail, for Test 1, Test 2 and Test 2 by year.

Then state the selected pair in one sentence, followed by the reasons and these limitations:

- The data ends in February 2020, so the result reflects behaviour before COVID-19.
- Accounts opened from March 2017 onwards do not influence the window.
- The cure test is applied to 60+ only. If 90+ is selected, it is because 60+ failed, not because 90+ was tested.

## 6. Notebook Layout and Style

- Order: title and purpose, imports, constants, load data, functions, Steps 1 to 5, export.
- Give each step a short Markdown introduction: the question, the rule and how to read the result.
- Export the Step 5 table to `data/processed/default_window_summary.parquet` with the `pyarrow` engine.
- No `src/` modules of its own. Write functions, not classes, only for complex or reused logic, one per cell. Write simple steps directly in cells.
- Put every import in the top import cell.
- Use double quotes, and one space on each side of `=` everywhere, including keyword arguments. Do not align `=` across lines. Use spaces, not tabs.
- In function signatures, put one parameter per line, with type hints and a return type. Docstrings have a one-line summary, `Description:`, `Args:` and `Returns:`. Return a `dict` for multiple outputs. No `print` inside functions.
- Start each cell with a short `# Comment`. Inline comments use `#Comment`.
- Give each chart a short English title and labelled axes.

## 7. Checks to Assert

- [ ] Account and month are unique together
- [ ] The latest starting row is February 2017 and the latest first touch in Step 1 is February 2019
- [ ] The four outcomes in Step 1 add up to all accounts in the step
- [ ] No starting row is at or after the account's first trigger month
- [ ] Bad rows never decrease as the window gets longer
- [ ] The worked example in Step 2 is reproduced
- [ ] Every bootstrap resamples accounts, not rows
