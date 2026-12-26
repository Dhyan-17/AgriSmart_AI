# API Documentation

Base URL (local default): `http://localhost:5000`

All JSON error responses follow a standardized envelope produced by `make_error_response()` in `src/app.py`:

```json
{
  "error": "Human-readable message",
  "code": "MACHINE_READABLE_CODE",
  "status": 400
}
```

Global Flask error handlers also cover:
- `404 NOT_FOUND`
- `405 METHOD_NOT_ALLOWED`
- `413 FILE_TOO_LARGE` (when request exceeds `MAX_FILE_SIZE_BYTES`, default `10 MB`)
- `500 INTERNAL_ERROR`

---

## 1. `GET /`

Serves `frontend/index.html` when present and `application/json` is not in the `Accept` header. Otherwise returns service metadata:

```json
{
  "service": "AgriSmart AI Backend",
  "status": "online",
  "version": "1.0.0",
  "endpoints": {
    "GET /": "Frontend Web Application / API status",
    "GET /health": "Real-time backend and model readiness status",
    "POST /predict": "Crop disease prediction (multipart/form-data: 'image')",
    "POST /irrigation": "Smart irrigation advisory (JSON)",
    "GET, POST /weather": "Real weather intelligence & crop disease risk (OpenWeatherMap)",
    "POST /sustainability": "Farm sustainability metric (JSON)",
    "POST /assistant": "GenAI multilingual farmer assistant (JSON)"
  }
}
```

## 2. `GET /<path:path>`

Serves static files from `frontend/` (e.g., `/style.css`, `/script.js`, `/js/config.js`, `/assets/farm_hero.jpg`). Returns `404 NOT_FOUND` if the file does not exist.

---

## 3. `GET /health`

Returns real-time server and model readiness without running dummy inference.

**Response `200 OK`**:
```json
{
  "status": "ok",
  "model_loaded": true,
  "model_path": "model/model_weights.pt",
  "framework": "pytorch",
  "input_shape": [224, 224, 3],
  "num_classes": 16,
  "version": "1.0.0"
}
```

When no weights file is loaded and `ENABLE_DEV_MOCK=false`, `status` is `"degraded"`, `model_loaded` is `false`, `framework` is `null`, and an explanatory `message` field is included.

---

## 4. `POST /predict`

Classifies a crop leaf image and attaches advisory data from `src/disease_info.py`.

- **Content-Type**: `multipart/form-data`
- **Form field**: `image` (required)
- **Allowed extensions / PIL formats**: `.jpg`, `.jpeg`, `.png`, `.webp` (`JPEG`, `PNG`, `WEBP`)
- **Constraints**: Non-empty, minimum `30×30` pixels, server limit `MAX_FILE_SIZE_BYTES` (default `10 MB`; note frontend enforces `5 MB`).

**Response `200 OK`**:
```json
{
  "class_label": "Maize_Turcicum_Leaf_Blight",
  "confidence": 0.892,
  "advisory": {
    "crop": "Maize",
    "disease_name": "Turcicum Leaf Blight / Northern Corn Leaf Blight",
    "pathogen_type": "Fungal (Exserohilum turcicum)",
    "severity": "High",
    "symptoms": "Long, elliptical, grayish-green or tan cigar-shaped lesions measuring up to 15 cm long.",
    "organic_remedy": "Spray bio-fungicide Bacillus subtilis @ 5 g/L at knee-high stage.",
    "chemical_remedy": "Spray Azoxystrobin 18.2% + Difenoconazole 11.4% SC @ 1 ml/L or Propiconazole @ 1 ml/L.",
    "prevention": "Use certified resistant hybrids; maintain proper plant density to reduce canopy humidity.",
    "hindi_summary": "Turcicum Leaf Blight in Maize: Long elliptical cigar-shaped lesions on leaves. Spray Azoxystrobin or Propiconazole, and use certified resistant hybrids."
  }
}
```

*(When `ENABLE_DEV_MOCK=true` and no model weights file exists, the response includes `"is_mock": true`.)*

**Errors**:
| HTTP | `code` | Cause |
|---:|---|---|
| `400` | `MISSING_FILE` | Missing `image` field or empty filename |
| `413` | `FILE_TOO_LARGE` | Image exceeds `MAX_FILE_SIZE_BYTES` |
| `415` | `INVALID_FILE_TYPE` | Disallowed file extension or decoded image format |
| `422` | `INVALID_IMAGE` | Empty bytes, corrupt/undecodable file, or dimensions `< 30×30` |
| `500` | `MODEL_CONFIGURATION_ERROR` | Model output count does not match `CLASS_NAMES` or warmup failed |
| `500` | `MODEL_OUTPUT_ERROR` | Non-finite or out-of-range confidence |
| `500` | `PREDICTION_FAILED` / `INTERNAL_ERROR` | Runtime inference failure |
| `503` | `MODEL_NOT_READY` | No trained model loaded and `ENABLE_DEV_MOCK=false` |

---

## 5. `GET, POST /weather`

