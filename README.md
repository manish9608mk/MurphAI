# MurphAI

<div align="center">

## Work. Trust. Reputation.

**An AI-assisted worker–job platform designed to make local work discovery, assignment management, completion records, and professional reputation more structured and transparent.**

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![MLflow](https://img.shields.io/badge/MLflow-Experiment%20Tracking-0194E2?logo=mlflow&logoColor=white)](https://mlflow.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Pytest](https://img.shields.io/badge/Testing-Pytest-0A9EDC?logo=pytest&logoColor=white)](https://pytest.org/)

</div>

---

## Table of contents

1. [Project overview](#1-project-overview)
2. [The real-world problem](#2-the-real-world-problem)
3. [Who MurphAI is for](#3-who-murphai-is-for)
4. [How MurphAI solves the problem](#4-how-murphai-solves-the-problem)
5. [End-to-end user journeys](#5-end-to-end-user-journeys)
6. [Features and current implementation](#6-features-and-current-implementation)
7. [System architecture](#7-system-architecture)
8. [Technology stack and why it is used](#8-technology-stack-and-why-it-is-used)
9. [Codebase and module responsibilities](#9-codebase-and-module-responsibilities)
10. [Database design and relationships](#10-database-design-and-relationships)
11. [Business rules and lifecycle management](#11-business-rules-and-lifecycle-management)
12. [Backend request lifecycle](#12-backend-request-lifecycle)
13. [API reference](#13-api-reference)
14. [Machine-learning implementation](#14-machine-learning-implementation)
15. [Frontend implementation](#15-frontend-implementation)
16. [Local setup and execution](#16-local-setup-and-execution)
17. [Environment configuration](#17-environment-configuration)
18. [Database migrations](#18-database-migrations)
19. [Testing and continuous integration](#19-testing-and-continuous-integration)
20. [Security and data considerations](#20-security-and-data-considerations)
21. [Current limitations](#21-current-limitations)
22. [Roadmap](#22-roadmap)
23. [Maintainer and project status](#23-maintainer-and-project-status)

---

# 1. Project overview

MurphAI is a worker-discovery and job-management application. It connects two sides of a service-work process:

- **Customers** who need a task completed and want to find and appoint a suitable worker.
- **Workers** who want to discover job opportunities, present their skills, manage assigned work, and build a record of completed jobs.

The application brings several steps that are often handled through disconnected conversations and records into one structured workflow:

```text
Post a job
   ↓
Discover workers / available jobs
   ↓
Express interest
   ↓
Review and create an assignment
   ↓
Accept or reject the assignment
   ↓
Record work progress
   ↓
Attach evidence
   ↓
Customer confirms completion
   ↓
Create and update a payment record
   ↓
Record customer feedback
   ↓
Build verified work history
```

MurphAI combines a React web frontend, a FastAPI backend, a relational database, and a machine-learning subsystem. The machine-learning component estimates whether a worker–job interaction is likely to be successful using structured worker and job attributes.

> **Project maturity:** MurphAI is an actively developed project, not a claim of a fully deployed or production-hardened marketplace. This README separates implemented functionality from limitations and future work. It does not claim that a live payment gateway, real-world trained model, or production deployment is already available.

## At a glance

| Item | Description |
|---|---|
| Product category | Worker discovery and job lifecycle management |
| Primary users | Customers and workers |
| Main workflow | Job → interest → assignment → work → evidence → confirmation → payment record → reputation |
| Backend | FastAPI application in Python |
| Frontend | React application powered by Vite |
| Database | PostgreSQL through SQLAlchemy |
| Schema changes | Alembic migrations |
| ML task | Binary classification of worker–job interaction success |
| ML models | Logistic Regression baseline and Random Forest |
| Model operations | MLflow tracking and Model Registry |
| Local runtime | Docker Compose |

---

# 2. The real-world problem

## 2.1 The problem MurphAI is addressing

Finding a worker for a repair, installation, maintenance, painting, plumbing, electrical, or other local service task can involve several separate steps. A customer may find a worker through a referral, a phone call, a messaging group, or a general listing. The job details, worker skills, agreement, progress updates, proof of completion, payment status, and customer feedback can then remain scattered across different conversations and records.

This creates practical problems for both sides.

### Problems for customers

1. **Difficult worker comparison:** A customer may have to compare people using incomplete descriptions rather than structured profiles, skills, availability, experience, and previous work.
2. **Unclear job lifecycle:** Details about who accepted a job, whether work has started, and whether it is complete may be spread across calls and messages.
3. **Limited completion evidence:** A customer may not have one place to review links or evidence submitted for a particular work record.
4. **Disconnected feedback:** A rating or comment may not be tied to a specific completed and confirmed job.
5. **Repeated coordination:** The customer may have to manually track the job, worker, completion, payment record, and feedback.

### Problems for workers

1. **Fragmented opportunities:** Workers may need to search across multiple informal channels to find suitable jobs.
2. **Hard-to-present skills:** Experience and skills may be difficult to communicate consistently to new customers.
3. **Limited work history:** A worker can complete many jobs but may not have a structured history that brings together job details, customer confirmation, evidence, and feedback.
4. **Unclear assignment status:** Workers need to know whether an opportunity is only an expression of interest, an actual assignment, or accepted work.
5. **Difficulty demonstrating reliability:** A profile is more useful when it can be supported by completed work and customer feedback rather than only self-written claims.

## 2.2 Why a structured workflow matters

The problem is not only discovering a worker. The full service lifecycle matters. A directory by itself does not record whether a job was accepted, completed, confirmed by the customer, paid, or reviewed.

MurphAI models those events as connected records. A job is connected to a customer. An assignment connects a job and a worker. A work record belongs to an accepted assignment. Evidence, customer confirmation, payment status, and reputation are linked to that work record.

This creates a more useful history than a standalone profile or an isolated review.

## 2.3 The product hypothesis

MurphAI is built around the following product hypothesis:

> When job discovery, assignment state, work evidence, customer confirmation, payment records, and feedback are connected in a single workflow, customers can make more informed choices and workers can build a more structured professional history.

This is the product problem the software is designed to address. The repository does not include a published customer study or measured market research, so this statement should be understood as the product rationale rather than a statistically validated market claim.

---

# 3. Who MurphAI is for

## 3.1 Customers

A customer is the person who needs a task completed. In the current application, a customer can register, create and manage jobs, review workers who express interest, create an assignment, and perform the customer-side completion workflow.

**Example:** A homeowner needs an electrician for a wiring repair. The customer creates a job with a title, description, location, and budget. Workers can discover the open job and express interest. The customer reviews the interested workers and assigns the job to a suitable person.

## 3.2 Workers

A worker is a person who offers services and maintains a worker profile. A worker can add profile information and skills, discover open jobs, express interest, respond to an assignment, record work progress, attach evidence references, and view verified work history.

**Example:** An electrician creates a worker profile, lists electrical and wiring skills, sets a location and availability, discovers relevant work, and expresses interest in a suitable job.

## 3.3 Platform / application operator

The repository also contains an ML training and inference subsystem. Developers or operators can generate the synthetic training dataset, train models, track experiments, register a model, assign the `champion` alias, and expose the prediction through the authenticated API.

The current code does not provide a separate ML operations dashboard or an automatic production recommendation engine.

---

# 4. How MurphAI solves the problem

| Problem | MurphAI approach | Relevant implementation |
|---|---|---|
| Job details are scattered | Store a job with a title, description, location, budget, owner, and status | `Job` model, `/jobs` routes, `job_service.py` |
| Workers are difficult to compare | Maintain worker profiles and normalized skills | `Worker` and `Skill` models, worker discovery routes |
| Opportunities are fragmented | Let workers browse open jobs and record interest | `/jobs/available`, `/job-interests` |
| Assignment state is unclear | Create explicit assignments and track pending/accepted/rejected/cancelled states | `Assignment` model and `assignment_service.py` |
| Progress is hard to track | Record work against an accepted assignment and manage work status | `Work` model and `work_service.py` |
| Completion proof is disconnected | Attach evidence type, URL, and description to a work record | `Evidence` model and `/evidence` routes |
| Customer approval is informal | Store a confirmation linked to a completed work record | `Confirmation` model and `/confirmations` |
| Payment status is difficult to track | Store an application payment record and update its status | `Payment` model and `/payments` |
| Feedback is detached from the job | Link reputation feedback to the relevant work, customer, and worker | `Reputation` model and `/reputations` |
| Work history is difficult to demonstrate | Build a verified history from completed, customer-confirmed, paid work | `worker_history_service.py` and public-profile service |
| Matching involves many factors | Estimate success likelihood from structured worker–job features | `ml/` training and inference pipeline; `/ml/predict` |

The goal is to make the service process more structured. MurphAI does not currently claim to eliminate disputes, guarantee worker quality, or guarantee successful job completion.

---

# 5. End-to-end user journeys

## 5.1 Customer journey: publish and complete a job

1. The customer creates an account and logs in.
2. The customer creates a job with its title, description, location, and budget.
3. The job is stored with an initial `open` status.
4. Workers browse jobs available to them and submit interest in the job.
5. The customer opens the list of interested workers for their job.
6. The customer creates an assignment for the selected worker.
7. The worker accepts or rejects the pending assignment.
8. After acceptance, the worker can create a work record and update its progress.
9. The worker can add evidence references while the work is in progress or completed.
10. After the work is marked completed, the customer can confirm it.
11. The customer can create a payment record after confirmation and mark the record as paid.
12. After the work is completed, confirmed, and paid, the customer can submit a rating and optional comment.

## 5.2 Worker journey: discover and build a work history

1. The worker registers and logs in.
2. The worker creates a profile containing a bio, location, experience, and availability.
3. The worker adds skills to the profile.
4. The worker browses open jobs or discovers workers through the directory tools available to the application.
5. The worker expresses interest in an open job.
6. The customer reviews the interest and may create an assignment.
7. The worker accepts or rejects the assignment.
8. For an accepted assignment, the worker creates a work record, moves it from pending to in progress, and then to completed.
9. The worker attaches evidence references to the work record.
10. Once the customer confirms the work and the payment record is marked paid, the work can appear in the worker's verified history.

## 5.3 Public worker profile use case

A customer views a worker's public profile before making a decision. The backend returns public-safe information such as the worker's name, bio, location, experience, availability, skills, count of verified work records, average rating, and available reviews.

The current verified-work definition used by the public profile is:

- The work record has `completed` status.
- A customer confirmation exists for that work.
- A payment record exists with `paid` status.

A reputation entry is included when one exists, but the reputation entry is not required for the work to count as verified.

## 5.4 ML prediction use case

A downstream part of the application or an authenticated client can send structured worker and job information to `POST /ml/predict`. The backend validates the input, derives model features, loads the registered champion model, and returns a binary prediction with a success probability.

This endpoint currently operates as a separate prediction capability. The worker discovery endpoint uses profile filters and availability ordering; the repository does not show the ML prediction being automatically applied to rank the worker directory.

---

# 6. Features and current implementation

## 6.1 Authentication and user accounts

**What it does:** Allows a person to register, log in, and access protected application routes and API operations.

**Implementation:**

- Routes are defined in `backend/app/api/auth.py` and `users.py`.
- Pydantic schemas validate registration, login, and user data.
- The authentication service handles account creation and login.
- Passwords are hashed with `pwdlib`'s recommended password-hashing configuration before storage.
- A signed JWT access token is created with the user's ID as the subject and an expiration time (30 minutes by default in the token helper).
- Protected API routes use HTTP Bearer authentication and resolve the current user ID from the token.
- The frontend stores the access token in browser local storage and adds it to requests as a Bearer token.

**Example use case:** A worker logs in once and then uses protected pages such as available jobs, assignments, work records, and worker history.

## 6.2 Job marketplace

**What it does:** Provides the customer-side job creation and management flow and the worker-side list of open jobs.

**Implementation:**

- The `Job` model stores a title, description, location, budget, status, customer ID, and creation timestamp.
- Job API routes live in `backend/app/api/jobs.py`.
- Business rules live in `backend/app/services/job_service.py`.
- New jobs begin with `open` status.
- Workers can retrieve open jobs that do not belong to their own user account.
- Customers can retrieve their own jobs and update or delete jobs they own.
- The budget cannot be changed after a job has moved away from the open state.

**Example use case:** A customer creates a plumbing job with a location and budget. The job becomes visible in the available-jobs list for other authenticated users.

## 6.3 Worker profiles and skills

**What it does:** Gives workers a structured profile that customers can inspect.

**Implementation:**

- The `Worker` model is linked to a user account and contains bio, location, experience years, availability, and timestamps.
- A worker profile is associated with one user account.
- Skills are represented separately and connected through the `worker_skills` many-to-many association table.
- Skill names have a normalized unique value to avoid duplicate spelling variations in the skill catalogue.
- The skills API supports listing, adding, and removing a worker's skills.

**Example use case:** A worker lists electrical repair, wiring, and appliance repair so customers can understand the services they offer.

## 6.4 Worker discovery

**What it does:** Lets an authenticated user search the worker directory using profile-related filters.

**Implementation:**

The discovery service supports:

- Text search over a worker's associated user name and bio.
- Location filtering.
- Skill filtering.
- An `available_only` filter.
- Pagination using `limit` and `offset`.
- Sorting that places available workers first and then considers profile update time.

The public profile endpoint returns skills and verified-work/review summaries.

**Example use case:** A customer looking for a plumber in a particular location searches by location and skill and filters to available workers.

**Important distinction:** This is database-driven filtering and sorting. It should not be described as an ML-ranked recommendation engine.

## 6.5 Job interests

**What it does:** Lets a worker indicate interest in an open job before the customer makes an assignment.

**Implementation:**

- A `JobInterest` record links a job and worker and stores a status and timestamps.
- The worker must have a worker profile.
- The job must still be open.
- A worker cannot express interest in their own job.
- A worker must be available.
- A worker cannot create a duplicate active interest for the same job. A withdrawn interest can be submitted again.
- Only the job owner can view the list of workers interested in that job.
- A worker can withdraw their own pending interest.

**Example use case:** Three workers express interest in a repair job. The customer can view those workers and decide whom to assign.

## 6.6 Assignments

**What it does:** Turns a selected worker's interest into an explicit job–worker assignment.

**Implementation:**

- An `Assignment` record connects one job to one worker.
- Only the customer who owns the job can create or cancel its assignment.
- The job must be open and the worker must be available.
- Duplicate assignments for the same job and worker are rejected by service logic.
- The assigned worker can accept or reject a pending assignment.
- When a worker accepts, the assignment becomes accepted, the worker is marked unavailable, and the job moves to assigned.
- Access checks ensure that only the assigned worker can accept or reject that assignment.

**Example use case:** A customer selects one of the interested electricians. The worker receives an assignment and accepts it before starting the work record.

## 6.7 Work tracking

**What it does:** Stores the execution record for an accepted assignment.

**Implementation:**

- A `Work` record belongs to an assignment.
- The service allows work creation only after the assignment is accepted.
- Only the worker attached to the assignment can create and update that work record.
- One work record is allowed per assignment through a unique assignment reference.
- Work status moves from `pending` to `in_progress` and then to `completed`.
- The service records start and completion timestamps and updates the linked job status as work progresses.
- Completed work cannot be edited through the work update operation.

**Example use case:** The worker starts a job, changes the work status to in progress, and marks it completed when the task is finished.

## 6.8 Evidence records

**What it does:** Associates supporting evidence references with a work record.

**Implementation:**

- An `Evidence` record stores a work ID, evidence type, URL, optional description, and creation time.
- Only the worker assigned to the work can add evidence.
- Evidence can be added when the work is in progress or completed.
- The customer and assigned worker can retrieve evidence for the work.

**Example use case:** A worker adds a URL to before-and-after images or a supporting document for the completed repair.

**Storage note:** The current model stores evidence URLs and metadata. It does not itself implement a file-upload service or object-storage bucket.

## 6.9 Customer confirmation

**What it does:** Records that the customer has confirmed a completed work record.

**Implementation:**

- A `Confirmation` record links to a work record and the customer who confirms it.
- Work must already have `completed` status.
- Only the customer who owns the job can confirm it.
- The service prevents more than one confirmation record for the same work.

**Example use case:** After reviewing the finished task and evidence, the customer confirms that the work is complete.

## 6.10 Payment records

**What it does:** Tracks the application-level payment status associated with completed work.

**Implementation:**

- A `Payment` record links the work, customer, and worker and stores amount, status, optional transaction reference, and payment timestamps.
- Payment creation is allowed only after work is completed and confirmed.
- The customer who owns the job creates the payment record.
- The initial payment status is `pending`.
- The current `PATCH /payments/{payment_id}/paid` operation changes the record to `paid` and records a timestamp.

**Critical limitation:** This is payment-record/status management. The inspected code does not integrate a payment gateway, collect card/bank details, or transfer money. The README must not describe this as live online payment processing.

## 6.11 Reputation and feedback

**What it does:** Stores customer feedback linked to a specific worker and completed work.

**Implementation:**

- A `Reputation` record includes the work, customer, worker, rating, optional comment, and creation timestamp.
- Only the customer who owns the job can submit feedback.
- Work must be completed and confirmed.
- A payment record must exist and have `paid` status.
- The service prevents duplicate reputation entries for the same work.
- Public profile and verified history services use available reputation records to calculate average rating and display reviews.

**Example use case:** After the customer confirms completion and marks the payment record as paid, they submit a rating and comment for the worker.

## 6.12 Verified work history

**What it does:** Gives a worker a structured record of jobs that passed the application's completion checks.

A work record is counted as verified when all three conditions are met:

1. `Work.status == "completed"`.
2. A linked customer confirmation exists.
3. A linked payment record exists with `Payment.status == "paid"`.

Reputation is included when available, but it is not required for a work record to appear in verified history.

The history response includes job information, work description, dates, evidence, confirmation, payment, optional reputation, total verified work count, and average rating.

---

# 7. System architecture

## 7.1 High-level architecture

```mermaid
flowchart TB
    CUSTOMER[Customer] --> WEB[React Web Application]
    WORKER[Worker] --> WEB
    WEB -->|HTTP + JSON| API[FastAPI Application]
    API --> AUTH[JWT Authentication / Access Checks]
    API --> SCHEMA[Pydantic Request and Response Schemas]
    API --> SERVICES[Business Service Layer]
    SERVICES --> DB[(PostgreSQL)]
    DB --- ALEMBIC[Alembic Migration History]
    SERVICES --> ML_SERVICE[ML Inference Service]
    ML_SERVICE --> MLFLOW[MLflow Model Registry]
    MLFLOW --> CHAMPION[Champion scikit-learn Model]
    API --> OPENAPI[OpenAPI / Swagger / ReDoc]
```

## 7.2 Request processing path

A typical authenticated API request follows this path:

```mermaid
sequenceDiagram
    participant Browser
    participant React
    participant API as FastAPI Route
    participant Auth as JWT / Dependencies
    participant Schema as Pydantic Schema
    participant Service as Service Layer
    participant ORM as SQLAlchemy
    participant DB as PostgreSQL

    Browser->>React: User action
    React->>API: HTTP request + Bearer token
    API->>Auth: Resolve authenticated user
    Auth-->>API: User ID / authorization result
    API->>Schema: Validate request data
    Schema-->>API: Validated object
    API->>Service: Execute business operation
    Service->>ORM: Query or update models
    ORM->>DB: SQL operation
    DB-->>ORM: Rows / transaction result
    ORM-->>Service: Model objects
    Service-->>API: Result or domain exception
    API-->>React: JSON response / HTTP error
    React-->>Browser: Updated interface
```

## 7.3 Architectural responsibilities

| Layer | Responsibility | Main location |
|---|---|---|
| Presentation | Screens, navigation, forms, and user interactions | `frontend/src/pages/` |
| API client | Sends requests, attaches token, handles responses and errors | `frontend/src/services/api.js` |
| API routing | Maps HTTP requests to service functions | `backend/app/api/` |
| Validation | Defines request and response contracts | `backend/app/schemas/` |
| Authentication and access | Validates JWTs, resolves user identity, checks ownership | `backend/app/core/security.py`, `dependencies.py` |
| Business logic | Enforces workflow rules and coordinates database operations | `backend/app/services/` |
| Persistence | Maps Python objects to relational tables | `backend/app/models/`, `database/` |
| Schema evolution | Applies versioned database migrations | `alembic/` |
| ML processing | Loads, engineers, trains, evaluates, and serves model predictions | `ml/` and `backend/app/services/ml_service.py` |

---

# 8. Technology stack and why it is used

The following table explains both the technology and its role in this implementation.

| Technology | Where it is used | Why it is used in MurphAI |
|---|---|---|
| **Python 3.12** | Backend and ML code | Provides one language for API services, data processing, model training, and inference. |
| **FastAPI** | `backend/app/main.py`, `backend/app/api/` | Defines REST endpoints, dependency injection, request handling, and generated OpenAPI documentation. |
| **Uvicorn** | Backend runtime and Docker command | Runs the FastAPI application as an ASGI server. |
| **Pydantic** | `backend/app/schemas/` and application settings | Validates incoming request data and defines consistent response contracts. |
| **React 19** | `frontend/src/` | Builds the interactive customer and worker web interface from reusable components and pages. |
| **Vite** | `frontend/` | Provides the frontend development server and production build tooling. |
| **React Router** | `frontend/src/App.jsx` | Maps URL paths to pages and groups authenticated pages behind a protected route. |
| **Lucide React** | Frontend page components | Supplies consistent icons for interface actions and navigation. |
| **PostgreSQL 16** | Docker Compose database service | Stores related users, jobs, worker profiles, assignments, work records, evidence, and reputation records in a relational database. |
| **SQLAlchemy 2.x** | `backend/app/models/`, `database.py`, services | Maps Python models to database tables and provides query/session handling. |
| **psycopg** | PostgreSQL connection URL | Provides the PostgreSQL database driver used by SQLAlchemy. |
| **Alembic** | `alembic/` | Versions database schema changes so environments can move forward through reviewed migrations. |
| **PyJWT** | `backend/app/core/security.py` | Creates and validates signed JWT access tokens. |
| **pwdlib** | `backend/app/core/security.py` | Hashes passwords before storage and verifies passwords during login. |
| **pandas** | `ml/src/data/`, `ml/src/features/` | Loads CSV interaction data and prepares feature DataFrames for training and inference. |
| **NumPy** | ML numerical dependencies | Supports numerical operations used by the Python ML ecosystem and model workflows. |
| **scikit-learn** | `ml/src/models/`, `evaluation/`, `inference/` | Implements Logistic Regression, Random Forest, train/validation/test splitting, and classification metrics. |
| **joblib** | `ml/models/` model artifacts | Persists locally trained scikit-learn model artifacts. |
| **MLflow** | `ml/src/tracking/`, `registry/` | Logs parameters, metrics, and models; registers model versions; exposes a stable `champion` alias for inference. |
| **Pytest** | `backend/tests/`, `ml/tests/` | Runs automated backend and ML tests. |
| **Docker** | `infrastructure/docker/Dockerfile` | Packages the backend and ML runtime into a consistent container image. |
| **Docker Compose** | `docker-compose.yml` | Runs the backend and PostgreSQL together for local development. |
| **GitHub Actions** | `.github/workflows/ci.yml` | Runs dependency installation, model preparation, Pytest, and Docker image build on pushes and pull requests to `main`. |

Pinned backend dependencies are listed in `requirements.txt`. Frontend dependencies and scripts are declared in `frontend/package.json` and `frontend/package-lock.json`.

---

# 9. Codebase and module responsibilities

```text
MurphAI/
├── backend/
│   ├── app/
│   │   ├── api/                 # HTTP endpoints grouped by resource
│   │   ├── core/                # Settings, security, dependencies, middleware, errors
│   │   ├── database/            # SQLAlchemy engine, sessions, Base
│   │   ├── models/              # Relational database models
│   │   ├── schemas/             # Pydantic request and response schemas
│   │   ├── services/            # Business logic and ML service integration
│   │   └── main.py              # FastAPI application and router registration
│   └── tests/                   # Backend tests and fixtures
│
├── frontend/
│   ├── public/                  # Static assets
│   └── src/
│       ├── components/          # Reusable UI components and ProtectedRoute
│       ├── pages/               # Landing, auth, jobs, workers, assignments, work
│       ├── services/api.js       # Shared HTTP client and API functions
│       ├── App.jsx               # React Router route configuration
│       └── main.jsx              # Frontend entry point
│
├── ml/
│   ├── data/synthetic/          # Synthetic worker-job interactions CSV
│   ├── models/                  # Local serialized model files
│   ├── src/
│   │   ├── data/                # Dataset generation, loading, validation, splitting
│   │   ├── evaluation/          # Model evaluation and comparison
│   │   ├── features/            # Shared feature engineering and inference preparation
│   │   ├── inference/           # Prediction and champion-model loading
│   │   ├── models/              # Logistic Regression and Random Forest training
│   │   ├── registry/            # MLflow model registration and alias management
│   │   └── tracking/            # MLflow experiment and artifact configuration
│   └── tests/                   # ML unit tests
│
├── alembic/
│   └── versions/                # Versioned schema migration scripts
│
├── infrastructure/
│   └── docker/Dockerfile        # Backend + ML container image
│
├── .github/workflows/ci.yml     # Automated test and image-build workflow
├── .env.example                 # Environment-variable template
├── docker-compose.yml           # Backend and PostgreSQL services
├── alembic.ini                  # Alembic configuration
├── pytest.ini                   # Pytest import configuration
├── requirements.txt             # Python dependencies
└── README.md
```

## 9.1 Backend API modules

| File | Responsibility |
|---|---|
| `auth.py` | Registration and login |
| `users.py` | Current-user and user resource operations |
| `jobs.py` | Job creation, listing, ownership, updates, and status changes |
| `workers.py` | Worker profiles, discovery, public profiles, verified history |
| `skills.py` | Worker skill listing and management |
| `job_interests.py` | Worker interest and customer review of job interests |
| `assignments.py` | Assignment creation, retrieval, acceptance, rejection, cancellation |
| `work.py` | Work creation, retrieval, description updates, status transitions |
| `evidence.py` | Evidence metadata and URL references |
| `confirmation.py` | Customer confirmation for completed work |
| `payment.py` | Payment records and paid-status operation |
| `reputation.py` | Customer ratings and feedback |
| `ml.py` | Authenticated worker–job success prediction endpoint |

## 9.2 Service modules

API route files are intentionally thin. They validate inputs, resolve dependencies, and call service functions. Service modules contain the application rules, database queries, ownership checks, and status transitions.

Examples:

- `job_service.py` protects job ownership and job-state rules.
- `worker_discovery_service.py` applies profile, location, skill, availability, and pagination filters.
- `assignment_service.py` ensures the job is open, the worker is available, and the customer owns the job before assigning.
- `work_service.py` ensures work belongs to an accepted assignment and validates work status transitions.
- `worker_history_service.py` joins completed work with customer confirmation and paid payment records.
- `ml_service.py` converts validated API input into model features and delegates prediction to the ML inference module.

This separation makes business rules easier to test and prevents database and workflow logic from being duplicated across route handlers.

---

# 10. Database design and relationships

MurphAI uses a relational model because the main domain contains connected entities with ownership and lifecycle constraints.

## 10.1 Main entities

| Entity | Important information | Purpose |
|---|---|---|
| `User` | Name, email, password hash | Account identity for customers and workers |
| `Worker` | User ID, bio, location, experience, availability | Worker-specific profile information |
| `Skill` | Skill name and normalized name | Reusable skill catalogue |
| `worker_skills` | Worker ID and skill ID | Many-to-many worker-to-skill association |
| `Job` | Title, description, location, budget, status, customer ID | Customer's work request |
| `JobInterest` | Job ID, worker ID, status | Worker's expression of interest |
| `Assignment` | Job ID, worker ID, status | Customer's selected worker for a job |
| `Work` | Assignment ID, status, description, started/completed times | Execution record for an accepted assignment |
| `Evidence` | Work ID, type, URL, description | Evidence metadata linked to work |
| `Confirmation` | Work ID, customer ID, comment, confirmation time | Customer acknowledgement of completed work |
| `Payment` | Work ID, customer ID, worker ID, amount, status, transaction reference | Application payment record |
| `Reputation` | Work ID, customer ID, worker ID, rating, comment | Feedback connected to a work record |

## 10.2 Relationship overview

```mermaid
erDiagram
    USER ||--o| WORKER : has_profile
    USER ||--o{ JOB : creates
    WORKER ||--o{ JOB_INTEREST : expresses
    JOB ||--o{ JOB_INTEREST : receives
    JOB ||--o{ ASSIGNMENT : has
    WORKER ||--o{ ASSIGNMENT : receives
    ASSIGNMENT ||--o| WORK : produces
    WORK ||--o{ EVIDENCE : contains
    WORK ||--o| CONFIRMATION : receives
    WORK ||--o| PAYMENT : has_record
    WORK ||--o| REPUTATION : receives
    WORKER }o--o{ SKILL : has
```

The diagram represents the main domain relationships. Actual constraints and access rules are enforced by SQLAlchemy models, database constraints, service logic, and request dependencies.

## 10.4 Container implementation

The supplied Dockerfile uses `python:3.12-slim`, installs the pinned Python requirements, copies the backend, ML, and Alembic source into the image, and runs the API as a non-root `murphai` user. It exposes port `8000` and defines a health check against `/ready`.

Docker Compose runs two services for local development:

- `backend`: builds the FastAPI + ML image, loads `.env`, waits for PostgreSQL to report healthy, and exposes the API on host port `8000`.
- `postgres`: runs PostgreSQL 16, exposes host port `5432`, uses `pg_isready` for its health check, and stores database data in a named volume.

Compose also defines named volumes for MLflow tracking metadata and model artifacts so these are kept separately from the container filesystem.

## 10.3 Why relational storage fits this problem

- A job belongs to a customer.
- A worker profile belongs to a user.
- An assignment must connect a real job and a real worker.
- Work must be linked to an accepted assignment.
- Evidence, confirmation, payment, and reputation must refer to the correct work record.
- Ownership and lifecycle rules require consistent joins and transactions.

PostgreSQL provides persistent relational storage for these connected records. SQLAlchemy provides the Python mapping and query layer, while Alembic versions schema changes.

---

# 11. Business rules and lifecycle management

A key part of MurphAI is that records do not simply change status arbitrarily. The service layer validates who can perform an operation and whether the requested transition is allowed.

## 11.1 Job lifecycle

The job status constants and transition rules are defined in `backend/app/core/job_status.py`.

```mermaid
stateDiagram-v2
    [*] --> open
    open --> assigned
    open --> cancelled
    assigned --> in_progress
    assigned --> cancelled
    in_progress --> completed
    in_progress --> cancelled
    completed --> [*]
    cancelled --> [*]
```

`completed` and `cancelled` are terminal states in the current transition map.

## 11.2 Assignment lifecycle

Assignments begin as `pending`. The assigned worker can accept or reject a pending assignment. The customer can cancel a pending assignment. The service validates the caller's relationship to the job or worker before changing state.

When an assignment is accepted:

- Assignment status becomes `accepted`.
- Worker availability becomes `false`.
- Job status becomes `assigned`.

## 11.3 Work lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> in_progress
    in_progress --> completed
    completed --> [*]
```

- Work can be created only for an accepted assignment.
- Only the assigned worker can create or update the work record.
- Starting work records `started_at` and updates the linked job to `in_progress`.
- Completing work records `completed_at` and updates the linked job to `completed`.
- Completed work cannot be edited through the work-description update operation.

## 11.4 Completion, confirmation, payment, and reputation rules

The application enforces the following sequence:

```mermaid
flowchart TD
    A[Work marked completed] --> B[Customer confirms work]
    B --> C[Customer creates payment record]
    C --> D[Payment record marked paid]
    D --> E[Customer submits reputation]
    E --> F[Verified work history can include this work]
```

The backend checks:

- Confirmation is allowed only for completed work and only by the customer who owns the job.
- Payment record creation is allowed only after work is completed and confirmed.
- The customer who owns the job creates the payment record.
- The paid operation updates the payment record's status and timestamp; it does not execute a bank or payment-provider transaction.
- Reputation can be submitted only after completed work, customer confirmation, and a paid payment record.
- The verified-history query requires completed work, an existing confirmation, and a payment record marked paid. A reputation entry is optional for inclusion.

These rules are important to the meaning of a "verified work" record in the current implementation.

---

# 12. Backend request lifecycle

## 12.1 FastAPI application

`backend/app/main.py` creates the FastAPI application, configures logging and request logging middleware, applies CORS settings when origins are configured, registers domain exception handlers, and includes the routers for users, authentication, jobs, workers, skills, assignments, interests, work, evidence, confirmation, payments, reputation, and ML.

FastAPI also exposes:

| Endpoint | Purpose |
|---|---|
| `GET /` | Basic application response |
| `GET /health` | Confirms the API process is alive |
| `GET /ready` | Runs a database query to check database readiness |
| `GET /docs` | Swagger UI / interactive OpenAPI documentation |
| `GET /redoc` | ReDoc API documentation |

A successful `/health` response does not prove database connectivity. Use `/ready` to check whether the backend can query its configured database.

## 12.2 Request schemas

Pydantic schema modules under `backend/app/schemas/` define the expected request and response formats. This helps reject invalid data before business logic changes the database.

Examples include:

- `JobCreate`, `JobUpdate`, and `JobStatusUpdate`.
- `WorkerCreate`, `WorkerUpdate`, and profile/discovery response schemas.
- `AssignmentCreate` and assignment response schemas.
- `WorkCreate`, `WorkUpdate`, and `WorkStatusUpdate`.
- `EvidenceCreate`, `ConfirmationCreate`, `PaymentCreate`, and `ReputationCreate`.
- `WorkerJobPredictionRequest` and `WorkerJobPredictionResponse`.

## 12.3 Database sessions

`backend/app/database/database.py` creates the SQLAlchemy engine and session factory from the configured `DATABASE_URL`. The `get_db` dependency creates a session for the request, rolls back on an exception, and closes the session when the request finishes.

## 12.4 Authentication and authorization

The application uses two related checks:

- **Authentication:** Is the request associated with a valid signed access token?
- **Authorization:** Is the authenticated user permitted to access or change this particular resource?

The dependency helpers include ownership checks for users, jobs, workers, and assignments. Service functions also enforce workflow ownership for operations such as interest submission, assignment acceptance, work updates, confirmation, payment, and reputation.

---

# 13. API reference

All paths below are relative to the backend origin, for example `http://localhost:8000`. Routes that use the current-user dependency require an `Authorization: Bearer <access_token>` header. The backend's OpenAPI page at `/docs` remains the authoritative interactive reference for request fields and response schemas.

## 13.1 Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/auth/register` | Register a user |
| `POST` | `/auth/login` | Authenticate and receive an access token |

## 13.2 Users

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/users/me` | Get the authenticated user's details |
| `GET` | `/users/{user_id}` | Get a user resource, subject to access checks |
| `PUT` | `/users/{user_id}` | Update an authorized user resource |
| `DELETE` | `/users/{user_id}` | Delete an authorized user resource |

## 13.3 Jobs

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/jobs/` | Create a job |
| `GET` | `/jobs/` | List jobs |
| `GET` | `/jobs/available` | List open jobs available to the current user |
| `GET` | `/jobs/mine` | List jobs created by the current customer |
| `GET` | `/jobs/{job_id}` | Get a job |
| `PUT` | `/jobs/{job_id}` | Update an owned job |
| `DELETE` | `/jobs/{job_id}` | Delete an owned job |
| `PATCH` | `/jobs/{job_id}/status` | Change job status through allowed transitions |

## 13.4 Workers and skills

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/workers/` | Create a worker profile |
| `GET` | `/workers/` | List worker profiles |
| `GET` | `/workers/discover` | Search workers by text, location, skill, and availability |
| `GET` | `/workers/me` | Get the current user's worker profile |
| `GET` | `/workers/me/history` | Get the current worker's verified work history |
| `GET` | `/workers/{worker_id}/profile` | Get a public worker profile with skill and reputation summary |
| `GET` | `/workers/{worker_id}` | Get a worker resource |
| `PUT` | `/workers/{worker_id}` | Update an owned worker profile |
| `DELETE` | `/workers/{worker_id}` | Delete an owned worker profile |
| `GET` | `/workers/{worker_id}/skills` | List worker skills |
| `POST` | `/workers/{worker_id}/skills` | Add a worker skill |
| `DELETE` | `/workers/{worker_id}/skills/{skill_id}` | Remove a worker skill |

The worker discovery endpoint accepts optional query parameters: `search`, `location`, `skill`, `available_only`, `limit`, and `offset`.

## 13.5 Job interests

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/job-interests/` | Express interest in a job |
| `GET` | `/job-interests/mine` | List the current worker's interests |
| `PATCH` | `/job-interests/{interest_id}/withdraw` | Withdraw a pending interest |
| `GET` | `/jobs/{job_id}/interests` | Let the job owner view interested workers |

## 13.6 Assignments

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/assignments/` | Assign a worker to a job |
| `GET` | `/assignments/mine` | List assignments for the current worker |
| `GET` | `/assignments/{assignment_id}` | Get an assignment when authorized |
| `PATCH` | `/assignments/{assignment_id}/accept` | Accept a pending assignment |
| `PATCH` | `/assignments/{assignment_id}/reject` | Reject a pending assignment |
| `PATCH` | `/assignments/{assignment_id}/cancel` | Cancel a pending assignment as the job owner |

## 13.7 Work and evidence

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/works/` | Create work for an accepted assignment |
| `GET` | `/works/mine` | List the current worker's work records |
| `GET` | `/works/assignment/{assignment_id}` | Get work for an assignment |
| `GET` | `/works/job/{job_id}` | Get work associated with a job |
| `GET` | `/works/{work_id}` | Get a work record |
| `PUT` | `/works/{work_id}` | Update work description when permitted |
| `PATCH` | `/works/{work_id}/status` | Advance work status |
| `POST` | `/evidence/` | Add evidence metadata/URL to work |
| `GET` | `/evidence/work/{work_id}` | List evidence for work |
| `GET` | `/evidence/{evidence_id}` | Get an evidence record |

## 13.8 Confirmation, payment, and reputation

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/confirmations/` | Confirm completed work as the job customer |
| `GET` | `/confirmations/work/{work_id}` | Get confirmation for work |
| `GET` | `/confirmations/{confirmation_id}` | Get a confirmation record |
| `POST` | `/payments/` | Create a payment record after confirmation |
| `PATCH` | `/payments/{payment_id}/paid` | Mark the payment record as paid |
| `GET` | `/payments/work/{work_id}` | Get the payment record for work |
| `GET` | `/payments/{payment_id}` | Get a payment record |
| `POST` | `/reputations/` | Submit customer feedback for eligible work |
| `GET` | `/reputations/work/{work_id}` | Get reputation for work |
| `GET` | `/reputations/{reputation_id}` | Get a reputation record |

## 13.9 Machine-learning API

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/ml/predict` | Predict worker–job interaction success using the registered champion model |

The ML endpoint requires an authenticated request and a model available through the configured MLflow registry.

---

# 14. Machine-learning implementation

## 14.1 ML objective

The current ML task is a binary classification problem:

> Given the available worker and job information before work starts, estimate whether that worker–job interaction is likely to be successful.

The target column is `successful`:

- `1` represents a successful synthetic outcome.
- `0` represents an unsuccessful synthetic outcome.

The model is decision support for experimentation. It is not a guarantee of real job performance.

## 14.2 Dataset and its limitations

The repository includes `ml/data/synthetic/worker_job_interactions.csv` and a generator in `ml/src/data/generate_synthetic_data.py`.

The generator is configured with:

| Generator setting | Value |
|---|---:|
| Synthetic workers | 200 |
| Synthetic jobs | 300 |
| Candidate workers sampled per job | 15 |
| Random seed | 42 |
| Maximum generated worker–job rows | 4,500 |

Each row represents one candidate worker considered for one job. Synthetic worker attributes include experience, completed-job count, success rate, rating, location, and skills. Synthetic job attributes include required skills, location, budget, and complexity.

The generator creates a synthetic success label using a probability function based on skill compatibility, worker experience, historical success rate, rating, location compatibility, and job complexity.

**Data limitation:** these are generated examples, not verified real marketplace outcomes. Metrics measured on this dataset describe model performance on the generated data only. They must not be represented as proof of production accuracy or real-world hiring quality.

## 14.3 Data loading and validation

`ml/src/data/data_loader.py` loads the CSV into a pandas DataFrame and validates:

- The dataset is not empty.
- Required columns are present.
- Required values do not contain missing entries.
- The target contains only `0` and `1`.
- Expected numeric columns contain numeric data.

This prevents malformed input data from silently entering the training pipeline.

## 14.4 Feature engineering

The feature engineering module converts raw worker–job information into the model's feature matrix.

### Input features

| Feature | Meaning |
|---|---|
| `worker_experience_years` | Worker's experience in years |
| `worker_completed_jobs` | Historical completed-job count |
| `worker_success_rate` | Historical success rate |
| `worker_rating` | Worker's rating value |
| `required_skill_count` | Number of skills required by the job |
| `matched_skill_count` | Number of required skills matched by the worker |
| `skill_match_ratio` | Proportion of required skills matched |
| `location_match` | Whether worker and job locations match |
| `distance_km` | Distance feature supplied for the interaction |
| `job_complexity` | Job complexity level |
| `job_budget` | Budget available for the job |

### Engineered features

The code derives:

- `skill_gap = required_skill_count - matched_skill_count`
- `worker_reliability_score = worker_success_rate * (worker_rating / 5.0)`
- `budget_per_complexity = job_budget / job_complexity`

At inference time, `skill_match_ratio` is calculated as:

`matched_skill_count / required_skill_count`

Training and inference use dedicated preparation paths. Keeping their feature definitions and ordering aligned is important because the trained model expects the same columns in the same order.

## 14.5 Train, validation, and test split

The dataset-splitting code uses stratified splitting with a fixed random state:

| Split | Proportion | Intended use |
|---|---:|---|
| Training | 60% | Fit model parameters |
| Validation | 20% | Compare and evaluate models during development |
| Test | 20% | Hold-out data for final evaluation |

The current split implementation uses `random_state=42` and stratifies by the target label. The Random Forest training script reports validation metrics; do not claim a final test-set score unless a test evaluation is separately run and recorded.

## 14.6 Models implemented

### Logistic Regression baseline

The baseline implementation uses a scikit-learn `Pipeline` with:

1. `StandardScaler` to scale numeric values.
2. `LogisticRegression` as the binary classifier.

It provides a simpler reference model against which the Random Forest model can be compared.

### Random Forest classifier

The current Random Forest training configuration is:

| Parameter | Value |
|---|---:|
| `n_estimators` | 200 |
| `max_depth` | 10 |
| `min_samples_split` | 5 |
| `min_samples_leaf` | 2 |
| `random_state` | 42 |
| `n_jobs` | -1 |

The model is trained on the engineered feature set and saved as a local Joblib artifact. The training script evaluates validation predictions and probabilities.

## 14.7 Evaluation metrics

The code calculates:

- **Accuracy:** proportion of predictions that are correct.
- **Precision:** proportion of predicted successful cases that are actually labelled successful.
- **Recall:** proportion of successful-labelled cases identified by the model.
- **F1 score:** harmonic mean of precision and recall.
- **ROC-AUC:** ability to distinguish the two target classes across probability thresholds.

No performance figures are hardcoded in this README because model scores depend on the dataset and training run. Use the printed output or MLflow run to report measured results.

## 14.8 MLflow tracking and model registry

MurphAI uses MLflow to make model experiments and inference model selection more manageable.

Current configuration includes:

- Experiment name: `murphai-worker-job-matching`.
- Registered model name: `murphai-worker-job-matching`.
- Model alias: `champion`.
- Local tracking fallback: SQLite, unless `MLFLOW_TRACKING_URI` is configured.
- Local artifact directory: configured through `MLFLOW_ARTIFACT_ROOT` or the project default.

Training logs model parameters, validation metrics, and the model artifact to MLflow. The registry helper can register the latest eligible Random Forest run and assign the `champion` alias.

The inference module resolves the model through the registered model alias and caches the loaded model in process memory. Clearing the cache allows the running application to load the currently assigned champion on the next prediction.

## 14.9 Prediction API input and output

The request schema includes:

| Field | Validation / meaning |
|---|---|
| `worker_experience_years` | Integer, minimum 0 |
| `worker_completed_jobs` | Integer, minimum 0 |
| `worker_success_rate` | Number from 0 to 1 |
| `worker_rating` | Number from 0 to 5 |
| `required_skill_count` | Integer, minimum 1 |
| `matched_skill_count` | Integer, minimum 0; inference logic also checks it does not exceed required skills |
| `location_match` | Integer, 0 or 1 |
| `distance_km` | Number, minimum 0 |
| `job_complexity` | Integer, minimum 1 |
| `job_budget` | Number greater than 0 |

Example request body:

```json
{
  "worker_experience_years": 5,
  "worker_completed_jobs": 30,
  "worker_success_rate": 0.90,
  "worker_rating": 4.7,
  "required_skill_count": 3,
  "matched_skill_count": 3,
  "location_match": 1,
  "distance_km": 5.0,
  "job_complexity": 2,
  "job_budget": 5000.0
}
```

Example response shape:

```json
{
  "predicted_success": 1,
  "success_probability": 0.87,
  "model_name": "RandomForest"
}
```

The probability above is an illustrative response shape, not a reported model result. The actual value is generated at inference time by the registered model.

## 14.10 ML source map

| Path | Responsibility |
|---|---|
| `ml/src/data/generate_synthetic_data.py` | Creates synthetic workers, jobs, candidate interactions, and labels |
| `ml/src/data/data_loader.py` | Reads and validates the CSV |
| `ml/src/data/dataset_split.py` | Creates stratified train, validation, and test sets |
| `ml/src/features/feature_engineering.py` | Builds model features for training and evaluation |
| `ml/src/features/inference_features.py` | Converts one API request into model-ready features |
| `ml/src/models/train_baseline.py` | Trains and evaluates Logistic Regression baseline |
| `ml/src/models/train_random_forest.py` | Trains and evaluates Random Forest |
| `ml/src/models/model_io.py` | Saves and loads local model artifacts |
| `ml/src/tracking/mlflow_tracking.py` | Configures experiments and logs parameters, metrics, and models |
| `ml/src/registry/model_registry.py` | Registers model versions and manages the champion alias |
| `ml/src/inference/champion_predict.py` | Loads the champion model and produces predictions |
| `backend/app/services/ml_service.py` | Connects validated API input to ML feature preparation and inference |
| `backend/app/api/ml.py` | Exposes the authenticated prediction endpoint |

---

# 15. Frontend implementation

The frontend lives in `frontend/` and uses React, Vite, React Router, and Lucide React.

## 15.1 Route structure

The route configuration is in `frontend/src/App.jsx`.

| Route | Page | Access |
|---|---|---|
| `/` | Landing page | Public |
| `/login` | Login | Public |
| `/register` | Registration | Public |
| `/dashboard` | Dashboard | Protected |
| `/jobs/new` | Create job | Protected |
| `/jobs/available` | Browse available jobs | Protected |
| `/jobs/:jobId` | Job details | Protected |
| `/jobs/:jobId/interests` | Interested workers for a job | Protected |
| `/assignments` | Worker assignments | Protected |
| `/works/:workId` | Work details and progress | Protected |
| `/workers/history` | Worker history | Protected |
| `/workers/discover` | Worker discovery | Protected |
| `/jobs/mine` | Customer's jobs | Protected |
| `/workers/:workerId/profile` | Public worker profile page | Protected in current route configuration |
| `/workers/profile` | Current worker profile | Protected |

The `ProtectedRoute` component is used to group authenticated application pages. Unknown paths redirect to the landing page.

## 15.2 API client

`frontend/src/services/api.js` centralizes calls to the backend.

It:

- Reads the API base URL from `VITE_API_BASE_URL`, defaulting to `http://localhost:8000`.
- Reads the `access_token` from browser local storage.
- Adds an `Authorization: Bearer ...` header when a token is present.
- Sends JSON request bodies for application operations.
- Parses JSON or text responses.
- Handles `204 No Content` responses.
- Removes the stored access token on a `401 Unauthorized` response.
- Converts unsuccessful responses into JavaScript errors for the UI to handle.

## 15.3 Frontend commands

Run commands from the `frontend/` directory:

| Command | Use |
|---|---|
| `npm install` | Install JavaScript dependencies |
| `npm run dev` | Start local Vite development server |
| `npm run build` | Create the production bundle in `dist/` |
| `npm run preview` | Preview the production bundle locally |
| `npm run lint` | Run ESLint |

The frontend is a separate development/build process from the FastAPI backend. Building the frontend does not deploy or start the backend or database.

---

# 16. Local setup and execution

## 16.1 Prerequisites

- Git
- Docker Desktop with Docker Compose
- Node.js and npm for the frontend
- Python 3.12 if you also want to run backend or ML commands directly on the host

## 16.2 Clone the repository

```bash
git clone https://github.com/manish9608mk/MurphAI.git
cd MurphAI
```

## 16.3 Configure the backend environment

Create a local environment file:

```bash
cp .env.example .env
```

Open `.env`. Set a local PostgreSQL password and use the same password in `DATABASE_URL`.

Example Docker Compose values:

```env
ENVIRONMENT=development
POSTGRES_PASSWORD=choose_a_local_password
DATABASE_URL=postgresql+psycopg://murphai:choose_a_local_password@postgres:5432/murphai
SECRET_KEY=replace_with_a_random_secret_at_least_32_characters_long
ALGORITHM=HS256
CORS_ORIGINS=http://localhost:5173
MLFLOW_DB_PATH=.mlflow/mlflow.db
MLFLOW_ARTIFACT_ROOT=mlruns
```

For local MLflow tracking, these paths provide a SQLite tracking database and artifact directory. Docker Compose overrides them with container paths for the backend service. Generate a random secret with:

```bash
openssl rand -hex 32
```

`POSTGRES_PASSWORD` is used by Docker Compose to initialize PostgreSQL. `DATABASE_URL` is used by the backend application to connect to the database service named `postgres` on the Compose network.

## 16.4 Start PostgreSQL and the backend

From the repository root:

```bash
docker compose up --build -d
```

Check the services:

```bash
docker compose ps
```

Apply database migrations:

```bash
docker compose exec backend alembic upgrade head
```

Inspect backend logs:

```bash
docker compose logs -f backend
```

## 16.5 Verify the backend

Open or test these URLs:

| URL | Expected purpose |
|---|---|
| `http://localhost:8000/` | Basic root response |
| `http://localhost:8000/health` | API liveness check |
| `http://localhost:8000/ready` | Database readiness check |
| `http://localhost:8000/docs` | Swagger API documentation |
| `http://localhost:8000/redoc` | ReDoc API documentation |

For example:

```bash
curl http://localhost:8000/health
curl http://localhost:8000/ready
```

## 16.6 Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Create the local frontend environment file:

```bash
cp .env.example .env.local
```

Set the backend URL:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Start the frontend:

```bash
npm run dev
```

Vite normally serves the local frontend at `http://localhost:5173`. Use the exact URL printed in your terminal if Vite chooses a different port.

The backend's `CORS_ORIGINS` should contain the frontend origin. If you change backend environment values, recreate or restart the backend service so it reads the updated configuration.

## 16.7 Stop the containers

```bash
docker compose down
```

This removes the containers but preserves named volumes. To delete the database and MLflow volumes as well:

```bash
docker compose down -v
```

> **Warning:** `docker compose down -v` deletes persistent volume data. Do not run it if you need to keep your local PostgreSQL data or MLflow tracking history.

## 16.8 Running the backend without Docker

The repository can also be run with a host Python environment, provided PostgreSQL (or another supported configured database) is available and `DATABASE_URL` points to it.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Set `DATABASE_URL`, `SECRET_KEY`, and other required environment variables in `.env`, then run:

```bash
alembic upgrade head
uvicorn backend.app.main:app --reload
```

The default PostgreSQL URL in the root `.env.example` uses the Docker service hostname `postgres`. When running directly on macOS or another host, change the hostname to `localhost` and use the host-mapped database port and password.

---

# 17. Environment configuration

## 17.1 Backend variables

| Variable | Required / optional | Purpose |
|---|---|---|
| `ENVIRONMENT` | Optional | Runtime environment label; defaults to development in settings |
| `DATABASE_URL` | Required | SQLAlchemy database connection string |
| `POSTGRES_PASSWORD` | Required for the supplied Compose PostgreSQL service | Password used to initialize PostgreSQL |
| `SECRET_KEY` | Required | Secret used to sign JWT access tokens; must satisfy the configured minimum length |
| `ALGORITHM` | Optional | JWT algorithm; current settings restrict it to `HS256` |
| `CORS_ORIGINS` | Optional | Comma-separated browser origins permitted by CORS middleware |
| `MLFLOW_TRACKING_URI` | Optional | Remote MLflow Tracking Server URI; if empty, local SQLite tracking is used |
| `MLFLOW_DB_PATH` | Optional | Path for the local MLflow SQLite tracking database |
| `MLFLOW_ARTIFACT_ROOT` | Optional | Local MLflow artifact directory |

The application reads settings through `backend/app/core/config.py`. The `.env.example` file documents the primary variables; add `POSTGRES_PASSWORD` to your local `.env` for the Compose database service.

## 17.2 Frontend variable

| Variable | Purpose |
|---|---|
| `VITE_API_BASE_URL` | Backend base URL used by the frontend API client |

Only non-secret public configuration should use the `VITE_` prefix. Vite exposes these values to client-side code; do not store passwords, private API keys, JWT signing secrets, or cloud credentials in frontend environment variables.

---

# 18. Database migrations

Alembic manages the database schema and migration history.

Show current revision:

```bash
alembic current
```

Show migration history:

```bash
alembic history
```

Apply all migrations:

```bash
alembic upgrade head
```

Roll back one revision:

```bash
alembic downgrade -1
```

Generate a migration after changing a SQLAlchemy model:

```bash
alembic revision --autogenerate -m "describe the schema change"
```

Review the generated script before applying it. Autogeneration is not a substitute for reviewing the migration. The Alembic environment imports the application models and obtains the connection URL from the same settings module used by FastAPI.

When using Docker:

```bash
docker compose exec backend alembic current
docker compose exec backend alembic upgrade head
```

See [`alembic/README`](alembic/README) for the migration-specific guide.

---

# 19. Testing and continuous integration

## 19.1 Test suite

MurphAI uses Pytest. Backend test fixtures in `backend/tests/conftest.py` configure an in-memory SQLite database and override the application's database dependency so API tests do not use the developer's local PostgreSQL data.

The ML test suite is located under `ml/tests/` and covers areas such as:

- Synthetic data generation.
- Dataset splitting.
- Feature engineering and inference feature preparation.
- Model training and model I/O.
- Prediction behavior.
- Model registry and MLflow tracking.
- Model comparison and evaluation helpers.

## 19.2 Prepare the local ML model and run tests

The repository's CI workflow prepares a Random Forest model and registers it before executing the test suite. To reproduce that sequence locally, use a configured Python environment and run from the repository root:

```bash
export DATABASE_URL=sqlite://
export SECRET_KEY=local-test-secret-key-change-this-123456
export ALGORITHM=HS256

python -m ml.src.models.train_random_forest
python -c "from ml.src.registry.model_registry import register_latest_random_forest; register_latest_random_forest()"
python -m pytest -q
```

For verbose output:

```bash
python -m pytest -v
```

Use a separate local MLflow tracking store for development and testing if you do not want to mix experiment history. Do not point test commands at a production database.

## 19.3 GitHub Actions workflow

The workflow in `.github/workflows/ci.yml` runs on pushes and pull requests targeting `main`. It currently:

1. Checks out the repository.
2. Sets up Python 3.12.
3. Installs the pinned Python requirements.
4. Trains the Random Forest model and registers it in MLflow using the CI environment.
5. Runs Pytest.
6. Builds the backend Docker image.

This workflow is a **CI test-and-build pipeline**. It does not currently deploy the application to a cloud environment, and it does not run a frontend npm build step.

---

# 20. Security and data considerations

Current security-related implementation includes:

- Password hashing through `pwdlib`.
- Signed JWT access tokens with expiration.
- Bearer-token validation on protected API routes.
- Ownership checks for user, job, worker, and assignment operations.
- Service-level permission and workflow-state checks.
- Pydantic request validation.
- Centralized exception handling and request logging middleware.
- Environment-based configuration for secrets and database connection details.

Before exposing the application publicly, review and harden at least the following areas:

- HTTPS and secure hosting configuration.
- Token lifecycle, revocation, refresh strategy, and secure browser storage.
- Rate limiting and abuse protection.
- Authorization coverage across every route and object relationship.
- Input validation and evidence URL handling.
- Audit logging and privacy/retention policies.
- Database backups and migration rollback procedures.
- Payment-provider integration and reconciliation, if real payments are introduced.
- Monitoring, alerting, and incident response.

The current frontend stores the JWT in local storage. This is convenient for the present client implementation but should be reviewed as part of a production security design. The current payment endpoint changes an application record; it does not move money.

---

# 21. Current limitations

Clear limitations are part of honest project documentation.

| Area | Current scope / limitation |
|---|---|
| Product maturity | Development-stage application; no public production deployment is documented here |
| ML dataset | Synthetic interactions generated by repository code, not validated real marketplace data |
| ML integration | Authenticated prediction endpoint exists; current worker discovery is not automatically ranked by this model |
| Payment | Database record and status transition only; no payment gateway or funds transfer |
| Evidence | URL and metadata records; no built-in object-storage/file-upload pipeline in the inspected implementation |
| Deployment | Docker Compose supports local services; production cloud deployment is not included in the current workflow |
| CI/CD | GitHub Actions runs backend/ML tests and builds a Docker image; it does not deploy the application or build the frontend |
| Authentication | JWT access-token flow exists; broader production session/token lifecycle hardening remains future work |
| Market validation | The README describes the product problem and product hypothesis; no measured customer research is included in this repository |

---

# 22. Roadmap

The roadmap below distinguishes possible next improvements from implemented functionality.

## Product and workflow

- [ ] Improve end-to-end customer and worker journeys.
- [ ] Add richer job and worker search controls.
- [ ] Improve notification and communication around interest and assignment state.
- [ ] Add stronger workflow audit history.
- [ ] Improve dispute and cancellation handling.

## Trust and reputation

- [ ] Improve evidence presentation and validation.
- [ ] Define stronger verification and moderation policies.
- [ ] Add abuse prevention for ratings and profile information.
- [ ] Improve privacy and public-profile controls.

## Machine learning

- [ ] Evaluate using consented, representative real-world outcomes when available.
- [ ] Track data quality and model performance over time.
- [ ] Add calibration and threshold analysis.
- [ ] Document model limitations and fairness considerations.
- [ ] Integrate model scores into product workflows only after evaluation and human review.

## Platform engineering

- [ ] Add a production deployment workflow.
- [ ] Build and deploy the frontend through CI.
- [ ] Add structured metrics, tracing, and alerting.
- [ ] Add rate limiting and stronger production authentication controls.
- [ ] Add backup and recovery procedures.
- [ ] Review scaling and infrastructure requirements before introducing additional services.

---

# 23. Maintainer and project status

**Maintainer:** Manish Kumar  
**GitHub:** [@manish9608mk](https://github.com/manish9608mk)  
**Repository:** [github.com/manish9608mk/MurphAI](https://github.com/manish9608mk/MurphAI)

MurphAI is being developed as a practical software project that combines full-stack application development, backend engineering, relational data modelling, workflow enforcement, and applied machine learning.

## License

A `LICENSE` file was not present in the repository tree inspected while preparing this documentation. Add the license you intend to use before describing the repository as MIT-licensed or making other open-source licensing claims.
 
---

<div align="center">

### MurphAI

**Make work discoverable. Make completion traceable. Make reputation meaningful.**

</div>
