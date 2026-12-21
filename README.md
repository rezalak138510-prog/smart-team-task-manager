# Smart Team Task Manager

A starter project for a team task-management system. The repository currently includes a minimal Node.js HTTP API scaffold and technical documentation for the planned storage, security, Docker, and AI-assisted priority-suggestion design.

## Backend

The API uses Node.js 22 and the built-in HTTP module.

Run locally:

```bash
cd backend
npm start
```

The server listens on port `3000` by default.

- `GET /` — basic service information
- `GET /health` — health check; returns `{"status":"ok"}`

## Run with Docker

From the repository root:

```bash
docker build -t smart-task-api ./backend
docker run --name smart-task-api -d -p 3000:3000 smart-task-api
docker ps
docker logs smart-task-api
```

Check the health endpoint at `http://localhost:3000/health`.

To stop and remove the container:

```bash
docker stop smart-task-api
docker rm smart-task-api
```

## Documentation

| Topic | Document |
|---|---|
| Activity 3 — Backend Docker setup | [activity-03-backend-docker.md](docs/activities/activity-03-backend-docker.md) |
| Activity 6 — Security review | [activity-06-security-review.md](docs/activities/activity-06-security-review.md) |
| Activity 7 — Docker build and run | [activity-07-docker-setup.md](docs/activities/activity-07-docker-setup.md) |
| Activity 8 — AI priority suggestion | [activity-08-ai-feature.md](docs/activities/activity-08-ai-feature.md) |
| Storage architecture | [storage-architecture.md](docs/07-storage/storage-architecture.md) |
| Detailed security review | [security-review.md](docs/06-security/security-review.md) |
| AI feature design | [ai-feature-design.md](docs/08-ai-feature/ai-feature-design.md) |

## Project status

The current backend is an initial runnable scaffold with a health endpoint. Task, user, authentication, database, and AI-provider functionality are design/documentation items and are not yet implemented.
