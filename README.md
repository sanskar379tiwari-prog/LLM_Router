# LLM Router

A carbon-, latency-, and privacy-aware router for multi-step AI tasks. Won **1st place among 100+ teams** at **HACKDAYS MSRIT** (`Sep 2026`).

Most AI apps send every single step of a task to one big cloud model. That's slow for simple steps, expensive over time, uses more energy than needed, and awkward when the prompt contains private data.

The idea behind LLM Router is straightforward: **break a task into smaller subtasks, keep private data local, and pick the best model for each step** based on speed, accuracy, cost, energy, and carbon.

## Architecture

```mermaid
flowchart TD
    A["User Task"] --> B["Decompose into Subtasks<br/>& Redact Personal Data"]
    B --> C{"Online?"}
    C -->|No| D["Local Fallback<br/>(runs offline on Ollama)"]
    C -->|Yes| E{"Contains Raw PII?"}
    E -->|Yes| F["Local Models Only"]
    E -->|No| G["Local + Cloud Pool"]
    F --> H["Similarity Cache"]
    G --> H
    H --> I["Score & Filter<br/>(latency, accuracy, cost, energy, carbon)"]
    D --> J["Execute Subtask"]
    I --> J
    J -->|Local| K["Ollama"]
    J -->|Cloud, redacted| L["Gemini / Cloud Gateway"]
    K --> M["Carbon & Energy Tracking<br/>(CodeCarbon + Grid Intensity)"]
    L --> N["Carbon Tracking<br/>(EcoLogits)"]
    M --> O{"Check Output"}
    N --> O
    O -->|Pass| P["Restore Placeholders & Save"]
    O -->|Fail, budget left| Q["Escalate to Stronger Model"]
    O -->|Fail, no budget| R["Stop Safely (Fail Closed)"]
    Q --> P
    D -.->|Back online| S["Reconcile Against<br/>Online Decision"]
```

## Core Ideas

### 1. Privacy stays on your machine
Instead of dumping a full document into a cloud model, the task is split using the document outline and personal details are replaced with placeholders (`[EMAIL_1]`, `[PHONE_2]`, `[PARTY_3]`, etc.).

```mermaid
flowchart LR
    subgraph Local ["Your Machine"]
        A["Raw Input"] --> B["Redact PII"]
        B --> C["Local Models (Ollama)"]
        B --> D["Placeholder Map"]
        E["Cloud Response"] --> F["Rehydrate Placeholders"]
        D --> F
    end
    subgraph Cloud ["Cloud"]
        G["Subtask Metadata & Redacted Text"]
    end
    B -.->|"no raw PII"| G
    G --> E
```

- Subtasks marked `raw_pii` are restricted to local models *before* scoring ever happens.
- Redacted text is only sent to cloud models when allowed, and original values are put back locally at the end.

### 2. Multi-factor routing instead of guessing
Every candidate model gets scored across five signals (lower is better):

```text
score = w_latency  * norm(latency_ms)
      + w_accuracy * (1 - norm(accuracy_tier))
      + w_cost     * norm(cost_usd)
      + w_energy   * norm(energy_kwh)
      + w_carbon   * norm(carbon_kgco2eq)
      - jev_bonus
```

- **Fixed bounds** keep scores comparable across runs instead of drifting with whichever models happen to be in the pool.
- **Urgency changes the weights** — normal tasks favor accuracy (`0.35`) and latency (`0.25`) while balancing cost/carbon (`0.15` each) and energy (`0.10`); urgent tasks bump latency to `0.50`.
- **Jev nudges, doesn't override** — the decision model's bonus is capped so it helps on close calls without breaking hard limits.
- **Explicit relaxation order** — if no model fits every constraint, limits relax in order: `latency → cost → carbon → accuracy` (accuracy last, logged loudly).

### 3. Different carbon math for local vs cloud
Local and cloud emissions aren't measured the same way:
- **Local (Ollama):** measured energy (`kWh`) multiplied by live electricity grid intensity (`gCO₂/kWh`) from Electricity Maps.
- **Cloud:** EcoLogits GWP estimate per 1k tokens directly, never multiplied by your local grid.

### 4. Verify, escalate, or fail closed
After a subtask runs, its output is checked (locally for `raw_pii`, or with Jev otherwise). If it fails:
- Within budget → escalate to a stronger model and log the event.
- Over budget → stop and mark it `failed` instead of silently spending more.

### 5. Offline-first fallback & reconciliation
A connectivity monitor checks network status every 5 seconds. When internet drops, subtasks route to local models and get flagged. Once connectivity returns, a reconciliation pass re-evaluates what the online router would have picked and logs the difference (plus backfills carbon if grid data was stale).

### 6. Similarity cache without blind trust
Repeated or similar subtasks can skip the Jev routing call via the similarity cache (`cosine ≥ 0.92` and token count within `±20%`), but they still pass through constraint and grid checks every time.

## Stack

| Layer | Tech |
| :--- | :--- |
| **Orchestrator** | TypeScript, Express, SQLite (`better-sqlite3`), Vitest |
| **Carbon Sidecar** | Python, FastAPI, CodeCarbon, EcoLogits |
| **Models** | Ollama (`phi3:latest`, `deepseek-coder:6.7b`), Gemini, Jev |
| **Dashboard** | Next.js, React, Tailwind CSS, Recharts |

## Quick Start

Copy the env template:

```bash
cp .env.example .env
```

It defaults to `mock` flags so you can explore the full flow locally without API keys. Flip `JEV_MODE`, `ELECTRICITY_MAPS_MODE`, or `SIDECAR_MODE` to `live` and add your keys when you want live APIs.

Run the three services in separate terminals:

```bash
# 1. Orchestrator (:3001)
cd orchestrator && npm install && npm run dev

# 2. Carbon sidecar (:8000)
cd sidecar && pip install -r requirements.txt && python main.py

# 3. Dashboard (:3000)
cd dashboard && npm install && npm run dev
```

Run tests or the offline evaluation script:

```bash
cd orchestrator && npm test
node eval/harness.js
```

*(Results saved in `eval/results/summary.json` compare the scheduler against always-strongest and random baselines on 20 subtasks across 3 synthetic contracts.)*

## Repo Layout

```text
config/        # Model registry, weights, bounds, tier floors, grid zones
orchestrator/  # API, pipeline runner, scoring, constraints, privacy, cache, reconciliation, tests
sidecar/       # FastAPI service for CodeCarbon, EcoLogits, and grid intensity
dashboard/     # Next.js UI (DAG canvas, route inspector, comparison charts)
eval/          # Synthetic contracts, gold labels, and evaluation harness
scripts/       # Standalone checks (PII canary, escalation, cold-start, e2e)
docs/          # Architecture notes, decisions, and demo script
```

## Team

Built during **HACKDAYS MSRIT** (`Sep 2026`) by Sanskar Tiwari, Ayush Gupta, and Shreyan Prasad.
