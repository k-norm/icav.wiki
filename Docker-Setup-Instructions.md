# Docker Development Setup

## Overview
This project follows a 3-tier architecture, with each tier corresponding to a separate docker container.<br>
**Frontend** (React + TS) Running on https://localhost:3000<br>
**Backend** (Spring Boot API) Running on https://localhost:8080 <br> 
**Database** (MariaDB with init SQL) <br>
**Swag** (nginx + Let's Encrypt) Production reverse proxy<br>
**Compose Files** compose.yaml for development, compose.deploy.yaml for production<br>

## 1. Prerequisites
Ensure that both the following are installed.<br>
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)<br>
* Git<br>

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
