# DataPilot AI — Natural Language to SQL Analytics

DataPilot AI is a full-stack analytics application that allows users to upload structured datasets and explore them using natural language.

Users can upload CSV or Excel files, inspect dataset profiles, ask business questions, generate PostgreSQL queries using an LLM, and execute validated queries to retrieve structured results.

The project demonstrates full-stack development, data ingestion, database engineering, LLM integration, SQL validation, Docker containerisation and AWS deployment.

## Live Demo

**Deployment:** AWS EC2
**Application:** http://34.227.86.127
**API documentation:** http://34.227.86.127/docs

The demo currently uses HTTP and is intended for portfolio demonstration. Do not upload confidential or sensitive information.

## Features

### Dataset management
- Upload CSV and Excel datasets.
- Store uploaded datasets and metadata.
- Dynamically create PostgreSQL tables.
- Inspect dataset structure and column information.
- Generate dataset profiles and statistical summaries.

### AI-powered analytics
- Ask questions using natural language.
- Generate PostgreSQL queries using Groq-hosted LLMs.
- Use dataset schema information during SQL generation.
- Execute validated queries against uploaded datasets.
- Display generated SQL and structured query results.

### SQL validation and execution
Generated SQL is validated before execution.

Implemented safeguards include:
- SELECT-only query validation.
- Single-statement validation.
- Dataset table restrictions.
- Column validation against the dataset schema.
- Automatic maximum result-row limit.
- Read-only query execution.
- Query execution timeout.

These are application-level safeguards and should be complemented by appropriate database permissions and infrastructure security in production.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| UI | Tailwind CSS, Lucide React |
| Charts | Recharts |
| Backend | Python 3.13, FastAPI |
| Database | PostgreSQL 16 |
| ORM | SQLAlchemy |
| Data processing | Pandas |
| File formats | CSV, Excel |
| AI integration | Groq API, OpenAI-compatible SDK |
| SQL validation | SQLGlot |
| Testing | Pytest, HTTPX |
| Containers | Docker, Docker Compose |
| Web server | Nginx |
| Cloud deployment | AWS EC2 |
| Version control | Git, GitHub |

## Architecture

```mermaid
flowchart TD
    U[User Browser] --> N[Nginx]
    N --> F[React Frontend]
    N -->|API Proxy| B[FastAPI Backend]

    U -->|CSV / XLSX Upload| B

    B --> I[Dataset Ingestion Service]
    I --> P[(PostgreSQL)]
    I --> V[Persistent Upload Storage]

    B --> PR[Dataset Profiling Service]
    PR --> P

    B --> L[Groq LLM]
    L --> S[SQL Generation Service]
    S --> Q[SQL Validation Service]
    Q --> E[Read-only Query Execution]
    E --> P

    P --> R[Structured Query Results]
    R --> B
    B --> N
    N --> U

    subgraph AWS EC2
        N
        F
        B
        P
        V
    end
```

### Deployment architecture

The application is deployed on an AWS EC2 Ubuntu instance using Docker Compose.

| Component | Deployment |
|---|---|
| Frontend | React production build served by Nginx |
| Reverse proxy | Nginx |
| Backend | FastAPI container |
| Database | PostgreSQL 16 container |
| Uploaded files | Docker named volume |
| Database persistence | Docker named volume |
| AI provider | Groq API |

Only the frontend is exposed publicly on port 80. Nginx forwards API requests to the backend over the internal Docker network. PostgreSQL is not exposed through a public host port.

### Docker services

- `datapilot-frontend`
- `datapilot-backend`
- `datapilot-db`

Persistent volumes:
- `postgres_data`
- `uploads_data`

## Application Workflow

1. The user uploads a CSV or Excel file.
2. FastAPI receives and processes the dataset.
3. Dataset metadata and structured records are stored in PostgreSQL.
4. The profiling service analyses the dataset.
5. The user submits a natural-language question.
6. The SQL generation service uses Groq to generate PostgreSQL.
7. SQLGlot-based validation checks the generated query.
8. Approved queries execute through the query execution service.
9. Results are returned to the React frontend.

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Application health check |
| GET | `/health/database` | Database connectivity check |
| GET | `/datasets` | List available datasets |
| POST | `/datasets/upload` | Upload CSV or Excel |
| GET | `/datasets/{dataset_id}/profile` | Retrieve dataset profile |
| POST | `/datasets/{dataset_id}/generate-sql` | Generate SQL |
| POST | `/datasets/{dataset_id}/execute-sql` | Validate and execute SQL |
| POST | `/datasets/{dataset_id}/ask` | Complete natural-language query workflow |

Interactive API documentation is available at `/docs`.

## Project Structure

