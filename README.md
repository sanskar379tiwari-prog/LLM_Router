# LLM Router

A carbon- and latency-aware workflow scheduler for multi-step AI tasks. Built in a team of 3 for **HACKDAYS MSRIT** (`Sep 2026`), where it won 1st place among 100+ teams.

Sending every subtask to one big cloud model is slow, expensive, unnecessary for easy steps, and risky when the input has personal data. LLM Router splits a task into smaller subtasks, keeps raw personal data on your machine, and picks a local or cloud model for each step based on **latency, accuracy, cost, energy, and carbon limits**.

It's a hackathon build, not a polished production framework — some parts are mocked by default so you can run it without keys, and the rough edges are listed honestly at the bottom.

## How it works

```mermaid
flowchart TD
    A["POST /api/tasks<br/>(Next.js dashboard or API)"] --> B["Redact PII & split task<br/>(redaction.ts, decomposer.ts)"]
    B --> C["Check internet & grid intensity<br/>(connectivity.ts, electricity-maps.ts)"]
    C -->|Offline| D["Local fallback<br/>(heuristic-router.ts)<br/>flags needs_reconciliation"]
    C -->|Online| E{"PII subtask?"}
    E -->|Yes| F["Local models only"]
    E -->|No| G["All configured models"]
    F --> H["Similarity cache<br/>(cosine ≥ 0.92, tokens ±20%)"]
    G --> H
    H -->|Miss| I["Jev routing hint"]
    H -->|Hit| J["5-factor scoring<br/>(score.ts)"]
    I --> J
    J --> K["Constraints & relaxation<br/>(accuracy → latency → cost → carbon)"]
    D --> L["Run chosen model"]
    K --> L
    L -->|Local| M["Ollama (phi3, deepseek-coder)"]
    L -->|Cloud, redacted| N["Gemini / Cloud Gateway"]
    M --> O["FastAPI sidecar<br/>(/carbon/local: CodeCarbon + grid)"]
    N --> P["FastAPI sidecar<br/>(/carbon/cloud: EcoLogits)"]
    O --> Q{"Verify output<br/>(local check or Jev ≥ 0.70)"}
    P --> Q
    Q -->|Fail, within budget| R["Escalate to stronger model<br/>(logged in SQLite)"]
    Q -->|Fail, over budget| S["Fail closed<br/>(status: failed)"]
    Q -->|Pass| T["Rehydrate placeholders locally"]
    R --> T
    T --> U["Save state & synthesize output<br/>(SQLite + output-synthesizer.ts)"]
    S --> U
    D -.->|Back online| V["Reconciliation pass<br/>(reconciliation.ts)"]
```

A few rules worth noting:
- **Privacy boundary:** `raw_pii` subtasks are filtered to local models *before* scoring, and the cloud verifier is skipped for them. Redacted cloud subtasks only receive text with typed placeholders (`[EMAIL_1]`, `[PHONE_2]`, `[PARTY_3]`, etc.), which get swapped back locally at the end.
- **No blind cache hits:** hitting the similarity cache skips the Jev call, never the scoring or constraint check.
- **Different carbon math for local vs cloud:** local models use `energy_kwh * live_grid_intensity`; cloud models use EcoLogits' GWP-per-1k-token estimate directly without multiplying by your local grid.
- **Fail closed on budget:** if verification fails and escalating would blow the remaining cost/carbon budget, it logs the blocked escalation and marks the subtask `failed` instead of silently spending more.
- **Offline resilience:** a connectivity monitor probes every 5 seconds. While offline, everything routes locally and gets flagged with `needs_reconciliation = 1`. When internet returns, `runReconciliationPass()` re-runs the online routing decision and logs what would have changed (plus backfills carbon if grid data was stale).

## Scoring & weights

Every candidate model gets a lower-is-better score (`orchestrator/src/scoring/score.ts`):

```text
score = w_latency  * norm(latency_ms)
      + w_accuracy * (1 - norm(accuracy_tier))
      + w_cost     * norm(cost_usd)
      + w_energy   * norm(energy_kwh)
      + w_carbon   * norm(carbon_kgco2eq)
      - jev_bonus
```

- Normalization uses **fixed bounds** from `config/bounds.json` (not min-max over the current pool), so scores stay comparable across runs.
- `jev_bonus` is `min(jev_confidence * 0.02, smallest_weight / 3)` so the decision model nudges close calls without overriding the hard limits.
- Default weights (`config/weights.json`): `accuracy 0.35`, `latency 0.25`, `cost 0.15`, `carbon 0.15`, `energy 0.10`.
- When `urgency = urgent`: `latency 0.50`, `accuracy 0.25`, `cost 0.10`, `energy 0.075`, `carbon 0.075`.
- When no model passes every limit, `engine.ts` relaxes constraints in this order: `latency` -> `cost` -> `carbon` -> `accuracy` (last resort, always logs a warning).

Default models in `config/registry.json`:
- **Local (Ollama):** `phi3:latest`, `deepseek-coder:6.7b`
- **Cloud:** `gemini-3.6-flash`, `gemini-pro-latest`

