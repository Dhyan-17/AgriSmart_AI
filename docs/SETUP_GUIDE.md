# Setup Guide

## 1. Prerequisites

- **Python** `3.10+` (verified in this workspace with Python `3.13.7`)
- **pip** and **venv**
- **Node.js** *(optional — only needed to run `scripts/test_part5_final.js`)*
- Modern web browser (Chrome, Edge, Firefox, Safari)
- API keys (optional for core startup, required for live external modules):
  - [OpenWeatherMap API key](https://openweathermap.org/api) (`OPENWEATHER_API_KEY`)
  - [Google Gemini API key](https://aistudio.google.com/) (`GEMINI_API_KEY`)

---

## 2. Local Installation

```bash
git clone https://github.com/VedPatel41/AgriSmart-AI.git
cd AgriSmart-AI

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows (PowerShell):
venv\Scripts\Activate.ps1
# Windows (CMD):
venv\Scripts\activate.bat
# Linux / macOS:
source venv/bin/activate

# Install Python dependencies
pip install -r requirements.txt
```

> **Note on PyTorch CPU builds**: If you do not need CUDA locally, you can install CPU-only wheels first to reduce download size:
> ```bash
> pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
> pip install -r requirements.txt
> ```

---

## 3. Environment Configuration

Copy `.env.example` to `.env`:

```bash
# Linux / macOS / Git Bash:
cp .env.example .env
# Windows (PowerShell):
Copy-Item .env.example .env
```

All environment variables read by the codebase:

| Variable | Default | Read In | Purpose |
|---|---|---|---|
| `OPENWEATHER_API_KEY` | `""` | `src/weather_service.py` | Required for live `/weather` (and live forecast fallback in `/irrigation`) |
| `GEMINI_API_KEY` | `""` | `src/assistant_service.py` | Required for `/assistant` |
| `GEMINI_MODEL` | `gemini-3.5-flash-lite` | `src/assistant_service.py` | Optional override for Gemini model ID (fallback on 404/503 is `gemini-3.6-flash`) |
| `SERVER_HOST` | `0.0.0.0` | `src/config.py` | Flask bind address |
| `PORT` | `5000` | `src/config.py` | Flask listening port |
| `FLASK_DEBUG` | `false` | `src/config.py` | Flask debug flag (`true`/`1`/`yes`) |
| `CORS_ALLOWED_ORIGINS` | `*` | `src/config.py` | Comma-separated origins for CORS (restrict in production) |
| `MODEL_PATH` | `model/model_weights.pt` (fallback `.h5`) | `src/config.py` | Custom path to `.pt`, `.pth`, `.h5`, `.keras`, or `.onnx` weights |
| `ENABLE_DEV_MOCK` | `false` | `src/config.py` | When `true` and no weights exist, `/predict` returns a mock result (`is_mock: true`) |
| `MAX_FILE_SIZE_BYTES` | `10485760` (10 MB) | `src/config.py` | Server upload limit (note `frontend/js/config.js` enforces 5 MB client-side) |
| `DATASET_PROFILE` | `icar` | `src/config.py` | Class list fallback (`icar` vs legacy classes) if `model/model_metadata.json` is absent |
| `API_BASE_URL` | `http://localhost:5000` | Integration tests | Target server URL for test scripts |

> Avoid leading/trailing whitespace around values in `.env`, and never commit `.env`.

---

## 4. Running the Application

### Option A — Single Server (Recommended)

Flask serves both the REST API and `frontend/`:

```bash
python src/app.py
```

Open `http://localhost:5000`.

### Option B — Separate Static Frontend Server

```bash
# Terminal 1 (Backend)
python src/app.py

# Terminal 2 (Frontend)
python -m http.server 5500 --directory frontend
```

Open `http://localhost:5500`. On `localhost` / `127.0.0.1`, `frontend/js/config.js` automatically calls `http://localhost:5000`. For remote deployments, set `window.__AGRISMART_API_URL__` or `localStorage.setItem("agrismart_api_url", "https://your-api-host")`.

### Option C — WSGI Server (Gunicorn on Linux/macOS)

```bash
gunicorn --bind 0.0.0.0:5000 --workers 2 src.app:app
```

*(Note: `weather_service.py` caches responses in-process per worker, and Gunicorn is not supported natively on Windows.)*

---

## 5. Obtaining the Dataset & Training a Model

Trained model weights are not included in this repository. To train a real 16-class Rice & Maize EfficientNet-B0 checkpoint:

1. Obtain the **ICAR Crop Disease and Insect-pest Image Dataset for Rice and Maize** from the [AIKosh IndiaAI portal](https://aikosh.indiaai.gov.in/home/datasets/details/crop_disease_and_insect_pest_image_dataset_for_rice_and_maize.html) (requires authenticated OTP login).
2. Place the downloaded archive in `data/icar_dataset.zip` (ignored by `.gitignore`).
3. Extract it into `data/icar_dataset/`:
   ```bash
   python scripts/download_icar_data.py --zip data/icar_dataset.zip
   ```
4. Train locally:
   ```bash
   python scripts/train_icar_model.py --data-dir data/icar_dataset --epochs 10 --batch-size 16
   ```
   Or upload `notebooks/Train_ICAR_Rice_Maize_Model.ipynb` to Google Colab with a GPU runtime (installs/uses `scikit-learn`, `matplotlib`, and `seaborn` in addition to PyTorch).
5. Place the resulting `model_weights.pt` into `model/model_weights.pt` and restart `python src/app.py`.

See [docs/MODEL_CARD.md](MODEL_CARD.md) for preprocessing and licensing notes.

---

## 6. Running Tests

### Standalone Tests (No Server or API Keys Required)

```bash
python -m unittest src/test_irrigation.py src/test_sustainability.py src/test_weather.py src/test_assistant.py src/test_assistant_e2e.py src/test_gemini_standardization.py
python scripts/test_assistant_grounding.py
python scripts/test_prompt6_boundary.py
```

### Live-Server Integration & QA Tests

Start `python src/app.py` in a separate terminal first:

```bash
python src/test_api.py
python scripts/test_prompt7_sustainability.py
python scripts/test_prompt8_assistant.py
python -m unittest src/test_e2e_integration.py
python -m unittest src/test_final_qa.py
node scripts/test_part5_final.js
```

**Expected caveats when running tests**:
- When `.env` defines `GEMINI_API_KEY`, 4 unit tests in `src/test_assistant.py`, `src/test_assistant_e2e.py`, and `src/test_gemini_standardization.py` fail because `AgriAssistantService(api_key="")` falls back to `os.getenv("GEMINI_API_KEY")` (`api_key or os.getenv(...)`). They pass when `GEMINI_API_KEY` is unset in the test environment.
- `src/test_final_qa.py`, `src/test_e2e_integration.py`, and `scripts/test_part5_final.js` assert `model_loaded === true`, which will fail until trained weights are placed in `model/model_weights.pt`.
- `src/test_e2e_integration.py` (`test_03_weather_intelligence_module`) contains legacy assertions expecting flat weather keys (`temperature`, `humidity`, `disease_risk`) when `/weather` returns `200`, whereas the backend returns nested objects (`current.temperature_c`, `current.humidity_percent`, `forecast.rain_probability_24h`, `risk.level`).
- `src/test_api.py` accepts either `200` or `503` on `/predict`.
- Passing invalid placeholder keys (e.g., `OPENWEATHER_API_KEY=invalid`, `GEMINI_API_KEY=invalid`) causes live-server weather/assistant tests to receive HTTP `502` instead of `503 NOT_CONFIGURED`.
