# Requirements: Reliable Citation Verification

Source: proposal v2, approved by our advisor Jin Er (Nov 2026). Issues reference these IDs in the
"Related requirement" field. Change this file only by PR, with both of us approving. If a scope
change is significant, agree it with Jin first.

## Goal

Make one workflow, a citation verifier, reliable end to end, replacing the simulated citation
analysis. Reliability is **demonstrated by measurement** (before/after, with and without injected
faults), not claimed. Silent failures (a run that looks green but gives a wrong or incomplete
answer) are the central concern.

## Functional requirements

| ID | Requirement |
|---|---|
| REQ-F-01 | Fixed-order Temporal workflow, one activity per reference, so that faulty and clean runs are directly comparable. No LLM-chosen control flow. |
| REQ-F-02 | Extract the reference list and the citing sentences from a paper. |
| REQ-F-03 | Existence check of each reference against arXiv, OpenAlex, Crossref and DBLP. |
| REQ-F-04 | Existence verdict ∈ `verified`, `metadata_mismatch`, `not_found`, `could_not_verify`. `could_not_verify` (sources failed or unreachable) is never reported as `not_found`. |
| REQ-F-05 | `verified` requires a **deterministic match**: equal DOI or arXiv ID; otherwise title, authors and year within fixed, documented thresholds. The LLM's judgement alone never yields `verified`. |
| REQ-F-06 | Record every case where the deterministic check overrules the model. |
| REQ-F-07 | Claim support for each verified reference: does the cited paper support the citing sentence? Verdict ∈ `supported`, `not_supported`, `cannot_tell` (e.g. only the abstract was available). |
| REQ-F-08 | Report both verdicts per reference with the retrieved source record and the passage behind each verdict. No verdict without evidence. |
| REQ-F-09 | Batch mode: papers run in parallel as child workflows, sharing a cache and per-source rate limits. |
| REQ-F-10 | Fair scheduling across sources: one slow or rate-limited source must not block the others. |
| REQ-F-11 | Failed or partial lookups are never cached as valid results. |

## Constraints

| ID | Constraint |
|---|---|
| REQ-C-01 | Paywalled full texts (test set only) are downloaded **by hand** through RWTH network/VPN. The system never downloads paywalled papers automatically or in bulk. |
| REQ-C-02 | Paywalled papers stay outside the repository and are never shared. If RWTH lacks access, swap the paper. |
| REQ-C-03 | Live runs use open-access papers only. |
| REQ-C-04 | Python via `uv`. Every PR is approved by the other team member before merging. |

## Failure scenarios

Referenced as `S1`–`S9` in issues, commits, tests and the failure log.

| ID | Scenario | Silent? | Owner |
|---|---|---|---|
| S1 | Worker crash mid-run | | Elif |
| S2 | API errors, timeouts, rate limits | | Elif |
| S3 | Partial or empty results from a source | yes | Dellwyn |
| S4 | Malformed LLM output | yes | Dellwyn |
| S5 | Model wrongly reports a match or claim support (**central**) | yes | Dellwyn |
| S6 | Placeholder or corrupted data (e.g. the arXiv fallback's fake PDF) | yes | Elif |
| S7 | All sources unavailable | yes | Elif |
| S8 | Overload in parallel runs (rate limits exhausted, one slow source blocking others) | yes | Elif |
| S9 | A failed or partial lookup cached and reused for later papers | yes | Elif |

Every scenario must be **injectable on purpose** and measured on the current code (baseline) and
on our version.

## Measurement

| ID | Requirement |
|---|---|
| REQ-M-01 | Test set of 30–50 papers with labelled references: real citation errors from published papers; references we break on purpose (non-existent papers, wrong authors or years); correct but hard-to-match references (preprint vs. published, title or author-name variants). |
| REQ-M-02 | A subset of citing sentences labelled for claim support. |
| REQ-M-03 | Record and replay: API responses recorded once and replayed, so faulty and clean runs share one baseline. Load tests run live and on the replay with simulated rate limits. |
| REQ-M-04 | Correctness metrics: precision and recall for erroneous references and for claim support; false-flag rate on correct references; deterministic-check overrule rate. |
| REQ-M-05 | Reliability metrics: share of runs that finish; agreement with the clean run; references processed twice. |
| REQ-M-06 | Load metrics: throughput (papers/hour), cost per paper (API calls, LLM tokens), cache hit rate. |
| REQ-M-07 | All metrics reported with and without injected faults. |
| REQ-M-08 | Every failure logged in [failure-log.md](failure-log.md) with symptom, root cause, fix and measurement. |

## Milestones

1. **Baseline**: run the *current* code with injected faults, before any fix. This is the "before"
   number in the final presentation.
2. Verifier (existence) with the deterministic match check, plus record and replay.
3. Claim support, then the full test set.
4. Batch mode, load, and fault runs.
5. Final measurement and presentation.

## Ownership

- **Elif**: retrieval, fault handling and load. Sources, retries, fallbacks, crash resume, record
  and replay, parallel runs, shared cache, rate limiting, fair scheduling, throughput and cost
  (S1, S2, S6–S9).
- **Dellwyn**: extraction, matching, claim support and evaluation. Verdict logic, the deterministic
  match check, test set design and metrics (S3–S5).
- **Shared**: test-set labelling, baseline run, integration, failure log, presentations, mutual
  review of PRs and results.
