# AI Platform Prototype Design

## Goal

Build a front-end/back-end separated AI platform prototype based on the provided VisioX-style screenshots. The prototype must support login, database-backed CRUD, and a polished management console for the first core workflow.

## Scope

The first version includes:

- Login
- Dashboard
- Dataset management
- Model workspace management
- Model application management
- Service management

The first version does not perform real model training, inference, deployment, or hardware integration. Those actions are represented as manageable records and state changes so the platform flow can be demonstrated end to end.

## Technology

Frontend:

- Vue 3
- Vite
- TypeScript
- Element Plus
- Axios
- Pinia
- Vue Router

Backend:

- Python FastAPI
- SQLAlchemy
- SQLite
- JWT authentication
- Pydantic schemas

The project is organized as a front-end/back-end separated repository:

- `frontend/` contains the Vue application.
- `backend/` contains the FastAPI application.
- `docs/` contains product and implementation notes.

## Authentication

The backend exposes `POST /api/auth/login`.

The default demo account is:

- Username: `admin`
- Password: `admin123`

After login, the backend returns a JWT. The frontend stores the token and sends it with protected API requests. Unauthenticated users are redirected to `/login`.

## Pages

### Login

Route: `/login`

The login page follows the screenshot style:

- Left-side brand and product introduction area.
- Right-side login form.
- Account and password fields.
- Remember-login style checkbox for visual completeness.
- Blue primary login button.

### Dashboard

Route: `/dashboard`

The dashboard summarizes the core platform state:

- Dataset count
- Model pipeline count
- Model application count
- Service count
- Recently created datasets
- Recently created models
- Recently created services

### Datasets

Route: `/datasets`

The datasets page supports CRUD for dataset records and mirrors the screenshot structure:

- Top action cards for unannotated data import, annotated data import, and video file import.
- Dataset list shown as cards.
- Search input.
- Create, edit, and delete actions.

Dataset fields:

- `id`
- `name`
- `dataset_type`: `unannotated`, `annotated`, or `video`
- `source`
- `status`: `pending`, `completed`, or `failed`
- `tags`
- `created_at`
- `updated_at`

### Models

Route: `/models`

The model workspace page supports CRUD for model pipeline records:

- Card grid layout.
- Search input.
- Task type filter.
- Status filter.
- Create pipeline action.

Model fields:

- `id`
- `name`
- `task_type`
- `status`: `configuring`, `running`, `success`, or `stopped`
- `owner`
- `created_at`
- `updated_at`

### Applications

Route: `/apps`

The model applications page supports CRUD for app records:

- Card grid layout.
- Search input.
- Create application action.

Application fields:

- `id`
- `name`
- `icon_type`
- `description`
- `creator`
- `created_at`
- `updated_at`

### Services

Route: `/services`

The service list page supports CRUD and basic lifecycle actions:

- Card grid layout.
- Search input.
- Create service action.
- Start service.
- Stop service.
- View logs.

Service fields:

- `id`
- `name`
- `model_id`
- `pipeline_name`
- `status`: `deploying`, `running`, or `stopped`
- `logs`
- `created_at`
- `updated_at`

## API Design

Authentication:

- `POST /api/auth/login`

Dashboard:

- `GET /api/dashboard/summary`

Datasets:

- `GET /api/datasets`
- `POST /api/datasets`
- `GET /api/datasets/{id}`
- `PUT /api/datasets/{id}`
- `DELETE /api/datasets/{id}`

Models:

- `GET /api/models`
- `POST /api/models`
- `GET /api/models/{id}`
- `PUT /api/models/{id}`
- `DELETE /api/models/{id}`

Applications:

- `GET /api/apps`
- `POST /api/apps`
- `GET /api/apps/{id}`
- `PUT /api/apps/{id}`
- `DELETE /api/apps/{id}`

Services:

- `GET /api/services`
- `POST /api/services`
- `GET /api/services/{id}`
- `PUT /api/services/{id}`
- `DELETE /api/services/{id}`
- `POST /api/services/{id}/start`
- `POST /api/services/{id}/stop`

## Frontend Structure

The frontend uses a shared admin layout:

- Top brand/header bar.
- Left navigation with the core modules.
- Main content area.
- Reusable card grids, status tags, search bars, and CRUD dialogs.

Suggested frontend folders:

- `src/api/`
- `src/router/`
- `src/stores/`
- `src/layouts/`
- `src/views/`
- `src/components/`
- `src/styles/`

## Backend Structure

The backend keeps each domain module small and explicit:

- `app/main.py`
- `app/core/config.py`
- `app/core/security.py`
- `app/db/session.py`
- `app/db/base.py`
- `app/models/`
- `app/schemas/`
- `app/api/`
- `app/services/`
- `app/seed.py`

The backend initializes SQLite tables and demo records for local development.

## Error Handling

Backend:

- Return `401` for missing or invalid tokens.
- Return `404` when a requested record does not exist.
- Return `400` for invalid lifecycle actions.
- Return validation errors through FastAPI/Pydantic.

Frontend:

- Show inline form validation.
- Show toast messages for create, update, delete, start, and stop operations.
- Redirect to login when authentication expires.

## Testing

Backend tests:

- Login succeeds with the demo account.
- Protected endpoints reject unauthenticated requests.
- CRUD works for datasets, models, applications, and services.
- Service start/stop updates status correctly.

Frontend checks:

- Login flow.
- Route guard behavior.
- Each module can create, edit, delete, search, and refresh records.

## GitHub Readiness

The repository should include:

- `README.md` with setup and run instructions.
- `.gitignore` for Python, Node, SQLite runtime files, and local brainstorm artifacts.
- Separate backend and frontend setup instructions.
- Seed data so reviewers can run the platform immediately.
