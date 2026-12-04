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

| RAW | HARNESS |
|---|---|
| $42.09 | $15.76 |

## Notes

- The GPT-4o judge isn't fully deterministic. In a separate scoring pass, it graded one identical answer differently.
- The run hit Anthropic's rate limit once and was resumed. Only the number of calls in flight and the retry on a
  rate-limit error changed. The answers already written stood.
- **Seals** (SHA-256 over the design, the code and the data):
  - `0fcc76180e2a550f1710dc8f2da6451de3044d249c92147d814bcdccfc0ed39c`, before the first scored call.
  - `802e99fc72720bcdbfa4f347e47f12724c492a4e7cd082d8c7b3ba83ead87270`, before the resume.
