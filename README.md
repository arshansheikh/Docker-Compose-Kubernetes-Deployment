# Docker Compose Multiservice Application

A Java-based web application deployed using Docker, Docker Compose, Nginx, and AWS EC2.

## Overview

This project demonstrates containerization and deployment of a multi-tier Java web application using Docker Compose.

The application consists of multiple independent services running in separate containers and communicating through an internal Docker network.

The original Java application is based on the work of Paul Ssenoga. This repository extends the project with Dockerization, Docker Compose orchestration, Nginx reverse proxy configuration, and AWS EC2 deployment.

## Technology Stack

- Java 21
- Maven
- Apache Tomcat 9
- MySQL 8
- RabbitMQ
- Memcached
- Nginx
- Docker
- Docker Compose
- AWS EC2

## Architecture

The project consists of five services running in separate containers:

| Service | Container Name | Internal Port | Purpose |
|---|---|---:|---|
| Nginx | `webserver01` | 80 | Reverse Proxy |
| Tomcat | `app01` | 8080 | Java Application Server |
| MySQL | `db01` | 3306 | Database |
| RabbitMQ | `rmq01` | 5672 | Message Broker |
| Memcached | `mc01` | 11211 | Caching Service |

### Application Traffic Flow

User → Nginx → Tomcat → MySQL / RabbitMQ / Memcached

All containers communicate through the Docker Compose internal network.

Only Nginx exposes a port on the EC2 host.

### Architecture Diagram

```mermaid
flowchart TD
    User["User / Browser"]
    Nginx["Nginx - Port 80"]
    Tomcat["Tomcat - Port 8080"]
    DB["MySQL - Port 3306"]
    RMQ["RabbitMQ - Port 5672"]
    MC["Memcached - Port 11211"]

    User --> Nginx
    Nginx --> Tomcat
    Tomcat --> DB
    Tomcat --> RMQ
    Tomcat --> MC
```

## Project Structure

```text
Docker-Compose-Multiservice-App/
│
├── Docker-files/
│   ├── app/
│   │   └── Dockerfile
│   ├── db/
│   │   ├── Dockerfile
│   │   └── db_backup.sql
│   └── web/
│       ├── Dockerfile
│       └── nginx.conf
│
├── src/
│   └── Java application source code
│
├── .env.example
├── .gitignore
├── docker-compose.yml
├── pom.xml
└── README.md
```

## Prerequisites

- Linux server or local machine
- Docker Engine
- Docker Compose plugin
- Git

## Setup and Deployment

### 1. Clone the Repository

```bash
git clone https://github.com/arshansheikh/Docker-Compose-Multiservice-App.git
cd Docker-Compose-Multiservice-App
```

### 2. Configure Environment Variables

Create your environment file:

```bash
cp .env.example .env
```

Edit `.env` and configure your database and RabbitMQ credentials.

Never commit your actual `.env` file to GitHub.

### 3. Build and Start Containers

```bash
docker compose up -d --build
```

### 4. Verify Containers

```bash
docker compose ps
```

### 5. Access the Application

Open the following address in your browser:

```text
http://YOUR_SERVER_PUBLIC_IP
```

The application redirects users to its login page.

## Docker Compose Features

- Multi-container application orchestration.
- Separate Dockerfiles for application, database, and Nginx.
- Multi-stage Docker build for Java application.
- Persistent MySQL storage using Docker named volumes.
- Environment-based configuration.
- Internal container-to-container communication.
- Nginx reverse proxy configuration.
- Simplified application deployment using Docker Compose.

## Data Persistence

MySQL data is stored in a named Docker volume:

```yaml
volumes:
  db_data:
```

This allows database data to persist across container recreation.

## Security Configuration

- Only Nginx port 80 is published on the EC2 host.
- Database and messaging services communicate internally.
- Tomcat is not directly exposed to the public.
- SSH access is restricted through AWS Security Group rules.
- Environment credentials are excluded from Git using `.gitignore`.

For production deployments, use strong credentials and a secrets manager or Docker secrets.

## Useful Docker Commands

Check running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs app01
```

View all service logs:

```bash
docker compose logs
```

Stop containers:

```bash
docker compose down
```

Restart services:

```bash
docker compose up -d
```

## Author Contributions

**Arshan Sheikh**

- Dockerized the multi-service Java application.
- Created Dockerfiles for application, database, and Nginx.
- Configured Docker Compose orchestration.
- Configured environment variables and persistent volumes.
- Implemented Nginx reverse proxy.
- Deployed the application on AWS EC2.
- Configured container networking and deployment security.

## Original Application Attribution

The original Java application was developed by Paul Ssenoga.

Original repository:

https://github.com/senopaul/Docker-Compose-Multiservice-App

This repository contains additional Docker, deployment, and infrastructure configurations.

---

**Note:** Refer to the original upstream repository for its applicable license and redistribution terms.
