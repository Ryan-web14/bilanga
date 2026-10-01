# BILANGA

Precision agriculture platform for the Republic of Congo, combining IoT sensing with machine learning diagnosis. Field devices stream soil and climate measurements, two model families turn them into a crop health diagnosis, and the platform returns actionable recommendations to the grower from a browser.

Crops covered: **tomato** and **cassava**.

## The problem

Congo has close to 10 million hectares of arable land, yet agriculture accounts for roughly 5% of GDP while employing about 40% of the working population, and the country depends heavily on food imports. Growers decide by eye, without objective data, and detect disease too late. Existing precision agriculture products are expensive, assume reliable connectivity, and are poorly adapted to local crops.

BILANGA targets that gap: real-time monitoring plus AI diagnosis plus recommendations, usable by small and large farms alike from a plain browser.

## System

Three components, deployed independently:

```
ESP32 field device
  soil moisture, air humidity, temperature,
  light, pH, N / P / K
        │
        │  shared-key auth, HTTP
        ▼
Spring Boot backend  ──────────►  FastAPI inference service
  ingestion, plausibility checks        tabular model  (soil / climate)
  probe health, persistence             vision models  (leaf disease, TFLite)
  diagnosis orchestration
  alerts, recommendations
        │
        ▼
  PostgreSQL
```

### Backend (Spring Boot 4.1, Java 25)

A pure REST API acting as the central orchestrator: it receives measurements, validates them, persists them, enforces security, and calls the inference service. 517 Java files across 31 controllers, 40 JPA entities and 32 Flyway migrations.

Domain modules:

| Module | Role |
|---|---|
| `iot` | Device registry, measurement ingestion, probe health |
| `diagnosis` | Diagnosis orchestration and the inference-service client |
| `farm` | Farms, plots, crops |
| `harvest` | Harvest records |
| `intervention` | Field interventions |
| `knowledge` | Agronomic reference values and thresholds |
| `weather` | Weather data |
| `notification` | Alerts and messaging |
| `organization` | Multi-tenant organisation model |
| `overview` | Dashboard aggregation |
| `audit`, `security`, `idempotency`, `generator` | Cross-cutting infrastructure |

### Inference service (FastAPI, Python)

Four routes: `/predict/soil` for the tabular model, `/predict/vision` and `/predict/vision-b64` for leaf-image disease detection, and `/health`.

Models are served as **TFLite** rather than full TensorFlow. Vision inference answers in about 1.3 s warm, where full TensorFlow would have approached the platform's 30 s request cutoff, and `tensorflow-cpu` keeps the deployment under the 500 MB slug limit.

**Confidence degradation is the design decision worth noting.** When a measurement is missing, the service imputes it but penalises the returned confidence, with a floor at 0.4 times the raw probability. A single imputed value is enough to drop a prediction below the 0.60 reliability threshold. The backend reads only the degraded value, and that is what decides whether an alert is raised. The system prefers to stay silent rather than alert on a number it fabricated.

The raw model probability is still returned separately, so the penalty is auditable rather than hidden.

### Field device (ESP32)

Firmware plus a Wokwi simulation of the full sensor rig, so the ingestion path can be exercised end to end without hardware. A frozen probe is detected, flips sensor health to failed, and inhibits diagnosis rather than feeding a stale reading into the model.

Unknown device identifiers are auto-registered on first measurement and attached to a plot, which makes simulation practical without an admin token. The behaviour is config-gated:

```yaml
bilanga.ingest.auto-register:
  enabled: true
  plot-id:                   # empty: most recently created plot
  device-name-prefix: "Boîtier auto"
```

## Stack

| | |
|---|---|
| Backend | Spring Boot 4.1, Java 25 |
| Database | PostgreSQL, Flyway (32 migrations) |
| Cache | Redis, Caffeine |
| Security | JWT, Spring Security, RBAC |
| Mapping | MapStruct |
| API docs | SpringDoc OpenAPI |
| Inference | FastAPI, TensorFlow Lite, scikit-learn, Pillow |
| Device | ESP32, Wokwi simulation |

## Running locally

```bash
git clone https://github.com/Ryan-web14/bilanga.git
cd bilanga
docker compose up -d
./mvnw spring-boot:run
```

Requires JDK 25 and a Docker daemon. API documentation is at `/swagger-ui.html` once running.

The inference service runs separately:

```bash
cd docs/ml-service
pip install -r requirements.txt
uvicorn main:app --reload
```

Pin the scikit-learn version that produced the `.pkl` artifacts. A version mismatch warns, then fails outright past a major gap, at startup, in production.

## Method

Built on a **spiral model** rather than agile. The project carried heavy technical uncertainty: IoT integration, model reliability, and communication between heterogeneous components. The spiral places risk handling at the centre of each cycle, so the risky pieces were prototyped and validated before the rest was built on top. Agile's continuous delivery to a customer did not apply here, as there was no customer in the loop.

## Repository layout

```
src/main/java/com/sni/bilanga/   backend
src/main/resources/db/migration/ Flyway migrations
docs/ml-service/                 FastAPI inference service
docs/wokwi/                      ESP32 firmware and simulation
docs/                            architecture and API specifications
scripts/seed-demo.py             demonstration data
compose.yaml                     local infrastructure
```

`docs/ARCHITECTURE.md` holds the exhaustive technical map: modules, flows, pivot classes, endpoints, and the table-by-table schema. The Flyway migrations remain the source of truth for the schema.
