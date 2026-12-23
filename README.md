# PhishSentinel: AI-Powered Phishing Detection Platform

PhishSentinel scores a URL from 0 to 100 for phishing risk, lists the risk factors behind the score, and can block high-risk pages through a Chrome or Edge extension. It was built as an MCA project.

## Results

Measured on a held-out test set of 6,000 URLs. The model was trained on 28,000 URLs from a balanced sample of 40,000, drawn from a dataset of 507,195 records.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| **Random Forest (used by the app)** | **88.72%** | **90.46%** | **86.57%** | **0.8847** | **0.9519** |
| Gradient Boosting | 88.22% | 88.93% | 87.30% | 0.8811 | 0.9502 |
| Decision Tree | 84.70% | 85.87% | 83.07% | 0.8445 | 0.9082 |
| Extra Trees | 79.65% | 93.03% | 64.10% | 0.7590 | 0.9313 |
| Logistic Regression | 77.10% | 83.00% | 68.17% | 0.7485 | 0.8551 |

The full metrics are in `backend/models/model_metrics.json`.

An earlier version of this README reported 98.64%. That figure came from a smaller dataset made mostly of generated URLs, so it has been replaced with the results above.

## How it works

```
Browser extension or web dashboard
        |  URL
        v
FastAPI backend (port 8000)
        |
        |-- 1. Reputation check: allow list and block list
        |-- 2. Feature extraction: 29 features from the URL
        |-- 3. Random Forest model: phishing probability
        v
Risk score, verdict and risk factors
```

- **Verdicts:** 70 and above is `PHISHING`, 40 to 69 is `SUSPICIOUS`, below 40 is `LEGITIMATE`.
- **Risk factors:** rule-based explanations, such as a raw IP host, a brand name on an unrelated domain, or a high-abuse domain ending.
- **Page checks:** if the page HTML is sent too, insecure password forms raise the score.

## Technologies

Python, FastAPI, scikit-learn, Pandas, JavaScript (Manifest V3), PyTest, Docker

## Run it

Python 3.11 or later is needed.

```bash
pip install -r requirements.txt
python -m uvicorn backend.main:app --port 8000
```

Open http://localhost:8000 for the dashboard, or http://localhost:8000/docs for the API documentation.

With Docker:

```bash
docker compose up --build
```

`scikit-learn` is pinned to 1.8.0, the version the model was saved with. The saved model did not load on 1.10.0.

## Browser extension

1. Start the backend.
2. Open `chrome://extensions` or `edge://extensions` and turn on Developer mode.
3. Select **Load unpacked** and choose the `extension/` folder.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/health` | Service and model status |
| POST | `/api/v1/predict` | Score a URL |
| POST | `/api/v1/analyze-dom` | Score a URL with its page HTML |
| POST | `/api/v1/report` | Report a phishing page or a false positive |
| GET | `/api/v1/metrics` | Model evaluation results |
| GET | `/api/v1/threat-intel` | Allow list and block list summary |

## Tests

```bash
python -m pytest tests/ -v
```

10 tests cover feature extraction, page parsing and the API.

## Retrain the model

```bash
python -m ml_pipeline.train_custom_dataset
```

`ml_pipeline.train` is the earlier script. It trains on the small generated dataset and overwrites the model used by the app, so do not use it to reproduce the results above.

## Known limitations

- It misses about 13% of phishing URLs and wrongly flags about 9% of legitimate ones on the test set.
- Allow list, block list and user reports are kept in memory and are lost on restart.
- The extension needs the backend running on the same computer. If the backend is not reachable, pages are not blocked.
- The API has no authentication, so it should not be exposed to the internet as it is.
