# Contributing to AgriSmart AI

Thank you for considering a contribution to **AgriSmart AI**. Contributions that improve model reliability, documentation, tests, security, and usability are welcome.

## Getting Started

1. Fork the repository and clone your fork:
   ```bash
   git clone https://github.com/VedPatel41/AgriSmart-AI.git
   cd AgriSmart-AI
   ```
2. Follow the setup steps in [docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md) to create a virtual environment, install dependencies, and copy `.env.example` to `.env`.
3. Create a feature branch from `main`:
   ```bash
   git checkout -b fix/describe-your-change
   ```

## Contribution Guidelines

- **Keep changes focused**: Submit small, single-purpose pull requests rather than bundling unrelated changes.
- **Match existing conventions**:
  - Backend: Python 3.10+ with Flask (`src/`). Keep service logic in dedicated modules rather than inside route handlers.
  - Frontend: Vanilla HTML5, CSS3, and ES6 JavaScript (`frontend/`) with no build step required.
- **Do not commit secrets or private artifacts**: Never commit `.env`, API keys, `kaggle.json`, virtual environments, raw datasets (`data/`), local model checkpoints (`*.pt`, `*.pth`, `*.h5`, `*.keras`, `*.onnx`), or internal planning files.
- **Do not fabricate data or metrics**:
  - Services must fail honestly (e.g., HTTP `503 NOT_CONFIGURED` or `MODEL_NOT_READY`) when keys or trained weights are missing.
  - Only report model accuracy, Macro-F1, precision/recall, or confusion matrices measured on real, quarantined held-out test data.
- **Respect licensing**: Do not commit third-party datasets (such as ICAR-IASRI images from AIKosh) unless redistribution is explicitly permitted by their license.
- **Document API or config changes**: Update [docs/API_DOCUMENTATION.md](docs/API_DOCUMENTATION.md), [docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md), and `.env.example` if endpoints, payloads, or environment variables change.

## Testing Before Opening a Pull Request

Run standalone unit tests (no server or API keys required):

```bash
python -m unittest src/test_irrigation.py src/test_sustainability.py src/test_weather.py src/test_assistant.py src/test_assistant_e2e.py src/test_gemini_standardization.py
python scripts/test_assistant_grounding.py
python scripts/test_prompt6_boundary.py
```

If you change Flask routes or frontend interactions, also start the backend (`python src/app.py`) and run the relevant integration suites listed in [docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md#6-running-tests). Note which tests pass, fail, or depend on a trained checkpoint in your PR description.

## Pull Request Checklist

- [ ] No secrets, `.env` files, datasets, or binary model weights staged (`git status` checked).
- [ ] Changes preserve API contracts or explicitly document breaking changes.
- [ ] Standalone unit tests pass locally.
- [ ] Documentation updated where behavior, configuration, or endpoints changed.
