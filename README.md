# FEC 2026 Hypothesis Testing

Are the differences in money raised between parties and between incumbents and challengers real, or just luck?

## Dataset

The cleaned FEC (Federal Election Commission) 2026 candidate table from Project 4 (clean_candidates.csv, 4,215 rows). One row is one candidate's campaign money totals plus office, party, state and incumbent status. Source: FEC bulk data downloads (fec.gov).

## Tests and results

| Question | Test | Result |
| --- | --- | --- |
| Do Democratic and Republican candidates raise different typical amounts? | Mann Whitney U | Medians $125,124 vs $137,263, p value 0.76. No evidence of a difference. |
| Do incumbents raise more than challengers? | Mann Whitney U | Medians $1,846,898 vs $44,922, p value 3.0e-149. The incumbent raised more in about 85% of pairings. |
| Are party and lending your own campaign money related? | Chi square | 30.6% of Democrats vs 39.0% of Republicans, p value 1.9e-06. A real link. |

Mann Whitney was used instead of a t test because campaign money is very right skewed. The significance level is 0.05.

## Limitations

- A small p value shows that a difference exists, not why it exists.
- One election cycle, and only candidates who raised money.
- Three tests were run, so one surprising result could still be a fluke.

## Tools

Python, pandas, scipy.