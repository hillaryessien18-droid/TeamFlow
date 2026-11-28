# TeamFlow

[![CI](https://github.com/hillaryessien18-droid/TeamFlow/actions/workflows/ci.yml/badge.svg)](https://github.com/hillaryessien18-droid/TeamFlow/actions/workflows/ci.yml)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Django](https://img.shields.io/badge/Django-REST-092E20?logo=django&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A full-stack project management platform where users create organizations, manage projects on Kanban boards, assign tasks, and collaborate with teammates under role-based permissions.

## Overview

Small teams often juggle tasks across chat threads, spreadsheets and sticky notes, which makes it hard to know who is doing what, what is overdue, and how close a project is to done. TeamFlow gives each organization one place to:

- organize people into an organization and teams, with **Owner / Admin / Member** roles,
- plan work as projects with a **To Do → In Progress → Completed** Kanban board,
- assign tasks with deadlines, priorities and descriptions,
- discuss work in task comments, with a full **activity history** of every change,
- see progress at a glance on a **dashboard**.

## Live Demo

- **Frontend (Vercel):** deployment coming soon
- **API (Render):** deployment coming soon — interactive docs will be at `/api/docs/`

Until then, run it locally in a few minutes with the steps under [Installation](#installation).

Demo accounts are created by `python manage.py seed_demo` (password `TeamFlow-demo-2026`):

| Role   | Email                      |
| ------ | -------------------------- |
| Owner  | `owner@demo.teamflow.dev`  |
| Admin  | `admin@demo.teamflow.dev`  |
| Member | `member@demo.teamflow.dev` |

## Screenshots

Captured from the seeded demo organization (`python manage.py seed_demo`).

**Dashboard:** project health, task status, priorities and recent activity at a glance.

![Dashboard](docs/screenshots/dashboard.png)

**Kanban board:** drag-and-drop tasks between To Do, In Progress and Completed, with filters for text, assignee, priority and deadline.

![Kanban board](docs/screenshots/board.png)

**Task details:** the description and discussion on the left, with status, assignee, priority, deadline and labels in a details panel on the right.

![Task details](docs/screenshots/task.png)

**My Tasks:** everything assigned to you across projects, grouped by deadline, with one-click completion.

![My Tasks](docs/screenshots/my-tasks.png)

**List view:** the same tasks as the board, in a table grouped by status.

![List view](docs/screenshots/list.png)

| Landing page | Log in |
| ------------ | ------ |
| ![Landing page](docs/screenshots/landing.png) | ![Log in](docs/screenshots/login.png) |

| Projects | Members & Teams |
| -------- | --------------- |
| ![Projects](docs/screenshots/projects.png) | ![Members and teams](docs/screenshots/team.png) |

## Features

- **Authentication:** register, log in, log out (refresh-token blacklisting), password reset by email, change password, profile editing.
- **Organizations & teams:** create multiple organizations, switch between them, change roles, remove members or leave, and group members into teams.
- **Invitations:** existing users are added right away. Anyone else gets an email invitation link that expires after 7 days. Admins can resend or revoke pending invitations, and the invitee accepts by logging in or creating an account with the invited email.
- **Projects:** create, edit, delete, archive and restore projects. Archived projects are read-only. Projects can be searched and attached to a team.
- **Kanban board and list view:** drag-and-drop tasks between and within the To Do, In Progress and Completed columns, or switch to a table view grouped by status. Card order is saved on the server. Tasks can be filtered by text, assignee, priority, label and deadline.
- **My Tasks:** a personal inbox of every task assigned to you across the organization's projects, grouped into Overdue, Due today, Next 7 days, Later and No deadline. A checkbox marks a task as done.
- **Navigation:** the sidebar lists active projects with their open-task counts, and project cards show a health status (On track, Due soon, Overdue, Complete).
- **Tasks:** title, description, priority (Low/Medium/High/Urgent), deadline with overdue highlighting, assignee (who must be a member of the organization), and a completion timestamp.
- **Labels & attachments:** colour-coded labels shared across the organization (filter tasks with `?label=`), and file uploads on tasks (size limit set by `MAX_ATTACHMENT_MB`, 10 MB by default).
- **Comments & activity history:** threaded discussion per task (authors can edit their comments, and admins can moderate them). An append-only audit log covers the organization, each project and each task.
- **Notifications:** an in-app bell with an unread count for assignments, completions, comments, new members and accepted invitations. Each notification can also go out by email, and users can turn that off on their profile. `python manage.py send_due_reminders`, run daily from a cron job, reminds assignees about tasks due today or tomorrow.
- **Search:** one search box finds projects and tasks by title, description or label.
- **Role-based access:** Owner, Admin and Member rules are enforced on the API and reflected in the UI (see [Security](#security)).
- **Dashboard:** active/archived projects, open and overdue tasks, completion rate, status breakdown, per-project progress bars, "my open tasks", open tasks by priority, and recent activity.
- **API documentation:** OpenAPI 3 schema with Swagger UI and ReDoc.

## Technology Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS v4, React Router, Axios
- **Backend:** Python, Django 5.2 or 6.x, Django REST Framework, SimpleJWT, drf-spectacular
- **Database:** PostgreSQL (SQLite fallback for quick local runs)
- **Testing:** Pytest + pytest-django (backend), Vitest + React Testing Library (frontend)
- **Deployment:** Vercel (frontend), Render web service + Render PostgreSQL (backend, `render.yaml` blueprint), WhiteNoise for static files, Gunicorn

## Architecture

```mermaid
flowchart LR
    U[Browser<br/>React SPA on Vercel] -- "HTTPS JSON<br/>Authorization: Bearer &lt;access JWT&gt;" --> A[Django REST API<br/>Gunicorn on Render]
    A -- "Django ORM" --> D[(PostgreSQL<br/>Render)]
    A -- "SMTP" --> E[Email<br/>password reset]
```

- The **React SPA** calls the REST API under `/api/` using Axios (`frontend/src/api/`). The base URL comes from `VITE_API_URL`.
- **Auth:** login returns a short-lived **access token** and a longer-lived **refresh token**, both stored in `localStorage`. An Axios interceptor attaches the access token to each request. On a `401` it refreshes once, sharing one in-flight refresh between parallel requests because refresh tokens rotate, then retries the request. Logging out blacklists the refresh token on the server.
- **Organization context:** the selected organization is kept in React context (`OrgContext`). Each page fetches data scoped to it with `?organization=<id>`.
- **Backend apps:**
  - `accounts`: email-based custom user model and the auth endpoints.
  - `organizations`: organizations, memberships with roles, teams, email invitations, and the shared permission helpers.
  - `projects`: projects, tasks, labels, attachments, comments, the activity log, search, and the dashboard aggregation.
  - `notifications`: in-app notifications, optional notification emails, and the due-date reminder command.
- **CORS** is restricted to the configured frontend origins, and **WhiteNoise** serves the admin and API-docs static files.

```
TeamFlow/
├── backend/            Django project (teamflow/), apps: accounts, organizations, projects, notifications; tests/
├── docs/screenshots/   README screenshots
├── frontend/           React + TS app: src/api, src/context, src/components, src/pages, src/lib
├── render.yaml         Render blueprint (API + PostgreSQL)
└── docker-compose.yml  Local PostgreSQL
```

## Installation

### Prerequisites

- Python 3.12+
- Node.js 20+
- PostgreSQL 15+ for Django 6.1 (or Docker, using the included `docker-compose.yml`). If you skip it, the backend falls back to SQLite.

### Backend Setup

1. **Clone the repository.**
   ```bash
   git clone https://github.com/hillaryessien18-droid/TeamFlow.git
   cd TeamFlow/backend
   ```
2. **Create a virtual environment.**
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   ```
3. **Install dependencies.**
   ```bash
   pip install -r requirements.txt
   ```
4. **Configure environment variables.** Copy the example file and adjust it. `backend/.env` is loaded automatically.
   ```bash
   cp .env.example .env
   # Start PostgreSQL if you don't have one running:
   docker compose -f ../docker-compose.yml up -d
   ```
   Remove `DATABASE_URL` from `.env` to use SQLite instead.
5. **Run database migrations** (and optionally load demo data).
   ```bash
   python manage.py migrate
   python manage.py seed_demo        # optional: demo org, users, projects, tasks
   python manage.py createsuperuser  # optional: Django admin at /admin/
   ```
6. **Start the backend server.**
   ```bash
   python manage.py runserver        # http://localhost:8000
   ```
   Password-reset emails are printed to this terminal while `EMAIL_BACKEND` is the console backend.

### Frontend Setup

1. **Install dependencies.**
   ```bash
   cd ../frontend
   npm install
   ```
2. **Configure the API URL.**
   ```bash
   cp .env.example .env.local        # VITE_API_URL=http://localhost:8000
   ```
3. **Start the development server.**
   ```bash
   npm run dev                       # http://localhost:5173
   ```

### Deployment

**Backend → Render**

1. Push the repo to GitHub. In Render, choose **New → Blueprint** and select the repo. `render.yaml` creates the PostgreSQL database and the `teamflow-api` web service, which runs `backend/build.sh` to install, collect static files and migrate.
2. After the frontend is deployed, set these on the web service:
   - `FRONTEND_URL=https://<your-app>.vercel.app`
   - `CORS_ALLOWED_ORIGINS=https://<your-app>.vercel.app`
   - `CSRF_TRUSTED_ORIGINS=https://<your-app>.vercel.app`
   - SMTP `EMAIL_*` variables, if you want real reset emails.
3. Optional: run `python manage.py seed_demo` from the Render shell.

The included free Render web service stores uploads on an ephemeral filesystem, so task attachments disappear when it restarts or redeploys. Configure persistent file storage before relying on attachments in a deployed app.

**Frontend → Vercel**

1. In Vercel, choose **Add New → Project** and import the GitHub repo. You can keep the default settings. The root `vercel.json` installs and builds `frontend/` and serves `frontend/dist`. If you set **Root Directory** to `frontend` instead, `frontend/vercel.json` is used and Vercel detects Vite automatically.
2. Under **Environment Variables**, add `VITE_API_URL=https://<your-api>.onrender.com` (no trailing slash, without `/api`) for Production and Preview, then deploy. The build stops with an error if this variable is missing, so a deploy can't silently point at `localhost`.
3. Copy the production URL (for example `https://teamflow.vercel.app`) into the Render variables listed above, then redeploy the API.
4. Optional: to let preview deployments call the API, set `CORS_ALLOWED_ORIGIN_REGEXES=^https://<your-project>-[a-z0-9-]+\.vercel\.app$` on Render.

Both `vercel.json` files rewrite every route to `index.html`, so deep links such as `/projects/3` work. They also cache the hashed files in `/assets/` for a year and add basic security headers.

## API Documentation

With the backend running:

- **Swagger UI:** <http://localhost:8000/api/docs/>
- **ReDoc:** <http://localhost:8000/api/redoc/>
- **OpenAPI schema:** <http://localhost:8000/api/schema/>

In Swagger, call `POST /api/auth/login/`, copy the `access` token, and click **Authorize**.

| Area          | Endpoints                                                                                                                                                         |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Auth          | `POST /api/auth/register/`, `login/`, `refresh/`, `logout/`, `change-password/`, `password-reset/`, `password-reset/confirm/`; `GET/PATCH /api/auth/me/` |
| Organizations | `GET/POST /api/organizations/`, `GET/PATCH/DELETE /api/organizations/{id}/`                                                                                       |
| Members       | `GET /api/memberships/?organization=`, `POST /api/memberships/` (by email), `PATCH/DELETE /api/memberships/{id}/`                                                 |
| Invitations   | `GET /api/invitations/?organization=`, `DELETE /api/invitations/{id}/`, `POST /api/invitations/{id}/resend/`, `GET /api/invitations/lookup/?token=` (public), `POST /api/invitations/accept/` |
| Teams         | `GET/POST /api/teams/?organization=`, `GET/PATCH/DELETE /api/teams/{id}/`                                                                                         |
| Projects      | `GET/POST /api/projects/?organization=&status=&search=`, `GET/PATCH/DELETE /api/projects/{id}/`, `POST /api/projects/{id}/archive/`, `.../unarchive/`              |
| Tasks         | `GET/POST /api/tasks/?project=&assignee=me&status=&priority=&label=`, `GET/PATCH/DELETE /api/tasks/{id}/`, `POST /api/tasks/{id}/move/` `{status, position}`      |
| Labels        | `GET/POST /api/labels/?organization=`, `GET/PATCH/DELETE /api/labels/{id}/`                                                                                       |
| Attachments   | `GET /api/attachments/?task=`, `POST /api/attachments/` (multipart `task`, `file`), `DELETE /api/attachments/{id}/`, `GET /api/attachments/{id}/download/`         |
| Comments      | `GET/POST /api/comments/?task=`, `PATCH/DELETE /api/comments/{id}/`                                                                                               |
| Notifications | `GET /api/notifications/?unread=1`, `GET /api/notifications/unread-count/`, `POST /api/notifications/{id}/read/`, `POST /api/notifications/read-all/`, `DELETE /api/notifications/{id}/` |
| Search        | `GET /api/search/?organization=&q=`                                                                                                                               |
| Activity      | `GET /api/activity/?organization=&project=&task=&limit=`                                                                                                          |
| Dashboard     | `GET /api/dashboard/?organization=`                                                                                                                               |
| Health        | `GET /api/health/`                                                                                                                                                |

## Database Design

```mermaid
erDiagram
    USER ||--o{ MEMBERSHIP : has
    ORGANIZATION ||--o{ MEMBERSHIP : has
    ORGANIZATION ||--o{ TEAM : has
    TEAM }o--o{ USER : "members (M2M)"
    ORGANIZATION ||--o{ PROJECT : owns
    TEAM |o--o{ PROJECT : "optional"
    PROJECT ||--o{ TASK : contains
    USER |o--o{ TASK : "assignee"
    TASK ||--o{ COMMENT : has
    USER ||--o{ COMMENT : writes
    ORGANIZATION ||--o{ ACTIVITY : logs
    PROJECT |o--o{ ACTIVITY : ""
    TASK |o--o{ ACTIVITY : ""
    USER |o--o{ ACTIVITY : actor
```

| Table            | Purpose and key columns                                                                                                                                                                                                                 |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **User**         | Custom user that logs in by `email` (unique, stored lowercase) and has a `full_name`.                                                                                                                                                  |
| **Organization** | `name`, `description`, `created_by`. Its users come through Membership.                                                                                                                                                                 |
| **Membership**   | Join table between User and Organization with a `role` (`owner`/`admin`/`member`). Unique per (organization, user).                                                                                                                    |
| **Team**         | Belongs to an organization; M2M `members` (validated to be organization members). The name is unique per organization.                                                                                                                 |
| **Project**      | Belongs to an organization, with an optional team. Has `status` (`active`/`archived`) and `due_date`. Indexed on (organization, status).                                                                                               |
| **Task**         | Belongs to a project. Has `status`, `priority`, `assignee` (FK User, SET NULL), `due_date`, `position` (order within a column) and `completed_at`. Indexed on (project, status, position) and (assignee, status).                       |
| **Comment**      | Belongs to a task and has an `author` and `body`.                                                                                                                                                                                      |
| **Label**        | A colored tag that belongs to an organization. M2M with Task.                                                                                                                                                                          |
| **Attachment**   | A file uploaded to a task, with the uploader, original name and size.                                                                                                                                                                  |
| **Invitation**   | A pending email invite to an organization with a `role`, a single-use token, `expires_at` (7 days) and `accepted_at`.                                                                                                                  |
| **Notification** | An in-app message for a `recipient`, with `actor`, `verb`, optional task/link and `read_at`.                                                                                                                                          |
| **Activity**     | Append-only audit log: `organization`, optional `project`/`task`, `actor`, `verb`, `message`. Project, task and actor links use `SET NULL` so history survives deletions.                                                              |

Deleting an organization cascades to its memberships, teams, projects, tasks, comments and activity. Removing a member unassigns their tasks and takes them off the organization's teams.

## Testing

**Backend:** Pytest tests cover auth flows, role hierarchy, organization isolation, projects, Kanban moves, comments, activity, the dashboard, invitations, attachments, notifications and the seed command.

```bash
cd backend
pytest
```

**Frontend:** Vitest + React Testing Library tests cover login/register/reset flows, route protection, session restore, Kanban rendering, drag-and-drop, keyboard access, read-only boards, board ordering logic, the My Tasks page, and error formatting.

```bash
cd frontend
npm test            # or: npm run test:watch
npm run typecheck   # TypeScript strict mode
```

## Security

**Authentication**
- JWT via SimpleJWT: short-lived access tokens (30 min by default) and refresh tokens (7 days), with **rotation and blacklisting**, so a used or logged-out refresh token cannot be reused.
- Passwords are hashed with Django's PBKDF2 and checked against Django's password validators (length, common passwords, numeric-only, similarity to user attributes).
- Password reset uses Django's signed, single-use tokens. The request endpoint returns the same response whether or not the email exists, so it can't be used to discover accounts.
- Login, registration and password-reset endpoints are **rate limited** (scoped throttles).

**Authorization (role-based access)**

| Action                                         | Member | Admin | Owner |
| ---------------------------------------------- | :----: | :---: | :---: |
| View organization, projects, tasks, activity   |   ✅   |  ✅   |  ✅   |
| Create/edit/move tasks, comment                |   ✅   |  ✅   |  ✅   |
| Delete a task                                  | own tasks |  ✅   |  ✅   |
| Edit own comments / delete any comment         | own / – | own / ✅ | own / ✅ |
| Create, edit, archive, delete projects         |   –    |  ✅   |  ✅   |
| Manage teams, add/remove members, change roles |   –    | ✅ (not owners) |  ✅   |
| Edit organization settings                     |   –    |  ✅   |  ✅   |
| Grant the owner role, delete the organization  |   –    |   –   |  ✅   |

- Every query is scoped to the organizations the user belongs to. Non-members get **404 instead of 403**, so the API never confirms that a resource exists.
- An organization always keeps at least one owner.
- Archived projects reject every write.

**Validation**
- Serializers check that assignees and team members belong to the organization, that teams belong to the project's organization, and that tasks, comments and teams can't be moved to another organization or project. Blank titles and comments are rejected, and query parameters are type-checked (`400` on bad input).
- In production (`DJANGO_DEBUG=False`): HTTPS redirect, secure cookies, `SECURE_PROXY_SSL_HEADER`, restricted `ALLOWED_HOSTS` and CORS origins. The secret key comes from the environment.

## Future Improvements

- Real-time board updates over WebSockets (Django Channels).
- @mentions in comments, subtasks, saved filters, calendar and timeline views.
- Pagination and full-text search for large organizations.
- End-to-end tests (Playwright) and a GitHub Actions CI pipeline.
- Store refresh tokens in httpOnly cookies to reduce XSS exposure.

## License

Released under the [MIT License](LICENSE).

## Author

**Ubong Essien** — Full-stack developer (React · Django · AI), Lagos, Nigeria

- GitHub: [@hillaryessien18-droid](https://github.com/hillaryessien18-droid)
- Email: hillaryessien18@gmail.com
