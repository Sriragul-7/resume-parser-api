# Resume Intelligence API

Production-oriented FastAPI service for resume parsing, cleanup, role prediction, scoring, and API-key-metered access.

## Features

- PDF and DOCX upload parsing
- Structured JSON extraction
- Hybrid rule-based and ML-backed role prediction
- Weighted domain detection across software, data, ML, cloud, QA, mobile, cybersecurity, VLSI, AR/VR, robotics, embedded, mechanical, blockchain, and finance
- SQLite-backed API key management with expiry and usage limits
- Rate limiting at both app and Nginx layers

## API Usage

Protected endpoint:

- `POST /parse-resume`

Client must send:

- `X-API-Key: <generated key>`

Example:

```bash
curl -X POST "http://127.0.0.1:8000/parse-resume" \
  -H "X-API-Key: your_generated_key" \
  -F "file=@resume.pdf"
```

Response includes normal JSON payload and:

- `X-Remaining-Requests`

## API Key Management

Storage:

- SQLite database at `app/data/api_keys.sqlite3` by default
- Set `API_KEYS_STORAGE_PATH` to a persistent mounted path in production

Admin key generation:

```bash
python -m app.scripts.create_api_key user@example.com 30 100
```

Arguments:

- `email`
- `days_valid`
- `max_requests`

The server stores only a SHA256 hash of the key. Limits, expiry, and usage are enforced only on the backend.

## Success Response

```json
{
  "name": "Priya Narayanan S",
  "email": "priya.data.ai@gmail.com",
  "phone": "+91 9123456789",
  "location": "Chennai, India",
  "skills": ["Python", "SQL", "Apache Spark"],
  "education": [],
  "experience": [],
  "projects": [],
  "certifications": [],
  "confidence_score": 0.88,
  "predicted_role": "Data Engineer",
  "predicted_roles": ["Data Engineer", "Data Analyst", "Machine Learning Engineer"],
  "resume_score": 83.5,
  "role_confidence": {
    "Data Engineer": 0.7,
    "Data Analyst": 0.18,
    "Machine Learning Engineer": 0.12
  },
  "top_skills": ["Apache Spark", "Kafka", "Airflow"],
  "cluster_basis": "Data + Machine Learning Domain",
  "score_explanation": "Strong alignment with Data Engineer role due to experience in distributed data processing (Apache Spark), streaming systems (Kafka), and workflow orchestration (Airflow), supported by real-world pipeline projects."
}
```

## Failure Responses

- `401` invalid or missing API key
- `403` expired API key
- `403` usage limit exceeded
- `429` rate limited

## Local Run

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open:

- Health: `http://127.0.0.1:8000/health`
- Docs: `http://127.0.0.1:8000/docs`

## Docker

```bash
cp .env.example .env
docker compose up --build -d
curl http://127.0.0.1/health
```

## AWS EC2

1. Launch Ubuntu 22.04 or 24.04.
2. Open ports `22`, `80`, and `443`.
3. Install Docker and Compose.
4. Clone the repository.
5. Copy `.env.example` to `.env`.
6. Set `API_KEYS_STORAGE_PATH`, LLM credentials if needed, and CORS values.
7. Run:

```bash
docker compose up --build -d
```

8. Create an API key:

```bash
docker compose exec app python -m app.scripts.create_api_key user@example.com 30 100
```

## Render / Railway

1. Deploy as a Docker service.
2. Set environment variables from `.env.example`.
3. Mount persistent disk or volume for your configured `API_KEYS_STORAGE_PATH`.
4. After deploy, run the admin key creation command inside the service shell.
5. Route clients to `POST /parse-resume` with `X-API-Key`.

## Environment

```env
APP_ENV=production
LOG_LEVEL=INFO
PORT=8000
CORS_ORIGINS=*
CORS_ALLOW_CREDENTIALS=false
MAX_UPLOAD_SIZE_BYTES=10485760
API_KEYS_STORAGE_PATH=app/data/api_keys.sqlite3
RATE_LIMIT_REQUESTS=60
RATE_LIMIT_WINDOW_SECONDS=60
LLM_PROVIDER=none
LLM_TIMEOUT_SECONDS=20
LLM_MAX_CHARS=24000
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
GEMINI_API_KEY=
GEMINI_MODEL=
```
