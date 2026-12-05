# Evaluation

## The golden set

80 synthetic cases, written from the catalog and reviewed by hand by the author. No real user message and no private phone number is included. Official numbers come from the verified official numbers register, and scam numbers from published regulator warnings.

| Dimension | Distribution |
|---|---|
| Expected verdict | 51 scam · 20 safe · 7 suspicious · 2 unknown |
| Check type | 40 messages · 20 links · 10 phone numbers · 5 news claims · 3 companies · 2 investments |
| Language | 40 Arabic · 25 English · 4 Turkish · 4 German · 4 French · 3 Spanish |
| Countries | 10 |
| Traps | 10 cases that look like the opposite of their true verdict (for example a friendly message with no request at all, which must be judged safe) |

Ten example cases are in [data/golden-set-sample.jsonl](data/golden-set-sample.jsonl).

Each case is scored on two things: whether the verdict matches, and whether the reply is in the user's language. Six of the number cases depend on the live official database, which is not available in the offline evaluation, so results are reported both on all 80 cases and on the 74 cases that do not depend on it.

## Comparison of configurations (30 September 2026)

All runs used real model calls, the same 80 cases and the same request format the app sends. Measured on the retrieval engine (v2) against the original full catalog engine (v1).

| Configuration | Verdict correct (80) | Verdict correct (74) | Language correct | Traps |
|---|---|---|---|---|
| v1, full catalog, Claude Sonnet 4.6 | 72 (90.0%) | 72 (97.3%) | 80 | 8 of 10 |
| v2, retrieval, Claude Sonnet 4.6 | 72 (90.0%) | 71 (95.9%) | 80 | 8 of 10 |
| v2, retrieval, Claude Haiku 4.5 | 66 (82.5%) | 66 (89.2%) | 80 | 8 of 10 |
| v2, retrieval, GPT 4o mini | 47 (58.8%) | 47 (63.5%) | 80 | 6 of 10 |

**Reading:** retrieval kept the accuracy of the full catalog with the large model while sending a fraction of the text. Smaller models were cheaper but lost accuracy, and the lowest cost model failed mostly by answering "suspicious" (26 of its 33 errors) when the evidence was decisive. A system that says "suspicious" to everything is never wrong in a narrow sense, and useless in practice.

Three further tuning rounds (30 September to 3 October) adjusted how link checks are retrieved and which rule takes precedence when two rules conflict. After them the selected configuration reached **75 of 80**.

## Regression rule for catalog updates

A new catalog issue must not change any verdict on the golden set unless the change is intended. The rule was applied to issue 13 (17 October 2026):

| | Reference (3 October) | After issue 13 |
|---|---|---|
| Verdict correct (80) | 75 | **75** |
| Verdict correct (74) | 74 | **74** |
| New errors | | **0** |
| Any verdict changed, in either direction | | **0** |
| Average cost of a check with a warm cache | | $0.0425 |
| Cost of the full 80 case run | | $4.08 |

The five remaining errors are the same five before and after, and all five are phone number cases that depend on the live official database, which the offline run cannot reach. On the 74 cases that do not depend on it, every verdict was correct, including all five news claims.

## Not yet measured

* The effect of the frames added in issues 17 to 21 on the golden set. The rule above says it should be measured; it has not been run for these issues yet.
* Accuracy on real user traffic. The golden set is synthetic by design, for privacy reasons, and real traffic is not labelled.
* Stability of news claim verdicts from one day to another, since they depend on what live search returns that day.
