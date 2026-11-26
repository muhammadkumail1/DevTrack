<div align="center">

# DevTrack

### A lightweight, AI-assisted project management system for student teams and small software houses

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![React](https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JWT](https://img.shields.io/badge/Auth-JWT_+_RBAC-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Groq](https://img.shields.io/badge/AI-Groq_LLM-F55036?style=flat-square)

</div>

---

## Why

Student teams and small studios often track work in chat threads and spreadsheets, and tools like Jira are too heavy and too expensive for them. DevTrack gives them an **Agile/Scrum workflow** (projects, sprints, tasks, bugs, milestones) with **role-based access** in a single app that is easy to self-host.

## Features

- **Projects, sprints & milestones**: plan iterations and track deliverables and approvals
- **Tasks & bug tracking**: assignees, statuses, and bug severity levels
- **Requirements**: capture functional and non-functional specs per project
- **Work logs & reports**: time tracking and progress dashboards
- **Role-based access control**: four roles (Admin, Manager, Developer, Tester) enforced through JWT auth plus manager/admin-only middleware and per-role checks in controllers
- **🤖 DevTrack AI assistant**: a natural-language command bar backed by a Groq LLM. You can say "create 3 tasks for the login sprint" or ask Agile/PM questions, and it creates records, filters data and navigates the app for you. It also suggests next steps for each project.

## Architecture

```mermaid
flowchart LR
    UI[React 18 SPA<br/>served by Express] -->|REST + JWT| API[Express API]
    API --> MW[Auth + RBAC middleware]
    MW --> C[Controllers<br/>projects · tasks · bugs · sprints · ...]
    C --> DB[(MongoDB<br/>Mongoose)]
    C -->|/api/ai/command| LLM[Groq LLM]
```

The frontend is a React 18 single-page app loaded from CDN, with **no build step**. Express serves it straight from `frontend/`, so the whole system runs with a single `npm start`.

---

## Quick start

**Prerequisites:** Node.js 18+ and MongoDB (local or Atlas).

```bash
git clone https://github.com/muhammadkumail1/DevTrack.git
cd DevTrack/backend
npm install
cp .env.example .env        # set MONGO_URI and JWT_SECRET (GROQ_API_KEY is optional)
node seed.js                # creates the admin user
npm start                   # http://localhost:5000
```

Log in as `admin@devtrack.com` / `Admin@123` (local demo credentials only; change them for any real deployment).

### Environment variables

| Variable | Required | Description |
|---|---|---|
| `MONGO_URI` | ✅ | MongoDB connection string |
| `JWT_SECRET` | ✅ | Secret for signing JWTs |
| `PORT` | | Server port (default `5000`) |
| `GROQ_API_KEY` | | Turns on the AI assistant |
| `BASE_URL` | | Base URL used by the integration tests |
| `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` | | Credentials used by the integration tests |

---

## API overview

All routes are prefixed with `/api` and need a `Bearer <token>` header, except register and login.

| Resource | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `GET /auth/me` |
| Projects | `GET/POST /projects`, `GET/PUT/DELETE /projects/:id` |
| Tasks | `GET/POST /tasks`, `PUT/DELETE /tasks/:id`, `PATCH /tasks/:id/status` |
| Bugs | `GET/POST /bugs`, `PUT/DELETE /bugs/:id`, `PATCH /bugs/:id/close` |
| AI | `POST /ai/command`, `GET /ai/suggestions/:projectId` |
| Also | sprints, milestones, requirements, work logs, users, roles, reports |

---

## Testing

```bash
cd backend
node test/runAllTests.js          # unit + smoke
node test/integration.test.js     # needs the server running
cd ../frontend && node test/frontend.test.js
```

Results are in [COMPREHENSIVE_TEST_REPORT.md](COMPREHENSIVE_TEST_REPORT.md) and [backend/TEST_REPORT.md](backend/TEST_REPORT.md).

## Project structure

```
backend/
├── server.js          # Express app, serves the frontend
├── config/db.js       # Mongo connection
├── middleware/auth.js # JWT + role checks
├── models/            # User, Project, Task, Bug, Sprint, Milestone, ...
├── controllers/       # Business logic (incl. aiController)
├── routes/            # REST routes
└── test/              # unit, integration, smoke
frontend/
├── index.html         # Loads React 18 from CDN
└── js/                # api client, contexts, pages, AIAssistant
```

## Design docs

- [Software Requirements Specification](DevTrack-SRS.md)
- [Database schema](devtrack_schema.md)
- [Wireframes](DevTrack-Wireframes.html)

## Roadmap

- Drag-and-drop Kanban board
- Real-time updates (WebSockets)
- Email notifications
- Docker setup for one-command deployment

## License

This project is proprietary software. Unauthorized copying or distribution is prohibited.
