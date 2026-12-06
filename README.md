# Annotating Engagement in V-that Constructions with Generative AI

This repository accompanies the study comparing Full-System Annotation (FSA) and Category-Specific Annotation (CSA) for Engagement in V-that constructions. The study evaluates seven Engagement categories on 424 Targets across three runs per workflow.

## Online supplement

[Browse the supplementary files](online-supplement/) or [download all eight CSV files as a ZIP](https://raw.githubusercontent.com/Gyenng/genai-engagement-annotation-prompts/main/online-supplement/online_appendix_20261120.zip).

| File | Contents |
| --- | --- |
| [`gold_labels.csv`](online-supplement/gold_labels.csv) | Gold Standard category labels for each Target. |
| [`predictions_by_run.csv`](online-supplement/predictions_by_run.csv) | Presence/absence judgments by Target, category, workflow, and run. The `custom_id` column links these predictions to the Gold Standard labels. |
| [`performance_by_run.csv`](online-supplement/performance_by_run.csv) | Category-level scores and TP, FP, FN, and TN counts for each run. |
| [`performance_aggregate.csv`](online-supplement/performance_aggregate.csv) | Macro- and micro-averaged performance by workflow and run. |
| [`span_agreement_by_run.csv`](online-supplement/span_agreement_by_run.csv) | Exact span matches and other span outcomes for Target–category pairs judged positive by both the model and the Gold Standard. |
| [`fluctuation_cases.csv`](online-supplement/fluctuation_cases.csv) | Cases with variation across runs in category presence or span selection. |
| [`validation_summary.csv`](online-supplement/validation_summary.csv) | Target recovery and output-validation summaries. |
| [`token_usage.csv`](online-supplement/token_usage.csv) | Request counts and input and output token usage, including resubmissions. |

The supplementary files omit source sentences and instance-level span strings. The source texts were drawn from published research articles and are subject to copyright. For further information, please contact the authors.

## Annotation prompts

- **Full-System Annotation (FSA)** — [`Full_System_Baseline.md`](Full_System_Baseline.md) covers all seven categories in a single prompt.
- **Category-Specific Annotation (CSA)** — One prompt per category, for [ACKNOWLEDGE](acknowledge.md), [CONCUR](concur.md), [COUNTER](counter.md), [DISTANCE](distance.md), [ENDORSE](endorse.md), [ENTERTAIN](entertain.md), and [PRONOUNCE](pronounce.md).
