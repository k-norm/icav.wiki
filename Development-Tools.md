---
title: Development Tools
---


# Saffron Development Tools and Environment Setup

This document outlines the development tools and environment setup required for the Saffron project.

## Table of Contents
1. [Essential Commands](#essential-commands)
2. [IDE and Code Editors](#ide-and-code-editors)
3. [Containerization](#containerization)
4. [Version Control](#version-control)
5. [Build Tools](#build-tools)
6. [Debugging Tools](#debugging-tools)

## Essential Commands

These are the most commonly used commands for daily development:

### Docker Compose (Primary)

| Command | Description |
|---------|-------------|
| `docker compose up --build` | Build and start all containers (use this when code changes) |
| `docker compose up` | Start all containers without rebuilding |
| `docker compose down` | Stop and remove all containers |
| `docker compose down -v` | Stop containers and remove volumes (full reset) |
| `docker volume rm yatdl_mariadb_data` | Remove database volume (reset database to initial state) |
| `docker compose logs -f` | Follow logs from all containers |
| `docker compose logs -f backend` | Follow logs from backend only |

### Common Workflow
```bash
# Start development
docker compose up --build

# If you need to reset everything (including database)
docker compose down
docker volume rm yatdl_mariadb_data
docker compose up --build

# Quick restart without rebuild
docker compose down
docker compose up
```

## IDE and Code Editors

### Visual Studio Code (Recommended)
- **Download**: [https://code.visualstudio.com/](https://code.visualstudio.com/)
- **Recommended Extensions**:
  - **Dev Containers** - For Docker-based development
  - **ESLint** - JavaScript/TypeScript linting
  - **Prettier** - Code formatting
  - **Java Extension Pack** - Java development support
  - **Spring Boot Extension Pack** - Spring Boot support
  - **GitLens** - Enhanced Git integration

### Alternative IDEs
- **IntelliJ IDEA** - For Java/Spring Boot development
- **WebStorm** - For React/TypeScript development

## Containerization

### Docker Desktop
- **Download**: [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)
- **Purpose**: Run the application in isolated containers
- **Components**:
  - Docker Engine
  - Docker Compose
  - Docker CLI

### Dev Containers (Optional)
VS Code Dev Containers allow you to develop inside a Docker container, providing a consistent development environment across team members.

## Version Control

### Git
- **Download**: [https://git-scm.com/downloads](https://git-scm.com/downloads)
- **Configuration**:
```bash
  git config --global user.name "Your Name"
  git config --global user.email "your.email@uoguelph.ca"
```

### GitLab
- **URL**: [https://gitlab.socs.uoguelph.ca/](https://gitlab.socs.uoguelph.ca/)
- **Features Used**:
  - Repository hosting
  - Issue tracking
  - Merge requests
  - CI/CD pipelines
  - Wiki documentation

## Build Tools

### Backend (Java/Spring Boot)
- **Gradle** - Build automation and dependency management
- **Commands** (run inside backend container or locally if Gradle installed):
```bash
  ./gradlew build        # Build the project
  ./gradlew test         # Run tests
  ./gradlew clean        # Clean build artifacts
  ./gradlew check        # Run linters
```

### Frontend (React/TypeScript)
- **npm** - Package management
- **Commands** (run inside frontend container or locally if Node.js installed):
```bash
  npm install            # Install dependencies
  npm start              # Start development server
  npm test               # Run tests
  npm run lint           # Run ESLint
```

> **Note**: For most development tasks, you don't need to run these commands directly. The `docker compose up --build` command handles building both frontend and backend automatically.

## Debugging Tools

### Backend Debugging
- Use IDE debugger with Spring Boot
- Check logs: `docker compose logs -f backend`

### Frontend Debugging
- Browser Developer Tools (F12)
- React Developer Tools browser extension
- Check logs: `docker compose logs -f frontend`

### Database Access
- Connect to MariaDB container:
```bash
  docker compose exec database mysql -u root -p
```
(Default password is `pwd` as defined in compose.yaml)