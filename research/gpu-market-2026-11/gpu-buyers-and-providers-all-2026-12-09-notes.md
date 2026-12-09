# All GPU buyers and providers, main list + near misses (9 Dec 2026)

One file combining `new-gpu-buyers-and-providers-2026-12-09.csv` (main list) and `gpu-near-misses-2026-12-09.csv` (near misses). Emails are removed from this repo copy; the full CSV was sent to the user.

## Layout
- `tier`: `main list (qualified)` or `near miss`. Main list first (buyers, then providers, by rank), then near misses (buyers, then providers; companies with an email first, then by fit score).
- `why_near_miss` explains what kept a near miss off the main list.
- `email_check` says how the address was verified, with `FLAG:` notes to read before outreach. `qa_check` gives the second-review result.
- One row per contact; companies without a decision-maker email keep one row with `company_mailboxes` where available.

## Counts
| tier | companies | with decision-maker email | emails |
|---|---|---|---|
| main list | 45 (19 buyers, 26 providers) | 45 | 71 |
| near miss | 168 (40 buyers, 128 providers) | 58 | 69 |
| total | 213 | 103 | 140 |

Rows without email: 23 named main-list contacts (their companies already have another verified contact) and 110 near-miss companies.

## Missing-email hunt for this file (9 Dec)
- Named main-list contacts (24 people, 2 agents): 1 found, Engram's co-founder and CTO (personal-domain address in his own PyPI package, 2021; flagged). Not found for the other 23 after crawling company sites, press releases, EDGAR, FDA records, ORCID, papers, git/PyPI metadata and personal sites.
- Near misses, sixth pass (111 companies, 6 agents): new source types (EU "Have your say" feedback, ARCEP and other regulator consultations, UK Parliament evidence, trade-fair and pavilion catalogues, export-agency and association directories, development-bank and procurement documents, partner MoUs). 1 found: CVTI SR's Director General, from a 2026 contract in Slovakia's Central Register of Contracts (checked by hand, including OCR of the scanned page).
- Rejected: Xeal's VP of Implementation (not a decision maker; also a 2024 source); addresses not tied to a named person (Sunrise form recipients, Telconet issuer address, Uztelecom financing manager, Micrologic public-affairs and communications contacts).
- Blocked sites were recorded and not worked around (e.g. regulations.gov rate limit, Ofcom, JETRO, committees.parliament.uk, newsfilecorp, imagen.ai robots.txt).
