# LongMemEval-S: one model, raw and in a harness

Self-run, December 4 2026. Results only.

## Setup

- **Benchmark:** [LongMemEval-S (cleaned)](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned), all 500
  questions. Each question comes with its own chat history of about 115K tokens.
- **Scorer:** the benchmark's official judge, [`evaluate_qa.py`](https://github.com/xiaowu0162/LongMemEval), unchanged,
  with GPT-4o (`gpt-4o-2024-08-06`).
- **Model:** `claude-haiku-5-5` at effort `high`, the same in both arms.
- **RAW:** the model gets the full history in context with the question.
- **HARNESS:** the same model, run inside our harness.
- The predictions and the pass/fail condition were written down and sealed before the first scored call.

## Results (official judge, % correct)

| Question type | n | RAW | HARNESS | Spread |
|---|---|---|---|---|
| **All** | **500** | **71.0** | **79.8** | **+8.8** |
| temporal-reasoning | 133 | 59.4 | 85.0 | +25.6 |
| knowledge-update | 78 | 88.5 | 94.9 | +6.4 |
| single-session-user | 70 | 88.6 | 94.3 | +5.7 |
| multi-session | 133 | 57.9 | 63.2 | +5.3 |
| single-session-assistant | 56 | 94.6 | 89.3 | −5.3 |
| single-session-preference | 30 | 50.0 | 40.0 | −10.0 |
| abstention (subset of the above) | 30 | 100 | 93.3 | −6.7 |

**Paired questions:**
- HARNESS was right where RAW was wrong on 86.
- RAW was right where HARNESS was wrong on 42.
- One-sided exact McNemar test: p = 0.00006.

**Code score:** a second score that uses no model. It covers the 337 questions whose gold answer is 5 words or fewer
and that aren't abstention questions, and checks whether the answer contains the gold answer. RAW 63%, HARNESS 75%.

## Detail

### Per type, with 95% confidence intervals and paired tests

| Question type | n | RAW % (95% CI) | HARNESS % (95% CI) | HARNESS right, RAW wrong | RAW right, HARNESS wrong | One-sided p |
|---|---|---|---|---|---|---|
| All | 500 | 71.0 (66.9–74.8) | 79.8 (76.1–83.1) | 86 | 42 | 6.3e-5 |
| knowledge-update | 78 | 88.5 (79.5–93.8) | 94.9 (87.5–98.0) | 8 | 3 | 0.1133 |
| multi-session | 133 | 57.9 (49.4–65.9) | 63.2 (54.7–70.9) | 25 | 18 | 0.1802 |
| single-session-assistant | 56 | 94.6 (85.4–98.2) | 89.3 (78.5–95.0) | 2 | 5 | 0.9375 |
| single-session-preference | 30 | 50.0 (33.2–66.8) | 40.0 (24.6–57.7) | 5 | 8 | 0.8666 |
| single-session-user | 70 | 88.6 (79.0–94.1) | 94.3 (86.2–97.8) | 5 | 1 | 0.1094 |
| temporal-reasoning | 133 | 59.4 (50.9–67.4) | 85.0 (77.9–90.0) | 41 | 7 | 3.1e-7 |
| abstention (subset) | 30 | 100.0 (88.6–100.0) | 93.3 (78.7–98.2) | 0 | 2 | 1.0000 |

- **Confidence intervals:** Wilson score.
- **p:** exact McNemar, one-sided, testing whether HARNESS beats RAW on the same questions.
- **Significance:** only the overall result and temporal-reasoning are significant on their own. The other types are
  too small, or too close, to say.
- **Both arms:** both were right on 313 questions and both wrong on 59.

### Code score per type

No model is involved here. The score is the share of answers that contain the gold answer, over the 337
non-abstention questions whose gold answer is 5 words or fewer.

| Question type | n | RAW % | HARNESS % |
|---|---|---|---|
| All | 337 | 62.9 | 74.8 |
| knowledge-update | 64 | 82.8 | 89.1 |
| multi-session | 111 | 42.3 | 54.1 |
| single-session-assistant | 35 | 88.6 | 88.6 |
| single-session-user | 58 | 79.3 | 86.2 |
| temporal-reasoning | 69 | 50.7 | 78.3 |

No single-session-preference question has a short gold answer.

### Abstention misses

HARNESS missed 2 of the 30 abstention questions. Both rest on a false premise:
- A bus fare the user never gave.
- A job title that differs from the one the user mentioned.

In both answers, HARNESS pointed out the mismatch, then answered anyway instead of declining.

## Every answer

[`results/answers.jsonl`](results/answers.jsonl) has one row per question, all 500, with these fields:
- `question_id`, `question_type`, `abstention`
- `raw_answer`, `raw_correct`
- `harness_answer`, `harness_correct`

The `_correct` fields are the official judge's grades. To look up a question's text and history, match its
`question_id` against the benchmark dataset.

[`results/RAW.jsonl`](results/RAW.jsonl) and [`results/HARNESS.jsonl`](results/HARNESS.jsonl) are in the judge's
input format, so anyone can grade the answers again with the official script:

```
python src/evaluation/evaluate_qa.py gpt-4o results/HARNESS.jsonl longmemeval_s_cleaned.json
```

## Pass/fail condition (written before the run)

The result would count as no gain if HARNESS beat RAW by under 3 points, or if the one-sided exact McNemar p came out
at 0.05 or above.

**Result:** +8.8 points, p = 0.00006. Not met, so the gain stands.

## Predictions (written before the run)

| Prediction | Result |
|---|---|
| HARNESS beats RAW overall by at least 5 points | Held |
| HARNESS wins knowledge-update and temporal-reasoning | Held |
| HARNESS wins abstention | Failed |
| RAW may win single-session-preference and single-session-assistant | Held |

## Cost (Anthropic API, full run)

| | RAW | HARNESS |
|---|---|---|
| Total, 500 questions | $42.09 | $15.76 |
| Per question | $0.084 | $0.032 |

## Notes

- The GPT-4o judge isn't fully deterministic. In a separate scoring pass, it graded one identical answer differently.
- The run hit Anthropic's rate limit once and was resumed. Only the number of calls in flight and the retry on a
  rate-limit error changed. The answers already written stood.
- **Seals** (SHA-256 over the design, the code and the data):
  - `0fcc76180e2a550f1710dc8f2da6451de3044d249c92147d814bcdccfc0ed39c`, before the first scored call.
  - `802e99fc72720bcdbfa4f347e47f12724c492a4e7cd082d8c7b3ba83ead87270`, before the resume.
