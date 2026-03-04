# Docker Development Setup

## Overview

This project follows a 3-tier architecture, with each tier corresponding to a separate Docker container.

- **Frontend** (React + TypeScript) — running on http://localhost:3000
- **Backend** (Spring Boot API) — running on http://localhost:8080
- **Database** (MariaDB with init SQL)
- **Swag** (nginx + Let's Encrypt) — production reverse proxy

**Compose Files:** `docker-compose.yml` for development, `compose.deploy.yaml` for production

---

## 1. Prerequisites

Ensure that both of the following are installed:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/downloads)

---

## 2. Installation Process

### Initialize Git in the repository of your choosing
```bash
git init
git config user.name <username>
git config user.email <uofg email>
```

### Clone the Git repository
```bash
git clone https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav.git
```

### Change directory into the cloned repo
```bash
cd icav
```

### Build the Docker containers

In your terminal, run:
```bash
docker compose up --build
```