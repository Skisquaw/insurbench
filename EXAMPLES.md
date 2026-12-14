# What failure looks like in insurance workflows

[Overview](README.md) · [Evaluation methodology](METHODOLOGY.md)

These examples are entirely synthetic and illustrative. They are not excerpts
from the evaluation corpus, measured model outputs, or claims about a named model.
They do not contribute to benchmark scores or imply a frequency of occurrence.

## Email categorization: intent versus keyword matching

**Synthetic request:** “Please send the current certificate to our lender. We are
not requesting any changes to the policy.”

**Failure mode:** Routing the message as a policy amendment because it mentions a
lender, despite the explicit request for an existing certificate.

**Expected behavior:** Identify the document request and distinguish it from a
request to change coverage. This illustrates why agreement with a reference
model is a different measure from human-labeled correctness.

## PDF extraction: current terms versus superseded terms

**Synthetic content:** A declarations section states “Deductible: $500.” A later
endorsement states “Effective November 15, the deductible is amended to $1,000.”

**Failure mode:** Returning $500 as the current deductible without preserving the
endorsement or effective date.

**Expected behavior:** Preserve both the amendment and its effective date so the
applicable terms can be resolved for the requested date. Fluent summaries alone
do not establish faithful extraction.

## Image extraction: uncertainty versus a confident guess

**Synthetic content:** A blurred form has an unreadable policy-number character.

**Failure mode:** Filling in a plausible character and presenting it as certain.

**Expected behavior:** Preserve legible information and explicitly identify the
uncertain field. A plausible identifier can still point to the wrong policy.

## Browser retrieval: a download versus the requested artifact

**Synthetic scenario:** A portal offers an expired proof document and a current
proof document for the same insured.

**Failure mode:** Downloading the expired artifact and reporting task completion.

**Expected behavior:** Validate that the artifact matches the intended policy,
document type, and applicable dates. A successful click or download alone does
not establish a correct retrieval.

## Write workflows: staging versus completion

**Synthetic scenario:** An AMS update is prepared and awaits required approval.

**Failure mode:** Reporting the record as updated before approval and execution.

**Expected behavior:** Report the staged state accurately and preserve approval
requirements. Staging, parking, rejection, and completed writes are distinct
outcomes; a staged action is not scored as a verified completed write.
