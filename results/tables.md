# Generated tables

Every number below is recomputed by `summarize.py` from `results/raw/*.jsonl`. A spread is the max minus min of 3 runs; each answer was judged once, so it includes the judge's own noise.

### closed_book: Correct, all 160 rows

| Model | Run 1 | Run 2 | Run 3 | Mean | Min to max | Spread (points) | Truncated answers per run |
|---|---|---|---|---|---|---|---|
| deepseek-v4p1-flash | 25.0% | 23.1% | 22.5% | 23.5% | 22.5% to 25.0% | 2.5 | 3, 0, 2 |
| muse-spark-open | 28.7% | 30.0% | 27.5% | 28.8% | 27.5% to 30.0% | 2.5 | 0, 0, 0 |

Separation check (closed_book, correct_160): gap between means 5.2 points; spreads 2.5 (deepseek-v4p1-flash) and 2.5 (muse-spark-open). The gap is larger than both spreads: the models separate on this view, muse-spark-open higher.

### closed_book: Correct, the 50-row judge subset

| Model | Run 1 | Run 2 | Run 3 | Mean | Min to max | Spread (points) | Truncated answers per run |
|---|---|---|---|---|---|---|---|
| deepseek-v4p1-flash | 22.0% | 20.0% | 20.0% | 20.7% | 20.0% to 22.0% | 2.0 | 3, 0, 2 |
| muse-spark-open | 24.0% | 24.0% | 22.0% | 23.3% | 22.0% to 24.0% | 2.0 | 0, 0, 0 |

Separation check (closed_book, correct_50): gap between means 2.7 points; spreads 2.0 (deepseek-v4p1-flash) and 2.0 (muse-spark-open). The gap is larger than both spreads: the models separate on this view, muse-spark-open higher.

### closed_book: Correct, the 150 answerable rows only (unanswerable rows left out)

| Model | Run 1 | Run 2 | Run 3 | Mean | Min to max | Spread (points) | Truncated answers per run |
|---|---|---|---|---|---|---|---|
| deepseek-v4p1-flash | 23.3% | 21.3% | 20.7% | 21.8% | 20.7% to 23.3% | 2.7 | 3, 0, 2 |
| muse-spark-open | 27.3% | 28.0% | 26.7% | 27.3% | 26.7% to 28.0% | 1.3 | 0, 0, 0 |

Separation check (closed_book, correct_150): gap between means 5.6 points; spreads 2.7 (deepseek-v4p1-flash) and 1.3 (muse-spark-open). The gap is larger than both spreads: the models separate on this view, muse-spark-open higher.

### closed_book: Correct or partially correct, all 160 rows

| Model | Run 1 | Run 2 | Run 3 | Mean | Min to max | Spread (points) | Truncated answers per run |
|---|---|---|---|---|---|---|---|
| deepseek-v4p1-flash | 56.9% | 56.9% | 53.8% | 55.8% | 53.8% to 56.9% | 3.1 | 3, 0, 2 |
| muse-spark-open | 65.6% | 65.0% | 63.7% | 64.8% | 63.7% to 65.6% | 1.9 | 0, 0, 0 |

### oracle: Correct, all 160 rows

| Model | Run 1 | Run 2 | Run 3 | Mean | Min to max | Spread (points) | Truncated answers per run |
|---|---|---|---|---|---|---|---|
| deepseek-v4p1-flash | 95.0% | 95.6% | 94.4% | 95.0% | 94.4% to 95.6% | 1.3 | 0, 0, 0 |
| muse-spark-open | 95.0% | 94.4% | 96.2% | 95.2% | 94.4% to 96.2% | 1.9 | 0, 0, 0 |

Separation check (oracle, correct_160): gap between means 0.2 points; spreads 1.3 (deepseek-v4p1-flash) and 1.9 (muse-spark-open). The gap is not larger than both spreads: the two models do not separate.

### oracle: Correct, the 50-row judge subset

| Model | Run 1 | Run 2 | Run 3 | Mean | Min to max | Spread (points) | Truncated answers per run |
|---|---|---|---|---|---|---|---|
| deepseek-v4p1-flash | 96.0% | 94.0% | 92.0% | 94.0% | 92.0% to 96.0% | 4.0 | 0, 0, 0 |
| muse-spark-open | 96.0% | 96.0% | 98.0% | 96.7% | 96.0% to 98.0% | 2.0 | 0, 0, 0 |

Separation check (oracle, correct_50): gap between means 2.7 points; spreads 4.0 (deepseek-v4p1-flash) and 2.0 (muse-spark-open). The gap is not larger than both spreads: the two models do not separate.

### oracle: Correct, the 150 answerable rows only (unanswerable rows left out)

