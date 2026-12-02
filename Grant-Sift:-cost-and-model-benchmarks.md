Measurements behind Grant Sift's model settings on NCSA Lumen. Each table is a snapshot from when it was taken (dates given); corpus sizes and prices have moved since, so read them for the ratios, not the absolute numbers.

## Prompt caching: yes for speed, no for billing

Measured with an identical 12,704-token prompt, once with a shared roster prefix and once with the roster lines shuffled so no prefix could be reused:

| | median latency |
| --- | --- |
| shared roster prefix | **1.21 s** |
| novel prefix | 3.41 s |

vLLM's automatic prefix caching is on and worth 2.8x in speed. It is not worth money: `prompt_tokens_details` comes back `null` and repeated prefixes still bill every token.

That is why `llm.assess()` puts the roster **first** in the user message and keeps it byte-identical across calls, and why Idea match keeps the catalogue chunk first and the idea last. Reorder either and the 2.8x quietly disappears.

## Thinking off

`GRANT_SIFT_LLM_THINKING=off` is the default. Reasoning is billed as output and this task does not need it. On glm-5.2 it cut completion tokens from about 1,350 to 180 with identical scores. It also fixed a real failure: reasoning counts against `max_tokens`, so at the old budget of 800 the model spent the whole allowance thinking, returned empty content, and every record scored 0.

## Roster size

Measured on `gemma-4-31b-it`, thinking off:

| | 49-entry roster | 286-party roster |
| --- | --- | --- |
| prompt tokens per record | 5,847 | **13,178** |
| completion tokens | ~190 | ~170 |
| | 1.0x | **2.25x** |

Of the 13,178, the roster is 11,417 (38 tokens a line over 299 lines); the system prompt plus the opportunity is a fixed 1,761. A full pass over 1,257 records came to roughly 2.6 coins against 1.2 before, and steady state at a few new postings a day about 0.6 coins a month. Only records without an assessment are scored, so a roster change does not re-price the corpus.

If that stops being acceptable, the lever is the roster, not the model: sending only the ~25 most relevant lines per opportunity would be ~2,716 tokens. Past a few hundred entries, the structural fix is to score without the roster first and send the roster only for records that clear a threshold. At current volumes that is not worth the complexity.

## Model choice (2026-09-04)

Benchmarked on real records from the pipeline, thinking off; cost for a full 597-record pass in Lumen coins:

| Model | Scores vs glm-5.2 | Coins |
| --- | --- | --- |
| **gemma-4-31b-it** (default) | identical | 0.57 |
| deepseek-v4-flash | lower, missed a match | 0.50 |
| nemotron-3-super-120b-a12b | close, slightly generous | 0.63 |
| ornith-1.0-35b | much lower, missed a match | 0.17 |
| glm-5.2 | baseline | 4.10 |

glm-5.2 with thinking on cost about 7.6 coins for the same pass. The sample was three opportunities in one subject area, so treat it as a shortlist. `ornith` scoring 25 where glm scored 50 would drop a real call below a threshold, which is how a cheap model costs you a lead. Run candidates on the same records before adding one to `GRANT_SIFT_LLM_MODELS` as a fallback.

## Per-request features

gemma cost about 0.16 Lumen coins per million tokens when measured: roughly 0.005 coins a chat conversation and 0.015 an Idea match search, against a refill of 24 coins a day. Nightly scoring spends the same key, so a drained bucket delays scoring until it refills; a separate ingest key removes that.

## Corpus growth

Dropping the keyword gate took the corpus from 597 to 1,041 records for about 0.4 coins, and reading Grants.gov whole added about 400 more once (1,469 open calls in six requests on 2026-10-30). Steady state is a few new postings a day, so cents.

## Scripts

`scripts/axis_experiment.py` tested, for a few cents, whether one assess call gives five subscores that really vary independently, before the axes were added to the schema. `.env.example` repeats the model table for whoever is choosing a key.
