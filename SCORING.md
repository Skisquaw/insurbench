# Insurbench Composite Quality v1

[Rankings](README.md) · [Released component scores](data/composite_v1.json)

`ICQ-v1 = mean(categorization, image, PDF, browser)`

Each component is on a scale from zero to 100 and has equal weight. Overall ranks
require complete eligible track coverage from the October evaluation. Partial
coverage receives no overall score or rank. Missing evidence is not zero-filled.
Cost, latency and write-track staging outcomes are excluded from this quality index.

| Component | Definition |
|---|---|
| Categorization | Reported consensus-agreement percentage; not human-labeled accuracy |
| Image | Reported win-or-tie percentage among resolved source-image comparisons |
| PDF | Win-or-tie share of resolved comparisons and known refusals; refusals contribute zero |
| Browser | Mean of observed verified policy-lookup and proof-retrieval success percentages |

Unresolved extraction outcomes remain excluded by the source methodology.
Site-attributed browser failures remain in success percentages. A reference model
is not assigned a self-comparison quality score. Retrieval-only evidence without
comparable completion verification does not qualify for browser scoring.

The public release withholds sample sizes, raw judgment tallies, denominator
values, refusal totals and evaluation volumes. Rates are rounded for publication;
composites are calculated from internal components before display rounding. Small
discrepancies from recomputing rounded inputs are expected. The index is a
conditional descriptive summary, not an absolute accuracy estimate or evidence of
statistical significance. The precision of the display does not imply certainty.

Older observations and the operational PDF pilot do not fill missing quality
components. Different samples, judge versions, output caps, prompts and timeouts
limit comparisons. Future scoring-definition changes require a new version.
Only a complete quality snapshot is currently available; no controlled composite
improvement curve is claimed. Sample sizes and statistical power remain undisclosed.
