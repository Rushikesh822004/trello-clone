# Trello Clone

A full-stack Kanban-style task management application. Users can register and log in, create boards, organize tasks, and move tasks through workflow stages with drag-and-drop ordering.

## Features

- User registration and login
- Board creation and board-level task organization
- Task creation and deletion
- Three task stages: To Do, Doing, and Done
- Drag-and-drop task ordering and persistence
- REST API built with Express
- MongoDB persistence through Mongoose
- Docker Compose setup for the database, backend, and frontend

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, React Router, Tailwind CSS, Axios, `@hello-pangea/dnd` |
| Backend | Node.js, Express 5, Mongoose |
| Database | MongoDB 8 |
| Authentication | JSON Web Tokens, bcryptjs |
| Containers | Docker, Docker Compose |
| CI/CD | GitHub Actions, Docker Hub, AWS EC2 deployment over SSH |

## Architecture

```text
Browser
  │
  ▼
React frontend (port 80 in Compose)
  │ REST API
  ▼
Express backend (port 5000)
  │ Mongoose
  ▼
MongoDB (port 27017)
```

## Run with Docker Compose

1. Install Docker Engine and Docker Compose.
2. Create `backend/.env` and configure the environment values required by the backend, including the MongoDB connection URI and authentication secret.
3. From the repository root, run:

```bash
docker compose up -d --build
```

4. Open the frontend at `http://localhost`. The API is exposed on port `5000`.

Stop the containers with:

```bash
docker compose down
```

## Run Without Docker

Install dependencies in both application folders:

```bash
cd backend
npm install
npm start
```

In another terminal:

```bash
cd frontend
npm install
npm start
```

Ensure MongoDB is available and the backend environment is configured before starting the application.

## CI/CD Workflow

The GitHub Actions workflow in `.github/workflows/ci.yml` runs for pushes and pull requests targeting `main`. It installs Node.js dependencies, builds the React application, builds and pushes backend/frontend Docker images to Docker Hub, and runs an SSH-based deployment step for AWS EC2.

The workflow expects repository secrets for Docker Hub authentication and EC2 deployment access. Add those secrets in GitHub Actions settings before expecting the deployment job to succeed.

## Configuration and Security

Keep database URIs, JWT secrets, Docker credentials, and SSH keys outside source control. Use unique production secrets. The board routes use authentication and ownership checks, but the task routes currently do not enforce equivalent authentication or board-ownership checks. Add and test those controls before public deployment.
