# PDF extraction

[Overview](../README.md) · [Scoring](../SCORING.md)

Corpus sizes and evaluation volumes are withheld.

![Quality](../charts/pdf-quality.svg)

![Efficiency history](../charts/pdf-history.svg)

| Model | Quality proxy (%) | Cost index (%) | Latency index (%) |
|---|---|---|---|
| gpt-6-sol | 88.89 | — | 195.83 |
| opus-5.5 | 88.24 | — | 150.00 |
| gpt-6.1-sol | 77.27 | — | 354.17 |
| fable-5.1-low | 76.47 | — | 133.33 |
| sonnet-5.5 | 68.42 | — | 87.50 |
| gemini-3.8-flash | 80.00 | — | 116.67 |
| gpt-6-luna | 44.44 | — | 150.00 |
| gemini-3.7-flash | — | — | 100.00 |

Categorization measures consensus agreement, not human-labeled accuracy. Extraction preference uses resolved judgments; unresolved outcomes remain excluded where stated. PDF scores additionally penalize known refusals. Different cohorts and judge settings are not pooled into a common accuracy trend. Reference models for normalized indices are specified in the data.

[Evaluation data](../data/pdf_october_report.csv) · [Normalized historical observations](../data/pdf_historical_runs.csv)

## Earlier timing comparison

![Normalized PDF timing](../charts/pdf-legacy-timing.svg)

Timing is indexed to Gemini 2.5 Pro. The evaluation date and quality scores are unavailable. The December pilot is also excluded from the quality index. [Timing indices](../data/pdf_legacy_timing.csv).

[Illustrative failure modes](../EXAMPLES.md) · [Data access and privacy](../DATA_ACCESS.md) · [Release notes](../RELEASES.md)
