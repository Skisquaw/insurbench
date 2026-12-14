# Browser getPOI

[Overview](../README.md)

Corpus sizes and evaluation volumes are withheld.

![Success](../charts/getpoi-quality.svg)

| Model | Observed success (%) | Latency index (%) | Cost index (%) |
|---|---|---|---|
| gemini-3.8-flash | 100.00 | 102.60 | 41.98 |
| gpt-6.1-sol | 66.67 | 64.29 | 19.08 |
| gpt-6-luna | 100.00 | 95.45 | 3.82 |
| gpt-6-sol | 100.00 | 100.00 | 100.00 |
| gpt-5.6-terra | 93.33 | — | — |
| opus-5.5 | 100.00 | 159.74 | — |
| sonnet-5.5 | 100.00 | — | — |
| gpt-6-astra | 75.00 | 115.58 | 1290.08 |

Performance indices use GPT-6 Sol as the reference. Site-attributed failures remain in the observed success percentages. Reference and contender evaluation windows differ. Retrieval-only outcomes do not establish verified completion and are excluded from composite browser scoring.

![Earlier trace outcomes](../charts/getpoi-legacy-traces.svg)

Trace completion is not accuracy. Charts macro-average normalized model/workflow groups; they do not disclose population sizes or weight groups by undisclosed volumes. Incomplete traces remain unknown.

[Evaluation percentages](../data/browser_october_report.csv) · [Earlier observations](../data/browser_archived.csv) · [Trace rates](../data/browser_legacy_sessions.csv).

## Named portal and AMS coverage

Configured for this workflow: Applied Epic, GEICO, Mercury, Progressive, Progressive — Commercial Express route, Travelers.

[Coverage matrix](../COVERAGE.md) separates configured/enabled routes from observed runs and validation evidence. A configured route does not imply benchmark success or current availability.

[Illustrative failure modes](../EXAMPLES.md) · [Data access and privacy](../DATA_ACCESS.md) · [Release notes](../RELEASES.md)
