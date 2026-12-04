# Project Containers

A Docker Compose project for databases and RustFS object storage, configured through `.env`.

## Features

- RustFS Object Storage Container
- Redis Container
- MongoDB Container
- MySQL Container
- PostgreSQL Container

## Prerequisites

- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- `.env` file in the root directory

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/adke29/project-containers.git
cd project-containers
```

### 2. Create a `.env` file

Create a `.env` file in the root directory like in .env.example:

### 3. Start the containers

```bash
docker compose up -d
```

- Enable the `rustfs` profile to use the S3 API on port `9000` and the web console on port `9001`.
- MongoDB will be available on port `27017`
- MySQL will be available on port `3306`
- PostgreSQL will be available on port `5432`

### 4. Stopping the Containers

```bash
docker compose down
```

## HashiCorp Consul init

After create the container run:

```bash
docker compose exec consul consul acl bootstrap
```
