# Node + TypeScript Layered Architecture Boilerplate

Production-oriented REST API boilerplate built with Express, TypeScript, TypeORM, and PostgreSQL.

This project follows a layered architecture to keep request handling, business rules, and database access separated. It is designed to be simple to extend for real products while still being easy to test and maintain.

## Project Overview

The codebase is organized around three core layers:

1. Controller layer
Handles HTTP concerns such as request parsing, validation handling, and response formatting.

2. Service layer
Contains use-case and business logic. Services orchestrate repositories and utility functions.

3. Repository layer
Contains TypeORM data access code and query builder logic.

Request flow is:

Route -> Controller -> Service -> Repository -> Database

## Current Feature Set

- Authentication
- User registration and login
- PASETO access token generation and verification
- User management
- List users with pagination and filtering
- User report by date range and optional role/job filters
- Income management
- Create, list, get by id, update, and delete income entries
- Category management
- Create, list, and delete categories
- Shared API behaviors
- Centralized error handling middleware
- Request pagination support with configurable limits
- Security middleware stack: helmet, hpp, cors, compression
- Structured logging with morgan + log4js

## API Surface

Base prefix: /api/v1

- POST /auth/register
- POST /auth/login
- GET /users
- POST /users/reports/dateranges
- GET /incomes
- POST /incomes
- GET /incomes/:id
- PUT /incomes/:id
- DELETE /incomes/:id
- GET /categories
- POST /categories
- DELETE /categories/:id

## Tech Stack

- Runtime: Node.js
- Language: TypeScript
- Web framework: Express
- ORM: TypeORM
- Database: PostgreSQL
- Auth token: PASETO (v3 local)
- Validation: express-validator
- Logging: morgan and log4js
- Testing: Jest and Supertest

## Data Model Summary

- User
- One-to-one relation with Profile
- One-to-many relation with Income
- Profile
- Stores address, gender, age, and job
- Income
- Belongs to User
- Many-to-many relation with Category
- Category
- Can be linked to many incomes

The project uses soft-delete columns in entities via deletedAt.

## Folder Guide

src/
- config/: database configuration
- controllers/: HTTP handlers
- services/: business logic
- repositories/: database access
- entities/: TypeORM entities and relations
- routes/: API route composition
- middleware/: auth and error middleware
- interfaces/: request and domain contracts
- utils/: helpers (pagination, token, date formatting)
- tests/: unit and integration tests

## Getting Started

1. Install dependencies

```bash
npm install
```

2. Configure environment variables in .env

Required values used by the project include:

- PORT
- DB_HOST
- DB_PORT
- DB_USERNAME
- DB_PASSWORD
- DB_NAME
- DB_NAME_DEV
- DB_NAME_TEST
- PASETO_SECRET_KEY

3. Start development server

```bash
npm run dev
```

4. Build for production

```bash
npm run build
```

5. Start compiled app

```bash
npm run start
```

## Scripts

- npm run dev: run with live reload using tsx
- npm run build: compile TypeScript
- npm run start: run compiled output
- npm run watch-ts: TypeScript watch mode
- npm run test: run Jest test suite
- npm run typeorm: run TypeORM CLI via tsx

## Testing

The repository includes:

- Unit tests for service logic (example: auth service)
- Integration tests for HTTP endpoints (example: category routes)

Run all tests with:

```bash
npm run test
```

## Implementation Notes

- TypeORM synchronize is currently enabled in data source config. This is convenient for development but should typically be disabled in production in favor of migrations.
- Auth middleware (protect and authorize) exists and is ready to be applied to route groups.
- Application boot initializes database connection before listening when server is run directly.

## Why This Boilerplate

This template gives teams a clean backend foundation with:

- Clear separation of concerns
- Easy module scalability
- Testable service and repository boundaries
- Practical defaults for security, logging, and error handling

It is a strong starting point for APIs that need to move fast without sacrificing maintainability.
