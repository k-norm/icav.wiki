#Docker Development Setup

## Overview
This project follows a 3-tier architecture, with each tier corresponding to a separate docker container.
**Frontend** (React + TS) Running on https://localhost:3000
**Backend** (Spring Boot API) Running on https://localhost:8080
**Database** (MariaDB with init SQL)
**Swag** (nginx + Let's Encrypt) Production reverse proxy
**Compose Files** compose.yaml for development, compose.deploy.yaml for production

## Prerequisites
Ensure that both the following are installed.
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* Git