Returns live current conditions, peak next-24-hour precipitation probability, and rule-based foliar disease risk via OpenWeatherMap.

- **Query parameters (`GET`)** or **JSON body (`POST`)**:
  - `city` (string, 1–80 chars; rejects `< > ; $ { } \ /`) **or**
  - `lat` (`-90..90`) and `lon` (`-180..180`)
  - `refresh` (optional boolean; `true`/`1` bypasses the 10-minute in-memory cache)

**Response `200 OK`**:
```json
{
  "location": {
    "name": "Ahmedabad",
    "country": "IN",
    "lat": 23.0258,
    "lon": 72.5873
  },
  "current": {
    "temperature_c": 31.2,
    "humidity_percent": 62,
    "condition": "Clouds",
    "description": "Scattered clouds",
    "icon": "03d",
    "wind_kph": 12.6
  },
  "forecast": {
    "rain_probability_24h": 40,
    "forecast_available": true,
    "window_hours": 24
  },
  "risk": {
    "level": "Low",
    "reason": "Low weather risk: Moderate humidity (62%) and low rain chance (40%) are currently unfavorable for rapid foliar disease spread."
  },
  "updated_at": "2026-09-13T12:00:00+00:00",
  "cached": false
}
```

**Disease risk rules (`src/weather_service.py`)**:
- `High`: `humidity_percent >= 75` AND `rain_probability_24h >= 60`
- `Moderate`: `humidity_percent >= 70` OR `rain_probability_24h >= 50` OR (`20.0 <= temperature_c <= 30.0` AND `humidity_percent >= 65`)
- `Low`: all other conditions

**Errors**:
| HTTP | `code` | Cause |
|---:|---|---|
| `400` | `MISSING_LOCATION` | Neither `city` nor `lat`+`lon` provided |
| `400` | `INVALID_LOCATION` | Empty/long/invalid city name or invalid/out-of-range coordinates |
| `404` | `LOCATION_NOT_FOUND` | OpenWeatherMap returned 404 |
| `429` | `RATE_LIMITED` | OpenWeatherMap returned 429 |
| `502` | `INVALID_API_KEY` | OpenWeatherMap returned 401 |
| `503` | `NOT_CONFIGURED` | `OPENWEATHER_API_KEY` is missing |
| `503` | `WEATHER_UNAVAILABLE` | Timeout, network error, invalid temperature payload, or upstream 5xx |
| `500` | `WEATHER_ERROR` | Unexpected error |

---

## 6. `POST /irrigation`

Computes a deterministic irrigation recommendation from soil moisture and 24-hour rain probability.

**Request JSON**:
```json
{
  "soil_moisture": 25.0,
  "rain_probability": 20,
  "city": "Ahmedabad",
  "lat": null,
  "lon": null
}
```
- `soil_moisture` (**required**): numeric `0.0–100.0`
- `rain_probability` (optional): `0–100` integer/percent. *Note*: if passed as a Python `float` in `0.0..1.0` (e.g., `0.65`), `validate_rain_probability` interprets it as a fraction and scales it by `100` (`65%`).
- `city` / `lat` / `lon` (optional): used to query `weather_service` when `rain_probability` is omitted (defaults to `"Ahmedabad"`).

**Decision rules (`src/irrigation_service.py`)**:
1. `rain_probability_24h > 60` → `"Delay irrigation"` (`decision: "delay_irrigation"`)
2. `soil_moisture < 30` AND `rain_probability_24h < 30` → `"Irrigate now"` (`decision: "irrigate_now"`)
3. Otherwise → `"Monitor"` (`decision: "monitor"`)

**Response `200 OK`**:
```json
{
  "recommendation": "Irrigate now",
  "decision": "irrigate_now",
  "soil_moisture": 25.0,
  "rain_probability_24h": 20,
  "rule": "Soil moisture (25.0%) is below 30% and rain probability (20%) is below 30%.",
  "reason": "Soil moisture is 25.0%, which is below the 30% threshold, and next-24h rain probability is 20%, which is below 30%. Immediate root zone irrigation is recommended.",
  "action": "Irrigation recommended",
  "location": "Provided Forecast"
}
```

**Errors**:
| HTTP | `code` | Cause |
|---:|---|---|
| `400` | `INVALID_REQUEST` | Body is not a JSON object |
| `400` | `MISSING_FIELD` | `soil_moisture` omitted |
| `400` | `INVALID_INPUT` | Non-numeric, `NaN`/`Inf`, or out-of-range soil moisture / rain probability |
| `503` | `WEATHER_UNAVAILABLE` | `rain_probability` omitted and live weather/forecast unavailable |
| `500` | `IRRIGATION_ERROR` | Unexpected error |

---

## 7. `POST /sustainability`

Computes a rule-based agronomic stewardship score (`0–100`) combining `water_efficiency` (60%) and `weather_adaptation` (40%).

