---
layout: post
title: "Solving a Complex Multi-File Build 100% Locally: Orchestration and Adaptive Thinking in MACA"
date: 2026-12-06
mermaid: true
tags: [ai, local-models, coding-assistant, multi-agent, context-engineering, llm]
image: /assets/images/posts/maca-local-orchestration-social.png
excerpt: "How MACA's orchestrator coordinated specialized planning, coding, verification, QA, and review roles with adaptive per-call thinking levels to solve a COMPLEX multi-file Python build entirely on a local 12B Gemma 4 model — 22/22 tests passing, zero cloud calls."
---

In my [previous post on MACA]({% post_url 2026-11-22-maca-hybrid-ai-coding %}), I introduced a hybrid routing model: keep simple coding tasks on a local Ollama model for free, and escalate harder work to cloud models like Gemini and Claude.

That split works well day to day, but it raised a bigger question: **what happens when you take a genuinely `COMPLEX` multi-file engineering problem and force the entire thing to run 100% locally?**

To find out, I ran MACA on an 18 GB MacBook with **`--model gemma`** — overriding hybrid escalation so every single stage ran locally on **`gemma4:12b-it-q4_K_M`** (`32K` context, zero cloud calls):

```sh
uv run maca --repo ./job_queue --model gemma \
  "Build a small Python job queue library that persists jobs in SQLite and enforces a token-bucket rate limit before processing jobs, with retry tracking when jobs fail and automated tests covering everything."
```

