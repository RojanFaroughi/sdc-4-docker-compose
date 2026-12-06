# Docker Compose Lab Assignment

## Project Overview

This project demonstrates the containerization of a FastAPI backend and a Streamlit frontend using Docker and Docker Compose.

## Configuration

Navigate to the `docker-lab` directory:

```bash
cd docker-lab
```

Create a private environment file:

```bash
cp backend/.env backend/.env.local
```

Replace the placeholder API keys in `backend/.env.local` with valid OpenAI and Stability AI API keys.

## Running the Application

Build and start both services:

```bash
docker compose up --build -d
```

## Accessing the Application

- Frontend: http://localhost:8501
- Backend API documentation: http://localhost:8000/docs

When using GitHub Codespaces, forward ports 8000 and 8501.

## Verification

Check the running services:

```bash
docker compose ps
```

Verify communication between the frontend and backend:

```bash
docker compose exec frontend python -c 'import os, requests; r = requests.get(os.environ["API_URL"] + "/openapi.json", timeout=10); print(r.status_code); r.raise_for_status()'
```

Expected HTTP status code: 200.

## Stopping the Application

```bash
docker compose down
```

## Security

API credentials are stored in `.env.local`, which is excluded from Git and Docker image builds. No personal API keys are included in the submitted solution.