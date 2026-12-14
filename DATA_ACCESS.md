# Data access and privacy

[Overview](README.md) · [Methodology](METHODOLOGY.md)

## Why there is no public starter corpus

Insurbench evaluates insurance workflows using records that can contain personal
information and carrier-proprietary documents. Names and policy identifiers are
only part of the exposure: addresses, signatures, financial details, embedded
metadata, screenshots, and document combinations can identify customers or reveal
restricted business information. Carrier forms and portal content may also carry
usage and redistribution restrictions.

Producing a public starter benchmark would require document-level privacy review,
rights clearance, and validation that redaction preserves the task being scored.
Removing identifiers alone is insufficient. We therefore do not publish the
production corpus, a lightly redacted subset, or a runnable starter dataset.
Corpus sizes and evaluation volumes also remain private.

## What is public

The release includes aggregate percentages and scores, normalized efficiency
indices, metric definitions, model configurations where documented, result sources,
and named carrier/AMS integration coverage. These support inspecting the reported
results and recalculating the composite to displayed precision. Independent
reruns require authorized access to the private corpus and harness.

[Illustrative failure modes](EXAMPLES.md) use newly written synthetic content.
They explain task requirements; they are not a starter benchmark, customer
records, or evidence of any named model's performance.
