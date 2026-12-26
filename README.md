# AgriSmart AI

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0%2B-green.svg)](https://flask.palletsprojects.com/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-red.svg)](https://pytorch.org/)
[![License](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)

**AgriSmart AI** is an agricultural decision-support web application combining a Flask REST backend, a zero-build vanilla HTML/CSS/JS dashboard, a PyTorch/TensorFlow/ONNX crop disease inference interface targeting 16 rice and maize classes, OpenWeatherMap weather intelligence, deterministic irrigation and sustainability rule engines, and a Google Gemini-powered farming assistant.

> **Important Status Notice**  
> Trained model weights are **not bundled** in this repository. The official ICAR-IASRI Rice & Maize image dataset requires authenticated access through the Government of India AIKosh portal. Until you place trained weights at `model/model_weights.pt` (or configure `MODEL_PATH`), `/health` reports `"status": "degraded"` and `/predict` honestly returns HTTP `503 MODEL_NOT_READY`. See [docs/MODEL_CARD.md](docs/MODEL_CARD.md) for details.

---

## Features Implemented

1. **Crop Disease Detection (`POST /predict`, `src/predictor.py`, `src/disease_info.py`)**
   - In-memory upload validation for `.jpg`, `.jpeg`, `.png`, and `.webp` images (minimum `30×30` pixels; 10 MB server limit, 5 MB client-side check).
   - Supports loading PyTorch (`.pt`, `.pth`), TensorFlow/Keras (`.h5`, `.keras`), or ONNX (`.onnx`) models and warms up at startup.
   - Configured by default for the 16-class ICAR-IASRI Rice & Maize taxonomy (with a fallback legacy list when `DATASET_PROFILE` is changed and `model/model_metadata.json` is absent).
   - Attaches structured advisory information (symptoms, severity, organic care, chemical care, prevention) from `src/disease_info.py`.

2. **Weather Intelligence (`GET, POST /weather`, `src/weather_service.py`)**
   - Fetches current weather and 5-day / 3-hour forecasts from OpenWeatherMap (`units=metric`).
   - Extracts peak next-24-hour precipitation probability (`pop` across the first 8 three-hour slices; never fabricated from humidity).
   - Caches responses in memory for 10 minutes (`600 s`) and evaluates a rule-based foliar disease risk level (`Low`, `Moderate`, `High`).
   - Returns HTTP `503 NOT_CONFIGURED` if `OPENWEATHER_API_KEY` is unset.

3. **Smart Irrigation Advisory (`POST /irrigation`, `src/irrigation_service.py`)**
   - Deterministic rule engine based on root-zone soil moisture (`0–100%`) and next-24h rain probability:
     - `rain_probability_24h > 60` → **Delay irrigation**
     - `soil_moisture < 30` and `rain_probability_24h < 30` → **Irrigate now**
     - Otherwise → **Monitor**
   - Accepts `rain_probability` directly or fetches live forecast data for `city` (defaulting to `"Ahmedabad"`) or `lat`/`lon`.

4. **Farm Sustainability Indicator (`POST /sustainability`, `src/sustainability_service.py`)**
   - Weighted 60/40 rule-based agronomic stewardship score (`0–100`):
     - `Water Efficiency` (60% weight) + `Micro-Climate Adaptation` (40% weight).
   - Rated as `Excellent` (>= 80), `Good` (>= 60), `Fair` (>= 40), or `Needs Improvement` (< 40).
   - Intended as an agronomic indicator, not a certified carbon audit.

5. **Grounded Farmer Assistant (`POST /assistant`, `src/assistant_service.py`)**
   - Pure server-side HTTPS REST integration with Google Gemini (`generateContent`) — no heavy GenAI SDK dependency and no API keys in client-side code.
   - Grounds user questions (max 600 chars, bounded history of last 8 messages) in supplied farm context (`farmer`, `crop`, `diagnosis`, `weather`, `irrigation`, `sustainability`).
   - Includes a keyword-based prompt-injection / secret-extraction pre-filter and system instructions enforcing agricultural topic boundaries, honest `[NOT AVAILABLE]` handling, and confidence-vs-accuracy distinction.
   - Defaults to model `gemini-3.5-flash-lite` (fallback `gemini-3.6-flash` on HTTP 404/503), configurable via `GEMINI_MODEL`.
   - Backend accepts `language` values `"en"` (default), `"hi"`, or `"gu"`; the frontend UI itself is English-only.

6. **Web Dashboard (`frontend/`)**
   - Single-page interface built with semantic HTML5, CSS3, and modular ES6 JavaScript (no bundler or build step required).
   - Views: Dashboard Overview, My Farm Profile, Crop Health, Weather Intelligence, Smart Irrigation, Sustainability, Farmer AI Assistant, and Settings.
   - Uses client-side `localStorage` for prototype session/onboarding state (including a demo farmer session).

### Explicitly Not Implemented
This repository does **not** include IoT sensor ingestion, autonomous multi-agent workflows, crop recommendation, yield prediction, marketplace/e-commerce, farm finance/insurance, inventory tracking, social/community features, GPS navigation, speech-to-text, or server-side user authentication/database persistence.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.10+ (tested on 3.13.7), Flask, Flask-CORS, Gunicorn, Pillow, NumPy, Requests, python-dotenv |
| **ML Inference** | PyTorch & TorchVision (default); optional TensorFlow/Keras or ONNX Runtime support in `src/predictor.py` |
| **Frontend** | HTML5, CSS3, Vanilla ES6 JavaScript (`localStorage` state) |
| **External APIs** | OpenWeatherMap API, Google Gemini REST API |

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/VedPatel41/AgriSmart-AI.git
cd AgriSmart-AI

# 2. Create and activate a virtual environment
python -m venv venv
# Windows (PowerShell):
venv\Scripts\Activate.ps1
# Linux / macOS:
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment variables
cp .env.example .env
# Edit .env to add OPENWEATHER_API_KEY and GEMINI_API_KEY (and optional GEMINI_MODEL)

# 5. Start the Flask server (serves both API and frontend on port 5000)
python src/app.py
```

Open `http://localhost:5000` in your browser. (You can also serve `frontend/` separately on another port; `frontend/js/config.js` defaults `localhost` API calls to `http://localhost:5000`.)

For production deployment with Gunicorn, dataset download/training instructions, and full test commands, see [docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md).

---

## Project Structure

```text
AgriSmart-AI/
├── .env.example                       # Environment template (placeholders only)
├── .gitignore                         # Excludes .env, venv, caches, data, model weights
├── CHANGELOG.md                       # Release notes
├── CONTRIBUTING.md                    # Contribution guidelines
├── LICENSE                            # MIT License
├── README.md                          # Project overview (this file)
├── requirements.txt                   # Core Python dependencies
├── docs/
│   ├── API_DOCUMENTATION.md           # Verified REST API contracts & error codes
│   ├── ARCHITECTURE.md                # System design, data flow & known limitations
│   ├── MODEL_CARD.md                  # EfficientNet-B0 16-class spec & AIKosh dataset guide
│   └── SETUP_GUIDE.md                 # Local, Gunicorn, Colab training & testing guide
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   ├── assets/
│   │   └── farm_hero.jpg
│   └── js/
│       ├── api.js
│       ├── auth.js
│       ├── config.js
│       ├── history.js
│       ├── i18n.js
│       ├── navigation.js
│       ├── onboarding.js
│       ├── state.js
│       ├── ui.js
│       └── components/
│           ├── assistantCard.js
│           ├── cropHealth.js
│           ├── dashboard.js
│           ├── irrigationCard.js
│           ├── myFarm.js
│           ├── sustainabilityCard.js
│           └── weatherCard.js
├── model/
│   ├── .gitkeep                       # Place trained model_weights.pt here
│   └── model_metadata.json            # 16-class taxonomy & baseline run metadata
├── notebooks/
│   └── Train_ICAR_Rice_Maize_Model.ipynb
├── scripts/
│   ├── download_icar_data.py
│   ├── train_icar_model.py
│   ├── test_assistant_grounding.py
│   ├── test_part5_final.js
│   ├── test_prompt6_boundary.py
│   ├── test_prompt7_sustainability.py
│   └── test_prompt8_assistant.py
└── src/
    ├── app.py
    ├── assistant_service.py
    ├── config.py
    ├── disease_info.py
    ├── irrigation_service.py
    ├── predictor.py
    ├── sustainability_service.py
    ├── weather_service.py
    └── test_*.py                      # Unit & integration test suites
```

---

## API Overview

| Endpoint | Method(s) | Description |
|---|---|---|
| `/` | `GET` | Serves `frontend/index.html` (or JSON status when `Accept: application/json`) |
| `/<path:path>` | `GET` | Serves static assets from `frontend/` |
| `/health` | `GET` | Backend readiness, model load status, framework, input shape, class count |
| `/predict` | `POST` | Multipart `image` leaf upload → `{ class_label, confidence, advisory }` |
| `/weather` | `GET`, `POST` | Weather by `city` or `lat`/`lon`, 24h peak rain probability, disease risk |
| `/irrigation` | `POST` | Soil moisture + rain probability (provided or live) → deterministic decision |
| `/sustainability` | `POST` | 60/40 agronomic stewardship score (`0–100`), breakdown, reasons, suggestion |
| `/assistant` | `POST` | Grounded Google Gemini conversational advisory |

Full request/response schemas and error codes are documented in [docs/API_DOCUMENTATION.md](docs/API_DOCUMENTATION.md).

---

## Running Tests

Standalone unit tests (no server or API keys required):

```bash
python -m unittest src/test_irrigation.py src/test_sustainability.py src/test_weather.py src/test_assistant.py src/test_assistant_e2e.py src/test_gemini_standardization.py
python scripts/test_assistant_grounding.py
python scripts/test_prompt6_boundary.py
```

Live-server integration and QA suites require `python src/app.py` running on port `5000` (and several assertions expect trained weights loaded in `model/`). See [docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md#6-running-tests) for the full matrix.

---

## Known Technical Notes & Limitations

- **Unbundled model weights**: `/predict` returns `503 MODEL_NOT_READY` until valid weights are provided in `model/` (unless `ENABLE_DEV_MOCK=true`, which is strictly for local testing).
- **Gemini model ID**: `src/assistant_service.py` defaults to `gemini-3.5-flash-lite` (fallback `gemini-3.6-flash` on HTTP 404/503), overridable via `GEMINI_MODEL` in `.env`.
- **Inference vs. training normalization**: Training code (`scripts/train_icar_model.py`, `notebooks/Train_ICAR_Rice_Maize_Model.ipynb`) applies ImageNet mean/std normalization, while `src/predictor.py` currently only scales pixel values to `[0.0, 1.0]`.
- **Upload limit mismatch**: The frontend validates uploads up to **5 MB** (`frontend/js/config.js`), while the backend allows up to **10 MB** by default (`MAX_FILE_SIZE_BYTES` in `src/config.py`).
- **Prototype authentication**: Login, registration, and farm profiles are stored purely client-side in `localStorage` (`frontend/js/auth.js`).
- **Advisory security & safety**: `src/disease_info.py` includes static chemical and organic reference entries (including example dosages). Always verify any chemical treatment against product labels and consult a local **Krishi Vigyan Kendra (KVK)** or agricultural extension officer before applying pesticides or fungicides.
- **Pickle checkpoint safety**: `src/predictor.py` loads `.pt`/`.pth` files using `torch.load(..., weights_only=False)`. Only load model checkpoints from trusted sources.
- **Third-party dataset licensing**: Code is MIT-licensed; external datasets (e.g., ICAR-IASRI via AIKosh) and pretrained torchvision weights carry their own terms.

---

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [API Documentation](docs/API_DOCUMENTATION.md)
- [Setup Guide](docs/SETUP_GUIDE.md)
- [Model Card](docs/MODEL_CARD.md)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)

## License

This project's source code is licensed under the **MIT License** — see [LICENSE](LICENSE).
