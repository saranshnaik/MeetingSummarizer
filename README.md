# Meeting Summarizer & Action Items Extractor

An AI meeting assistant that transcribes meetings, writes structured summaries, extracts action items and carries them out through Gmail, Google Calendar and Google Tasks using LLM agents.

![Python](https://img.shields.io/badge/Python-FastAPI-009688)
![Next.js](https://img.shields.io/badge/UI-Next.js%2015-black)
![Docker](https://img.shields.io/badge/docker-compose-2496ED)
![LLM](https://img.shields.io/badge/LLM-Ollama-lightgrey)

## Demo

N/A: no screenshot or recording is committed yet. After the Quickstart, the app is at http://localhost:3000 and the API docs at http://localhost:8000/docs.

## Problem

An AI-powered meeting assistant that:

* transcribes meetings
* generates structured meeting summaries
* extracts actionable items
* validates AI-generated outputs
* provides real-time execution status updates
* plans execution using LLM agents
* executes actions using Google Workspace tools
* evaluates execution quality through reflection and validation agents

The system currently supports:

* Gmail
* Google Calendar
* Google Tasks
* Action Assignment Workflows (through Google Calendar)

and uses a multi-stage agentic architecture for planning, execution, reflection, evaluation, and real-time monitoring.

## Features

### Meeting Processing Pipeline

```text
Audio / Video / URL
        ↓
Transcription
        ↓
Summarization
        ↓
Summary Validation
        ↓
Action Extraction
        ↓
Action Validation
        ↓
User Reviews & Edits Actions
        ↓
Planning Pipeline
        ↓
Plan Validation
        ↓
Execution Pipeline
        ↓
Execution Validation
        ↓
Reflection Pipeline
        ↓
Reflection Validation
        ↓
Final Result
```

### Current capabilities

#### Meeting Processing

* Audio file ingestion
* Video file ingestion
* Direct video URL ingestion
* Long meeting transcript chunking
* Structured meeting summaries
* Action item extraction
* Editable action cards
* End-to-end meeting validation

#### Agentic Execution

* Planner Agent
* Execution Agent
* Reflection Agent
* Multi-stage orchestration pipeline
* Tool selection and execution planning
* Reflection-based execution review

#### Google Workspace Integrations

* Gmail
* Google Calendar
* Google Tasks

#### Validation & Evaluation

* Summary validation
* Action extraction validation
* Planning validation
* Execution validation
* Reflection validation

#### Authentication & User Management

* JWT authentication
* User registration
* User login
* Protected frontend routes
* Password hashing
* Authentication middleware

#### Prompt Management

* Dynamic prompt management
* Prompt versioning
* Admin prompt editor
* Runtime prompt updates

#### Real-Time Status Updates

* WebSocket-based status streaming
* Live meeting processing progress
* Live action execution progress
* Automatic frontend reconnection
* User-scoped event delivery
* Real-time pipeline monitoring
* Automatic Alembic migrations

#### Observability

* Structured logging
* Application tracing
* Execution monitoring
* Real-time pipeline status tracking
* WebSocket event monitoring
* Log viewing endpoints

### Admin prompt management

```text
http://localhost:3000/admin
```

Administrators can:

* Create prompts
* Edit prompts
* Rollback to prompt versions
* View system logs

## Architecture

```mermaid
flowchart LR
    U[User] --> FE["Next.js frontend<br/>Zustand stores"]
    FE -->|REST + WebSocket status| BE["FastAPI backend"]
    BE --> TR["Faster-Whisper<br/>transcription"]
    BE --> LLM["Ollama (local LLM)"]
    BE --> AG["Agents: planner → execution → reflection"]
    AG --> VAL["Validators / evaluation"]
    AG --> G["Google Workspace<br/>Gmail, Calendar, Tasks"]
    BE --> DB[("PostgreSQL<br/>SQLAlchemy + Alembic")]
```

The services run together under Docker Compose:

```text
docker-compose
├── frontend     (Next.js)
├── backend      (FastAPI)
├── postgres     (PostgreSQL)
├── ollama       (Local LLM server)
└── ollama-init  (Download models)
```

### Database

Current persistence layer:

* PostgreSQL
* SQLAlchemy ORM
* Repository Pattern

Database schema is version-controlled using Alembic migrations.

Models currently include:

* User
* Prompt

### State management

Frontend global state is managed using Zustand.

Stores include:

* Action Store
* Authentication Store
* Meeting Store
* Prompt Store
* WebSocket Store

### Backend highlights

* **Agents** — Planner, Execution, and Reflection agents responsible for action planning and execution review.
* **Pipelines** — End-to-end meeting processing, planning, execution, and reflection workflows.
* **Evaluation** — Validation framework for summaries, actions, plans, execution results, and reflections.
* **Integrations** — Google Workspace, Ollama, Whisper, and authentication integrations.
* **Observability** — Structured logging, tracing, and monitoring.

### Frontend highlights

* **Next.js App Router** architecture.
* **Zustand** for global state management.
* **WebSocket-powered** real-time status updates.
* **Admin dashboard** for prompt management.
* **Modular UI components** for actions, summaries, execution results, and uploads.

## Tech stack

#### Backend

* FastAPI
* Python
* UV
* Pydantic
* SQLAlchemy
* PostgreSQL
* Alembic
* Ollama
* Faster-Whisper
* Google APIs
* WebSockets
* Docker

#### Frontend

* Next.js 15
* TypeScript
* TailwindCSS
* shadcn/ui
* Zustand
* Axios
* Docker

## Quickstart (Docker)

```bash
git clone https://github.com/saranshnaik/MeetingSummarizer.git && cd MeetingSummarizer
cp .env.example .env        # then fill in the values (see Environment Setup below)
docker compose up --build
```

Run

```bash
docker compose up --build
```

Wait until terminal logs show `Models ready`.

Application runs on:

* Frontend      `http://localhost:3000`
* Backend API   `http://localhost:8000`
* Swagger Docs  `http://localhost:8000/docs`

To stop

```bash
docker compose down
```

To Rebuild:

```bash
docker compose up --build
```

Google Workspace access needs a Google Cloud project and credentials; the steps are under *Google Workspace Setup* below.

## Local development (without Docker)



### Prerequisites

Required

* Docker Desktop
* Docker Compose

Optional (for local development)

* Python 3.12
* UV
* Node.js
* npm

### Environment Setup

Copy

.env.example

to

.env

and configure the required environment variables.

### Google Workspace Setup

#### 1. Create A Google Cloud Project

Enable:

* Gmail API
* Google Calendar API
* Google Tasks API

#### 2. Download Credentials

Download and place the `credentials.json` file inside `backend/config/`.

`token.json` will be generated automatically after authentication.

#### 3. Configure Access

When app runs for the first time, grant access required for:

* Gmail
* Google Calendar
* Google Tasks

### Local Development (Optional)

### Backend Setup

In a new terminal

#### 1. Navigate to backend

```bash
cd backend
```

#### 3. Install dependencies

```bash
uv sync
```

#### 4. Create required directories

```bash
mkdir -p data/raw data/processed data/temp logs
```

#### 5. Start backend

```bash
uvicorn main:app --reload
```

* Backend: `http://localhost:8000`
* Swagger Docs: `http://localhost:8000/docs`

### Database Initialization

Database tables are created automatically on application startup through SQLAlchemy metadata initialization.

Admin user and seed prompts are automatically inserted on application startup.

### Frontend Setup

In a new terminal

#### 1. Navigate to frontend

```bash
cd frontend
```

#### 2. Install dependencies

```bash
npm install
```

#### 3. Start development server

```bash
npm run dev
```

* Frontend: `http://localhost:3000`

## Project structure

```text
backend/
│
├── agents/              # Planner, execution, and reflection agents
├── alembic/             # Database migration related files
├── auth/                # JWT authentication and authorization
├── config/              # Application settings and credentials
├── data/                # Temporary test files and non-persistent uploaded files
├── db/                  # Database models, repositories, sessions
├── evaluation/          # Validators and evaluation framework
├── integrations/        # External service integrations
├── llms/                # Prompt templates, management and database seeding prompts
├── logs/                # Application logs
├── observability/       # Logging and tracing
├── pipelines/           # Meeting and execution pipelines
├── routes/              # Application routes
├── schemas/             # Application schemas
├── scripts/             # Utility and seeding scripts
├── services/            # Business logic services
├── test/                # Files for testing backend components
├── tools/               # Tool implementations and registry
├── utils/               # Shared utilities
│
├── .dockerignore        # Files to ignore for Dockerfile 
├── alembic.ini          # Alembic initialization 
├── Dockerfile           # Container creation commands 
├── main.py              # Application entrypoint
└── pyproject.toml       # Project backend dependencies


frontend/
│
├── app/                 # Next.js application routes
├── components/          # UI components
│   ├── actions/
│   ├── admin/
│   ├── execution/
│   ├── feedback/
│   ├── layout/
│   ├── providers/
│   ├── results/
│   ├── summary/
│   ├── ui/
│   └── upload/
│
├── hooks/               # Custom React hooks
├── lib/                 # Shared frontend utilities
├── public/              # Static assets
├── services/            # API and WebSocket services
├── store/               # Zustand stores
├── types/               # TypeScript type definitions
│
├── .dockerignore        # Files to ignore for Dockerfile 
├── Dockerfile           # Container creation commands 
├── package-lock.json    # For npm
├── package.json         # Frontend dependencies
│
├── other-configuration-files
...
```

## Results / metrics

Measured by the author during development, on local models served by Ollama:

| Metric | Result |
|---|---|
| End-to-end processing of a 45-minute meeting (transcription, summary, action items) | ~5 minutes |
| False-positive action items across 4 test meetings | 5 → 0 with the four-stage pipeline (planning, execution, reflection, validation), which verifies each action item 3 times before execution |
| Status update latency to the UI (WebSocket, optimistic UI) | < 300 ms |

The test meetings and raw measurements are not part of this repository. Output quality is also checked at run time by the validation and evaluation agents described under Features.

## Limitations & roadmap

### Current limitations

* No meeting history persistence
* No user-specific Google OAuth
* Limited evaluation analytics dashboard
* WebSocket events are currently in-memory and non-persistent

### Roadmap

Derived from the limitations above: meeting history persistence, per-user Google OAuth, an evaluation analytics dashboard, persistent WebSocket events.

## References

- Ollama, Faster-Whisper, FastAPI, SQLAlchemy, Alembic, Next.js, Zustand and Google Workspace API documentation.
- Author: Saransh.

## License

No license granted; all rights reserved.
