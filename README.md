# Insurbench: AI for Insurance Operations

A benchmark suite for evaluating AI models on insurance document understanding
and browser automation across carrier portals and agency management systems.

[Leaderboard](#overall-rankings-insurbench-composite-quality-v1) ·
[Tasks](#benchmark-tasks) · [Coverage](COVERAGE.md) ·
[Methodology](METHODOLOGY.md) · [Scoring](SCORING.md) ·
[Evaluation history](LEGACY_HISTORY.md) · [Release notes](RELEASES.md) ·
[Illustrative failure modes](EXAMPLES.md)

Insurbench measures how well models categorize insurance emails, extract
information from PDFs and images, and complete insurance workflows. Quality,
cost, and latency are reported separately so readers can compare task performance
and operational tradeoffs.

Building on insurance automation developed since **March 2025**, with dedicated
model benchmarking since **July 2026**. The work was consolidated under
**Insurbench in October 2026**. [Project history](LEGACY_HISTORY.md#project-origins).

**Results version:** ICQ-v1 · **Quality evaluation:** October 2026 ·
**Results catalog updated:** December 2026

This public release contains aggregate results, track documentation, and
machine-readable data. The evaluation corpus and executable harness remain
private. Corpus sizes and evaluation volumes are withheld.

## Explore the results

[Open the interactive leaderboard](index.html) to filter by task, search models,
and sort available quality, cost, or latency measures. Filter selections are
stored in the link for sharing. GitHub's file view displays HTML source; download
this folder and open `index.html`, or use a static host, to use the interactive view.

## Overall rankings: Insurbench Composite Quality v1

![Composite quality](charts/composite.svg)

ICQ-v1 equally weights email categorization, image extraction, PDF extraction,
and browser completion. Only models with eligible results across all components
receive an overall rank. Cost and latency do not contribute to the quality score.
[Metric definitions and eligibility](SCORING.md).

| Rank | Model | ICQ-v1 / 100 | Coverage |
|---|---|---|---|
| 1 | opus-5.5 | 90.31 | complete |
| 2 | gpt-6-sol | 89.72 | complete |
| 3 | gpt-6.1-sol | 83.40 | complete |
| 4 | gemini-3.8-flash | 78.75 | complete |
| 5 | gpt-6-luna | 77.36 | complete |

[Component scores (CSV)](data/composite_v1.csv) ·
[Composite results (JSON)](data/composite_v1.json)

Scores describe the published evaluation; rank differences do not establish
statistical significance. See [interpretation and limitations](METHODOLOGY.md).

## Benchmark tasks

| Track | Evaluated capability | Published results |
| --- | --- | --- |
| [Email categorization](tracks/categorization.md) | Classify insurance correspondence | Consensus agreement and efficiency |
| [Document images](tracks/images.md) | Extract information from insurance images | Comparative extraction quality and efficiency |
| [PDF extraction](tracks/pdf.md) | Extract information from PDF documents | Comparative extraction quality and efficiency |
| [Policy lookup](tracks/getpolicy.md) | Retrieve policy information through carrier portals | Workflow completion and efficiency |
| [Proof retrieval](tracks/getpoi.md) | Retrieve proof of insurance through carrier portals | Workflow completion and efficiency |
| [Certificate issuance](tracks/getcoi.md) | Complete certificate workflows | Historical operational comparison |
| [Amendments](tracks/amendments.md) | Stage policy changes | Evaluation protocol; quality results pending |
| [AMS updates](tracks/ams-updates.md) | Update agency management records | Evaluation protocol; quality results pending |
| [AMS policy creation](tracks/addpolicy.md) | Create agency management policy records | Evaluation protocol; quality results pending |

## Carrier and AMS breadth

**AMS systems:** Applied Epic, EZLynx, NowCerts.

**Carrier portals and named route variants:** Allied Trust, Allstate, American Modern, AmTrust, Assurant Flood, Bamboo, BHHC, Bristol West, California FAIR Plan, Chubb, Chubb — Corepath route, Commonwealth, Consumers County Mutual, Cowbell, Farmers / Foremost route, First Community Flood, Foremost, GEICO, GUARD, Hanover, Homeowners of America, Kemper Auto, Liberty Mutual — Commercial Lines, Mercury, National General, National General — Corepath route, Nationwide, Patriot, Pekin, Progressive, Progressive ASI, Progressive — Commercial Express route, Safeco, Safepoint, Southern County Mutual, Spinnaker, State Auto, Steadily, Stillwater, TFPA, The Hartford, Travelers, Travelers — Personal Lines route, Trexis, TWIA, USLI, Wright Flood.

[Coverage matrix by workflow](COVERAGE.md) distinguishes configured routes,
enabled/probe-only workflows, recorded workflow observations, and read-validation
evidence. Named coverage is not a claim that every portal completed a scored
benchmark. Route variants are not distinct insurer groups. Corpus sizes remain
withheld.

## Efficiency over time

![Normalized efficiency](charts/efficiency-history.svg)

Cost is indexed to a reference model within each matched-input experiment;
lower is cheaper. Track pages also report latency. Experiments with different
corpora, judges, or configurations are shown separately. The release has a
quality snapshot, rather than a comparable longitudinal composite series.

## Model results

The table includes models with partial track coverage. A missing score means
that a comparable quality result is unavailable; it is excluded from the overall
ranking. Model configurations and operational pilots are documented separately.

| Model/configuration | Email score | Image score | PDF score | Browser score | Coverage |
|---|---|---|---|---|---|
| fable-5 | — | — | — | — | partial |
| fable-5-low | — | — | — | — | partial |
| fable-5.1-low | 92.00 | — | 76.47 | — | partial |
| gemini-2.5-pro | 76.00 | 39.00 | — | — | partial |
| gemini-3.1-flash-lite-preview | — | — | — | — | partial |
| gemini-3.1-pro-preview | — | — | — | — | partial |
| gemini-3.6-flash | 100.00 | — | — | — | partial |
| gemini-3.7-flash | 92.00 | — | — | — | partial |
| gemini-3.8-flash | 75.00 | 60.00 | 80.00 | 100.00 | complete |
| gemini-4-carbon | — | — | — | — | partial |
| gemini-4-hydrogen | — | — | — | — | partial |
| gemini-4-neon | — | — | — | — | partial |
| glm-5.3-flash | 76.00 | — | — | — | partial |
| gpt-5.5 | — | — | — | — | partial |
| gpt-5.6-luna | 76.00 | 55.00 | — | — | partial |
| gpt-5.6-sol | 88.00 | 81.00 | — | — | partial |
| gpt-5.6-terra | 80.00 | 31.00 | — | 93.33 | partial |
| gpt-6-astra | — | — | — | 75.00 | partial |
| gpt-6-luna | 84.00 | 81.00 | 44.44 | 100.00 | complete |
| gpt-6-sol | 83.00 | 87.00 | 88.89 | 100.00 | complete |
| gpt-6.1-sol | 84.00 | 89.00 | 77.27 | 83.33 | complete |
| gpt-6.1-terra | — | — | — | — | partial |
| gpt-6.2-astra | — | — | — | — | partial |
| gpt-6.2-sol | — | — | — | — | partial |
| gpt-oss-120b | 84.00 | — | — | — | partial |
| kimi-k2.6 | — | — | — | — | partial |
| kimi-k3 | 80.00 | — | — | — | partial |
| llamaparse | — | — | — | — | partial |
| opus-4.8 | — | — | — | — | partial |
| opus-5 | 80.00 | 78.00 | — | — | partial |
| opus-5.5 | 88.00 | 85.00 | 88.24 | 100.00 | complete |
| qwen3.6-27b | — | — | — | — | partial |
| qwen3.8-27b | 76.00 | 11.00 | — | — | partial |
| sonnet-5 | 80.00 | 47.00 | — | — | partial |
| sonnet-5.5 | 92.00 | 73.00 | 68.42 | — | partial |

Reference models are not assigned self-comparison quality scores.
The December PDF pilot measured operational behavior without quality scoring.

## Evaluation history

![Historical normalized outcomes](charts/legacy-browser-traces.svg)

Historical evaluations include model-tagged browser runs, a certificate-flow comparison,
PDF timing observations, and categorization output shares. GPT-4o and GPT-4 Turbo
appear in the categorization configuration history; scored comparisons are
unavailable for these versions. [Historical results and configurations](LEGACY_HISTORY.md).

## Detailed data by track

- [Email categorization](tracks/categorization.md)
- [Document images](tracks/images.md)
- [PDF extraction](tracks/pdf.md)
- [Browser policy lookup](tracks/getpolicy.md)
- [Browser proof retrieval](tracks/getpoi.md)
- [Certificate issuance](tracks/getcoi.md)
- [Amendments](tracks/amendments.md)
- [AMS updates](tracks/ams-updates.md)
- [AMS policy creation](tracks/addpolicy.md)

## Data and reproducibility

Track pages link to the published CSV and JSON results. The scoring specification
and component scores allow readers to recalculate ICQ-v1 to displayed precision.
Rerunning the evaluations requires authorized access to the private corpus and
harness. Customer content, per-call outputs, credentials, and corpus sizes are
excluded from this release.

[Evaluation protocol and limitations](METHODOLOGY.md) ·
[Result sources and evaluation windows](data/sources.json)

## Acknowledgments

We thank the teams at **OpenAI, Anthropic, and Google DeepMind** for their input
on improving Insurbench. Their feedback helps us refine the benchmark and its
evaluation methodology. This acknowledgment does not imply endorsement or
independent validation of the published results.

## Public data and citation

Insurance records contain personal information and carrier-proprietary content.
We publish aggregate results while keeping the corpus and its size private.
[Why there is no public starter corpus](DATA_ACCESS.md).

When referencing results, identify Insurbench, the scoring version **ICQ-v1**,
the **October 2026 quality evaluation**, and the specific track or result file.
[Citation metadata](CITATION.cff) · [Release and correction policy](RELEASES.md).
