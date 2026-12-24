# Queuing Systems Study: Waiting Time at University Services

A group research project (CSC 524) on how long queues affect students at three university services, and whether a digital queue or booking system could help. The three case study sites are the **shuttle (transport)**, the **health centre** and the **CBT examination centre**.

**Headline result:** of 357 cleaned survey responses, **52.7%** of students said queues had made them miss a class, deadline or appointment, and **55.7%** said a digital queue or booking system would help (only 11.8% said no).

> **Data note:** the survey dataset combines a 150-row simulated file with responses collected through an online form. The findings below describe that combined dataset and should be read with this in mind. The secondary data includes simulation outputs (the hospital scenarios file is simulated).

## Questions

1. How long do students wait, and how frustrated are they?
2. What do students believe causes long queues?
3. Do long queues have real consequences (missed classes, deadlines, appointments)?
4. Would a digital queue or booking system be welcomed?
5. At what times of day are the services busiest?

## Data

| Dataset | Type | Used for |
|---|---|---|
| University queue survey (simulated file + online form responses, 359 rows before cleaning) | Primary | Wait times, frustration, perceived causes, usage patterns |
| Service queue records (10,000 rows, 24 columns: arrival time, wait time, queue length, staff on duty, abandonment) | Secondary | Queueing metrics such as utilisation and abandonment |
| Hospital simulation, 6 scenarios | Secondary (simulated) | Comparing doctor and medication wait times across scenarios |

Raw data is not included in this repository. See "How to run".

## Approach

1. **Combine and clean the survey data.** Matched the column names of the two sources, dropped the ID and timestamp columns, merged them, and removed 2 exact duplicates (359 to 357 rows). Standardised spelling and case in categories (for example, "Occassionally" to "Occasionally"), mapped inconsistent free-text faculty names to 13 faculties, grouped rare write-in causes into "Other", and bucketed non-standard levels as "Postgraduate/Other".
2. **Descriptive statistics.** Distributions of wait time, frustration (1 to 5), queue frequency, perceived cause and peak usage times.
3. **Hypothesis tests** at a 5% significance level: Kruskal-Wallis for frustration across groups, and chi-square with Cramér's V for associations between categories.
4. **Charts.** Twelve figures saved to `figures/`.
5. **Secondary data.** Cleaned the service queue records (dropped logging-error rows, flagged abandoned records instead of deleting them) and wrote code to compute queueing metrics per facility: arrival rate, service rate, utilisation (rho), mean wait, and a Little's Law check.

## Key findings (survey, n = 357)

| Finding | Result |
|---|---|
| Typical wait | 39.2% wait 30-60 mins, 35.0% wait 10-30 mins, 7.6% wait over 1 hour |
| Frustration | Mean 4.03 out of 5 |
| Queue frequency | 44.3% face long queues often and 18.5% daily |
| Consequences | 52.7% missed a class, deadline or appointment (22.1% "maybe") |
| Perceived cause | High demand 35.9%, poor scheduling 25.2%, understaffing 22.4%, manual process 14.6% |
| Digital system | 55.7% yes, 32.5% maybe, 11.8% no |
| Peak times | Mornings: shuttle 58.5%, CBT 60.2%, health centre 44.5% |

**Statistical tests**

| Test | Result |
|---|---|
| Frustration vs average wait time | Significant (p < 0.001). Mean frustration rises from 3.23 for waits under 10 mins to 4.67 for waits over 1 hour |
| Long-queue frequency vs missing a class or deadline | Significant (p = 0.0001, Cramér's V = 0.196) |
| Perceived cause vs belief a digital system would help | Significant (p = 0.022, V = 0.158) |
| Frustration across faculties | Significant (p = 0.041), but several faculties have few respondents |
| Queue jumping vs frustration | Not significant (p = 0.62) |
| Shuttle usage vs wait time | Not significant (p = 0.13) |
| Frustration by academic level | Not significant (p = 0.083) |

![Frustration by wait time](figures/07_frustration_by_waittime.png)
![Missed class or deadline by queue frequency](figures/09_queuefreq_vs_missed.png)
![Perceived cause of long queues](figures/05_perceived_cause.png)

## Recommendations

- **Introduce a digital queue or booking system.** Most students support it, and the cause most often named is demand and scheduling, which booking can address directly.
- **Spread demand away from the morning peak** with appointment slots or extra shuttle trips and staff in the morning.
- **Treat long waits as an academic risk**, not only an inconvenience, since half of students report missing something because of queues.

## Limitations

- The survey data mixes simulated and collected responses, so results may not reflect real student opinion. Reporting results for collected responses alone would be a stronger test.
- Responses are self-reported and rely on students' estimates of wait time.
- Several tests were run at the 5% level without correcting for multiple comparisons, and some faculty groups are small, so the faculty result is weak evidence.
- The queueing metrics for the secondary data (utilisation, Little's Law check, abandonment rate) have not been added to this README yet. The code is in the notebook.

## How to run

The notebook was developed on Kaggle with the data stored as Kaggle datasets, so the file paths in the first cells point to `/kaggle/input/...`. To run it elsewhere:

```bash
pip install -r requirements.txt
jupyter notebook queuing-systems-analysis.ipynb
```

Place your data files in a `data/` folder and update the paths in the data-loading cells.

## Team and my role

Group project. My role: project leader and data analyst. Add the names of your teammates here.

## Tools

Python, pandas, NumPy, SciPy, Matplotlib
