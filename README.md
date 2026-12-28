# CI/CD Pipeline for a Containerized Web Application

## Project Overview

This project demonstrates how to build and deploy a web application using a CI/CD pipeline with Linux, Git, GitHub, Docker, Nginx and Jenkins.

The application is containerized using Docker, and Jenkins automates the build and deployment process.

## Technologies Used

- Linux (Ubuntu)
- Git and GitHub
- Docker
- Docker Compose
- Nginx
- Jenkins
- HTML

## Project Architecture

Developer → GitHub → Jenkins → Docker Build → Docker Container → Nginx → Web Application

## Project Features

- Source code management using Git and GitHub.
- Docker image creation using Dockerfile.
- Containerized web application using Nginx.
- Automated CI/CD pipeline using Jenkins.
- Automatic Jenkins build trigger after GitHub code changes.
- Application deployment through Docker containers.

## Docker Configuration

The Dockerfile uses the lightweight Nginx Alpine image.

```dockerfile
FROM nginx:alpine
COPY app/index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

## Jenkins Pipeline

The Jenkins pipeline performs the following stages:

1. Checkout SCM – Retrieves source code from GitHub.
2. Checkout – Checks out the project source.
3. Build Docker Image – Builds the Docker image.
4. Run Container – Removes the previous application container and starts a new one.

### Docker Commands Used

Build Docker image:

```bash
docker build -t devops-web-app:latest .
```

Remove the previous container:

```bash
docker rm -f devops-web-app
```

Run the application:

```bash
docker run -d --name devops-web-app -p 8081:80 devops-web-app:latest
```

Check running containers:

```bash
docker ps
```

## Application Access

Open the application in your browser:

http://localhost:8081

## GitHub Repository

https://github.com/karishmadaiya2906/devops-web-app

Branch: main

## Project Outcome

Successfully created and executed a Jenkins CI/CD pipeline to build a Docker image and deploy a containerized web application using Nginx.

The project demonstrates practical knowledge of Linux, Git, GitHub, Docker and Jenkins.

## Skills Demonstrated

- Linux command-line operations
- Git version control
- GitHub repository management
- Docker image and container management
- Dockerfile creation
- Jenkins pipeline execution
- CI/CD fundamentals
- Application deployment and troubleshooting
