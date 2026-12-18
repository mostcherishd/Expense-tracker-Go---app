# Expense Tracker (Go): CI/CD Pipeline

A Go expense tracker web app with a **GitHub Actions** pipeline that tests the code, then builds and pushes a Docker image to Docker Hub.

The app lets users register, log in, record expenses by category, view a spend-by-category dashboard and use a 12-month savings planner. It is a demo app with in-memory storage.

## Pipeline

```
 git push ──► job: test ──(only if tests pass)──► job: docker ──► Docker Hub
              go test ./...                         QEMU + Buildx
                                                    build and push expense_abayomi:v2.1
```

Defined in `.github/workflows/expense_tracker.yaml`:

1. **test**: checks out the code, sets up Go 1.21 and runs `go test ./...`.
2. **docker**: runs only if `test` succeeds (`needs: test`). Logs in to Docker Hub with the repository secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`, sets up QEMU and Buildx, then builds and pushes the image.

Secrets are stored as GitHub repository secrets and are never written in the code.

## Docker image

Multi-stage `Dockerfile`:

- **Build stage** (`golang:1.21-alpine`): downloads modules and compiles the binary.
- **Run stage** (`alpine`): copies in only the binary and the HTML templates, and runs as a non-root `express` user on port 8080.

## Repository structure

| Path | Purpose |
|------|---------|
| `main.go` | Go web server: login, register, dashboard, planner, add and delete expense, logout |
| `templates/` | HTML templates |
| `Dockerfile` | Multi-stage, non-root container build |
| `.github/workflows/expense_tracker.yaml` | Test-then-build CI/CD pipeline |

## Running locally

```bash
go run .
```

Or with Docker:

```bash
docker build -t expense-tracker .
docker run -p 8080:8080 expense-tracker
```

Then open http://localhost:8080.

## Issues fixed along the way

- Corrected Docker Hub credentials and the image tag format in the workflow.
- Updated the Dockerfile to copy the `templates/` folder into the final runtime image, which the app needs to render pages.

## Tools

Go, Docker, GitHub Actions, Docker Buildx, QEMU, Docker Hub
