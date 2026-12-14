# Carrier portals and AMS systems

[Overview](README.md) · [Machine-readable coverage](data/carrier_ams_coverage.csv)

These names come from the workflow registry and historical
evaluation records. Route variants are labeled explicitly and must not be interpreted as
distinct insurance groups. This is integration/evidence coverage, not a claim
that every named system completed a scored benchmark or is currently reachable.
Corpus sizes, agency identities, customer/policy targets and credentials remain
private.

**Registry workflows** identifies configured task routes. **Enabled workflows**
means a route is enabled on a configured lane; agency-specific eligibility still
applies. **Probe-only workflows** are configured without an enabled route in the
workflow registry. **Observed workflows** means an explicit model-tagged runtime
trace is recorded; it does not establish success. **Read-validation evidence**
requires the domain-specific getPolicy/getPOI validation events. Evidence is
historical, not a live availability check. Completed-write accuracy is not inferred.

Workflow labels: getPolicy = policy lookup, getPOI = proof retrieval, getCOI =
certificate issuance, amendment = carrier policy changes, amsUpdate = AMS record
updates, addPolicy = AMS policy creation.

## AMS systems

| System / portal | Registry workflows | Enabled workflows | Probe-only workflows | Observed workflows | Read-validation evidence |
|---|---|---|---|---|---|
| Applied Epic | amsUpdate; getCOI; getPOI; getPolicy | amsUpdate; getCOI; getPOI; getPolicy | — | amsUpdate; getPOI; getPolicy | getPolicy |
| EZLynx | addPolicy; amsUpdate; getCOI | addPolicy; amsUpdate | getCOI | — | — |
| NowCerts | getCOI | getCOI | — | — | — |

## Carrier portals

| System / portal | Registry workflows | Enabled workflows | Probe-only workflows | Observed workflows | Read-validation evidence |
|---|---|---|---|---|---|
| Allied Trust | getPolicy | getPolicy | — | — | — |
| Allstate | getPolicy | getPolicy | — | — | — |
| American Modern | getPolicy | getPolicy | — | — | — |
| AmTrust | getCOI; getPolicy | getCOI; getPolicy | — | — | — |
| Assurant Flood | getPolicy | getPolicy | — | — | — |
| Bamboo | amendment; getPolicy | amendment; getPolicy | — | getPolicy | — |
| BHHC | getPolicy | getPolicy | — | — | — |
| Bristol West | getPolicy | getPolicy | — | — | — |
| California FAIR Plan | getPolicy | getPolicy | — | getPolicy | getPolicy |
| Chubb | getPolicy | getPolicy | — | — | — |
| Chubb — Corepath route | getPolicy | getPolicy | — | — | — |
| Commonwealth | getPolicy | getPolicy | — | getPolicy | — |
| Consumers County Mutual | getPolicy | getPolicy | — | — | — |
| Cowbell | getPolicy | getPolicy | — | — | — |
| Farmers / Foremost route | getPolicy | getPolicy | — | — | — |
| First Community Flood | getPolicy | getPolicy | — | — | — |
| Foremost | amendment; getPolicy | amendment; getPolicy | — | — | — |
| GEICO | getPOI; getPolicy | getPOI; getPolicy | — | — | — |
| GUARD | getPolicy | getPolicy | — | — | — |
| Hanover | getCOI; getPolicy | — | getCOI; getPolicy | getPolicy | — |
| Homeowners of America | getPolicy | getPolicy | — | — | — |
| Kemper Auto | getPolicy | getPolicy | — | — | — |
| Liberty Mutual — Commercial Lines | getPolicy | getPolicy | — | — | — |
| Mercury | amendment; getPOI; getPolicy | amendment; getPOI; getPolicy | — | amendment; getPOI; getPolicy | getPOI; getPolicy |
| National General | getPolicy | getPolicy | — | getPolicy | — |
| National General — Corepath route | getPolicy | getPolicy | — | — | — |
| Nationwide | getPolicy | getPolicy | — | getPolicy | — |
| Patriot | getCOI | — | getCOI | — | — |
| Pekin | getPolicy | getPolicy | — | — | — |
| Progressive | amendment; getCOI; getPOI; getPolicy | amendment; getCOI; getPOI; getPolicy | — | — | — |
| Progressive ASI | getPolicy | getPolicy | — | — | — |
| Progressive — Commercial Express route | amendment; getCOI; getPOI | amendment; getPOI | getCOI | getPOI | getPOI |
| Safeco | getPolicy | getPolicy | — | — | — |
| Safepoint | getPolicy | getPolicy | — | — | — |
| Southern County Mutual | getPolicy | getPolicy | — | — | — |
| Spinnaker | getPolicy | getPolicy | — | — | — |
| State Auto | getPolicy | getPolicy | — | — | — |
| Steadily | getPolicy | getPolicy | — | — | — |
| Stillwater | getPolicy | getPolicy | — | — | — |
| TFPA | getPolicy | getPolicy | — | — | — |
| The Hartford | getCOI; getPolicy | getCOI; getPolicy | — | getPolicy | — |
| Travelers | amendment; getCOI; getPOI; getPolicy | getPOI; getPolicy | amendment; getCOI | getPOI | getPOI |
| Travelers — Personal Lines route | getPolicy | getPolicy | — | — | — |
| Trexis | getPolicy | getPolicy | — | — | — |
| TWIA | getPolicy | getPolicy | — | — | — |
| USLI | getPolicy | getPolicy | — | — | — |
| Wright Flood | getPolicy | getPolicy | — | getPolicy | — |
