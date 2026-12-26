# Architecture Overview

This document describes the **actual implemented architecture** of AgriSmart AI based directly on the source code in `src/` and `frontend/`.

## 1. High-Level System Diagram

```mermaid
flowchart TD
    Browser["Browser Client (frontend/ SPA)"]
    Static["Flask Static Proxy (GET /, GET /path)"]
    API["Flask REST API Gateway (src/app.py :5000)"]
    Config["Config & Env Loader (src/config.py)"]

    Pred["Inference Service (src/predictor.py)"]
    Advisory["Disease Knowledge Base (src/disease_info.py)"]
    Weather["Weather Service (src/weather_service.py)"]
    Irrig["Irrigation Engine (src/irrigation_service.py)"]
    Sust["Sustainability Engine (src/sustainability_service.py)"]
    Asst["Assistant Service (src/assistant_service.py)"]

    Model["Local Weights File (model/model_weights.pt)"]
    OWM["OpenWeatherMap API"]
    Gemini["Google Gemini REST API"]

    Browser -->|"Static assets"| Static
    Browser -->|"REST JSON / multipart"| API
    API --> Config
    API -->|"POST /predict"| Pred
    Pred -.->|"Load if present"| Model
    API --> Advisory
    API -->|"GET, POST /weather"| Weather
    Weather -->|"HTTPS + 10m cache"| OWM
    API -->|"POST /irrigation"| Irrig
    Irrig -.->|"Fallback live POP"| Weather
    API -->|"POST /sustainability"| Sust
    Sust -.->|"Fallback live weather"| Weather
    API -->|"POST /assistant"| Asst
    Asst -->|"HTTPS generateContent"| Gemini
```

---

## 2. Backend Architecture (`src/`)

| Module | Responsibility | Key Implementation Details |
|---|---|---|
| `src/config.py` | Centralized configuration & constants | Loads `.env` via `python-dotenv`, resolves `MODEL_PATH` (`model_weights.pt` fallback to `model_weights.h5`), resolves `CLASS_NAMES` from `model/model_metadata.json` → `DATASET_PROFILE=icar` → `DEFAULT_CLASS_NAMES`, defines `ErrorCode` constants. |
| `src/app.py` | Flask HTTP gateway & static host | Registers all routes, configures `CORS` (`CORS_ALLOWED_ORIGINS`, default `*`), sets `MAX_CONTENT_LENGTH`, validates multipart image uploads in memory via Pillow, calls `load_model()` once at import/startup, and maps domain exceptions to `{ error, code, status }`. |
| `src/predictor.py` | Model loader & inference runner | Supports `.h5`/`.keras` (TensorFlow), `.pt`/`.pth` (PyTorch via `torch.load(..., weights_only=False)`), and `.onnx` (ONNX Runtime). Verifies output class count vs `CLASS_NAMES`, performs a dummy zero-tensor warm-up, resizes images to target input shape, applies softmax if outputs are logits, and supports optional `ENABLE_DEV_MOCK=true`. |
| `src/disease_info.py` | Static agronomic advisory DB | Dictionary mapping 16 ICAR Rice/Maize classes + 3 legacy Tomato classes to `crop`, `disease_name`, `severity`, `symptoms`, `organic_remedy`, `chemical_remedy`, `prevention`, and `hindi_summary` (currently English text). Falls back to a generic KVK advisory for unmatched labels. |
| `src/weather_service.py` | OpenWeatherMap client & disease risk | Fetches `/data/2.5/weather` and `/data/2.5/forecast` (`units=metric`, `timeout=6.0s`). Computes peak next-24h `pop` from the first 8 forecast slices (never fabricates from humidity). Caches normalized results in memory for `600s` keyed by city or rounded `lat`/`lon`. |
| `src/irrigation_service.py` | Deterministic irrigation rule engine | Pure functions `validate_soil_moisture`, `validate_rain_probability`, and `calculate_irrigation_recommendation`. Evaluates strict thresholds (`rain > 60` → Delay, `soil < 30 & rain < 30` → Irrigate now, else Monitor). Calls `weather_service` (default city `"Ahmedabad"`) when `rain_probability` is omitted. |
| `src/sustainability_service.py` | Stewardship scoring engine | Computes weighted score `round(water_efficiency * 0.60 + weather_adaptation * 0.40)`, clamped to `[0, 100]`. If `rain_probability` or `disease_risk` is omitted and weather lookup fails, falls back internally to `rain_prob = 20` and `disease_risk = "Moderate"`. |
| `src/assistant_service.py` | Context-grounded GenAI advisor | Builds sanitized `[ACTIVE APPLICATION FACTS]` block from request context, runs substring-based prompt-injection/secret-extraction pre-checks, constructs agricultural topic-boundary system instructions (`en`/`hi`/`gu`), caps input (`600` chars) and history (`8` messages), and calls Gemini REST `generateContent` (`timeout=7s`) with one fallback model retry on HTTP `404`/`503`. |

