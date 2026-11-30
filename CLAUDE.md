# DIAOS: Durable Industrial Agent Orchestration System

RWTH lab "Building LLM Applications" (SS26), advisor Jin Er. Team: Elif and Dellwyn.

## Tooling
- Python: always use **uv** (`uv run ...`, `uv add ...`), from `temporal-worker/`.
  Tests: `uv run pytest tests/unit -v`.
- Client (`temporal-client/`, Next.js): bun, biome/ultracite lint.
- Local stack: `docker-compose up -d` (Temporal UI on :8080, client on :3000).

## Codebase today
The inherited general research agent. A Next.js chat starts `ResearchWorkflow` on the task queue
`research-agent-queue` and polls its status. The Python worker runs an **LLM-driven loop**: plan,
then LLM picks a tool, then `dynamic_tool_activity`, repeated, then a summary. Tools (arXiv, PDF,
citations, similarity) live in `temporal-worker/src/tools/`.

Its reliability is poor by design of the current code: activities swallow exceptions (so retries
never fire), LLM failures end runs as "successful", citation analysis is simulated, and the arXiv
fallback writes a fake PDF.

**Read [docs/architecture.md](docs/architecture.md) before changing workflows, activities, the
worker or the client–worker interface**, and update it in the same PR.

## Project direction
We are making **one** workflow reliable end to end: a **citation verifier** (not built yet) that
checks each reference's existence against arXiv, OpenAlex, Crossref and DBLP, checks claim support,
and reports evidence-backed verdicts. Reliability must be *measured* before and after, with and
without injected faults. Silent failures are the main enemy. Failure scenarios are referenced as
`S1`–`S9`.

**Read [docs/requirements.md](docs/requirements.md) before implementing, testing or evaluating
anything in the verifier.** Cite requirement IDs (`REQ-F-05`, `S3`, ...) in issues and PRs.
Log failures in [docs/failure-log.md](docs/failure-log.md).

## Hard rules
- **Baseline first**: don't fix the known problems before the baseline run with injected faults
  on the current code has been measured. That number is the "before".
- A reference is `verified` only on a **deterministic match** (DOI or arXiv ID, otherwise
  title, authors and year within fixed thresholds), never on the LLM's word alone. Record overrules.
- `could_not_verify` (sources failed) must never collapse into `not_found`.
- Every verdict carries its source record or passage. No verdict without evidence.
- Don't catch-and-swallow exceptions in activities. Let Temporal see failures so retries work,
  and mark non-retryable errors explicitly.
- **Paywalled papers**: downloaded by hand only (RWTH VPN). Never write code that downloads them
  automatically or in bulk. Keep them outside the repo and never share them. Live runs use open
  access only.
- Every PR is approved by the other team member. Don't push to `main` directly. Issues use
  `.github/ISSUE_TEMPLATE/task.yml`.
- If a change alters the architecture or requirements, update the matching doc in `docs/` in the
  same PR.
