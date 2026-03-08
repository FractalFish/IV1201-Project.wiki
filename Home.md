# Architectural Design Log Group 5

This page documents architectural decisions for the project.  
Format: **Decision area** → **Date / Status** → **Decision** → **Description / Rationale**.

---

## Version Control

> Date: 2026-01-21  
> Status: Accepted  
>
> Decision:  
> Use GitHub with a public repository.
>
> Description:  
> Required by the course and familiar to all team members.

---

## Branch Strategy

> Date: 2026-01-21  
> Status: Accepted  
>
> Decision:  
> Use feature branches with pull request reviews.
>
> Description:  
> Prevents direct commits to main and enables structured code review.

---

## Backend Language

> Date: 2026-01-21  
> Status: Accepted  
>
> Decision:  
> Use Java 21 (LTS).
>
> Description:  
> Required for compatibility with Spring Boot.

---

## Backend Framework

> Date: 2026-01-21  
> Status: Accepted  
>
> Decision:  
> Use Spring Boot.
>
> Description:  
> Provides transaction management, security, and JPA integration required by course tasks.

---

## Frontend

> Date: 2026-01-21  
> Status: Accepted  
>
> Decision:  
> Use Thymeleaf.
>
> Description:  
> Simpler than an SPA, integrates with Spring Security, and aligns with the course monolithic architecture recommendation.

---

## Build Tool

> Date: 2026-01-21  
> Status: Accepted  
>
> Decision:  
> Use Maven.
>
> Description:  
> A safe and standard choice that supports Task 16 requirements.

---

## Database

> Date: 2026-01-21  
> Status: Accepted  
>
> Decision:  
> Use PostgreSQL.
>
> Description:  
> Matches the provided database schema.

---

## Database Migrations

> Date: 2026-02-13  
> Status: Accepted  
>
> Decision:  
> Use Flyway for database migrations, run automatically on application startup (local and Azure).
>
> Description:  
> Flyway provides versioned, repeatable, and traceable schema changes.  
> Using the same migration approach across environments reduces drift and avoids manual SQL execution errors.

---

## Persistence

> Date: 2026-01-21  
> Status: Accepted  
>
> Decision:  
> Use Spring Data JPA.
>
> Description:  
> Implements the repository with queries using Hibernate ORM.

---

## Security

> Date: 2026-01-21     
> Status: Accepted  
>
> Decision:  
> Use Spring Security with BCrypt.
>
> Description:  
> Supports password hashing and authentication required by Tasks 5–7.

---

## Legacy User Account Claiming

> Date: 2026-03-09           
> Status: Accepted
>
> Decision:
> Use email-based verification with time-limited tokens (24h) to allow legacy 
> users to claim their accounts and set new credentials.
>
> Description:
> Applicants from the old system exist with an email but no password. 
> A token based email verification flow lets them prove email ownership 
> and set a username and password. Email sending is simulated (logged to console) since the database 
> contains fictional email addresses.

---

## Task Management

> Date: 2026-01-21  
> Status: Accepted  
>
> Decision:  
> Use GitHub’s Kanban board.
>
> Description:  
> Provides a visual Kanban board.

---

## CI/CD

> Date: 2026-02-13  
> Status: Accepted  
>
> Decision:  
> Use GitHub Actions for CI/CD.
>
> Description:  
> Automates testing, static analysis, build, container publishing, and deployment.  
> Improves repeatability and reduces “works on my machine” issues.

---

## Static Analysis

> Date: 2026-02-13  
> Status: Accepted  
>
> Decision:  
> Use Checkstyle (Google Java Style) for static code analysis.
>
> Description:  
> Enforces consistent style and catches common issues early.  
> Fits well into CI pipelines and supports objective code quality requirements.

---

## Code Coverage

> Date: 2026-02-13  
> Status: Accepted  
>
> Decision:  
> Use JaCoCo for test coverage reporting.
>
> Description:  
> Standard Java tool that integrates cleanly with Maven and CI.  
> Helps assess test completeness and supports evaluation/reporting needs.

---

## Container Image Hosting

> Date: 2026-02-13  
> Status: Accepted  
>
> Decision:  
> Publish Docker images to GitHub Container Registry (ghcr.io).
>
> Description:  
> Tight integration with GitHub Actions and repository permissions.  
> Keeps artifacts close to source and simplifies deployment pipelines.

---

## Deployment and Hosting

> Date: 2026-01-21  
> Status: Accepted  
>
> Decision:  
> Deploy the application on Azure.
>
> Description:  
> Recommended by the course and supported by available team Azure credits.

---

## Azure Deployment Architecture

> Date: 2026-02-13  
> Status: Accepted  
>
> Decision:  
> Use a split architecture: Azure Web App (application) + Azure Database for PostgreSQL (managed database).
>
> Description:  
> Managed PostgreSQL provides better operational support (backups, scaling, monitoring, reliability) than running the database as a container in production.  
> Clear separation of concerns between compute and data.  
> Flyway migrations run automatically on app startup to keep schema aligned.

---

## Testing (Backend + Integration)

> Date: 2026-01-21  
> Status: Accepted  
>
> Decision:  
> Use JUnit 5 and Mockito for backend testing.
>
> Description:  
> Supports backend unit testing (Task 20).
>
> Last updated: 2026-02-17  
> Update / refinement:  
> Use MockMvc for integration testing of HTTP endpoints and H2 as the test database for execution.
>
> Rationale for update:  
> - MockMvc enables fast endpoint testing without a browser.  
> - H2 allows tests to run without requiring PostgreSQL (faster, easier in CI), while still supporting PostgreSQL-like behavior via compatibility settings.

---

## End-to-End Testing / Browser Testing

> Date: 2026-01-21  
> Status: Accepted  
>
> Decision:  
> Use Selenium for browser-based end-to-end verification.
>
> Description:  
> Enables end-to-end verification by simulating real user interactions (Task 22).
>
> Last updated: 2026-02-17  
> Update / refinement:  
> Use MockMvc for end-to-end *integration* tests of HTTP endpoints; use Selenium only for cross-browser / UI-level tests.
>
> Rationale for update:  
> MockMvc is faster and simpler for API/HTTP flows and does not require browser drivers.  
> Selenium remains valuable for real browser behavior and cross-browser coverage.

---

## Logging

> Date: 2026-02-17  
> Status: Accepted  
>
> Decision:  
> Use SLF4J with Logback for application logging, with file-based output and rolling policies.
>
> Description:  
> SLF4J with Logback is included via Spring Boot.  
> Logs are written to `logs/recruitment-app.log`.  
> Log levels are configured per environment: DEBUG for development, INFO/WARN for production and tests.

---

## API Documentation

> Date: 2026-01-21  
> Status: Deprecated (2026-03-05)  
>
> Decision:  
> Use SpringDoc (Swagger).
>
> Description:  
> Automatically generates API documentation to support project handover (Task 19).