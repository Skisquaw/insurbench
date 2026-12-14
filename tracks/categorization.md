# Email categorization

[Overview](../README.md) · [Scoring](../SCORING.md)

Corpus sizes and evaluation volumes are withheld.

![Quality](../charts/categorization-quality.svg)

![Efficiency history](../charts/categorization-history.svg)

| Model | Quality proxy (%) | Cost index (%) | Latency index (%) |
|---|---|---|---|
| gemini-3.6-flash | 100.00 | 1400.00 | 242.86 |
| gemini-3.7-flash | 92.00 | 633.33 | 242.86 |
| sonnet-5.5 | 92.00 | 2166.67 | 154.29 |
| fable-5.1-low | 92.00 | 10900.00 | 420.00 |
| opus-5.5 | 88.00 | 4600.00 | 325.71 |
| gpt-5.6-sol | 88.00 | 2733.33 | 208.57 |
| gpt-6.1-sol | 84.00 | 1366.67 | 240.00 |
| gpt-6-luna | 84.00 | 66.67 | 211.43 |
| gpt-oss-120b | 84.00 | 100.00 | 100.00 |
| gpt-6-sol | 83.00 | 1366.67 | 277.14 |
| gpt-5.6-terra | 80.00 | 1400.00 | 211.43 |
| kimi-k3 | 80.00 | 2900.00 | 728.57 |
| gemini-2.5-pro | 76.00 | 1566.67 | 608.57 |
| gpt-5.6-luna | 76.00 | 133.33 | 194.29 |
| gemini-3.8-flash | 75.00 | 800.00 | 491.43 |
| opus-5 | 80.00 | — | — |
| sonnet-5 | 80.00 | — | — |
| qwen3.8-27b | 76.00 | — | — |
| glm-5.3-flash | 76.00 | — | — |

Categorization measures consensus agreement, not human-labeled accuracy. Extraction preference uses resolved judgments; unresolved outcomes remain excluded where stated. PDF scores additionally penalize known refusals. Different cohorts and judge settings are not pooled into a common accuracy trend. Reference models for normalized indices are specified in the data.

[Evaluation data](../data/categorization_october_report.csv) · [Normalized historical observations](../data/categorization_historical_runs.csv)

## Earlier output distribution

![Category shares](../charts/categorization-legacy-distribution.svg)

Category shares are not correctness scores. The source snapshot does not record a native model version. [Distribution percentages](../data/categorization_legacy_distribution.csv) · [Configuration evidence](../data/legacy_configuration_evidence.json).

[Illustrative failure modes](../EXAMPLES.md) · [Data access and privacy](../DATA_ACCESS.md) · [Release notes](../RELEASES.md)