```text
datapilot-ai/
│
├── backend/
│   ├── app/
│   │   ├── agent/
│   │   │   ├── sql_generation_service.py
│   │   │   └── sql_validation_service.py
│   │   ├── api/
│   │   │   ├── query.py
│   │   │   └── upload.py
│   │   ├── core/
│   │   │   └── config.py
│   │   ├── database/
│   │   │   ├── connection.py
│   │   │   └── models.py
│   │   ├── services/
│   │   │   ├── dataset_service.py
│   │   │   ├── profiling_service.py
│   │   │   └── query_execution_service.py
│   │   └── main.py
│   ├── Dockerfile
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
│
├── datasets/
│   └── sample_sales.csv
│
├── docker-compose.yml
├── README.md
└── .gitignore
```

## Run Locally with Docker Compose

### Prerequisites

- Git
- Docker Engine
- Docker Compose
- Groq API key

### 1. Clone the repository

```bash
git clone https://github.com/asrar-e/datapilot-ai.git
cd datapilot-ai
```

### 2. Configure the PostgreSQL password

Create a root `.env` file:

```bash
echo "POSTGRES_PASSWORD=$(openssl rand -hex 32)" > .env
```

### 3. Configure backend environment

Copy the example configuration:

```bash
cp backend/.env.example backend/.env
```

Set your Groq API key in `backend/.env`:

```env
APP_NAME=DataPilot AI
APP_ENV=development
DATABASE_URL=postgresql://username:password@localhost:5432/datapilot_ai
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-20b
```

Replace the placeholder API key with your own. Do not commit either `.env` file.

### 4. Build and start the application

From the project root:

```bash
docker compose up --build -d
```

Check the containers:

```bash
docker compose ps
```

### 5. Access the application

| Service | URL |
|---|---|
| Frontend | http://localhost |
| API documentation | http://localhost/docs |
| Health check | http://localhost/health |

### 6. View logs

```bash
docker compose logs -f backend
```

Or view all services:

```bash
docker compose logs -f
```

### 7. Stop the application

```bash
docker compose down
```

This stops and removes containers but preserves named volumes.

**Important:** Do not use `docker compose down -v` unless you intentionally want to delete the persistent database and uploaded-file volumes.

## Testing

Backend SQL validation tests are located in:

```text
backend/test_sql_validation.py
```

Run the tests inside the backend container:

```bash
docker cp backend/test_sql_validation.py datapilot-backend:/tmp/test_sql_validation.py

docker exec -w /app datapilot-backend \
  pytest -v /tmp/test_sql_validation.py
```

The tests cover:
- Automatic query result limits.
- Valid aggregation queries.
- Rejection of unauthorized tables.
- Rejection of multiple SQL statements.
- Rejection of unknown columns.

Build the frontend:

```bash
docker compose build frontend
```

## Environment Variables

### Root `.env`

| Variable | Purpose |
|---|---|
| `POSTGRES_PASSWORD` | PostgreSQL database password |

### Backend `.env`

| Variable | Purpose |
|---|---|
| `APP_NAME` | Application name |
| `APP_ENV` | Application environment |
| `DATABASE_URL` | Database connection string |
| `GROQ_API_KEY` | Groq API credential |
| `GROQ_MODEL` | LLM model identifier |

Actual credentials must remain in local environment files and must never be committed to GitHub.

## AWS Deployment

The application is deployed on an AWS EC2 Ubuntu instance.

Deployment steps:

1. Provision an EC2 Ubuntu instance.
2. Install Docker Engine and Docker Compose.
3. Clone the GitHub repository.
4. Configure the root and backend environment files.
5. Build and start services using Docker Compose.
6. Expose the frontend through the EC2 security group on port 80.
7. Verify application and database health endpoints.

Useful commands:

```bash
docker compose ps
docker compose logs --tail=100 backend
curl -i http://localhost/health
curl -i http://localhost/health/database
```

The current deployment uses EC2-hosted PostgreSQL and persistent Docker volumes. It does not currently use RDS, ECS, S3 or Kubernetes.

## Security and Limitations

This is a portfolio demonstration, not a production-ready multi-user service.

Current limitations:
- No user authentication or registration.
- Public HTTP access; HTTPS is not configured.
- No multi-tenant isolation.
- PostgreSQL and uploaded files use local Docker volumes on EC2.
- No automated database backup or disaster-recovery setup.
- LLM-generated SQL requires continued validation and monitoring.

Do not upload confidential, personal or regulated datasets to the public demo.

## Future Improvements

- HTTPS and domain configuration.
- Authentication for private deployments.
- Automated database backups.
- Expanded automated API and integration tests.
- Interactive chart generation and export.
- CI/CD using GitHub Actions.
- Cloud monitoring and alerting.

## Author

**Asrar**

GitHub: https://github.com/asrar-e

---

DataPilot AI is an engineering portfolio project demonstrating full-stack analytics, data ingestion, PostgreSQL, LLM-powered SQL generation, SQL safety and AWS deployment.
