# Real-Time Event Ticket Booking System

A full-stack event ticket booking application built with **Java 21, Spring Boot, PostgreSQL, Redis, Docker, and AWS**. The system provides event discovery, seat selection, temporary seat reservations, booking confirmation, ticket issuance with QR codes, and administrative management.

The project focuses on handling concurrent seat reservations safely by combining **Redis Lua scripts** for temporary holds with **PostgreSQL transactions and pessimistic locking** for confirmed bookings.

> **Project status:** The application has been deployed to AWS ECS Fargate and tested through an Application Load Balancer. The current deployment uses one ECS task and manual deployment steps; autoscaling and automated CI/CD are not configured.

---

## Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Booking Workflow and Concurrency Control](#booking-workflow-and-concurrency-control)
- [Database Design](#database-design)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Run Locally](#run-locally)
- [Configuration](#configuration)
- [API Overview](#api-overview)
- [Testing](#testing)
- [Docker](#docker)
- [AWS Deployment](#aws-deployment)
- [Security Notes](#security-notes)
- [Known Limitations and Future Improvements](#known-limitations-and-future-improvements)

---

## Features

### Customer

- Register and log in using email and password.
- Authenticate API requests with JWT Bearer tokens.
- Browse and search public events.
- View event details, venue information, seat maps, seat availability, and prices.
- Temporarily hold selected seats for **5 minutes**.
- Confirm a booking and receive individual tickets.
- View booking history and booking details.
- Cancel a confirmed booking.
- View issued tickets and retrieve ticket QR codes.

### Administrator

- Manage venues and physical seats.
- Create and update events.
- Manage event status and ticket prices.
- View bookings and booking details.
- Manage users and account status.
- Validate tickets at entry; valid tickets are marked as used.

### Core business rules

- Newly registered accounts receive the `CUSTOMER` role.
- Administrative APIs require the `ADMIN` role.
- Event booking is allowed only when the event is `OPEN` and within its configured sale period.
- A booking can contain multiple seats, subject to the request validation rules.
- The backend calculates the booking total from prices stored in the database.
- Each booking detail receives a corresponding ticket.
- A ticket has a unique ticket code used to generate its QR image.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Language and runtime | Java 21 |
| Backend framework | Spring Boot 4.1.2 |
| Build tool | Maven 3.10.0 (Maven Wrapper included) |
| Web/API | Spring Web MVC, RESTful API |
| Security | Spring Security, JWT (JJWT 0.12.6) |
| Persistence | Spring Data JPA, Hibernate |
| Relational database | PostgreSQL |
| Temporary reservation/cache | Redis 7, Spring Data Redis |
| Atomic reservation operations | Redis Lua scripts |
| Object mapping | MapStruct 1.6.3 |
| QR code generation | ZXing 3.5.4 |
| Frontend | HTML5, CSS3, JavaScript (SPA-style navigation) |
| Containerization | Docker, Docker Multi-stage Build |
| Local infrastructure | Docker Compose |
| AWS | ECR, ECS Fargate, Application Load Balancer, RDS for PostgreSQL, ElastiCache for Redis, Secrets Manager, CloudWatch |

---

## System Architecture

### Application architecture

The frontend is served as static resources by the Spring Boot application. The frontend and backend are packaged into the same Docker image and run in one application container.

```mermaid
flowchart LR
    U[Customer / Administrator] --> FE[Web Browser<br/>HTML, CSS, JavaScript]
    FE -->|REST API / JSON| API[Spring Boot Application<br/>Java 21]
    API --> DB[(PostgreSQL)]
    API --> R[(Redis)]
    API --> QR[ZXing QR Generator]
```

### AWS deployment architecture

```mermaid
flowchart TB
    User[User / Web Browser]
    subgraph AWS["AWS - ap-southeast-1 (Singapore)"]
        ALB[Application Load Balancer<br/>HTTP :80]
        TG[Target Group<br/>HTTP :8080]
        ECS[ECS Fargate Service<br/>1 Running Task]
        App[Docker Container<br/>Spring Boot + Frontend]
        RDS[(Amazon RDS<br/>PostgreSQL)]
        Redis[(Amazon ElastiCache<br/>Redis 7)]
        ECR[Amazon ECR<br/>Docker Image]
        Secrets[AWS Secrets Manager]
        CW[Amazon CloudWatch<br/>Application Logs]
        ALB --> TG --> ECS --> App
        App <--> RDS
        App <--> Redis
        ECR -. Pull image .-> ECS
        Secrets -. Inject runtime secrets .-> ECS
        App -. Application logs .-> CW
    end
    User -->|HTTP| ALB
```

**Deployment notes**

- AWS Region: `ap-southeast-1` (Asia Pacific - Singapore).
- The Application Load Balancer listens on HTTP port `80` and forwards requests to the application on port `8080`.
- The ECS service currently runs **one Fargate task**. This project deployment does not currently configure ECS Service Auto Scaling.
- The frontend is served by Spring Boot; it is not deployed separately to S3 or CloudFront.
- ECR stores the Docker image used by the ECS task.
- Secrets Manager supplies sensitive runtime configuration to the ECS task.
- CloudWatch receives application logs from the ECS container.
- Database and Redis access should be restricted through security-group rules so that only the application layer can connect.

---

## Booking Workflow and Concurrency Control

The booking process uses Redis and PostgreSQL for different responsibilities.

### 1. Temporary seat hold in Redis

1. A customer selects one or more seats and sends a hold request.
2. The backend checks that the event is `OPEN`, the sale period is valid, the seats belong to the event, and their database status is `AVAILABLE`.
3. The backend executes `hold-seats.lua`.
4. Redis creates a key for each event seat, stores the owning `customerId`, and applies a **300-second TTL**.
5. The Lua script applies an all-or-nothing rule: all requested seats are held, or the request fails without partially holding the requested set.

Redis key format:

```text
event:{eventId}:seat:{eventSeatId}:hold
```

The key value is the customer ID that owns the temporary hold.

### 2. Booking confirmation in PostgreSQL

1. The backend executes `verify-hold-seats.lua` to verify that the requested seats are still held by the current customer.
2. `BookingPersistenceService.confirmBooking()` runs inside a PostgreSQL transaction.
3. The application retrieves the requested event-seat rows using `PESSIMISTIC_WRITE`, equivalent to `SELECT ... FOR UPDATE`, ordered by event-seat ID.
4. It checks the database seat status again and calculates the total using prices stored in PostgreSQL.
5. It creates a `Booking` with status `CONFIRMED`.
6. It creates the related `BookingDetail` records.
7. It changes the event-seat status to `BOOKED` and creates corresponding `Ticket` records with status `VALID`.
8. After the persistence service transaction completes successfully, the application attempts to release the customer's Redis holds.

### 3. Redis release and expiration

Three Lua scripts are used:

| Script | Responsibility |
|---|---|
| `hold-seats.lua` | Atomically hold all requested seats or none of them. |
| `verify-hold-seats.lua` | Verify that all requested holds belong to the current customer. |
| `release-seats.lua` | Release requested holds only when they belong to the specified customer. |

If the customer does not confirm within 300 seconds, Redis automatically expires the hold keys. A temporary hold is **not** stored as a `HELD` status in PostgreSQL; an unbooked event seat remains `AVAILABLE` in the database.

### 4. Booking cancellation

When a customer cancels an eligible confirmed booking, the application updates the related records in PostgreSQL:

- `Booking`: `CONFIRMED` → `CANCELLED`
- `Ticket`: `VALID` → `VOID`
- `EventSeat`: `BOOKED` → `AVAILABLE`

---

## Database Design

The database contains eight main entities:

| Entity | Responsibility |
|---|---|
| `USERS` | Customer and administrator account information and roles. |
| `VENUES` | Event venues and their information. |
| `SEATS` | Physical seats belonging to a venue. |
| `EVENTS` | Event details, schedule, sale period, and status. |
| `EVENT_SEATS` | Seats assigned to an event, including event-specific price and booking status. |
| `BOOKINGS` | Booking header, customer, event, total amount, and status. |
| `BOOKING_DETAILS` | Seat-level details belonging to a booking. |
| `TICKETS` | Issued tickets, ticket codes, and usage status. |

### Important statuses

| Domain | Statuses used in the application |
|---|---|
| User role | `CUSTOMER`, `ADMIN` |
| Event | `DRAFT`, `UPCOMING`, `OPEN`, `CLOSED`, `COMPLETED`, `CANCELLED` |
| Event seat | `AVAILABLE`, `BOOKED` |
| Booking | `CONFIRMED`, `CANCELLED` |
| Ticket | `VALID`, `USED`, `VOID` |

Temporary `HELD` state is represented by Redis keys, not by a PostgreSQL event-seat status.

---

## Project Structure

```text
ticket_booking/
├── .mvn/
│   └── wrapper/
├── src/
│   ├── main/
│   │   ├── java/com/ticketbooking/
│   │   │   ├── config/           # Application, Redis and security configuration
│   │   │   ├── controller/       # REST controllers
│   │   │   ├── dto/               # Request and response DTOs
│   │   │   ├── entity/            # JPA entities
│   │   │   ├── enums/             # Domain enums and statuses
│   │   │   ├── exception/         # Business exceptions and global handler
│   │   │   ├── mapper/            # MapStruct mappers
│   │   │   ├── repository/        # Spring Data repositories
│   │   │   ├── security/          # JWT filter and user details
│   │   │   └── service/           # Business logic
│   │   └── resources/
│   │       ├── redis/             # Redis Lua scripts
│   │       ├── static/            # Customer and admin frontend
│   │       └── application.properties
│   └── test/
│       └── java/com/ticketbooking/
├── Dockerfile
├── docker-compose.yml
├── api-contract.md
├── mvnw
├── mvnw.cmd
└── pom.xml
```

---

## Prerequisites

Install the following tools:

- Java Development Kit (JDK) 21.
- Docker Desktop with Docker Compose.
- Git.
- A terminal (PowerShell, Command Prompt, Bash, or equivalent).

Maven is not required globally because the repository includes the Maven Wrapper.

---

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/ngibaooo/ticket_booking.git
cd ticket_booking
```

If you are using the latest development branch:

```bash
git checkout develop
git pull origin develop
```

### 2. Start PostgreSQL and Redis

The provided `docker-compose.yml` starts the local PostgreSQL and Redis services.

Create a local `.env` file in the project root. Do not commit this file.

```dotenv
POSTGRES_PASSWORD=change_this_local_password
```

Start the services:

```bash
docker compose up -d
```

Check the containers:

```bash
docker compose ps
```

The local services use:

| Service | Host | Port | Database |
|---|---|---:|---|
| PostgreSQL | `localhost` | `5432` | `ticket_booking` |
| Redis | `localhost` | `6379` | - |

The PostgreSQL container is configured with database `ticket_booking` and username `postgres`.

### 3. Configure application environment variables

The application reads the following environment variables:

| Variable | Description |
|---|---|
| `POSTGRES_PASSWORD` | Password for the local PostgreSQL user. |
| `JWT_SECRET` | Base64-encoded secret used to sign JWTs. |

Generate a Base64 secret with OpenSSL:

```bash
openssl rand -base64 32
```

Set the variables in the terminal used to start Spring Boot.

**PowerShell:**

```powershell
$env:POSTGRES_PASSWORD="change_this_local_password"
$env:JWT_SECRET="PASTE_YOUR_BASE64_SECRET_HERE"
```

**Bash:**

```bash
export POSTGRES_PASSWORD="change_this_local_password"
export JWT_SECRET="PASTE_YOUR_BASE64_SECRET_HERE"
```

Use your own local values. Never use production credentials in local development or commit secrets to Git.

### 4. Configure the frontend API address for local development

The current frontend API configuration is in:

```text
src/main/resources/static/js/api-config.js
```

For local development, set the API base URL to:

```javascript
export const API_BASE = "http://localhost:8080/api/v1";
```

The checked-in deployment configuration may point to the AWS Application Load Balancer. Switch it to `localhost` when running the application locally, and restore the intended deployment URL before building a production image.

### 5. Run the Spring Boot application

**Windows PowerShell / Command Prompt:**

```powershell
.\mvnw.cmd spring-boot:run
```

**macOS / Linux:**

```bash
chmod +x mvnw
./mvnw spring-boot:run
```

The backend and static frontend are available at:

```text
http://localhost:8080
```

Customer interface:

```text
http://localhost:8080/index.html
```

Administrator interface:

```text
http://localhost:8080/admin/index.html
```

The JPA configuration currently uses `spring.jpa.hibernate.ddl-auto=update` for development schema updates.

### 6. Register and access the application

- Register through the customer interface or `POST /api/v1/auth/register`.
- Newly registered accounts are assigned the `CUSTOMER` role.
- Admin endpoints require an account with the `ADMIN` role. The registration endpoint does not create administrator accounts; provision an admin account through a controlled database/admin setup process.

---

## Configuration

The default configuration is stored in `src/main/resources/application.properties`.

| Property | Default / source | Purpose |
|---|---|---|
| `spring.datasource.url` | `jdbc:postgresql://localhost:5432/ticket_booking` | PostgreSQL JDBC URL |
| `spring.datasource.username` | `postgres` | Database username |
| `spring.datasource.password` | `${POSTGRES_PASSWORD}` | Database password from environment |
| `spring.data.redis.host` | `localhost` | Redis host |
| `spring.data.redis.port` | `6379` | Redis port |
| `app.jwt.secret` | `${JWT_SECRET}` | Base64 JWT signing secret |
| `app.jwt.expiration` | `86400000` | JWT expiration in milliseconds (24 hours) |
| `spring.jpa.hibernate.ddl-auto` | `update` | Development schema update mode |
| `spring.jpa.properties.hibernate.jdbc.time_zone` | `Asia/Ho_Chi_Minh` | Hibernate JDBC timezone |

For AWS, the ECS task receives the database password and JWT secret through the configured Secrets Manager integration. The database and Redis connection properties must point to the corresponding AWS endpoints in the deployed task configuration.

---

## API Overview

All APIs use the `/api/v1` prefix. Protected endpoints require:

```http
Authorization: Bearer <access_token>
```

### Authentication

| Method | Endpoint | Access |
|---|---|---|
| `POST` | `/api/v1/auth/register` | Public |
| `POST` | `/api/v1/auth/login` | Public |
| `GET` | `/api/v1/auth/me` | Authenticated |

### Events and venues

| Method | Endpoint | Access |
|---|---|---|
| `GET` | `/api/v1/events` | Public |
| `GET` | `/api/v1/events/{id}` | Public |
| `GET` | `/api/v1/events/{eventId}/seats` | Public |
| `GET` | `/api/v1/venues` | Public |
| `GET` | `/api/v1/venues/{id}` | Public |
| `GET` | `/api/v1/admin/events` | Admin |
| `POST` | `/api/v1/admin/events` | Admin |
| `PATCH` | `/api/v1/admin/events/{id}` | Admin |
| `PATCH` | `/api/v1/admin/events/{id}/status` | Admin |
| `GET` | `/api/v1/admin/venues` | Admin |
| `POST` | `/api/v1/admin/venues` | Admin |
| `PUT` | `/api/v1/admin/venues/{id}` | Admin |
| `GET` | `/api/v1/admin/venues/{venueId}/seats` | Admin |
| `POST` | `/api/v1/admin/venues/{venueId}/seats` | Admin |
| `PUT` | `/api/v1/admin/venues/{venueId}/seats/{seatId}` | Admin |
| `DELETE` | `/api/v1/admin/venues/{venueId}/seats/{seatId}` | Admin |

### Booking

| Method | Endpoint | Access |
|---|---|---|
| `POST` | `/api/v1/bookings/{eventId}/hold-seats` | Customer |
| `GET` | `/api/v1/bookings/hold-seats?eventId={eventId}` | Customer |
| `DELETE` | `/api/v1/bookings/{eventId}/hold-seats` | Customer |
| `POST` | `/api/v1/bookings/{eventId}/confirm-booking` | Customer |
| `GET` | `/api/v1/bookings` | Customer |
| `GET` | `/api/v1/bookings/{id}` | Customer |
| `PUT` | `/api/v1/bookings/{id}/cancel` | Customer |
| `GET` | `/api/v1/admin/bookings` | Admin |
| `GET` | `/api/v1/admin/bookings/{id}` | Admin |

### Tickets and users

| Method | Endpoint | Access |
|---|---|---|
| `GET` | `/api/v1/tickets` | Customer |
| `GET` | `/api/v1/tickets/{id}` | Customer |
| `GET` | `/api/v1/tickets/{id}/qr` | Customer |
| `POST` | `/api/v1/admin/tickets/validate` | Admin |
| `GET` | `/api/v1/users/me` | Authenticated |
| `PUT` | `/api/v1/users/me` | Authenticated |
| `GET` | `/api/v1/admin/users` | Admin |
| `PUT` | `/api/v1/admin/users/{id}/status` | Admin |

For request/response examples and additional API details, see [`api-contract.md`](api-contract.md). The controller mappings in the source code are the implementation reference if an API contract document differs from the running code.

---

## Testing

The repository includes tests for booking service behavior and Redis seat-hold operations.

Run the test suite:

**Windows:**

```powershell
.\mvnw.cmd test
```

**macOS / Linux:**

```bash
./mvnw test
```

The Spring Boot integration tests connect to the configured application dependencies. Make sure the required local PostgreSQL and Redis services are running and the environment variables are set before executing the full test suite.

The Redis tests cover cases such as:

- Successfully holding available seats.
- Rejecting a hold owned by another customer.
- All-or-nothing behavior when one requested seat cannot be held.
- Releasing only keys owned by the requesting customer.
- Verifying hold ownership.
- Handling expired or already released keys.

---

## Docker

### Build the application image

```bash
docker build -t ticket-booking-backend:local .
```

The Dockerfile uses a multi-stage build:

1. Build stage: Maven 3.9.9 with Eclipse Temurin JDK 21 compiles and packages the Spring Boot application.
2. Runtime stage: Eclipse Temurin 21 JRE runs the packaged JAR.

The container exposes port `8080`.

### Run the image

The container needs reachable PostgreSQL and Redis services plus the required environment variables. Pass the appropriate connection configuration and secrets when running it; do not bake credentials into the Docker image.

The provided `docker-compose.yml` is for local PostgreSQL and Redis services. It does not define the Spring Boot application container.

---

## AWS Deployment

The application was deployed to AWS using the following services:

| AWS service | Purpose |
|---|---|
| Amazon ECR | Stores the private Docker image. |
| Amazon ECS Fargate | Runs the Spring Boot container without managing EC2 hosts for the application task. |
| Application Load Balancer | Receives HTTP traffic on port 80 and forwards it to the target group on port 8080. |
| Amazon RDS for PostgreSQL | Stores persistent application data. |
| Amazon ElastiCache for Redis | Stores temporary seat-hold keys with a 300-second TTL. |
| AWS Secrets Manager | Stores sensitive values injected into the ECS task configuration. |
| Amazon CloudWatch | Collects ECS application logs. |

### Manual deployment workflow used by the team

1. Merge the completed frontend and backend changes into the `develop` branch.
2. Build the Docker image locally using the multi-stage Dockerfile.
3. Authenticate Docker to the ECR repository using AWS CLI.
4. Tag and push the image to ECR.
5. Create a new revision of the ECS Task Definition referencing the new image.
6. Update the ECS Service to deploy the new Task Definition revision.

This is a **manual deployment workflow**. GitHub Actions or another automated CI/CD pipeline is not currently configured.

---

## Security Notes

- Do not commit `.env`, database passwords, JWT signing secrets, AWS access keys, or production credentials.
- The `.gitignore` and `.dockerignore` exclude `.env` files.
- Use AWS Secrets Manager for production secrets rather than hardcoding values in source code or Docker images.
- Admin endpoints are protected by the `ADMIN` role.
- JWT authentication is stateless; the application does not create HTTP sessions for API authentication.
- Restrict database and Redis inbound access to the application security group.
- The current deployed ALB endpoint uses HTTP. HTTPS/TLS should be configured before using the deployment for real users or sensitive production traffic.

---

## Known Limitations and Future Improvements

The following are not currently implemented in the deployed project and are potential future improvements:

- Integrate an online payment gateway.
- Configure ECS Service Auto Scaling and test multiple running tasks under load.
- Add an automated CI/CD pipeline, for example with GitHub Actions.
- Configure HTTPS using an SSL/TLS certificate and an appropriate domain.
- Review production database migration strategy instead of relying on Hibernate `ddl-auto=update`.
- Add further load, concurrency, and end-to-end tests.
- Improve production observability with metrics, alarms, and dashboards.

---

## Contributors

Developed as a university Cloud Computing project by a five-member team.

**Repository:** [ngibaooo/ticket_booking](https://github.com/ngibaooo/ticket_booking)

