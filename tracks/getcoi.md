# Certificate issuance

[Overview](../README.md)

Corpus sizes and evaluation volumes are withheld. The track is implemented in the private harness; controlled quality results are not yet published. Stage/park/reject checks do not establish successful writes. Existing eligibility and human approval gates remain intact.

[Track status](../data/write_tracks.json).

## Earlier certificate-flow comparison

![Relative latency](../charts/getcoi-legacy-ab.svg)

Performance is normalized to GPT-5.5; lower latency and model-turn indices are better. Judge confidence is a source-reported score, not measured accuracy. No cross-carrier or significance claim follows.

| Model | Latency index (%) | Model-turn index (%) | Judge confidence |
|---|---|---|---|
| gpt-5.5 | 100.00 | 100.00 | 0.93 |
| gpt-5.6-sol | 27.31 | 32.32 | 0.99 |

[Normalized historical comparison](../data/getcoi_legacy_ab.csv).

## Named portal and AMS coverage

Configured for this workflow: AmTrust, Applied Epic, EZLynx, Hanover, NowCerts, Patriot, Progressive, Progressive — Commercial Express route, The Hartford, Travelers.

[Coverage matrix](../COVERAGE.md) separates configured/enabled routes from observed runs and validation evidence. A configured route does not imply benchmark success or current availability.

[Illustrative failure modes](../EXAMPLES.md) · [Data access and privacy](../DATA_ACCESS.md) · [Release notes](../RELEASES.md)
