# Architecture

This describes the code as it is **today**: the general research agent we inherited. The
citation verifier we are building is described in [requirements.md](requirements.md). Add its
design to this file (section "Citation verifier") as it gets built.

Keep this file about structure and responsibilities. Avoid line numbers, which go stale.
Update it in the same PR as any change to workflows, activities, the worker or the client–worker
interface.

## Services (`docker-compose.yml`)

| Service | Port | Role |
|---|---|---|
| `postgresql` | 5432 | Temporal persistence (user/pass `temporal`) |
| `temporal` | 7233 | Temporal server (`auto-setup` image) |
| `temporal-ui` | 8080 | Web UI: inspect workflow histories, retries, failures |
| `temporal-worker` | – | Python worker, runs `uv run worker`, mounts `src/` read-only |
| `redis` | 6379 | Started but not used by the worker yet |
| client | 3000 | Next.js app (`temporal-client/`), run separately with bun |

Task queue: `research-agent-queue` (env `TEMPORAL_TASK_QUEUE`, hard-coded in the client).

## Request flow

```
Next.js chat  ──workflow.start(ResearchWorkflow)──▶  Temporal server  ◀──polls──  Python worker
 app/(chat)/api/chat/route.ts                                                    src/worker.py
       │
       └─ UI polls  app/(chat)/api/research/status/[workflowId]
                    app/(chat)/api/research/poll/[workflowId]
                    (describe() + result() on the workflow handle)
                    hooks/use-research-polling.ts, components/research-activity-monitor.tsx
```

## Worker (`temporal-worker/src/`)

- `worker.py`: connects to Temporal and registers `ResearchWorkflow` plus six activities.
  Anything new must be registered here.
- `workflows/research_workflow.py`, `ResearchWorkflow` is an LLM-driven loop:
  1. `llm_plan_research`: the LLM makes a research plan.
  2. Up to 10 iterations of: `get_available_tools`, then `llm_analyze` (the LLM picks the next
     tool or `complete`), then `validate_tool_usage`, then `dynamic_tool_activity`. Results are
     folded into `research_context` by `_update_context_with_results`.
  3. `llm_analyze(..., "summarize")` produces the final summary.
  - Query `get_current_status`, signal `update_research_focus`.
  - The order of steps is chosen by the LLM at runtime. This is why the verifier will be a
    separate fixed-order workflow: runs must be comparable.
- `activities/`
  - `llm_activities.py`: OpenAI (`gpt-4.1-mini`) calls in JSON mode.
  - `dynamic_tool_activity.py`: maps a tool name to a handler through an `if/elif` chain with lazy
    imports (to stay out of the workflow sandbox), then runs it.
  - `tool_registry_activities.py`: tool descriptions and validation for the LLM.
- `tools/`: plain async functions taking `args: dict`.
  - `arxiv_client_mcp.py`: arXiv search, download, read and metadata, through an arXiv MCP server
    with a fallback to the `arxiv` package.
  - `citation_analyzer.py`: `extract_citations`, `analyze_citation_network`.
  - `pdf_processor.py`: pdfplumber text and section extraction.
  - `semantic_search.py`: TF-IDF and Jaccard similarity against a built-in sample corpus.
  - `registry.py`: an older registry duplicating `tool_registry_activities.py`.
- `config/arxiv_config.py`: arXiv/MCP settings.

Adding a tool currently means touching three places: the handler chain in
`dynamic_tool_activity.py`, the descriptions in `tool_registry_activities.py`, and `registry.py`.

## Known reliability problems (the "before" state; measure these first, then fix)

| Problem | Where | Effect | Scenario |
|---|---|---|---|
| Every activity and tool catches `Exception` and returns `{"success": False, ...}` | activities, tools | Temporal never sees a failure, so `RetryPolicy` never fires | 2 |
| `llm_analyze` returns `{"action": "complete"}` on any error | `llm_activities.py` | An LLM or API failure ends the loop early, and the run reports `success: True` | 4 |
| `llm_plan_research` returns a fallback plan on error | `llm_activities.py` | Silent degradation | 4 |
| `ResearchWorkflow.run` wraps everything in `try/except` and returns `success: False` | `research_workflow.py` | Temporal marks the workflow COMPLETED, not FAILED | 1, 2 |
| Citation network is simulated (`_simulate_cited_papers`, `_simulate_citing_papers`) | `citation_analyzer.py` | Output is fabricated | 5 |
| arXiv download fallback writes `"fake pdf content for testing"` and fake metadata | `arxiv_client_mcp.py` | Corrupted data flows downstream | 6 |
| Similarity search compares against a built-in sample corpus | `semantic_search.py` | Results are not real papers | 6 |
| Most activities don't set heartbeats, idempotency keys or a non-retryable error split | activities | Crash resume and duplicate detection are untested | 1 |

## Tests

```bash
cd temporal-worker
uv run pytest tests/unit -v          # unit tests for tools
./scripts/test.sh                    # unit, integration and coverage modes
```

There are no workflow-level tests (Temporal test environment) or fault-injection tests yet.

## Citation verifier

_Not built yet. Document the workflow, activities, verdict data model, cache, rate limiter and
record-and-replay layer here as they land._
