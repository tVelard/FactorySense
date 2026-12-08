# FactorySense

Real-time industrial machine monitoring prototype on Docker Compose: simulated sensors send vibration, temperature and pressure readings, the backend detects threshold breaches, and a live dashboard shows measurements and alerts. Horizontally scalable behind an nginx load balancer.

| Service | Role | Scalable |
|---|---|---|
| `load-balancer` | nginx, single entry point, spreads load across `frontend` and `backend` replicas | no |
| `frontend` | Node/Express dashboard: live measurements, charts, alerts | yes |
| `backend` | FastAPI: ingestion, threshold detection, alerts, WebSocket | yes |
| `sensor-simulator` | Simulates 3 machines, one of which slowly drifts | yes |
| `telemetry-db` | InfluxDB: telemetry time series | no |
| `alerts-db` | PostgreSQL: alerts, shared by every backend replica | no |

Non-scalable services hold state (databases) or are the single entry point.

## Architecture

```mermaid
flowchart LR
    SIM["sensor-simulator ×N"] -->|"POST /telemetry<br/>X-API-Key header"| LB8000
    subgraph LB["load-balancer (nginx)"]
        LB3000[":3000<br/>public"]
        LB8000[":8000<br/>localhost only"]
    end
    LB8000 -->|"round-robin<br/>(Docker DNS)"| BE["backend ×N<br/>FastAPI"]
    BE -->|"write / query<br/>time series"| INF[("telemetry-db<br/>InfluxDB")]
    BE -->|"INSERT alert<br/>+ pg_notify('alerts')"| PG[("alerts-db<br/>PostgreSQL")]
    PG -.->|"LISTEN alerts<br/>(every replica)"| BE
    U["Browser"] -->|"HTTP + WebSocket /ws"| LB3000
    LB3000 --> FE["frontend ×N<br/>Node/Express"]
    FE -->|"REST /machines, /alerts,<br/>/telemetry/history"| LB8000
    FE -->|"WebSocket /ws/alerts<br/>(relayed to browsers)"| LB8000
```

The browser only talks to the frontend, never directly to the backend.

## How alerts work

Every reading is compared to thresholds (defined in `backend/app/config.py`):

| Sensor | Warning | Critical |
|---|---|---|
| Vibration | 4 mm/s | 6 mm/s |
| Temperature | 70 °C | 85 °C |
| Pressure | 8 bar | 10 bar |

```mermaid
flowchart LR
    R["Reading"] --> T{"Above a<br/>threshold?"}
    T -->|no| N["normal:<br/>stored only"]
    T -->|yes| S{"Severity higher than<br/>the active alert?"}
    S -->|"no (same level)"| N2["no new alert<br/>(anti-spam)"]
    S -->|"yes (none → warning → critical)"| A["alert stored in PostgreSQL<br/>+ pushed live to dashboards"]
    A --> K["active until acknowledged<br/>from the dashboard"]
```

For the demo, the first machine of each simulator drifts slowly: a **vibration warning after about 1 min 40 s** and a **vibration critical around 3 min 20 s** after start. The other machines stay normal.

A machine with no reading for 30 seconds is shown as **Offline** on the dashboard (failed sensor, or simulator stopped after a scale-down). It goes back to normal as soon as a new reading arrives.

## Getting started

Requires Docker (Compose v2).

```bash
cp .env.example .env          # then set your own passwords and API key
docker compose up -d --build
```

- Dashboard: http://localhost:3000
- API and interactive docs: http://localhost:8000/docs (local machine only)

Stop: `docker compose down`. Also wipe the data: `docker compose down -v`.

## Tests

The tests use fake data to check that the sensor → alert → dashboard chain works:

| File | What it tests |
|---|---|
| `backend/tests/test_analysis.py` | Detection: a value is classified normal / warning / critical, and an alert is only re-raised when severity increases |
| `backend/tests/test_alerts_api.py` | End-to-end API: a normal reading creates no alert, a critical one creates an alert that can be acknowledged, a request without API key is rejected (`401`) |
| `backend/tests/test_alerts_db.py` | Alert storage in PostgreSQL: create, search, filters, acknowledge (writes are rolled back after each test) |
| `backend/tests/test_ws.py` | Backend WebSocket broadcast: alerts reach every connected client, a disconnected client is removed |
| `frontend/test/ws-relay.test.js` | Frontend relay: a critical reading sent to the backend reaches the frontend WebSocket live, as for a browser |

The relay test sends a fake machine (`ws-test-…`) with the current time: it shows up on the dashboard after a reload, then goes offline. API tests use an old timestamp, so their machines do not show up.

The stack must be running.

```bash
set -a; . ./.env; set +a      # load .env variables into the shell

# backend
cd backend
pip install -r requirements-dev.txt
python -m pytest tests/ -v
cd ..

# frontend WebSocket relay
docker compose exec -e BACKEND_URL=http://load-balancer:8000 -e SENSOR_API_KEY frontend node test/ws-relay.test.js
```

## Scalability

```bash
docker compose up -d --scale backend=3 --scale frontend=2 --scale sensor-simulator=3
```

- nginx discovers new replicas automatically through Docker DNS and spreads requests across them.
- The backend keeps no local state: readings live in InfluxDB and alerts in PostgreSQL, so any replica can serve any request.
- An alert created by one replica is broadcast to all others through PostgreSQL `LISTEN/NOTIFY`, so every dashboard receives it.

Check that load is spread (the `X-Upstream` header gives the replica that answered):

```bash
for i in $(seq 9); do curl -sI localhost:8000/health | grep -i x-upstream; done | sort | uniq -c
```

Back to one replica: `docker compose up -d --scale backend=1 --scale frontend=1 --scale sensor-simulator=1`

## Security

- **Authenticated sensors:** `POST /telemetry` requires the `X-API-Key` header (constant-time comparison), otherwise `401`.
- **Reduced network surface:** only port 3000 is exposed. The API (8000) and PostgreSQL (5432) only listen on `127.0.0.1`, and InfluxDB is not exposed.
- **Secrets out of the code:** they live in `.env`, which is not versioned. Compose refuses to start if a variable is missing.
- **Validated input:** Pydantic schemas, regex on InfluxDB query parameters (anti-injection), parameterized SQL.

## Technical choices

| Need | Tool | Why |
|---|---|---|
| Telemetry | InfluxDB | Time-series database, built for heavy writes and time-range queries |
| Alerts | PostgreSQL | Alerts change state (active → acknowledged); shared database across replicas |
| Load balancing | nginx | Follows `--scale` without restart and handles WebSockets |
| API | FastAPI | Built-in input validation, native WebSocket, auto docs on `/docs` |
| Dashboard | Node/Express + Chart.js | The browser only talks to the frontend, never to the backend |
| Orchestration | Docker Compose | Healthchecks: each service waits for its dependencies |

## Known limitations

- No dashboard authentication, and a single API key shared by all sensors.
- No TLS between services and no encryption at rest.
- InfluxDB, PostgreSQL and nginx remain single instances.
- An alert stays active until manually acknowledged, even if the reading goes back to normal.
- A machine that appears after the page has loaded only shows up after a reload.
- If InfluxDB goes down after startup, readings are rejected and no new alerts are raised.

## Repository layout

| Folder | Content |
|---|---|
| `backend/` | FastAPI service (`app/`) and its tests (`tests/`) |
| `frontend/` | Express server, EJS view, static dashboard assets, relay test |
| `sensor-simulator/` | Machine simulator |
| `load-balancer/` | nginx configuration |
| `alerts-db/` | PostgreSQL alert schema, applied on first start |
| `presentation/` | Defense slides |
