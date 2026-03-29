# NestJS Microservices

> Microservice system with NestJS, RabbitMQ/Redis, and API gateway

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
NestJS, TypeScript, Redis, PostgreSQL, Bull

## 🏗️ Architecture
Backend service with NestJS, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/nestjs-microservices
cd nestjs-microservices

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
