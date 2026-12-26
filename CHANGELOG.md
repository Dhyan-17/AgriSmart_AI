# Changelog

All notable changes to **AgriSmart AI** are documented in this file.

## [1.0.0] — Open-Source Repository Preparation

### Added
- **Backend REST API (`src/app.py`)**:
  - `GET /` and `GET /<path:path>` to serve the static frontend web app (and API status JSON when `Accept: application/json`).
  - `GET /health` reporting real-time model readiness, framework, input shape, and class count.
  - `POST /predict` for in-memory leaf image validation (`.jpg`, `.jpeg`, `.png`, `.webp`, >= 30x30 px, <= 10 MB server limit) and classification via PyTorch, TensorFlow/Keras, or ONNX models with ICAR agronomic advisory enrichment (`src/disease_info.py`).
  - `GET, POST /weather` integrating OpenWeatherMap current conditions, 24-hour peak precipitation probability, 10-minute in-memory caching, and rule-based crop disease risk (`src/weather_service.py`).
  - `POST /irrigation` implementing deterministic threshold-based irrigation guidance (`src/irrigation_service.py`).
  - `POST /sustainability` computing a weighted 60/40 agronomic stewardship score (`src/sustainability_service.py`).
  - `POST /assistant` integrating Google Gemini REST API (`generateContent`) with structured farm-context grounding, prompt-injection pre-filters, and safe error handling (`src/assistant_service.py`).
- **Frontend Single-Page App (`frontend/`)**:
  - Zero-build HTML5, CSS3, and modular ES6 JavaScript UI with views for Dashboard Overview, My Farm Profile, Crop Health, Weather Intelligence, Smart Irrigation, Sustainability, Farmer Assistant, and Settings.
  - Client-side session/onboarding state persisted in `localStorage` with demo farmer mode.
- **Training & Dataset Helpers**:
  - `scripts/download_icar_data.py` to unpack a user-downloaded ICAR-IASRI Rice & Maize dataset zip.
  - `scripts/train_icar_model.py` and `notebooks/Train_ICAR_Rice_Maize_Model.ipynb` for EfficientNet-B0 transfer learning (PyTorch).
- **Automated Test Suites**:
  - Standalone unit tests (`src/test_weather.py`, `src/test_irrigation.py`, `src/test_sustainability.py`, `src/test_assistant.py`, `src/test_assistant_e2e.py`, `src/test_gemini_standardization.py`, `scripts/test_assistant_grounding.py`, `scripts/test_prompt6_boundary.py`).
  - Live-server integration and QA suites (`src/test_api.py`, `src/test_e2e_integration.py`, `src/test_final_qa.py`, `scripts/test_prompt7_sustainability.py`, `scripts/test_prompt8_assistant.py`, `scripts/test_part5_final.js`).
- **Public Documentation & Security Hygiene**:
  - Added `docs/ARCHITECTURE.md`, `docs/API_DOCUMENTATION.md`, `docs/SETUP_GUIDE.md`, `docs/MODEL_CARD.md`, `CONTRIBUTING.md`, and `CHANGELOG.md`.
  - Expanded `.gitignore` and `.env.example` with placeholders only; excluded `.env`, synthetic placeholder dataset (`data/icar_dataset/`), synthetic demo checkpoint (`model/model_weights.pt`), internal planning files, duplicate/unused images, and orphaned legacy frontend components.
  - Updated `requirements.txt` with minimum compatible versions (without platform-specific wheel suffixes).
  - Kept `model/model_metadata.json` for taxonomy reference; excluded synthetic checkpoint so `/predict` honestly returns HTTP `503 MODEL_NOT_READY` until trained weights are placed in `model/`.

### Known Limitations
- Trained ICAR-IASRI model weights are not bundled; download the dataset via AIKosh and train locally or in Colab.
- `src/predictor.py` divides pixels by `255.0` without applying the ImageNet mean/std normalization used during training scripts.
- `frontend/js/config.js` enforces a 5 MB client-side upload cap while `src/config.py` defaults to 10 MB.
- `src/assistant_service.py` defaults to `gemini-3.5-flash-lite` (fallback `gemini-3.6-flash`), overridable via `GEMINI_MODEL`.
- Authentication (`frontend/js/auth.js`) is client-side prototype state in `localStorage`, not server-side authentication.
