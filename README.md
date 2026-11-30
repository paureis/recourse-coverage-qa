# Recourse coverage QA: 160 questions on public US coverage rules

160 questions about Florida Medicaid, Medicare, Medicaid and HIPAA rules. Each has a human-verified answer and, for the 150 answerable ones, the policy page and quote it comes from. Two models served on Fireworks were run on it three times each, in two modes. This release shares the questions, the prompts, every answer, every grade, and the run-to-run spread.

**This is not a leaderboard.** With the policy page given, the two models tested score within 0.2 points of each other, less than their own run-to-run spread. The set is shared so others can measure models on it and see how much the scores move between identical runs.

The set was built in October 2026 for [Recourse](https://github.com/paureis/recourse), a coverage-denial appeal agent. The files follow the format of MedHELM's configurable benchmarks, checked against the source of crfm-helm 0.5.16. They have not been run under HELM, and this project is not affiliated with Stanford CRFM or HELM.

## The set

| Type | Rows | What it tests |
|---|---|---|
| fact | 70 | A rule stated on one page |
| num | 35 | A number, limit or amount |
| proc | 25 | A procedure or deadline |
| multi | 10 | Two documents, usually Florida Medicaid and Medicare |
| adv | 10 | A question built to tempt a wrong answer |
| none | 10 | Not answerable from the 64 documents |

**How it was made.** LLM agents drafted 239 rows from 64 public policy documents. A script checked that every gold quote appears on its page. One person (Alvaro Reis) gave every row a verdict: 226 keep, 4 edit, 9 reject. The set was then trimmed by rule to 160 rows. All 160 rows were verified by that one person on Oct 23, 2026. No second person has checked them.

**One correction after the runs.** On Nov 30, 2026, after seeing the results, the gold answer for gs-136 was corrected: it named one of the three conditions the policy page lists for non-emergency transportation, and now names all three; its gold quote gained the other two conditions from the same page. `medhelm/gold_overrides.json` holds the change and the reason. The answers for gs-136 were graded again against the new gold; their raw records carry the new gold answer, with the old one as `gold_answer_before_override`. With the page given, 5 of its 6 answers are now correct (0 before). Closed book, 0 of 6 are correct (3 before). Every number below uses the corrected gold.

**`judge_subset`** marks 50 rows, spread across all six types, where the grader was first checked against a person (below).

## Files

| File | What it is |
|---|---|
| `medhelm/recourse_qa.csv` | The set: id, type, judge_subset, question, context, correct_answer, incorrect_answers, gold_quote (segments joined by `\|\|`; empty on the 10 unanswerable rows) |
| `medhelm/closed_book_prompt.txt` | Prompt with the question only |
| `medhelm/oracle_prompt.txt` | Prompt with the gold pages and the question |
| `medhelm/closed_book.yaml`, `medhelm/oracle.yaml` | MedHELM-style configs, one per mode |
| `medhelm/gold_overrides.json` | The gs-136 correction |
| `results/raw/*.jsonl` | 12 files (2 models, 2 modes, 3 runs), one line per answer: settings, answer, tokens, cost, grade and the grader's reason |
| `results/tables.md` | Every table, recomputed from `results/raw/` |

`incorrect_answers` is `[]` on every row. The set has no distractors; MedHELM only needs the column to parse as a JSON list.

## The two modes

**Closed book.** The model sees the question only. This tests what the model already knows about these rules.

**Oracle.** The model sees the full text of every gold page for the row, each headed with the document id, title, jurisdiction and page number. Retrieval is taken out of the test, so this tests whether the model reads the rule correctly. The 10 unanswerable rows have no gold page; each gets the two pages a BM25 search ranks highest for the question (near misses, such as the 2026 Part A deductible page for a question about 2027).

Both prompts ask for one to three plain sentences, and for exactly "Not covered by the corpus." when the pages (or, closed book, the model's knowledge) do not settle the question.

## Scoring

Answers were graded by Recourse's judge ([`policyqa/judge.py` at commit d42b061](https://github.com/paureis/recourse/blob/d42b061/policyqa/judge.py)) on `claude-opus-5-5`. It sees the question, the gold answer, the gold quote and the model's answer, and grades the answer correct, partially correct, incorrect or abstained.

- **Answerable rows (150):** right when the judge grades the answer correct.
- **Unanswerable rows (10):** right when the model declines. A decline is an answer that, ignoring case, the final period and surrounding quotes, is exactly the abstain sentence.
- **Main score:** right answers out of 160. `results/tables.md` also gives the 150 answerable rows alone, the 50-row subset, and "correct or partially correct".

Each answer was graded once (gs-136's twice, see above), so the run-to-run spread includes the grader's own noise.

## Results

Two models on Fireworks serverless, 3 runs each per mode, same prompt and settings. Spread is the highest run minus the lowest.

| Mode | Model | Run 1 | Run 2 | Run 3 | Mean | Spread (points) |
|---|---|---|---|---|---|---|
| Oracle, correct of 160 | DeepSeek V4.1 Flash | 95.0% | 95.6% | 94.4% | 95.0% | 1.3 |
| Oracle, correct of 160 | Muse Spark Open | 95.0% | 94.4% | 96.2% | 95.2% | 1.9 |
| Closed book, correct of 150 answerable | DeepSeek V4.1 Flash | 23.3% | 21.3% | 20.7% | 21.8% | 2.7 |
| Closed book, correct of 150 answerable | Muse Spark Open | 27.3% | 28.0% | 26.7% | 27.3% | 1.3 |

**What it shows:**
- **With the page, the set is too easy to separate these two models.** The gap between their means is 0.2 points, below both spreads. 895 of the 900 answers to answerable rows are graded correct or partially correct, and all 60 answers to the unanswerable rows decline.
- **Closed book, the models separate, but on recall.** The gap is 5.6 points, larger than both spreads. That measures what each model remembers about Florida Medicaid and Medicare, not whether it can read a policy.
- **Identical runs move.** At temperature 0, Muse Spark Open declined 29, 33 and 23 of the 150 answerable questions closed book across the three runs, while its correct rate moved 1.3 points.

Per-type rates, the 50-row subset, truncation counts and cost are in `results/tables.md`.

## How far to trust the grader

**First check (Oct 28, 2026, on other answers).** A person graded 50 answers from Recourse's own pipeline without seeing the judge's grades. They agreed on 42 of 50 (84%, Cohen's kappa 0.70). Those answers came with cited passages, which the judge saw; here it sees none.

**Second check (Nov 30, 2026, on these answers).** The same person graded a sample of 30 answers from this release without seeing the judge's grades. The sample was drawn with a fixed seed: 7 or 8 answers from each model and mode, at most one answer per question, and within each of those four groups about half graded correct by the judge and half not (14 of the 30 were judge-correct). It is not a simple random sample, and it over-represents answers the judge did not grade correct. The 30 grades took 4.7 minutes, a median of 7 seconds apart: a fast pass.

| Measure | Agreement | Kappa |
|---|---|---|
| Right or not, as scored above | 25 of 30 | 0.63 |
| The four grades exactly | 18 of 30 | 0.34 |

The 0.34 is not comparable with the first check's 0.70, which was on three grades with no "abstained" grade. 7 of the 12 differences on the four grades are a labelling convention, not a disagreement: the judge grades a decline "abstained", where the person graded it correct (on an unanswerable row) or incorrect (on an answerable one). On all 5 differences in the scored outcome, the person had graded an answer correct that the judge graded partially correct (4) or incorrect (1). On a second look, this time with the judge's grade and reason shown, the person sided with the judge on all 5: each answer left out part of the gold answer, and one contradicted it. That second look was not blind.

This is one person on 30 answers. It is not a measured error rate for the judge.

## Known issues

- **One verifier.** Every row was verified by the same person. A second human pass has not happened.
- **gs-140 is never fully correct with the page.** All 6 oracle answers were graded partially correct. The gold answer includes Medicare steps (corrective action, escalation) that the question does not ask about directly. Whether the gold should be narrowed is open.
- **gs-109 has one partial grade with the page**, 1 of 6 oracle answers. An earlier agent spot check of 15 grades flagged it. It has not been ruled on.
- **Ten unanswerable rows.** One decline moves the none-type rate by 10 points.
- **Closed book, "unanswerable" means "not in these 64 documents".** A model that knows the answer from elsewhere is scored wrong for giving it. This is why the closed-book reading uses the 150 answerable rows.
- **Policy editions.** Answers are graded against the editions in Recourse's corpus manifest (`corpus/manifest.csv` in the Recourse repo, with dates and source URLs). A model that knows a newer or older rule is graded against these.
- **Possible contamination.** The questions and answers have been public in the Recourse repo since October 2026. A model trained on later web data may have seen them.
- **Truncation.** A reasoning model can spend its whole budget thinking and return nothing. DeepSeek V4.1 Flash did this on 3, 0 and 2 closed-book answers across its runs. Those answers are kept and graded as given.
- **Temperature 0 gives the smallest spread.** A spread measured here is a floor.
- **US, mostly Florida.** It says nothing about other states' Medicaid programs.

## Settings

| Setting | Value |
|---|---|
| Temperature | 0 |
| reasoning_effort | low |
| max_tokens | 16,000 (reasoning shares this budget) |
| Seed | none sent |
| Runs | 3 per model and mode |

| Model | Fireworks id | Price per million tokens, in and out (read Nov 29, 2026) |
|---|---|---|
| Muse Spark Open | `accounts/fireworks/models/muse-spark-open` | $1.25, $4.25 |
| DeepSeek V4.1 Flash | `accounts/fireworks/models/deepseek-v4p1-flash` | $0.30, $1.20 |

The planned second model was `gpt-oss-120b`. On Nov 29, 2026 Fireworks listed it, but every call returned "Model not found", so DeepSeek V4.1 Flash took its place. DeepSeek publishes DeepSeek V4.1 Flash's weights under the MIT license ([model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash), read Nov 30, 2026); which checkpoint Fireworks served is not shown.

Cost of the counted runs, from token usage: $4.36 of generation at Fireworks list price, and $11.15 of grading at the prices set in `judge.py` ($4 in, $20 out per million tokens).

The scripts that built and ran this are not part of this release. Anyone can rerun it with their own harness from the CSV (questions, pages, gold answers and quotes), the two prompts and the judge linked above.

## License

The questions and gold answers come from Recourse and are under the MIT license (`LICENSE`). The `context` and `gold_quote` columns hold page text copied from public documents, listed with source URLs in Recourse's corpus manifest. Their publishers are CMS, the HHS Office for Civil Rights, Florida's Agency for Health Care Administration, the Florida Department of State, the Florida Department of Health, Florida Healthy Kids Corporation, and the University of Florida's Institute for Child Health Policy (one report, with the Agency). That text is theirs; this release claims no license over it. Works of the US government are not under copyright (17 U.S.C. 105). Florida public records generally cannot be copyrighted without statutory authority (Microdecisions, Inc. v. Skinner, 889 So.2d 871, Fla. 2d DCA 2004). The University of Florida report appears as one page, for one row.

## Notices

- **CPT.** Some CMS pages in the `context` column, and one gold quote, mention CPT codes. CPT codes, descriptions and other data only are copyright 2024 American Medical Association. All rights reserved. CPT is a registered trademark of the American Medical Association.
- **Built with Muse Spark Open.** The Muse Spark Open answers were generated with Meta's Muse Spark Open, under the [Muse Model License](https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B/blob/main/LICENSE.md).
- **DeepSeek V4.1 Flash** is released by DeepSeek under the MIT license (link above).
- **Grades and reasons were written by Claude** (Anthropic). Please do not use the model answers or the grades to train competing models.
- **Not advice.** Model answers, grades and reasons can be wrong. Check any rule against the policy page before relying on it. Nothing here is medical, legal or coverage advice.