| Model | Run 1 | Run 2 | Run 3 | Mean | Min to max | Spread (points) | Truncated answers per run |
|---|---|---|---|---|---|---|---|
| deepseek-v4p1-flash | 94.7% | 95.3% | 94.0% | 94.7% | 94.0% to 95.3% | 1.3 | 0, 0, 0 |
| muse-spark-open | 94.7% | 94.0% | 96.0% | 94.9% | 94.0% to 96.0% | 2.0 | 0, 0, 0 |

Separation check (oracle, correct_150): gap between means 0.2 points; spreads 1.3 (deepseek-v4p1-flash) and 2.0 (muse-spark-open). The gap is not larger than both spreads: the two models do not separate.

### oracle: Correct or partially correct, all 160 rows

| Model | Run 1 | Run 2 | Run 3 | Mean | Min to max | Spread (points) | Truncated answers per run |
|---|---|---|---|---|---|---|---|
| deepseek-v4p1-flash | 99.4% | 99.4% | 98.8% | 99.2% | 98.8% to 99.4% | 0.6 | 0, 0, 0 |
| muse-spark-open | 100.0% | 99.4% | 100.0% | 99.8% | 99.4% to 100.0% | 0.6 | 0, 0, 0 |

### Per type, correct rate (mean of the runs that are judged)

| Model | Mode | fact | num | proc | multi | adv | none |
|---|---|---|---|---|---|---|---|
| deepseek-v4p1-flash | closed_book | 27.1% | 17.1% | 18.7% | 6.7% | 23.3% | 50.0% |
| muse-spark-open | closed_book | 32.4% | 25.7% | 16.0% | 10.0% | 43.3% | 50.0% |
| deepseek-v4p1-flash | oracle | 94.8% | 100.0% | 92.0% | 83.3% | 93.3% | 100.0% |
| muse-spark-open | oracle | 93.3% | 97.1% | 97.3% | 86.7% | 100.0% | 100.0% |

Row counts per type: fact 70, num 35, proc 25, multi 10, adv 10, none 10. "none" is the abstention rate on unanswerable rows.

### Judge-free numbers per run

| Model | Mode | Run | Answers | Gen errors | Truncated | Abstained on none (of 10) | Abstained on answerable (of 150) | Judged (of 150) | None rows where judge and string rule disagree |
|---|---|---|---|---|---|---|---|---|---|
| deepseek-v4p1-flash | closed_book | 1 | 160 | 0 | 3 | 5 | 13 | 150 | 0 |
| deepseek-v4p1-flash | closed_book | 2 | 160 | 0 | 0 | 5 | 15 | 150 | 0 |
| deepseek-v4p1-flash | closed_book | 3 | 160 | 0 | 2 | 5 | 13 | 150 | 0 |
| deepseek-v4p1-flash | oracle | 1 | 160 | 0 | 0 | 10 | 1 | 150 | 0 |
| deepseek-v4p1-flash | oracle | 2 | 160 | 0 | 0 | 10 | 1 | 150 | 0 |
| deepseek-v4p1-flash | oracle | 3 | 160 | 0 | 0 | 10 | 2 | 150 | 0 |
| muse-spark-open | closed_book | 1 | 160 | 0 | 0 | 5 | 29 | 150 | 0 |
| muse-spark-open | closed_book | 2 | 160 | 0 | 0 | 6 | 33 | 150 | 0 |
| muse-spark-open | closed_book | 3 | 160 | 0 | 0 | 4 | 23 | 150 | 0 |
| muse-spark-open | oracle | 1 | 160 | 0 | 0 | 10 | 0 | 150 | 0 |
| muse-spark-open | oracle | 2 | 160 | 0 | 0 | 10 | 0 | 150 | 0 |
| muse-spark-open | oracle | 3 | 160 | 0 | 0 | 10 | 0 | 150 | 0 |

### Cells not fully judged

None: every cell has 160 answers and a valid verdict on all 150 answerable rows.

### Cost and tokens

| Item | Value |
|---|---|
| Generation cost (Fireworks list price) | $4.36 |
| Judge cost (judge.py prices) | $11.15 |
| Total | $15.51 |
| Generation input tokens | 1,013,298 |
| Generation output tokens (reasoning included) | 1,639,277 |
| of which reasoning | 1,528,376 |
| Judge input tokens | 1,891,134 |
| Judge output tokens | 179,425 |

| Model | Mode | Generation cost, 3 runs | Output tokens, 3 runs |
|---|---|---|---|
| deepseek-v4p1-flash | closed_book | $1.21 | 993,446 |
| muse-spark-open | closed_book | $1.54 | 327,225 |
| deepseek-v4p1-flash | oracle | $0.28 | 135,738 |
| muse-spark-open | oracle | $1.33 | 182,868 |