**Request JSON**:
```json
{
  "soil_moisture": 35.0,
  "rain_probability": 75,
  "recommendation": "Delay irrigation",
  "disease_risk": "Low",
  "city": "Ahmedabad",
  "lat": null,
  "lon": null
}
```
- `soil_moisture` (**required**): `0.0–100.0`. *(Legacy compatibility note: if `soil_moisture` is omitted and `water_used_liters` is present, `src/app.py` substitutes `40.0`.)*
- `rain_probability`, `disease_risk`, `recommendation`, `city`, `lat`, `lon`: optional. If `rain_probability` or `disease_risk` is omitted and weather lookup fails, `src/sustainability_service.py` falls back internally to `rain_prob = 20` and `disease_risk = "Moderate"`.

**Component Scoring**:
- **Water Efficiency (60%)**: `Delay irrigation` = `95`; `Monitor` (`30–60%` = `85`, `>60%` = `65`, `<30%` = `75`); `Irrigate now` = `75`.
- **Micro-Climate Adaptation (40%)**: `Low` = `90`, `Moderate`/default = `70`, `High` = `50`.
- **Ratings**: `>= 80` `Excellent`, `>= 60` `Good`, `>= 40` `Fair`, `< 40` `Needs Improvement`.

**Response `200 OK`**:
```json
{
  "score": 93,
  "rating": "Excellent",
  "category": "Excellent",
  "breakdown": {
    "water_efficiency": 95,
    "weather_adaptation": 90
  },
  "weights": {
    "water_efficiency": 0.6,
    "weather_adaptation": 0.4
  },
  "metrics": {
    "soil_moisture": 35.0,
    "rain_probability_24h": 75,
    "recommendation": "Delay irrigation",
    "disease_risk": "Low"
  },
  "reasons": [
    "Water conservation: Postponing irrigation ahead of forecast rainfall (75%) prevents runoff and preserves water.",
    "Favorable micro-climate: Low foliar disease risk reduces the need for synthetic fungicide applications."
  ],
  "suggestion": "Rely on upcoming natural precipitation to replenish root zone moisture without pumping.",
  "indicator_type": "Rule-based Agronomic Stewardship Score"
}
```

**Errors**: `400 INVALID_REQUEST`, `400 MISSING_FIELD`, `400 INVALID_INPUT`, `500 SUSTAINABILITY_ERROR`.

---

## 8. `POST /assistant`

Dispatches a farmer question with structured application context to the Google Gemini `generateContent` REST endpoint.

**Request JSON**:
```json
{
  "message": "Why should I delay irrigation today?",
  "language": "en",
  "history": [
    { "role": "user", "content": "Hello" },
    { "role": "assistant", "content": "Hello! How can I help your farm today?" }
  ],
  "context": {
    "farmer": { "name": "Farmer Name", "farm_name": "Farm", "state": "Gujarat", "district": "Ahmedabad" },
    "crop": { "name": "Rice", "growth_stage": "Vegetative" },
    "diagnosis": { "class_label": "Rice_Brown_Spot", "confidence": 0.87, "advisory": {} },
    "weather": { "city": "Ahmedabad", "temperature": 29.5, "humidity": 82, "rain_probability_24h": 70, "disease_risk": "High" },
    "irrigation": { "soil_moisture": 35, "recommendation": "Delay irrigation", "reason": "Rain expected" },
    "sustainability": { "score": 85, "rating": "Excellent", "breakdown": { "water_efficiency": 95, "weather_adaptation": 70 } }
  }
}
```
- `message` (**required**, max `600` chars). *(Legacy support: if omitted and `class_label` is passed, synthesizes a question and wraps `class_label`/`confidence` into `context.diagnosis`.)*
- `language` (optional): `"en"` (default), `"hi"`, or `"gu"`. Other values normalize to `"en"`.
- `history` (optional): up to last `8` entries processed, each `content` truncated to `500` chars.

**Response `200 OK`**:
```json
{
  "response": "...",
  "reply": "...",
  "language": "en",
  "grounded_modules": ["farmer", "crop", "diagnosis", "weather", "irrigation", "sustainability"],
  "model_provider": "google-gemini-3.5-flash-lite"
}
```
*(When Gemini returns `promptFeedback.blockReason` with no candidates, `reply` is omitted and a safe safety-guideline message is returned in `response`.)*

**Errors**:
| HTTP | `code` | Cause |
|---:|---|---|
| `400` | `INVALID_REQUEST` | Body is not a JSON object |
| `400` | `EMPTY_MESSAGE` | Missing or whitespace-only `message` |
| `400` | `MESSAGE_TOO_LONG` | `message` exceeds `600` characters |
| `429` | `RATE_LIMITED` | Gemini returned HTTP 429 |
| `502` | `AI_PROVIDER_ERROR` | Gemini HTTP 400/403/5xx, network failure, or unparseable response |
| `503` | `NOT_CONFIGURED` | `GEMINI_API_KEY` is missing |
| `504` | `TIMEOUT` | Request timed out (`7s`) |
| `500` | `ASSISTANT_ERROR` | Unexpected error |
