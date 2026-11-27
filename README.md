# Customer Workflow Multi-Agent

A Langflow multi-agent flow for handling customer support requests. An orchestrator agent routes each request to analysis and response agents. The agents read and write a Postgres `support_requests` table and send email through Gmail (via Composio).

## Prerequisites

- Python 3.10–3.14
- Docker Desktop (or Docker Engine with the Compose plugin)
- A Google AI Studio API key (Gemini)
- A Composio API key, with a Gmail account connected in Composio

## Setup

```bash
git clone <repo-url>
cd multiagent-customer

# 1. Configure environment
cp .env.example .env
# Edit .env: set the passwords, GOOGLE_API_KEY, COMPOSIO_API_KEY,
# and make DATABASE_URL use the same password as POSTGRES_PASSWORD.

# 2. Start Postgres (creates and seeds the support_requests table)
docker compose up -d --wait

# 3. Install Langflow
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux
pip install -r requirements.txt

# 4. Run Langflow with the env file
langflow run --env-file .env
```

Then open http://127.0.0.1:7860, choose **Upload a flow** (or **Import**), and select `flows/customer-workflow-multi-agent.json`.

In the imported flow, open the **Gmail** component and click **Connect**. Authorize your Gmail account in the Composio window that opens. Gmail access goes entirely through Composio; no Google OAuth client is needed.

## How configuration reaches the flow

| Setting | Source | Used by |
|---|---|---|
| `GOOGLE_API_KEY` | `.env`, imported as a Langflow global variable | The three agents (Gemini 2.5 Flash) |
| `COMPOSIO_API_KEY` | `.env`, imported as a Langflow global variable | Gmail component |
| `DATABASE_URL` | `.env`, imported via `LANGFLOW_VARIABLES_TO_GET_FROM_ENVIRONMENT` | SQL Database, Create Support Request, Update Support Request |
| `LANGFLOW_SSRF_ALLOWED_HOSTS` | `.env` | Lets the SQL components reach `localhost` |

If the agents show a missing API key, select the Gemini model again in each agent, or add the key under **Settings → Model Providers**.

## Database

`docker-compose.yml` runs PostgreSQL 17. On first start, `db/init/01_support_requests.sql` creates the `support_requests` table and inserts 5 sample rows.

To reset the database to the sample data:

```bash
docker compose down -v
docker compose up -d --wait
```

## Troubleshooting

- **"Hostname localhost resolves to blocked IP address(es)"**: `LANGFLOW_SSRF_ALLOWED_HOSTS` is missing, or Langflow was started without `--env-file .env`.
- **"No module named psycopg2"**: run `pip install -r requirements.txt` in the same environment Langflow runs from.
- **Connection refused on port 5432**: Postgres isn't running. Check `docker compose ps`.