### Module Startup & Request Flow

1. Importing `src/app.py` imports `src/config.py`, which calls `load_dotenv(<repo>/.env)` before service singletons (`weather_service`, `assistant_service`) initialize.
2. `src/app.py` immediately calls `load_model()`. If `MODEL_PATH` does not exist on disk, `_MODEL` remains `None` and the server still starts (reporting `"status": "degraded"` on `/health`, unless `ENABLE_DEV_MOCK=true`).
3. When served by Flask (`python src/app.py`), `GET /` returns `frontend/index.html` for browser clients (or API JSON if `Accept` includes `application/json`), and `GET /<path:path>` serves files from `frontend/`.

---

## 3. Frontend Architecture (`frontend/`)

The frontend is a **zero-build single-page application** written in HTML5, CSS3, and ES6 JavaScript loaded sequentially via `<script>` tags in `frontend/index.html`.

### Script Load Order & Responsibilities

| Layer | Files | Role |
|---|---|---|
| Config & Transport | `js/config.js`, `js/api.js` | Runtime API base URL discovery (`window.__AGRISMART_API_URL__` → `localStorage.agrismart_api_url` → `http://localhost:5000` on local hosts → same-origin), endpoint map, upload limits (5 MB client-side), resilient `fetch` wrappers with error mapping. |
| State & Infrastructure | `js/state.js`, `js/i18n.js`, `js/auth.js`, `js/history.js`, `js/ui.js`, `js/onboarding.js` | Pub/sub `AgriState` store, English-only `AgriI18n` dictionary (`data-i18n` binding), `localStorage`-backed prototype auth/farm profile & demo farmer session, scan history persistence, UI helpers, and 3-step onboarding modal. |
| Active View Components | `js/components/weatherCard.js`, `irrigationCard.js`, `sustainabilityCard.js`, `assistantCard.js`, `dashboard.js`, `myFarm.js`, `cropHealth.js` | Module cards subscribing to `AgriState` and `AgriAuth`. Each companion module includes a CTA button that navigates to the Assistant view with a pre-seeded question. |
| Navigation & Bootstrap | `js/navigation.js`, `script.js` | View switching across `overview`, `my-farm`, `crop-health`, `weather`, `irrigation`, `sustainability`, `assistant`, and `settings`, plus application initialization. |

### Static Assets
- `frontend/assets/farm_hero.jpg` (638×480 RGB), referenced by `frontend/style.css`.
- Google Fonts (`Inter`, `Outfit`) linked in `frontend/index.html`.

---

## 4. Security & Reliability Design Notes

- **Secret isolation**: `OPENWEATHER_API_KEY` and `GEMINI_API_KEY` are read exclusively server-side in Python; no keys exist in `frontend/`.
- **In-memory upload validation**: `/predict` checks field presence, filename extension, empty bytes, max payload size, `PIL.Image.verify()`, decoded format whitelist (`JPEG`, `PNG`, `WEBP`), and minimum `30×30` dimensions without writing uploaded files to disk.
- **Honest unconfigured states**: `/weather` and `/assistant` return HTTP `503 NOT_CONFIGURED` when keys are missing, and `/predict` returns `503 MODEL_NOT_READY` when weights are absent (with `ENABLE_DEV_MOCK=false`).
- **Known areas for future hardening**:
  1. `src/predictor.py` uses `torch.load(..., weights_only=False)`, which executes pickle data if given an untrusted checkpoint.
  2. `CORS_ALLOWED_ORIGINS` defaults to `*`; restrict it to trusted origins in production.
  3. `frontend/js/auth.js` is client-side-only (`localStorage`); it provides no real server-side authentication or multi-tenant isolation.
  4. Frontend components build templates via `innerHTML` across several modules; review interpolated external strings against XSS if exposing publicly.
  5. `src/predictor.py` scales images by `/ 255.0` without applying the ImageNet mean/std normalization used in `scripts/train_icar_model.py` and `notebooks/Train_ICAR_Rice_Maize_Model.ipynb`.
  6. `src/weather_service.py` cache is per-process in memory (not shared across multiple Gunicorn workers).
  7. `src/app.py` line 543 retains a legacy `water_used_liters` fallback (`soil_moisture = 40.0`) on `/sustainability`, and `src/sustainability_service.py` defaults to `rain_prob=20` / `disease_risk="Moderate"` if live weather lookup fails when those fields are omitted.
  8. `src/assistant_service.py` prompt-injection pre-filter relies on lowercase substring matching; primary defense remains the system instruction and server-side secret isolation.
