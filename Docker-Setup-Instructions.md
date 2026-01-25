# Docker Development Setup

## Overview
This project follows a 3-tier architecture, with each tier corresponding to a separate docker container.
**Frontend** (React + TS) Running on https://localhost:3000 \n
**Backend** (Spring Boot API) Running on https://localhost:8080 \n
**Database** (MariaDB with init SQL) \n
**Swag** (nginx + Let's Encrypt) Production reverse proxy \n
**Compose Files** compose.yaml for development, compose.deploy.yaml for production \n

## Prerequisites
Ensure that both the following are installed.
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)
* Git