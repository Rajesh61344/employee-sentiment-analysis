# Employee Sentiment Analysis

Analysis of 2,191 unlabeled employee emails (10 employees, Jan 2010 – Dec 2011) to assess sentiment and engagement: automatic sentiment labeling, EDA, monthly employee scoring, ranking, flight-risk identification, and a predictive model.

## Repository Structure

```
.
├── Employee_Sentiment_Analysis.ipynb        # Full analysis notebook (all 6 tasks, executed)
├── Employee_Sentiment_Analysis_Report.docx  # Final written report
├── data/
│   └── test.csv                             # Source dataset
├── visualization/                           # All charts (PNG), also embedded in notebook + report
└── README.md                                # This file
```

## Method Summary

- **Sentiment labeling:** VADER (lexicon/rule-based), standard thresholds (≥ 0.05 Positive, ≤ -0.05 Negative, else Neutral). Chosen for speed, determinism, and reproducibility on unlabeled data — no training set required.
- **Monthly score:** +1 per Positive message, -1 per Negative, 0 for Neutral, summed per employee per calendar month.
- **Ranking:** per month, top 3 highest and top 3 lowest scoring employees (ties broken alphabetically).
- **Flight risk:** any employee with 4+ negative messages in any rolling 30-day window (not bound to calendar months).
- **Predictive model:** linear regression predicting monthly score from message_count, avg_msg_length, avg_word_count (positive/negative counts excluded — including them leaks the target since score is defined from them). Test-set R² = 0.670, MAE = 1.551, RMSE = 1.962.

## Top 3 Positive / Negative Employees (Overall, full period)

Ranking by summed monthly score across all 24 months:

| Rank | Employee | Total Score |
|---|---|---|
| 1 | lydia.delgado@enron.com | 182 |
| 2 | john.arnold@enron.com | 177 |
| 3 | patti.thompson@enron.com | 150 |

| Rank (lowest) | Employee | Total Score |
|---|---|---|
| 10 | kayne.coulter@enron.com | 99 |
| 9 | rhonda.denton@enron.com | 110 |
| 8 | bobette.riner@ipgdirect.com | 122 |

*Month-by-month Top 3 Positive / Top 3 Negative lists (as specified in Task 4) are computed for all 24 months inside the notebook — see the "Employee Ranking" section of `Employee_Sentiment_Analysis.ipynb`.*

## Flight Risk List

6 of 10 employees were flagged — each triggered by a 30-day window containing 4+ negative messages:

| Employee | Flagged Window | Negative Msgs in Window |
|---|---|---|
| bobette.riner@ipgdirect.com | 2011-03-26 to 2011-04-24 | 4 |
| don.baughman@enron.com | 2010-12-12 to 2011-01-10 | 4 |
| john.arnold@enron.com | 2010-05-25 to 2010-06-23 | 4 |
| johnny.palmer@enron.com | 2010-02-09 to 2010-03-10 | 4 |
| kayne.coulter@enron.com | 2010-04-06 to 2010-05-05 | 4 |
| sally.beck@enron.com | 2011-08-06 to 2011-09-04 | 5 |

Not flagged: eric.bass@enron.com, lydia.delgado@enron.com, patti.thompson@enron.com, rhonda.denton@enron.com.

**Note:** a flight-risk flag reflects a concentrated burst of negative messages in one 30-day window, not overall sentiment. john.arnold@enron.com, for example, is flagged but still ranks #2 overall — the two signals are intentionally independent.

## Key Insights & Recommendations

- The corpus skews strongly positive overall (~70% Positive messages), but sentiment and flight-risk status vary meaningfully by employee and by time window.
- Message volume is the strongest available predictor of monthly sentiment score (regression coefficient 0.62); message length/verbosity barely matters.
- **Recommendation:** treat flight-risk flags as a prompt to review the specific flagged window (workload, deadlines, org changes) rather than a standalone verdict on the employee.
- **Recommendation:** track each employee's monthly score trend, not a single snapshot — every employee's score fluctuates month to month.
- **Recommendation:** the current model explains ~67% of score variance from volume/verbosity alone; richer features (topic, thread context, time-of-day) would likely improve predictive power if pursued further.
