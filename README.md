
# Kanban Dashboard – Docker and Jenkins CI/CD on AWS

## 1. Project Overview

This project deploys a React-based Kanban Task Manager application using Docker, Jenkins and AWS EC2.

The objective is to implement an automated CI/CD pipeline that builds the application, creates a Docker image, pushes it to Docker Hub and deploys it to an AWS EC2 instance.

## 2. Technology Stack

- Frontend: React, TypeScript, Vite
- Containerization: Docker
- CI/CD: Jenkins
- Container Registry: Docker Hub
- Cloud Platform: AWS EC2 (Ubuntu)
- Source Control: Git and GitHub

## 3. CI/CD Architecture

GitHub → Jenkins → Docker Build → Docker Hub → EC2 Deployment → Health Check

A GitHub push triggers Jenkins through a webhook. Jenkins checks out the source code, builds and tags the Docker image, pushes it to Docker Hub, deploys it and validates the application.

## 4. Repository

GitHub:
https://github.com/tanmay0904/kanban-dashboard

Docker Hub:
https://hub.docker.com/r/tanmay0409/kanban-dashboard

## 5. Application Setup

Clone the repository:

```bash
git clone https://github.com/tanmay0904/kanban-dashboard.git
cd kanban-dashboard
```

Install dependencies:

```bash
npm install
```

Build the application:

```bash
npm run build
```

Run the development server:

```bash
npm run dev -- --host 0.0.0.0
```

The development server uses port 5173.

## 6. Docker Containerization

The project uses a multi-stage Dockerfile:

- Build stage: Uses Node.js to install dependencies and build the React application.
- Runtime stage: Uses an unprivileged Nginx image to serve the generated static files.

Build the image:

```bash
sudo docker build -t kanban-dashboard:v1 .
```

Run the container:

```bash
sudo docker run -d \
  --name kanban-app \
  -p 8080:8080 \
  kanban-dashboard:v1
```

Application URL:

http://65.2.74.101:8080

## 7. Docker Hub and Image Versioning

Docker images are tagged using Jenkins build numbers.

Example:

```bash
tanmay0409/kanban-dashboard:build-3
```

Images are pushed to Docker Hub so they can be pulled and deployed on the EC2 instance.

## 8. AWS EC2 Infrastructure

The application and Jenkins are hosted on an Ubuntu EC2 instance in AWS Mumbai region.

Services:

- Jenkins: Port 8081
- Application: Port 8080
- SSH: Port 22

Access URLs:

- Jenkins: http://65.2.74.101:8081
- Application: http://65.2.74.101:8080

Access is controlled through AWS Security Group rules.

## 9. Jenkins CI/CD Pipeline

The Jenkins pipeline is defined in the `Jenkinsfile`.

Pipeline stages:

1. Checkout SCM
2. Checkout source
3. Build Docker image
4. Push image to Docker Hub
5. Deploy application and perform health checks
6. Post-build success/failure actions

Docker Hub credentials are stored securely in Jenkins Credentials and are not hardcoded in the Jenkinsfile.

## 10. GitHub Webhook

A GitHub webhook is configured to notify Jenkins when code is pushed to the repository.

Webhook endpoint:

```text
http://65.2.74.101:8081/github-webhook/
```

A repository push automatically triggers the Jenkins pipeline.

## 11. Health Check and Validation

The Dockerfile includes a HEALTHCHECK instruction.

Useful commands:

```bash
sudo docker ps
sudo docker inspect kanban-app
sudo docker logs kanban-app
sudo curl -I http://localhost:8080
```

The application is validated after deployment before the pipeline reports success.

## 12. Docker Security

Security practices implemented:

- Minimal Alpine-based build image.
- Unprivileged Nginx runtime image.
- Application runs as a non-root user.
- `.dockerignore` excludes unnecessary files and environment files.
- Credentials are stored in Jenkins Credentials.
- No application secrets are intentionally included in the Docker image.

## 13. Docker Resource Limits

The production container uses:

```bash
--memory=512m
--cpus=1
```

This limits the container's memory and CPU consumption.

## 14. Deployment Validation and Rollback

The pipeline starts a candidate container and validates it before replacing the production container.

If the new production container fails to start or pass its health check, the pipeline attempts to restore the previous image.

This provides a recovery mechanism for failed deployments.

## 15. Deliverables

- GitHub source repository
- Dockerfile
- `.dockerignore`
- Jenkinsfile
- Docker Hub repository with versioned images
- AWS EC2 application deployment
- GitHub webhook integration
- Jenkins pipeline execution evidence
- Application validation screenshots

GitHub webhook test - 16 Dec 2026
Automated deployment configured using Jenkins and Docker.
