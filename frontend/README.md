# MurphAI Frontend

The MurphAI frontend is the React web application for customers and workers. It provides the screens used to manage jobs, discover workers, express job interest, handle assignments, track work, and view worker profiles and history.

The frontend communicates with the FastAPI backend through a shared API client. It does not connect directly to PostgreSQL or execute ML training; those responsibilities belong to the backend and ML subsystem.

## 1. Technology stack

| Technology | Role in this frontend |
|---|---|
| React 19 | Component-based user interface |
| Vite | Development server and production bundler |
| React Router | Client-side page routing and protected route grouping |
| Lucide React | Interface icons |
| JavaScript | Page logic and API integration |
| CSS | Page and component styling |

## 2. Prerequisites

- Node.js and npm.
- MurphAI backend available at a reachable URL.
- Backend CORS configuration allowing the frontend origin.

## 3. Install and run

From the repository root:

```bash
cd frontend
npm install
```

Create a local environment file:

```bash
cp .env.example .env.local
```

Set the API base URL in `frontend/.env.local`:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Start the development server:

```bash
npm run dev
```

Vite normally starts at `http://localhost:5173`. Use the exact URL printed by the command if another port is selected.

Ensure the backend's `CORS_ORIGINS` includes the frontend origin, such as `http://localhost:5173`.

## 4. Available scripts

Run these commands from `frontend/`:

| Command | Purpose |
|---|---|
| `npm install` | Install frontend dependencies |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build optimized static assets in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## 5. Application routes

The route configuration is in `src/App.jsx`.

| Route | Page | Route access |
|---|---|---|
| `/` | Landing page | Public |
| `/login` | Login | Public |
| `/register` | Registration | Public |
| `/dashboard` | Dashboard | Protected |
| `/jobs/new` | Create a job | Protected |
| `/jobs/available` | Browse available jobs | Protected |
| `/jobs/:jobId` | Job details | Protected |
| `/jobs/:jobId/interests` | Review workers interested in a job | Protected |
| `/assignments` | Worker assignments | Protected |
| `/works/:workId` | Work details and status | Protected |
| `/workers/history` | Worker history | Protected |
| `/workers/discover` | Worker discovery | Protected |
| `/jobs/mine` | Current customer's jobs | Protected |
| `/workers/:workerId/profile` | Public worker profile page | Protected in the current route configuration |
| `/workers/profile` | Current worker profile | Protected |

The `ProtectedRoute` component wraps the authenticated route group. Unknown routes redirect to `/`.

## 6. Main user workflows

### Customer workflow

1. Register or log in.
2. Create a job with job details, location, and budget.
3. Review workers who express interest.
4. Create an assignment for the selected worker.
5. Follow the work record and submitted evidence.
6. Confirm completed work.
7. Create/update the payment record and provide reputation feedback when the workflow rules allow it.

### Worker workflow

1. Register or log in.
2. Create and maintain a worker profile.
3. Add skills and availability details.
4. Browse available jobs and express interest.
5. Accept or reject an assignment.
6. Create a work record for an accepted assignment.
7. Update progress and attach evidence references.
8. View verified completed work history.

The backend remains the source of truth for ownership, valid status transitions, and completion requirements. The frontend should display backend errors rather than assuming an operation succeeded.

## 7. API client implementation

The shared API client is located at:

```text
src/services/api.js
```

It provides functions for authentication, current user, jobs, workers, skills, interests, assignments, work records, evidence, confirmation, payment records, reputation, and worker-job ML prediction-related flows where used by pages.

The request helper:

- Reads `VITE_API_BASE_URL`, with `http://localhost:8000` as the default.
- Reads the `access_token` value from browser local storage.
- Adds an `Authorization: Bearer <token>` header when a token exists.
- Sends JSON request data.
- Parses JSON or text responses based on the response content type.
- Handles `204 No Content` responses.
- Removes the saved token when the backend responds with `401 Unauthorized`.
- Throws an error for unsuccessful responses so the page can display an error state.

## 8. Authentication and frontend security

The current frontend stores the access token in `localStorage`. This is the current implementation, not a claim that local storage is the strongest option for production authentication. Review token storage, expiration handling, refresh/revocation strategy, and cross-site protections before public deployment.

Never put private credentials, database passwords, JWT signing secrets, payment secrets, or cloud API keys in `VITE_` variables. Vite variables are included in client-side code and can be inspected by users.

## 9. Project structure

```text
frontend/
├── public/                 # Static assets
├── src/
│   ├── components/         # Shared UI components, including ProtectedRoute
│   ├── pages/              # Landing, auth, jobs, workers, assignments, and work pages
│   ├── services/
│   │   └── api.js           # Shared backend API client
│   ├── App.jsx              # React Router route configuration
│   ├── App.css              # Application-level styles
│   ├── index.css            # Global styles
│   └── main.jsx             # React entry point
├── .env.example             # Frontend environment template
├── package.json             # Scripts and dependencies
├── package-lock.json        # Locked dependency tree
└── vite.config.js           # Vite configuration
```

## 10. Production build

Build the frontend:

```bash
npm run build
```

Vite creates the production assets in `dist/`. Configure the chosen static hosting service to serve that directory and set `VITE_API_BASE_URL` to the deployed backend origin at build time.

The frontend bundle does not include the FastAPI backend, PostgreSQL database, or MLflow tracking service. Those components need their own runtime and deployment configuration.

## 11. Related documentation

- [Main MurphAI README](../README.md) — product problem, architecture, backend, database, ML pipeline, setup, and API reference.
- [Alembic migration guide](../alembic/README) — database schema migration commands.
