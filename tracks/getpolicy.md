# Browser getPolicy

[Overview](../README.md)

Corpus sizes and evaluation volumes are withheld.

![Success](../charts/getpolicy-quality.svg)

| Model | Observed success (%) | Latency index (%) | Cost index (%) |
|---|---|---|---|
| gemini-3.8-flash | 100.00 | 171.59 | 350.00 |
| gpt-6.1-sol | 100.00 | 130.68 | 200.00 |
| gpt-6-luna | 100.00 | 106.82 | 8.33 |
| gpt-6-sol | 100.00 | 100.00 | 100.00 |
| gpt-5.6-terra | 93.33 | — | — |
| opus-5.5 | 100.00 | 129.55 | — |
| sonnet-5.5 | 100.00 | 137.50 | 633.33 |
| gpt-6-astra | 75.00 | 122.73 | 1666.67 |

Performance indices use GPT-6 Sol as the reference. Site-attributed failures remain in the observed success percentages. Reference and contender evaluation windows differ. Retrieval-only outcomes do not establish verified completion and are excluded from composite browser scoring.

![Earlier trace outcomes](../charts/getpolicy-legacy-traces.svg)

Trace completion is not accuracy. Charts macro-average normalized model/workflow groups; they do not disclose population sizes or weight groups by undisclosed volumes. Incomplete traces remain unknown.

[Evaluation percentages](../data/browser_october_report.csv) · [Earlier observations](../data/browser_archived.csv) · [Trace rates](../data/browser_legacy_sessions.csv).

## Named portal and AMS coverage

Configured for this workflow: Allied Trust, Allstate, American Modern, AmTrust, Applied Epic, Assurant Flood, Bamboo, BHHC, Bristol West, California FAIR Plan, Chubb, Chubb — Corepath route, Commonwealth, Consumers County Mutual, Cowbell, Farmers / Foremost route, First Community Flood, Foremost, GEICO, GUARD, Hanover, Homeowners of America, Kemper Auto, Liberty Mutual — Commercial Lines, Mercury, National General, National General — Corepath route, Nationwide, Pekin, Progressive, Progressive ASI, Safeco, Safepoint, Southern County Mutual, Spinnaker, State Auto, Steadily, Stillwater, TFPA, The Hartford, Travelers, Travelers — Personal Lines route, Trexis, TWIA, USLI, Wright Flood.

[Coverage matrix](../COVERAGE.md) separates configured/enabled routes from observed runs and validation evidence. A configured route does not imply benchmark success or current availability.

[Illustrative failure modes](../EXAMPLES.md) · [Data access and privacy](../DATA_ACCESS.md) · [Release notes](../RELEASES.md)
