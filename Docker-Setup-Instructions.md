# Docker Development Setup

## Overview
This project follows a 3-tier architecture, with each tier corresponding to a separate docker container.
- **Frontend** (React + TS) Running on https://localhost:3000
- **Backend** (Spring Boot API) Running on https://localhost:8080
- **Database** (MariaDB with init SQL)
- **Swag** (nginx + Let's Encrypt) Production reverse proxy
- **Compose Files** compose.yaml for development, compose.deploy.yaml for production

## 1. Prerequisites
Ensure that both the following are installed.
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Git

## 2. Installation Process

### Initialize Git in the repository of your choosing
```
git init  
git config user.name <username>
git config user.email <uofg email>
```

### Clone the Git repository
```
git clone https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl.git
```

### Change Directory into the Cloned Repo
```
cd yatdl
```

### Build the docker containers
In your terminal, run
```
docker compose up --build
```