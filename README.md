# AEGIS

**An autonomous disaster response commander.**
Not a dashboard you read — an agent that decides.

Built for **PRISM: Agentic AI Hackathon** (Chennai Institute of Technology × n.e.o) — Theme 1: *Autonomous AI Agents for Real-World Impact*.

---

## The problem

In the first hours of a flood or cyclone, emergency cells receive thousands of SOS messages an hour — voice notes, damage photos, dropped pins, mixed languages, across a helpline, WhatsApp, and social media at once.

Every one of them is triaged by a human. Location arrives as a landmark, not a coordinate. Severity is judged inconsistently under stress. One collapsed building gets reported by thirty people and dispatched thirty times, while an unreported street stays invisible.

Existing crisis dashboards don't solve this — they *assume someone has already structured the data*. Nobody has automated the step before the dashboard.

**The bottleneck isn't information. It's the human in the middle of it.**

---

## What AEGIS does

Citizens message a Telegram bot — no app install, no literacy requirement, no data plan beyond what they already use. AEGIS then runs a continuous autonomous loop:

| Stage | What happens |
|---|---|
| **PERCEIVE** | Transcribes voice notes, scores damage from photos, resolves location, classifies need type |
| **PLAN** | Clusters nearby reports into *incidents* (not messages), scores severity with attached evidence, matches the nearest available shelter or hospital |
| **ACT** | Dispatches to the closest responder with location and need type; tracks acknowledgement; confirms back to the citizen |
| **RE-PLAN** | New reports escalate existing incidents, weather forecasts raise flood-zone risk, resolved units free up — continuously, with no human prompt |

A human commander holds veto power over red-tier dispatches. They are not in the loop for everything else.

---

## Architecture

```mermaid
flowchart TD
    A[Citizen SOS via Telegram<br/>text · voice · photo · GPS pin] --> B

    subgraph P[PERCEPTION AGENTS]
        B[Speech-to-Text] --> C[Vision Damage Score]
        C --> D[Geocoding + Need Classifier]
    end

    D --> E

    subgraph R[REASONING CORE]
        E[Orchestrator] --> F[DBSCAN Geo-Clustering]
        F --> G[Severity Engine<br/>with evidence trail]
        G --> H[(Persistent Event State)]
    end

    H --> I

    subgraph T[TOOL LAYER]
        I[OpenStreetMap<br/>shelters + hospitals]
        J[Open-Meteo<br/>rainfall forecast]
    end

    I --> K
    J --> G

    subgraph AC[ACTION]
        K[Resource Match] --> L[Dispatch Composer]
        L --> M{Human Approval Gate<br/>red-tier only}
        M --> N[Responder notified]
        M --> O[Live Incident Map]
    end

    N -.acknowledgement.-> H
    O -.new reports.-> E
```

The loop from `Live Incident Map` back to `Orchestrator` is the point: the plan is never final, it is continuously revised as the situation changes.

---

## Tech stack — 100% free tier, no credit card

| Layer | Choice | Cost |
|---|---|---|
| Citizen channel | Telegram Bot API (long-polling) | Free |
| Speech-to-text | Whisper via Groq free tier | Free |
| Vision / planning | Google AI Studio (Gemini free tier) | Free |
| Offline fallback | Ollama, local model | Free |
| Clustering | scikit-learn DBSCAN | Free |
| Geospatial data | OpenStreetMap · Overpass · Nominatim | Free |
| Weather | Open-Meteo (keyless) | Free |
| Storage | SQLite | Free |
| Interface | Streamlit + folium | Free |

Total infrastructure cost: **₹0**. That is a design constraint, not an accident — a district disaster cell can deploy this without a procurement cycle.

**Telegram uses long-polling, not webhooks.** No public URL, no tunnel, nothing to fail mid-demo.

---

## Quick start

```bash
git clone https://github.com/balajisabk32-cmd/AEGIS.git && cd AEGIS
```

```bash
python -m venv .venv && .venv\Scripts\Activate.ps1 && pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in your own keys:

```
TELEGRAM_BOT_TOKEN=      # from @BotFather
GEMINI_API_KEY=          # from Google AI Studio
GROQ_API_KEY=            # from console.groq.com
RESPONDER_CHAT_ID=       # chat id that receives dispatches
DEMO_CITY=               # city used to pre-fetch shelters
```

Fetch the shelter and hospital data for your city, once:

```bash
python -m tools.fetch_osm
```

Run everything — bot, orchestrator loop, and commander console:

```bash
python run.py
```

The console opens at `http://localhost:8501`. Message your bot and watch the incident appear.

To replay a simulated SOS surge instead of messaging by hand:

```bash
python -m demo.seed_reports
```

---

## Repository structure

```
aegis/
├── core/           # schema, database, config, LLM provider wrapper
├── agents/         # orchestrator, triage, perception, resource, dispatch
├── bot/            # Telegram long-polling ingest
├── tools/          # OpenStreetMap, weather, distance helpers
├── ui/             # Streamlit commander console + folium map
├── demo/           # seeded SOS firehose for reproducible demos
└── data/           # pre-fetched shelters.json
```

Full engineering breakdown, ownership map, and build schedule: [`PLAN.md`](PLAN.md).

---

## Design decisions worth defending

**Clustering, not deduplication.** DBSCAN was chosen specifically because it finds arbitrarily shaped dense regions *without being told how many incidents exist* — which is exactly the situation during an unfolding disaster.

**Every severity score carries its evidence.** The engine emits a human-readable `severity_reason` alongside the number. A commander can audit why an incident was ranked 8.6 before acting on it. An unauditable dispatch decision is not deployable in public safety.

**Idempotent dispatch.** Thirty reports of one collapsed building produce one dispatch, not thirty.

**Fails soft, by layer.** If vision fails, the text path still works. If the hosted model is rate-limited, a local model takes over. If connectivity drops, the queue drains on reconnect.

**Voice-first is an equity decision.** The people worst affected by a disaster are usually the last reached, because reaching help requires literacy, data, and a working app. A voice note on a messaging app they already have removes all three barriers at once.

---

## Status

Hackathon prototype, built in a 12-hour window. Working end to end; not production-hardened.

Performance figures quoted in the pitch are **measured on a simulated report stream**, not field data — stated as such deliberately.

**Next:** offline store-and-forward queue · multi-responder assignment · shadow-mode pilot alongside an existing district workflow · SMS fallback for zero-data areas.

---

## Team

| | |
|---|---|
| **Balaji** | Orchestration, clustering + severity engine, integration |
| **Nithin** | Perception layer — ingest, speech, vision |
| **Prabanjan** | Geospatial tooling, resource matching, dispatch |
| **Santhosh** | Commander console, simulation, presentation |

---

## References

- UNDRR — *Sendai Framework for Disaster Risk Reduction 2015–2030*
- The Sphere Handbook — *Minimum Standards in Humanitarian Response*
- NDMA India — *National Disaster Management Guidelines*
- Ester, Kriegel, Sander & Xu (1996) — *A Density-Based Algorithm for Discovering Clusters* (DBSCAN), KDD
- Yao et al. (2022) — *ReAct: Synergizing Reasoning and Acting in Language Models*
- Radford et al. (2022) — *Robust Speech Recognition via Large-Scale Weak Supervision* (Whisper)
- Ushahidi — crowdsourced crisis mapping, Haiti 2010

---

## License

MIT — see [`LICENSE`](LICENSE).

The core stays open source deliberately. Public-safety operators will not adopt a black box that makes dispatch decisions; auditability is the product.
