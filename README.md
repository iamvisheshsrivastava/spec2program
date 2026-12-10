# spec2program

**AI-assisted generation of vehicle commissioning programs from structured specifications.**

`spec2program` takes the heterogeneous data sources that drive end-of-line
vehicle commissioning — the bill of materials (ECUs), the vehicle
configuration, the supported UDS diagnostic services, software/flash versions,
and process standards — and generates a correct, ordered **commissioning
program**: open a diagnostic session, unlock security access, flash software,
write configuration parameters, validate, and clear fault codes.

Every generated program is then **validated against its specification**,
**self-repaired** if the LLM's first attempt fails that validation, scheduled
with a **critical-path optimiser** to quantify real (not naive) cycle-time
savings, and **analysed** for optimisation potential. Step durations come from
a small regression model trained on run-log data rather than a hardcoded
table. The generator is pluggable: it runs fully offline with a deterministic
rule-based planner, or against any OpenAI-compatible LLM.

![CI](https://github.com/iamvisheshsrivastava/spec2program/actions/workflows/ci.yml/badge.svg)
![status: prototype](https://img.shields.io/badge/status-prototype-black)
![python](https://img.shields.io/badge/python-3.11-black)
![license](https://img.shields.io/badge/license-MIT-black)

**Live demo: [spec2program.onrender.com](https://spec2program.onrender.com)**
(free tier — the instance sleeps after inactivity, so the first request can
take up to ~30s to wake it up.)

---

## Screenshots

Captured against the live deployment at spec2program.onrender.com.

**Vehicle specification input** — a bundled sample spec (VW ID.4, 5 ECUs) loaded
into the editor, ready to generate:

![Vehicle specification input UI](docs/screenshots/02_input_ui.png)

**Generated commissioning program** — the resulting 18-step program for that
spec: passed all structural/UDS/safety checks, with per-ECU schedule, critical-path
speedup (3.69x), and the runtime-recovery simulator below it:

![Generated commissioning program output](docs/screenshots/03_generated_program.png)

**`/api/health`** — the source of truth for which LLM the live instance is
actually running (`z-ai/glm-4.6` via OpenRouter, plus the trained duration
model's AutoML metadata):

![/api/health response showing the live model](docs/screenshots/01_api_health.png)

---

## Why this project exists

Today, programs for vehicle commissioning are created from specifications that
carry many organisational and technical interfaces. Each hand-off is a place
where errors creep in — and those errors directly affect production stability,
cycle time, commissioning quality, and cost.

This prototype explores the core idea of **using AI to systematically reduce
those process weaknesses**: turn the structured inputs into a commissioning
program automatically, check it against the spec so mistakes are caught before
they reach the line, and quantify where cycle time can be reduced.

It is intentionally domain-honest: it models real UDS services (ISO 14229),
real safety ordering (security access before flashing), and real process
standards — not a toy.

---

## What it does

| Stage | Description |
|-------|-------------|
| **Ingest** | Reads a structured `VehicleSpec`: BOM/ECUs, configuration, UDS services, software versions, process standards. |
| **Generate** | Produces an ordered `CommissioningProgram` (session → unlock → flash → write → validate → clear DTC). |
| **Validate** | Rule-based checks: unknown ECUs, unsupported UDS services, unsafe ordering, missing coverage, broken dependencies. |
| **Self-repair** | If validation fails, the validator's findings and the failed program are fed back to the LLM (up to 2 rounds) so it corrects its own mistakes. |
| **Estimate** | Step durations come from a regression model trained on run-log data (`backend/duration_model.py`), not a hardcoded table. |
| **Optimise** | A critical-path scheduler (`backend/scheduler.py`) computes the true minimum cycle time under *unlimited* parallel execution, vs. the naive sequential total - shown as a Gantt chart in the UI. |
| **Channel-constrain** | The same scheduler also answers the practical question: given exactly *N* tester channels, what's the real cycle time and which step runs on which channel? Includes a channels-1-to-16 sweep to show diminishing returns. |
| **Analyse** | Cycle-time estimate, step-type breakdown, ECU coverage, and parallelisation headroom. |
| **Batch** | `/api/batch` runs the full pipeline over a fleet of specs and rolls results up into fleet-level bottleneck findings. |
| **Recover** | `/api/recover` handles the *other* kind of corrective action: a step that failed at runtime on the actual line. Given the program, which step failed, and why, it generates and validates a short corrective retry sub-program. |
| **Export** | `/api/export/otx` renders a program as an OTX-style (ISO 13209) XML procedure a real tester tool could load. |

The **validation** layer is deliberate: an LLM can produce a plausible program
that is subtly wrong. The system never trusts the generator blindly — it
verifies every program against the specification it came from, and gives the
model a bounded chance to fix what it got wrong before accepting the result.

---

## Architecture

```
                    ┌─────────────────────────────┐
   VehicleSpec ───► │  generator.py (orchestrator) │
   (structured      └──────────────┬──────────────┘
    JSON input)                    │
                     ┌─────────────┼──────────────┐
                     ▼             ▼              ▼
              llm_service.py   validator.py   analytics.py
              (mock | openai)  (rule checks)  (cycle time…)
                     │
                     ▼
              CommissioningProgram ──► validated + analysed ──► JSON API
                                                                   │
                                            frontend/ (static SPA) ┘
```

- **`backend/`** — FastAPI service. Thin routes; all logic in small, testable
  modules (`models`, `llm_service`, `generator`, `validator`, `analytics`,
  `scheduler`, `duration_model`, `batch`, `otx_export`, `recovery`).
- **`frontend/`** — dependency-free single-page UI (HTML/CSS/JS), served by the
  backend so the whole product is **one deployable container**. Includes a
  Gantt chart, a channel-count control with live re-scheduling, a
  channel-count-vs-cycle-time sweep chart, and a runtime-failure recovery
  simulator.
- **`data/`** — realistic sample specs (a BEV `ID.4` and an ICE `Golf`), the
  trained `duration_model.json`, and `eval_report.md` (harness output).
- **`scripts/`** — `train_duration_model.py` (AutoML: fits and cross-validates
  several duration-model candidates on a synthetic run-log stand-in, keeps
  the best) and `eval_harness.py` (measures LLM validity rate, with and
  without the self-repair loop, across randomised specs).
- **`tests/`** — pytest suite covering the generator, validator, critical-path
  and channel schedulers, self-repair loop, batch mode, duration model,
  runtime recovery, and OTX export.
- **`.github/workflows/ci.yml`** — GitHub Actions: runs the full test suite on
  every push/PR, on Python 3.11 and 3.12.

The generator depends only on a small `LLMProvider` interface, so the model
backend is swapped through configuration — no code changes.

---

## Quick start

### Run locally (no API key needed)

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements-dev.txt

# 3. Start the app (defaults to offline mock mode)
uvicorn backend.main:app --reload
```

Open <http://localhost:8000>. Load a sample, press **Generate**, and you'll get
a full validated commissioning program — with zero configuration.

### Run with Docker

```bash
docker compose up --build
# open http://localhost:8000
```

### Use a real LLM

Copy `.env.example` to `.env` and set:

**Option A — OpenRouter** (one key, many model providers):

```env
LLM_PROVIDER=openrouter
LLM_API_KEY=sk-or-...                     # your OpenRouter key
LLM_MODEL=meta-llama/llama-3.3-70b-instruct
```

**Option B — any OpenAI-compatible endpoint** (OpenAI, Groq, Together AI,
Azure gateways, Ollama, …):

```env
LLM_PROVIDER=openai
LLM_API_KEY=sk-...
LLM_BASE_URL=https://api.openai.com/v1    # or e.g. https://api.groq.com/openai/v1
LLM_MODEL=gpt-4o-mini
```

Both paths use the same Chat Completions contract, so switching provider or
model is configuration only — never a code change. If a real provider is
selected but no key is present, the app falls back to the offline mock planner
rather than crashing.

---

## API

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET`  | `/api/health` | Liveness + active provider. |
| `GET`  | `/api/samples` | List bundled sample specs. |
| `GET`  | `/api/samples/{file}` | Fetch one sample spec. |
| `POST` | `/api/generate` | Generate + self-repair + validate + optimise + analyse a program. |
| `POST` | `/api/batch` | Run the pipeline over a fleet of specs and return a rollup. |
| `POST` | `/api/optimize/channels` | Schedule an existing program under a finite tester-channel count. |
| `POST` | `/api/optimize/channel-sweep` | Cycle time for channel counts 1..N, to plot diminishing returns. |
| `POST` | `/api/recover` | Given a program, a failed step, and why it failed, generate a validated corrective retry sub-program. |
| `POST` | `/api/export/otx` | Export a `CommissioningProgram` as OTX-style XML. |
| `POST` | `/api/compare` | Compare two commissioning programs by step order. |

To compare a previously approved program with a newly generated one, pass the
approved program as `program_a` and the new program as `program_b`. The response
lists added, removed, and modified steps relative to `program_a`.

Interactive API docs are available at `/docs` (Swagger UI, provided by FastAPI).

**Example:**

```bash
curl -s http://localhost:8000/api/samples/sample_id4_bev.json \
  | jq '{spec: .}' \
  | curl -s -X POST http://localhost:8000/api/generate \
      -H 'Content-Type: application/json' -d @- \
  | jq '{valid: .is_valid, steps: (.program.steps | length), cycle_time: .analytics.estimated_cycle_time_seconds}'
```

---

## Testing

```bash
pytest
```

The suite covers the generator (safe ordering, correct flashing, valid
end-to-end pipeline) and the validator (it *catches* unknown ECUs, unsupported
UDS services, and unsafe flashing order).

---

## Data model (summary)

**Input — `VehicleSpec`**
- `vehicle_id`, `model`, `model_year`
- `configuration`: option/feature codes
- `ecus[]`: `ecu_id`, `part_number`, `software_version`,
  `target_software_version`, `supported_uds_services`
- `process_standards[]`: rules the program must honour

**Output — `CommissioningProgram`**
- `steps[]`: `order`, `step_type`, `ecu_id`, `uds_service`,
  `estimated_seconds`, `depends_on`

UDS services referenced: `0x10` session control, `0x27` security access,
`0x34`/`0x36` request download / transfer data (flashing), `0x2E` write data,
`0x22` read data, `0x31` routine control, `0x14` clear diagnostic information.

---

## Evaluation

`scripts/eval_harness.py` generates randomised vehicle specs (seeded, so runs
are reproducible) and measures how often the pipeline produces a valid
program — for the mock planner, and for a real LLM with and without the
self-repair loop:

```bash
python scripts/eval_harness.py --n 20                 # mock only, offline
python scripts/eval_harness.py --n 5 --live            # also hits the real LLM (uses your configured key)
```

It writes a short report to `data/eval_report.md` with the validity rate
(first attempt vs. after repair) per provider, so "does self-repair actually
help" is an answered, reproducible question rather than an assumption.

**Latest run** (seed 42, `anthropic/claude-sonnet-5` via OpenRouter): the mock
planner is 50/50 valid by construction; the real LLM was 10/10 valid on the
*first* attempt across 10 randomised specs, so the self-repair loop had
nothing to fix on this particular sample - itself a useful, honest data point
(the model is already reliable on structurally-typical specs; the loop exists
for the harder tail, which a larger `--live-n` run would be needed to surface
reliably). See `data/eval_report.md` for the full, reproducible table.

---

## AutoML for duration estimates

`scripts/train_duration_model.py` doesn't just fit one hand-picked model. It
fits three candidate feature sets - a per-step-type mean baseline, a linear
flash-size term, and a quadratic flash-size term - scores each with 5-fold
cross-validation, and automatically keeps whichever generalises best. On the
current synthetic dataset the plain linear model wins (CV MAE ≈1.46s vs.
≈1.64s for the mean baseline and ≈1.46s for the quadratic term, which
overfits without improving on held-out folds). Every candidate's score is
written to `data/duration_model.json` alongside the winner, and surfaced at
`GET /api/health` → `duration_model.automl`, so the selection is auditable,
not just asserted.

This is deliberately small in scope - automated selection over a handful of
interpretable candidates, not neural-architecture search - but it is
genuinely automated, and the same harness scales to more candidates (a
decision tree, a small MLP) without changing how the rest of the pipeline
consumes the model.

---

## Finite tester-channel scheduling

The critical-path optimiser answers "what's the theoretical floor with
infinite parallel hardware" - useful as a ceiling, not actionable on its own.
`backend/scheduler.schedule_with_channels()` answers the practical question:
given exactly *N* tester channels, what's the real cycle time, and which step
runs on which channel? This is resource-constrained project scheduling
(NP-hard in general); the implementation uses the same class of heuristic
real RCPS tooling uses - greedy list scheduling, assigning each
dependency-ready step to whichever channel frees up soonest. `channel_sweep()`
runs this for every channel count from 1 to N and returns the resulting
curve, so "how many channels before adding more stops helping" becomes a
direct, visual answer (rendered as a bar chart in the UI) rather than
something you'd have to reason about by hand.

---

## Runtime corrective actions

Self-repair (above) handles a *planning-time* failure: the LLM produced a
program that doesn't validate, before the vehicle ever reaches the line. This also covers a different, *runtime* failure: a step that actually
executed on the line and failed. `POST /api/recover` handles that case -
given the program, which step failed, and a free-text reason (communication
timeout, security access denied, flash verification failed, ...), it
classifies the likely missing precondition, generates a short corrective
retry sub-program (LLM-backed, e.g. "re-open the diagnostic session, then
retry" or "re-establish security access, then retry"), and validates it
against the spec and the ECU's *actual* unlock state at the moment of
failure - not a fresh full-program validation, since most of the original
program already ran. If no real LLM is configured or the call fails, a
deterministic keyword-based recovery policy takes over, so this endpoint
never hard-fails either. Try it in the UI's "Simulate a step failure &
recover" panel after generating a program.

---

## From UDS to SOVD

This prototype models diagnostics through classic **UDS** (Unified Diagnostic
Services, ISO 14229) — one physical/transport binding, one service ID space.
A related industry direction is **service-oriented vehicle diagnostics** (SOVD, ASAM's newer specification), which exposes the same diagnostic capabilities as a **RESTful, service-oriented API**
instead of a proprietary transport protocol, so any tool on the network can
address a vehicle the same way it addresses any other web service.

Nothing in this codebase is UDS-specific by accident of laziness — it's
UDS-specific because that's what the sample data models. The design already
separates *what* a step does (`StepType`, a domain concept) from *how* it's
addressed on the wire (`uds_service`, currently a UDS SID string). Extending
to SOVD would mean: (1) adding a `diagnostic_protocol` field to `Ecu`/`Step`
so a spec can declare UDS, SOVD, or both, (2) replacing the string SID with a
resource-style identifier (e.g. `/vehicles/{id}/components/{ecu}/data/{id}`),
and (3) teaching the validator's support-check to look up the right protocol's
capability list. The OTX-style export (`backend/otx_export.py`) is already
protocol-agnostic at the `diag-comm-action` level for exactly this reason.

---

## Performance

End-to-end cost is dominated by the LLM round-trip, so the work here splits in
two: making everything *around* that call cheap (below), and then choosing the
call itself on evidence ([Choosing the model](#choosing-the-model)).

| Hot path | Before | After | |
|---|---:|---:|---:|
| Duration-model prediction (300 steps) | 59.8 ms | 3.2 ms | **18×** |
| `channel_sweep` (300 steps, 16 channels) | 28.6 ms | 4.3 ms | **6.7×** |
| Full `run_pipeline` (20 ECUs, mock) | 27.5 ms | 2.8 ms | **9.7×** |
| Batch of 8 specs (mock, CPU-bound) | 148 ms | 37 ms | **4×** |
| Batch of 8 specs @ 1.5 s simulated latency | 12.0 s | 1.5 s | **7.9×** |
| Batch of 6 specs, **live on Render + OpenRouter** | 334.8 s | 64.1 s | **5.23×** |

The last row is the one that matters: measured end-to-end against the deployed
free-tier instance calling the real model, with the sequential baseline taken
from three consecutive single-spec generations on the same warm instance
(60.6 s, 50.7 s, 56.1 s — mean 55.8 s). Six specs finished in barely longer
than one, close to the 6× ceiling.

What changed:

- **The trained duration model is cached.** It was being re-read from disk and
  re-parsed as JSON once *per step, per program, per request*. It's now parsed
  once and invalidated on `(path, mtime, size)`, so retraining is still picked
  up without a restart.
- **Batch mode overlaps its LLM calls.** Each spec is an independent blocking
  network call, so a fleet ran at N × latency. They now share a bounded thread
  pool (`BATCH_MAX_WORKERS`), which is why the last row above collapses from
  12 s to 1.5 s. Input order is preserved, so the fleet rollup stays correctly
  attributed to each vehicle.
- **One pooled HTTP client instead of one per call.** Every request used to pay
  a fresh DNS + TCP + TLS handshake, on each self-repair round and each spec.
- **Fewer prompt tokens.** Specs and prior programs are sent as compact JSON
  rather than `indent=2`, which cuts input tokens without changing what the
  model is asked.
- **Cheaper scheduling.** Earliest-free-channel selection uses a heap instead
  of a linear scan, the sweep skips building a Pydantic object per step per
  channel count, and it stops early once cycle time reaches the critical-path
  floor (no further channel can beat it).

Scheduler output is unchanged — verified byte-identical against the previous
implementation across 9,200 comparisons on 400 randomly generated programs.

**A caution learned the hard way:** do not set `LLM_MAX_TOKENS` casually.
Reasoning models bill hidden reasoning tokens against that same budget. A cap
of 4096 looks generous beside the ~1.2k tokens of visible JSON, but one
measured run needed **8751** completion tokens; capped, two of three requests
came back truncated (`finish_reason='length'`), failed to parse, and silently
fell back to the mock planner, wasting the whole call. The cap is unset by
default, and a truncated reply now raises an explicit error instead of a
misleading JSON parse failure.

---

## Choosing the model

The obvious lever — "pick a fast model" — is easy to get wrong, because on
this task the two things that matter (latency and rule-correctness) trade off
against each other, and the usual proxies for quality don't predict either.

Each candidate generated a program for both sample specs, twice, through the
production pipeline. Scoring is what the project already cares about: does the
program pass `validator.py`, and does it touch every ECU.

| Model | Clean runs | Mean latency | Cost / 1000 generations |
|---|:---:|---:|---:|
| **meta-llama/llama-3.3-70b-instruct** | **4/4** | **18.2 s** | **$0.55** |
| mistralai/mistral-small-24b-instruct | 4/4 | 34.1 s | $0.19 |
| deepseek/deepseek-v4-flash | 4/4 | 46.7 s | $1.48 |
| microsoft/phi-4 | 2/4 | 16.0 s | — |

Three findings worth recording, because each contradicts an intuition:

1. **The "cheap" model was the most expensive.** `deepseek-v4-flash` has a low
   per-token price, but it is a *reasoning* model: it emitted **4400** completion
   tokens per request, of which ~3300 were hidden reasoning never shown to the
   user, against ~790 for Llama 3.3. Paying less per token for 5.6× more tokens
   is a worse deal — 2.7× worse here. Per-token price is the wrong unit; cost
   per *task* is the right one.

2. **The fastest model was unusable.** `phi-4` was quickest at 16.0 s but
   failed on half its runs, always the same way: emitting security access
   (`0x27`) on an ECU whose spec doesn't list it — precisely the class of
   error `validator.py` exists to catch. And an invalid program is not merely
   wrong, it is *slow*, because it triggers the self-repair loop and costs a
   second round-trip. Correctness and latency are not independent axes.

3. **Reasoning effort is not a dial you can turn.** `reasoning_effort: low`
   and `minimal` were both accepted by the API and both ignored by the model —
   reasoning tokens went *up* (4285 → 4735 → 6015). The only reliable way to
   stop paying for reasoning was to choose a non-reasoning model.

A fourth, subtler finding drove a code change. Three of the four candidates
produced programs that were **fully valid yet skipped an ECU entirely**,
leaving it unopened and unvalidated. Nothing flagged this, because every other
check in `validator.py` is per-step and an absent ECU has no step to inspect.
That gap is now closed: an untouched ECU raises a warning, and the system
prompt states the requirement explicitly. With that rule in place, every
model reached full coverage.

**Read the latency column with caution.** Provider-side latency is extremely
noisy: repeated generations of the *same* spec with the *same* model measured
14 s, 30 s, 34 s, 79 s, 118 s and 229 s, plus a 340 s outlier on another model.
Concurrent requests on one API key inflate this further. The clean-run column
is the stable, decision-relevant signal; the latency column is a rough
ordering, not a benchmark. Anyone reproducing this should expect different
absolute numbers and should run more than two samples per cell — the sample
size here (2 runs × 2 specs per model) is enough to disqualify a model that
fails repeatedly and for an identifiable reason, but not enough to finely rank
the models that pass.

Reproduce or extend with `scripts/eval_harness.py`. Switching model is one
environment variable (`LLM_MODEL`) with no code change.

**Note on the live demo:** the code default (`.env.example`, `docker-compose.yml`,
`backend/config.py`) is still `meta-llama/llama-3.3-70b-instruct`, per the
table above. The deployed instance at spec2program.onrender.com currently
runs `z-ai/glm-4.6` instead — that switch (`render.yaml`) was a cost
consolidation across several unrelated projects sharing one OpenRouter
account, not a re-run of this bake-off. `GET /api/health` always reports
whichever model is actually configured, so it's the source of truth if the
two drift.

---

## Deployment

The whole app ships as one Docker image (backend serves the static frontend),
so any container host works. Free option used for the live demo:

**Render** (Dockerfile-based web service, free tier):
1. Push this repo to GitHub (already done).
2. On [render.com](https://render.com), New → Web Service → connect the repo →
   Render detects the `Dockerfile` automatically.
3. Set environment variables: `LLM_PROVIDER=openrouter`, `LLM_API_KEY=...`,
   `LLM_MODEL=...` (the checked-in `render.yaml` blueprint already sets
   `LLM_MODEL`, so a Blueprint deploy needs only the API key; see the note
   under "Choosing the model" for why the live instance's value can differ
   from the code default).
4. Deploy. Free instances sleep after inactivity (first request after a while
   takes ~30s to wake up); everything after that is instant.

Other free/cheap options that work equally well since the app is just a
Dockerfile: **Fly.io** (`fly launch`, always-on free allowance) and
**Railway** (GitHub auto-deploy, trial-credit based). Vercel is not a good fit
here — it's built for serverless functions, not a persistent Python process.

---

## Roadmap

- Retrain the duration model (and re-run AutoML selection) on real
  commissioning telemetry once available, replacing the synthetic stand-in
  dataset.
- Richer process-standard DSL, checked automatically by the validator.
- SOVD support alongside UDS (see above).
- An optimal (not just greedy-heuristic) solver for the channel-constrained
  scheduling problem - e.g. via constraint programming (OR-Tools' CP-SAT) -
  with the current greedy list-scheduler kept as a fast baseline to compare
  against.
- A recovery-policy library learned from actual recovery outcomes on the
  line, rather than the current single-shot LLM/keyword-heuristic approach.

---

## License

MIT — see [LICENSE](LICENSE).

Built by **Vishesh Srivastava** · [visheshsrivastava.com](https://visheshsrivastava.com)

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for setup steps, and check issues labeled [`good first issue`](https://github.com/iamvisheshsrivastava/spec2program/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) if you want a place to start.