MACA classified the request as **`COMPLEX`** (and kept three core implementation sub-tasks at **`MEDIUM`**). Yet the local 12B model solved the entire problem end-to-end: 6 production Python modules, 4 test suites, packaging files, **22/22 automated tests passing**, and a full audit trail — committed unmodified in a single commit at **[GSSwain/maca-generated-job-queue-example](https://github.com/GSSwain/maca-generated-job-queue-example)**.

The takeaway isn't that a 12B model suddenly became a frontier cloud model. **It's that the orchestrator around the model did the heavy lifting.**

---

## The big picture: one orchestrator in charge, distinct agent roles

When a local model tries to build a multi-file system in one shot, it fails in predictable ways: it loses track of cross-file interfaces, stalls for minutes overthinking simple scaffolding, or produces clean-looking code that crashes the moment you run a test.

MACA avoids that by putting a single deterministic **Orchestrator** in charge of the entire run while splitting the work across clearly separated roles — **Classifier & Clarifier** (intake), **Planner & SpecWriter** (architecture and interface contracts), **Researcher** (live official docs), **SpecCoder** (DAG implementation), **CodeCompletionVerifier** (manifest and AST completeness), **QAEngineer** (test authoring, sandbox execution, failure diagnosis, and repair), and **Reviewer** (final source + test audit):

- **The Orchestrator owns state, routing, staging, checkpoints, and quality gates.** Coding and verification agents never call each other directly (enforced by AST tests). They only hand structured artifacts back to the Orchestrator — `plan.md`, `spec.md`, staged code, test reports, and review verdicts. The sole exception is the `Researcher`, which any stage can consult point-to-point for live official docs.
- **Work is sliced into small, interface-backed tasks.** Before any code is written, the Orchestrator gets a locked interface specification (`## Public Interfaces & Integration Contracts`), a dependency DAG of single-file sub-tasks, and an `## Automated Testing Specification`, then pauses for human approval.
- **Thinking depth is tuned per call, not globally.** The Orchestrator dials Ollama's `think` parameter up (`medium` or `high`) for architecture, root-cause failure diagnosis, and review, and turns it `off` for fast classification, single-file module generation, and verification.
- **Compile, test, and review happen in staging before anything touches your repo.** Automated tests before review are a baseline requirement, so MACA verifies staged code in an isolated temp sandbox and promotes changes atomically only after tests and review pass.

### The entire 25-call run at a glance

Here is the exact agent interaction flow from this 100% local `gemma4:12b-it-q4_K_M` run, reconstructed directly from [`.maca/.../task.json`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/task.json) and [`.maca/traces.db`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/traces.db):

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Orch as Orchestrator
    participant PlanSpec as Planner + Spec
    participant Researcher
    participant Coder as SpecCoder (DAG)
    participant Verifier
    participant QA as QAEngineer + Sandbox
    participant Reviewer

    User->>Orch: Prompt (--model gemma -> gemma4:12b-it-q4_K_M, 32K ctx)
    Orch->>Orch: Classify (COMPLEX) + Clarify (2x think=off, 3.1s)

    Orch->>PlanSpec: Plan architecture (medium, 88.9s)
    PlanSpec->>Researcher: Check Python / SQLite docs (think=off, 27.8s)
    Researcher-->>PlanSpec: Version notes
    PlanSpec-->>Orch: plan.md + spec.md with T1-T7 DAG (medium, 111.0s)

    Orch->>QA: Prepare Automated Testing Spec (think=off, 52.9s)
    QA->>Researcher: Check unittest conventions (think=off, 27.6s)
    QA-->>Orch: Spec updated with test plan
    Orch-->>User: Pause for spec.md approval
    User-->>Orch: Approved

    Orch->>Coder: Execute T1-T7 in DAG order (7x think=off, 413.5s)
    Coder->>Researcher: Cutoff doc check (think=off, 32.4s)
    Coder-->>Orch: 10 staged source & packaging files

    Orch->>Verifier: Check manifest + AST summaries (think=off, 25.1s)
    Verifier-->>Orch: Attempt 1 PASS

    Orch->>QA: Author 4 test modules (4x think=off, 253.3s)
    QA->>Researcher: Test pattern check (think=off, 22.9s)
    QA->>QA: Sandbox #1 -> py_compile + unittest (21/22 pass, 1.2s)
    Orch->>QA: Diagnose failure (high, 149.8s) -> target=QA
    Orch->>QA: Fix tests in-place, source untouched (med->off, 459.3s)
    QA-->>Orch: Sandbox #2 -> 22/22 PASS (1.2s)

    Orch->>Reviewer: Audit all 14 source + test files (med->off, 545.8s)
    Reviewer->>Researcher: Review doc check (think=off, 23.4s)
    Reviewer-->>Orch: APPROVED
    Orch-->>User: Atomic promote 14 files from staging
```

Every single arrow above ran locally on the same 12B model. What changed from step to step was the **agent's scope, context, and thinking budget** — all controlled by the Orchestrator.

---

## How the agents worked together across thinking levels

### Stage 0–1: Fast intake (`think=off`), deliberate design (`think=medium`)

The Orchestrator opened with two ultra-fast calls at **`think=off`**: `ComplexityEvaluator` classified the task as `COMPLEX` in `0.9s`, and `Clarifier` resolved greenfield Python defaults in `2.2s`. Spending reasoning tokens on routing would have been pure waste.

Once the problem needed architecture, the Orchestrator stepped thinking up to **`medium`**:

- **`Planner`** (`88.9s`, `think=medium`) produced [`.maca/.../plan.md`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/plan.md).
- **`SpecWriter`** (`111.0s`, `think=medium`, consulting `Researcher` at `think=off` in `27.8s`) wrote [`.maca/.../spec.md`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/spec.md), locking down public class signatures under `## Public Interfaces & Integration Contracts` and slicing the build into seven single-file sub-tasks:

```markdown
- **T1**: Project Scaffolding [COMPLEXITY: SIMPLE] [DEPENDS: none] [FILES: .python-version, .gitignore, pyproject.toml, README.md]
- **T2**: Exception and Model Definitions [COMPLEXITY: SIMPLE] [DEPENDS: T1] [FILES: src/job_queue/exceptions.py, src/job_queue/models.py]
- **T3**: Token Bucket Limiter [COMPLEXITY: SIMPLE] [DEPENDS: T2] [FILES: src/job_queue/limiter.py]
- **T4**: Database Persistence Layer [COMPLEXITY: MEDIUM] [DEPENDS: T2] [FILES: src/job_queue/manager.py]
- **T5**: Job Manager Core Logic [COMPLEXITY: MEDIUM] [DEPENDS: T3, T4] [FILES: src/job_queue/manager.py]
- **T6**: Worker Engine [COMPLEXITY: MEDIUM] [DEPENDS: T5] [FILES: src/job_queue/worker.py]
- **T7**: Package Initialization [COMPLEXITY: SIMPLE] [DEPENDS: T1] [FILES: src/job_queue/__init__.py]
```

- **`QAEngineer`** (`52.9s`, `think=off`) then appended an `## Automated Testing Specification` before the Orchestrator paused for human approval.

### Stage 2a–2b: Crisp local execution (`think=off`) and AST verification

With clear interfaces and small single-file targets in `spec.md`, the Orchestrator turned thinking back **`off`** and walked `TaskDAG` in topological order (`T1` → `T7`), feeding completed upstream files into downstream prompts.

All seven sub-tasks — including the three `MEDIUM` modules (`T4`–`T6`) — ran locally on `gemma4:12b-it-q4_K_M` in **6m 54s total** (`34.8s` to `90.8s` each). Here is an unmodified excerpt from [`src/job_queue/limiter.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/src/job_queue/limiter.py), with an injectable `clock` for deterministic tests and a lock around token refill and consumption:

```python
class TokenBucket:
    def __init__(self, capacity: float, refill_rate: float, clock: Optional[Callable[[], float]] = None):
        self.capacity = capacity
        self.refill_rate = refill_rate
        self.tokens = capacity
        self._clock = clock if clock else time.time
        self.last_refill_time = self._clock()
        self._lock = threading.Lock()

    def consume(self, amount: float = 1.0) -> bool:
        with self._lock:
            self._refill()
            if self.tokens >= amount:
                self.tokens -= amount
                return True
            return False
```

Next, the Orchestrator handed the 10 staged files to **`CodeCompletionVerifier`** (`25.1s`, `think=off`). Rather than dumping raw files until a local window overflows, the verifier inspects a full file manifest paired with compact AST summaries — and passed Attempt 1 cleanly.

### Stage 2c: Verification and failure diagnosis — `off` to write, `high` to diagnose, `medium → off` to repair

Compiling and running automated tests before code review is a basic requirement, and MACA now handles it automatically inside a temporary sandbox before engaging `Reviewer`. What is interesting here is how the Orchestrator modulated thinking depth across the loop:

- **Per-module test authoring (`4x think=off`, `253.3s` total):** Rather than asking a 12B model to emit an entire multi-file suite in one prompt, the Orchestrator ran `QAEngineer` one module at a time ([`test_models.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/tests/test_models.py), [`test_limiter.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/tests/test_limiter.py), [`test_manager.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/tests/test_manager.py), [`test_worker.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/tests/test_worker.py)). The first sandbox run compiled cleanly and passed **21 of 22 tests** (`1.18s`).
- **Root-cause diagnosis (`think=high`, `149.8s`):** For the one failing test (`test_handle_failure_with_backoff` in `test_manager.py`), the Orchestrator stepped thinking up to **`high`**. `QAEngineer` traced the failure to **`target: QA`** — the production backoff logic was right, and the test was calling `dequeue()` on a job whose `next_run_at` had intentionally moved into the future.
- **Scoped repair (`medium → off`, `459.3s`):** Because diagnosis pointed to `QA`, the Orchestrator kept every passing production file untouched, fixed the test in-place, and re-ran the sandbox (`22/22` passed in `1.17s`, logged in [`.maca/.../test_report.md`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/test_report.md)). (When diagnosis points to `CODER` instead, test files are write-protected and regressions roll back to the best snapshot.)

### Stage 3: Final review (`medium → off`) and atomic promotion

With all 22 tests green, the Orchestrator handed all 14 source and test files to **`Reviewer`** (`medium → off`, `545.8s`, plus `Researcher` at `23.4s`), received `APPROVED`, and promoted the staged files atomically into the workspace.

---

## Under the hood: the guardrails that make local orchestration reliable

### 1. Adaptive per-call thinking, per-level timeouts, and up/down retry exploration

Probing Gemma 4 directly against Ollama's `/api/chat` endpoint showed that `think: false` drops routine calls to ~1 second with zero reasoning overhead, whereas leaving thinking on indiscriminately turns boilerplate into multi-minute stalls. MACA now routes thinking per `(agent, phase, task_complexity)` with matching HTTP timeouts:

| Role / Phase | Default Thinking | Timeout | Why |
| :--- | :---: | :---: | :--- |
| `ComplexityEvaluator`, `Clarifier`, `Researcher`, `CodeCompletionVerifier` | `false` | `180s` (3m) | Fast routing, manifest checks, and structured summaries don't need long reasoning chains. |
| `SpecCoder` (`SIMPLE` / `MEDIUM`), `QAEngineer` (`qa_test_plan`, initial `qa_test_gen`) | `false` | `180s` (3m) | Small, single-file modules with explicit spec interfaces stay fast and accurate without extended thinking. |
| `Planner`, `SpecWriter`, `QAEngineer` (`qa_test_fix`), `Coder` (`qa_fix`), `Reviewer` | `medium` | `600s` (10m) | Architecture, contract design, test/code repair, and holistic review benefit from deeper reasoning. |
| `SpecCoder` (`COMPLEX` / `VERY_COMPLEX`), `QAEngineer` (`qa_diagnose`) | `high` | `1200s` (20m) | Root-cause triage and complex multi-concern logic get the widest reasoning budget. |

*(Timeouts are configurable via `OLLAMA_TIMEOUT_NO_THINK`, `OLLAMA_TIMEOUT_THINK_LOW`, `OLLAMA_TIMEOUT_THINK_MEDIUM`, and `OLLAMA_TIMEOUT_THINK_HIGH`.)*

When a loop retries, the Orchestrator doesn't blindly repeat the same setting — it explores **up one level and down one level** around the baseline (`base → +1 → -1 → +2 → -2`), because sometimes a failure needs deeper reasoning and sometimes a smaller local model gets stuck overthinking and succeeds cleanly one level lower. And if a thinking call hits its HTTP timeout, MACA retries once with `think: false` over direct HTTP instead of aborting or falling back to the 4K-context CLI wrapper — which is exactly how `qa_test_fix` and `Reviewer` recovered cleanly during this run.

### 2. Hybrid DAG routing vs. `--model` override & explicit Gemma 4 `Q4_K_M` RAM tiers

In normal day-to-day use (`--model auto`), MACA routes each sub-task independently by complexity — keeping `SIMPLE` modules local on Gemma 4 and escalating only `MEDIUM`/`COMPLEX` slices to Gemini or Claude:

<p>
  <img src="{{ '/assets/images/posts/maca-subtask-dag-routing.svg' | relative_url }}" alt="Per-subtask local-first DAG routing diagram" class="img-fluid" />
</p>

Passing **`--model gemma`** (or `gemini` / `claude`) overrides that router across every stage — useful for offline work, strict data privacy, $0 spend, or benchmarking how far a local model can go on its own.

To avoid manual GGUF guesswork or memory swapping, MACA maps host RAM directly to verified Gemma 4 `Q4_K_M` tags and scales `OLLAMA_NUM_CTX` (with `OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KV_CACHE_TYPE=q8_0`, and loopback-safe HTTP that skips corporate proxies for `localhost`/`127.0.0.1`/`::1`):

| System RAM | Selected Model Tag | Context (`OLLAMA_NUM_CTX`) |
| :--- | :--- | :---: |
| `< 6 GB` | Refused locally (recommends `>= 8 GB` RAM) | — |
| `6 – 8 GB` | `gemma4:e2b-it-q4_K_M` | `16384` |
| `8 – 10 GB` | `gemma4:e4b-it-q4_K_M` | `16384` |
| `> 10 – 24 GB` | `gemma4:12b-it-q4_K_M` | `32768` |
| `> 24 – 36 GB` | `gemma4:26b-a4b-it-q4_K_M` | `65536` |
| `> 36 GB` | `gemma4:31b-it-q4_K_M` | `131072` |

Around those tiers, two other pieces of plumbing make multi-turn local runs hold up across real developer machines:

### 3. Context and token compaction for finite local windows

A `16K` or `32K` local context window fills up fast once a run hits 15–25 calls across multiple modules. Rather than letting Ollama silently drop earlier instructions, MACA budgets and compacts context deliberately at every handoff:

- **AST symbol summaries:** Planning and completion verification read compact symbol maps and file manifests instead of dumping raw source files until the prompt overflows.
- **Delta-only fix nudges:** When verification, test repair, or review requests changes, the Orchestrator passes targeted diffs and failing context rather than re-sending entire unchanged files on every turn.
- **Rolling conversation compaction & compact todos:** Recent turns stay verbatim while older dialogue is compacted, and completed `- [x]` items in `.maca/<task>/*.todo` collapse into a one-line progress header in prompts while full checklists remain intact on disk.
- **Deduplicated stage payloads & pre-flight token budgeting:** Avoids repeating large `plan.md`/`spec.md` bodies across handoffs and queries Ollama's `/api/show` for the model's real window (capped by `OLLAMA_NUM_CTX`), applying explicit head+tail truncation with clear markers before inference.
- **Brownfield fidelity & cutoff-aware docs:** `.maca/repo-tech.md` locks in detected repo versions and test commands so agents don't silently upgrade dependencies, while `Researcher` fetches concise official examples whenever a package post-dates the local model's training cutoff.

### 4. Multi-OS support and live Ollama CI (macOS, Linux, Windows)

Everything in MACA is built to behave identically across macOS, Linux, and Windows without OS-specific hacks:

- **Unified `uv` + `poethepoet` workflow:** Dependency locking (`uv.lock`), local checks (`uv run poe check`), live E2E (`uv run poe e2e`), and full builds (`uv run poe build`) use the exact same commands across all three platforms, paired with native installers (`install.sh` / `setup_gemma.sh` on macOS/Linux and `install.ps1` / `setup_gemma.ps1` on Windows).
- **Cross-OS isolated execution:** Subprocess builds and tests run in OS-native process groups (`start_new_session` / `killpg` on POSIX, `CREATE_NEW_PROCESS_GROUP` on Windows) with strict timeouts so hung tests are cleaned up cleanly with no orphan processes, and UTF-8 / path handling is normalized across platforms.
- **Live local-model CI on every OS:** GitHub Actions runs Ruff, Mypy, Bandit, unit tests, output quality evals, and a **real non-mock Ollama end-to-end build** on `ubuntu-latest`, `macos-latest`, and `windows-latest` on every pull request.

### 5. Full traceability in `task.json` and `.maca/` artifacts

Every model call in the run is logged automatically into [`.maca/.../task.json`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/task.json) (`model_calls` + `execution_stats`), alongside OpenTelemetry spans in [`.maca/traces.db`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/traces.db) and resumable workflow checkpoints in [`.maca/adk_sessions.db`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/adk_sessions.db):

```json
{
  "total_model_calls": 25,
  "total_model_duration_seconds": 2236.832,
  "models_used": ["gemma4:12b-it-q4_K_M"],
  "calls_by_agent": {
    "ComplexityEvaluator": 1,
    "Clarifier": 1,
    "Planner": 1,
    "Researcher": 5,
    "SpecWriter": 1,
    "QAEngineer": 7,
    "SpecCoder": 7,
    "CodeCompletionVerifier": 1,
    "Reviewer": 1
  },
  "calls_by_thinking": {
    "false": 20,
    "medium": 4,
    "high": 1
  },
  "attempts": {
    "verify_completion": 1,
    "qa_gate": 2,
    "review": 1
  }
}
```

You can see where every minute went: **20 of the 25 calls ran with `think=false`** (~15 minutes combined, ~45s average), while the **5 thinking-enabled calls** took ~22 minutes combined for planning, spec design, root-cause diagnosis, test repair, and final review.

Browse the entire verbatim output in **[GSSwain/maca-generated-job-queue-example](https://github.com/GSSwain/maca-generated-job-queue-example)**:

| Category | Files |
| :--- | :--- |
| **Production code** | [`__init__.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/src/job_queue/__init__.py), [`exceptions.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/src/job_queue/exceptions.py), [`models.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/src/job_queue/models.py), [`limiter.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/src/job_queue/limiter.py), [`manager.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/src/job_queue/manager.py), [`worker.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/src/job_queue/worker.py) |
| **Automated tests (22/22 passing)** | [`test_models.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/tests/test_models.py), [`test_limiter.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/tests/test_limiter.py), [`test_manager.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/tests/test_manager.py), [`test_worker.py`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/tests/test_worker.py) |
| **Packaging & docs** | [`pyproject.toml`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/pyproject.toml), [`README.md`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/README.md) |
| **Stage plans & reports** | [`plan.md`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/plan.md), [`spec.md`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/spec.md), [`test_report.md`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/test_report.md), [`progress.md`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/progress.md), [`qa.todo`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/qa.todo), [`reviewer.todo`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/reviewer.todo) |
| **Traceability & checkpoints** | [`task.json`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/task.json), [`tasks.json`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/tasks.json), [`research_trace.json`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/build-a-small-python-jo-6c6059/research_trace.json), [`traces.db`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/traces.db) (32 OTel spans), [`adk_sessions.db`](https://github.com/GSSwain/maca-generated-job-queue-example/blob/main/.maca/adk_sessions.db) (39 session events) |

---

## Honest trade-offs and what comes next

Solving a `COMPLEX` 14-file build entirely on a laptop GPU for $0 works well now, with a few clear areas still to tighten:

- **Thinking-call latency on 12B weights:** `think=high` was worth every second on `qa_diagnose` (`149.8s` to isolate the exact test bug), while large diff/review prompts at `medium` can still spend several minutes reasoning before falling back. Tighter prompt compaction for `Reviewer` and `qa_test_fix` is an easy speed win.
- **Structured control outputs ([Issue #76](https://github.com/GSSwain/multi-agent-coding-assistant/issues/76)):** Triage and control agents still return markdown prose that the Orchestrator parses. Switching those handoffs to strict JSON/JSONL schemas is next on the roadmap.
- **Warning hygiene in generated tests:** All 22 tests pass cleanly, though `unittest` prints minor `ResourceWarning: unclosed database` notices on temp SQLite connections in `test_manager.py` and a harmless mock `StopIteration` on background thread shutdown in `test_worker.py` — a good candidate for stricter warning gates in the QA runner.

If you want to run MACA locally, everything works identically across macOS, Linux, and Windows via `uv` and `poethepoet`:

```sh
# Install dependencies and auto-select Gemma 4 Q4_K_M for your RAM
./local/scripts/install.sh

# Run with default hybrid routing, or pin a specific model end-to-end
uv run maca
uv run maca "add retry backoff to the HTTP client"
uv run maca --model gemma "build a sqlite-backed job queue with tests"
uv run maca --model gemini "refactor payment reconciliation"

# Run static checks, unit tests, evals, or live Ollama E2E
uv run poe check
uv run poe e2e
```

Explore the source at **[GSSwain/multi-agent-coding-assistant](https://github.com/GSSwain/multi-agent-coding-assistant)** or inspect the unmodified local build at **[GSSwain/maca-generated-job-queue-example](https://github.com/GSSwain/maca-generated-job-queue-example)**. Issues, benchmarks across hardware tiers, and PRs are always welcome.
