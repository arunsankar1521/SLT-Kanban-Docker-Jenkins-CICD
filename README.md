# SLT Kanban Dashboard – Docker & Jenkins CI/CD

## Project Overview

This project demonstrates automated CI/CD deployment of a Kanban Dashboard application using GitHub, Jenkins, Docker, Docker Hub and AWS EC2.

Blue-Green Deployment is implemented to reduce deployment downtime and support rollback to the previous application version.

## Tech Stack

- React
- TypeScript
- Vite
- Docker
- Nginx
- Jenkins
- GitHub
- Docker Hub
- AWS EC2
- Ubuntu

## Project Architecture

GitHub → Jenkins → Docker Build → Docker Hub → AWS EC2 → Blue-Green Deployment → Nginx Reverse Proxy → Application

## GitHub Repository

https://github.com/arunsankar1521/SLT-Kanban-Docker-Jenkins-CICD

## Docker Hub Repository

https://hub.docker.com/r/arunsankarr/slt-kanban

## Application URL

http://65.0.97.217/

## CI/CD Pipeline Workflow

1. Developer pushes code to GitHub.
2. Jenkins detects repository changes using Poll SCM.
3. Jenkins checks out the latest source code.
4. Docker image is built.
5. Docker image is pushed to Docker Hub.
6. Jenkins deploys the new version to the inactive environment.
7. Container health is verified.
8. Nginx reverse proxy switches traffic to the new environment.
9. Previous environment is retained for rollback.

## Blue-Green Deployment

Two environments are maintained:

- Blue Environment
- Green Environment

Only one environment receives production traffic at a time.

The inactive environment receives the new application version. After successful health verification, Nginx switches traffic to it.

The previous environment remains available for rollback.

## Rollback Testing

Manual rollback was tested by changing the Nginx proxy configuration to route traffic to the previous Blue environment.

Nginx configuration validation and reload were successful.

Application availability was verified using:

```bash
curl -I http://localhost
```

Result: HTTP 200 OK.

## Important Project Files

- Dockerfile – Builds the application Docker image.
- Jenkinsfile – Defines the CI/CD and Blue-Green deployment pipeline.
- README.md – Project documentation.
- nginx-proxy/default.conf – Nginx reverse proxy configuration.

## Conclusion

Successfully implemented a Jenkins-based CI/CD pipeline with Docker, Docker Hub and AWS EC2.

Blue-Green Deployment and manual rollback were tested successfully.
