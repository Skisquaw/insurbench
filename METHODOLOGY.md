# Methodology and publication limits

[Overview](README.md) · [Scoring](SCORING.md)

## Evidence

The October report compares insurance email categorization, document image reading,
PDF extraction and live read-only portal workflows. Historical numerical records,
earlier runtime traces, configuration evidence and undated timing observations are
kept as separate evidence classes. They are not pooled into a common quality rank.

Consensus agreement is not human-labeled correctness. Some earlier extraction
judges saw text only, which can favor plausible hallucinations; source-image review
is stronger evidence. Unresolved judgments remain excluded from conditional
preference metrics. Earlier output-cap bugs affected some archived extraction
results. Successful API completion does not establish faithful extraction.

## Normalization

All public outcome measurements are percentages or scores. Performance indices
use a named reference indexed to 100%. Cost and latency indices are ratios from
matched inputs or explicitly labeled reported comparisons; they do not disclose
total spend, total elapsed work or original per-item amounts. Lower performance
indices mean lower cost, latency or model-turn use. References are recorded in the
data and can differ between evidence families.

Historical cost observations compare each model with a fixed named reference on
matched items within an experiment. Failed requests may incur unreported charges.
Changing samples and configurations prevent treating these observations as a
controlled longitudinal accuracy trend. Undated observations are not placed on
an inferred date. Macro-averaged trace charts give equal weight to published
group rates rather than reconstructing private population weights.

## Corpus-size redaction

Corpus sizes and evaluation volumes are intentionally withheld for every track.
The release excludes document/page/email/item totals, sample sizes, raw
wins/ties/losses, refusal totals, success/failure tallies, category volumes, session
inventories, per-model call totals, statistical denominator values, and total cost.
These exclusions apply to prose, tables, CSV/JSON data, charts, labels and metadata.
Only size-redacted allowlisted outputs may enter the public folder.

Percentages are not sufficient to reconstruct unique population sizes. Readers
cannot assess sampling uncertainty, significance or statistical power from this
release. Full independent verification requires authorized access to the private
fixtures, source outputs and denominator information. The released component
scores support recalculating the composite to displayed precision.

## Workflow safety and history

Browser read tasks require domain validation, not transport success alone. Write
tracks preserve eligibility and human-approval boundaries. Staging, parking,
rejecting, and executing a control are distinct from a correct completed write.
No controlled current write-track quality rankings are inferred from old traces.
GPT-4o and GPT-4 Turbo appear in earlier categorization configurations, but scored
model-comparison results are unavailable. Configuration is not performance.

The public folder excludes customer content, document identifiers, raw responses,
private fixture paths, approval tokens and credentials. Unredacted intermediate
builds remain in the private workspace and are never copied to this repository.