## Running locally

There are three parts:
- `orchestrator/` — TypeScript + Express + SQLite API (`:3001`)
- `sidecar/` — Python + FastAPI carbon estimator (`:8000`)
- `dashboard/` — Next.js UI (`:3000`)

Mock flags are on by default in `.env.example` (`JEV_MODE=mock`, `ELECTRICITY_MAPS_MODE=mock`, `SIDECAR_MODE=mock`), so you can run the full loop without API keys first.

### 1. Environment

```bash
cp .env.example .env
```

Leave the `*_MODE=mock` values as-is for a local demo, or switch them to `live` and fill in `GEMINI_API_KEY`, `TYPESAFE_API_KEY`, and `ELECTRICITY_MAPS_API_KEY`.

### 2. Orchestrator (`:3001`)

```bash
cd orchestrator
npm install
npm run dev
```

### 3. Carbon sidecar (`:8000`)

```bash
cd sidecar
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

### 4. Dashboard (`:3000`)

```bash
cd dashboard
npm install
npm run dev
```

*(Optional)* If you want real local inference instead of fallbacks, run [Ollama](https://ollama.com/) and pull the configured models:

```bash
ollama pull phi3:latest
ollama pull deepseek-coder:6.7b
```

## Tests & offline eval

```bash
# Unit tests (Vitest)
cd orchestrator && npm test

# Offline eval harness (3 synthetic contracts, 20 subtasks, 3 repeats)
node eval/harness.js
```

Latest saved output from `eval/results/summary.json` (offline harness comparing this scheduler against always-strongest and random baselines on 20 synthetic subtasks):

| Policy | Cost (USD) | Carbon (kgCO2eq) | Latency (ms) | Quality |
| :--- | ---: | ---: | ---: | ---: |
| Always strongest | `$0.0921` | `0.1032` | `70,000` | `1.00` |
| Random | `$0.0208` | `0.0320` | `84,867` | `0.94` |
| This router | `$0.0265` | `0.0423` | `54,300` | `1.00` |

That's **71.3% less cost** and **59% less carbon** than always-strongest while keeping quality at `1.00` — *caveat:* these are from the synthetic offline harness with registry estimates, not live production traffic.

There are also standalone check scripts in `scripts/` (including `canary-pii-test.js`, `test-escalation.js`, `test-cold-start.js`, `test-baseline.js`, and `test-e2e-pipeline.js`).

## Main API endpoints

**Orchestrator (`:3001`)**
- `GET /api/health` · `GET /api/config` · `GET /api/grid` · `GET /api/baselines`
- `POST /api/tasks` — run the pipeline on an input
- `GET /api/tasks` · `GET /api/tasks/latest` · `GET /api/tasks/:id`
- `POST /api/score` — score candidate models without executing
- `POST /api/run-model` — execute a single model directly
- `POST /api/time-shift` — check local grid shift window
- `GET /api/reconciliation` · `POST /api/reconcile` — inspect or trigger offline reconciliation

**Sidecar (`:8000`)**
- `GET /health`
- `POST /carbon/cloud` — EcoLogits estimate (no grid lookup)
- `POST /carbon/local` — CodeCarbon energy x live grid intensity
- `GET /grid/intensity` — cached Electricity Maps lookup

## Repo layout

```text
config/        # Model registry, weights, bounds, tier floors, zones, token defaults
orchestrator/  # Express API, pipeline runner, scoring, constraints, privacy, cache, SQLite, tests
sidecar/       # FastAPI carbon & grid intensity service
dashboard/     # Next.js UI (DAG canvas, route inspector, comparison charts)
eval/          # Synthetic contracts, gold labels, offline eval harness & summary
scripts/       # Canary PII, escalation, cold-start, baseline, and e2e test scripts
docs/          # Architecture notes, decisions, task log, demo script
```

## Honest limits (things we didn't finish or kept simple)

- **PII redaction** (`privacy/redaction.ts`) uses regex patterns (`CANARY`, `SSN`, `EMAIL`, `PHONE`, `DATE`) plus a small hardcoded list of sample company/person names — not a full NER model yet.
- **Similarity cache** (`cache/similarity-cache.ts`) is in-memory per run and uses a deterministic 128-dim char-frequency + trigram vector in `runner.ts` instead of a real embedding model.
- **Local verification** (`privacy/local-verifier.ts`) checks recall when expected entities are provided, and falls back to simple keyword heuristics otherwise.
- **Calibration stage:** the header comment in `runner.ts` mentions Stage 6 EMA calibration, but the per-token update loop isn't wired into `runTaskPipeline` yet.
- **Mock defaults:** mock mode estimates carbon and energy from order-of-magnitude config values; switch to live mode with real keys for measured values.
- **Docs vs code:** some notes in `docs/ARCHITECTURE.md` describe the original hackathon design (like Presidio/spaCy and `nomic-embed-text`) — this README reflects what's actually in the code.

## Team

Built during HACKDAYS MSRIT (`Sep 2026`) by a team of 3: Sanskar Tiwari, Ayush Gupta, and Shreyan Prasad.
