Architectural Design Log Group 5


**Version Control**

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Use GitHub with a public repository.

> Description:
> Required by the course and familiar to all team members.

Branch Strategy

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Use feature branches with pull request reviews.

> Description:
> Prevents direct commits to main and enables structured code review.

**Backend Language**

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Use Java 21 (LTS).

> Description:
> Required for compatibility with Spring Boot.

**Backend Framework**

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Use Spring Boot.

> Description:
> Provides transaction management, security, and JPA integration required by course tasks.

**Frontend**

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Use Thymeleaf.

> Description:
> Simpler than an SPA, integrates with Spring Security, and aligns with the course monolithic architecture recommendation.

**Build Tool**

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Use Maven.

> Description:
> A safe and standard choice that supports Task 16 requirements.

**Database**

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Use PostgreSQL.

> Description:
> Matches the provided database schema.

**Persistence**

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Use Spring Data JPA.

> Description:
> Implements the repository with queries using Hibernate ORM.

**Security**

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Use Spring Security with BCrypt.

> Description:
> Supports password hashing and authentication required by Tasks 5–7.

**Task Management**

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Use Githubs kanban board.

> Description:
> Provides a visual Kanban board.

**Deployment and Hosting**

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Deploy the application on Azure.

> Description:
> Recommended by the course and supported by available team Azure credits.

**Testing**

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Use JUnit 5 and Mockito for backend testing, and Thymeleaf testing for frontend.

> Description:
> Supports backend unit testing (Task 20) and frontend unit testing (Task 21).

**End-to-End Testing**

> Date: 2026-01-21
> Status: Accepted

> Decision:
> Use Selenium.

> Description:
> Enables end-to-end verification by simulating real user interactions (Task 22).

**API Documentation**

> Date: 2026-01-21
> Status: Status: Deprecated (2026-03-05)

> Decision:
> Use SpringDoc (Swagger).

> Description:
> Automatically generates API documentation to support project handover (Task 19).

**Testing**

> Date: 2026-02-17
> Status: Accepted

> Decision:
> Use JUnit 5 and Mockito for backend unit tests, MockMvc for integration testing and H2 database for test execution.

> Description:
> JUnit is the standard testing framework. Mockito allows unit testing of service layer. MockMvc allows testing of HTTP endpoints without using a browser. H2 allows tests without using PostgreSQL.

**End-to-End testing**

> Date: 2026-02-17
> Status: Accepted

> Decision:
> Use MockMvc for end to end intergration tests. Selenium is only used for browser testing. 

> Description:
> MockMvc is simpler than Selenium and does not require browser drivers and is faster for testing HTTP endpoints. Selenium is however better for browser testing.

**Logging**

> Date: 2026-02-17
> Status: Accepted

> Decision: Use SLF4J with Logback for application logging, with file-based output and rolling policies.

> Description: SLF4J with Logback is included via Spring Boot. Logs are written to logs/recruitment-app.log. Log levels are configured 
per environment: DEBUG for development, INFO/WARN for production and tests.
