# Evaluation history

[Overview](README.md) · [Methodology](METHODOLOGY.md)

Corpus sizes and evaluation volumes are withheld throughout the historical release.

## Project origins

Insurbench grew out of production insurance automation and subsequent model
comparisons across document and browser workflows.

| Date | Milestone | Source revision |
| --- | --- | --- |
| March 2025 | Working insurance email categorization and routing documented in the predecessor email automation system | `langgraph-email-automation`, `701ffa2` |
| July 2026 | Browser model comparison documented for a certificate workflow | `covu-agentic-automation`, `5b96ab4` |
| July 23, 2026 | Dedicated model comparison harness added for categorization and PDF reading | `langgraph-email-automation`, `05c92f3` |
| October 1, 2026 | Insurbench repository established for the insurance document benchmark | `assisters-insurbench`, `f3f73d3` |

These dates identify documented milestones. March 2025 marks the insurance
application's development history; it is not a claim that the current benchmark
protocol or scored model comparisons existed then. The dedicated comparison
harness is documented from July 2026.

## Earlier categorization

March 2025 source revisions configure GPT-4o and GPT-4 Turbo for categorization.
Scored comparisons are unavailable for those versions. A saved category snapshot
records output distribution but no native model version or correctness labels.
Nearby configurations are not used to guess the model that produced it.

[Configuration provenance](data/legacy_configuration_evidence.json) ·
[Category shares](data/categorization_legacy_distribution.csv)

September 2025 reports compare provider-level service-quality ratings. Native
model versions are unavailable, and this task is not email categorization.
Their consensus-error scores are not assigned to guessed model versions.
[Provider-level rating scores](data/legacy_service_qa.csv)

## Earlier computer use

Earlier runtime audits explicitly identify models on some sessions; untagged
traces are not assigned a default. Job-completed, terminal-error and unavailable
terminal status are distinct. Domain-validation, staging, rejection and executed
control evidence are separately normalized. Completion or control execution alone
does not establish a correct task outcome. Heterogeneous carriers, development
requests and harness revisions prevent treating these traces as a controlled
head-to-head evaluation. Observations may overlap archived reports and should not
be combined into independent evidence.

[Normalized model/workflow trace outcomes](data/browser_legacy_sessions.csv) ·
[Other archived browser percentages](data/browser_archived.csv)

An earlier certificate-flow comparison favors GPT-5.6 Sol over GPT-5.5 on normalized
latency and model-turn use. Judge confidence is a reported score, not accuracy.
[Normalized certificate comparison](data/getcoi_legacy_ab.csv)

## Earlier PDF timing

A saved comparison explicitly identifies Gemini versions and records successful
API behavior. Date and extraction-quality measurements are unavailable. Timing
indices use Gemini 2.5 Pro as reference; no dated quality trend is inferred.
[PDF performance indices](data/pdf_legacy_timing.csv)

Only percentages, scores and normalized indices are released. Raw records, private
identities, outcome tallies and denominator information remain outside this folder.
