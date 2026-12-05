# Picture Server

A Flask service that classifies uploaded images with YOLOv8n-cls. A browser client exercises the same JSON API that other clients use, including registration, login, classification, and service status.

[Wire protocol](interface.md) · [Classifier](web/website/classifier.py) · [QA guide](qa/README.md)

## Try the full flow

From the repository root, run `docker compose up --build` and open <http://localhost:5000>. Register a local account, sign in, classify an image, and inspect the returned labels and scores.

| Request | What to observe |
|---|---|
| `POST /login` | Returns the token used for authenticated requests. |
| `POST /classifier` | Accepts an image in a multipart upload and returns predicted classes and scores. |
| `GET /status` | Reports model health, API version, uptime, and processed request counts. A request without authentication returns HTTP 401. |

## Inspect the service boundary

The app decodes images with Pillow and loads the classifier once at startup. Its tests exercise response schemas, authentication errors, classification, and interoperability. With the server running, run the status tests in a separate Python environment:

```bash
python -m pip install -r requirements-test.txt
python -m pytest tests/test_status.py
```

[Status contract tests](tests/test_status.py) · [Classification tests](tests/test_classifier.py)
