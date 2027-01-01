# Online Job Portal — Backend API

A RESTful backend service for an Online Job Portal built with **Spring Boot**, **Spring Security (JWT)**, **Spring Data JPA**, and **PostgreSQL**. It enables employers to post and manage job listings, and job seekers to discover opportunities, apply for roles, and track their applications.

---

## Features

- **Role-Based Authentication & Authorization (JWT)**
  - Stateless authentication using JSON Web Tokens (HMAC-SHA256) with BCrypt password hashing.
  - Supports **Employer** (`ROLE_EMPLOYEER`) and **Job Seeker** (`ROLE_JOBSEEKER`) accounts.
- **Job Management & Search**
  - Full CRUD for job listings (title, company name, description, required skills, salary range, posted date).
  - Case-insensitive job search by title.
- **Job Applications**
  - Authenticated job seekers can apply to jobs and withdraw applications.
  - Duplicate application prevention (a user cannot apply to the same job twice).
  - Employers can view all applicants for a specific job posting, and job seekers can view all jobs they applied to.
- **User, Employer & Job Seeker Profiles**
  - Retrieve current logged-in user via JWT, list employers/job seekers, and fetch employer-specific posted jobs.

---

## Tech Stack

- **Language:** Java 22
- **Framework:** Spring Boot 3.3.5
- **Security:** Spring Security 6, JJWT (`0.12.5`), BCrypt
- **Database:** PostgreSQL, Spring Data JPA / Hibernate
- **Build Tool:** Maven
- **Utilities:** Lombok

---

## Architecture & Project Structure

```text
src/main/java/com/example/OnlineJobPortal/
├── Config/          # Spring Security filter chain & CORS configuration
├── Controller/      # REST controllers (Auth, Jobs, Applications, Users, Employers, JobSeekers)
├── Security/        # JWT generation/validation service & custom UserDetailsService
├── filter/          # OncePerRequestFilter for validating Bearer JWT tokens
├── model/           # JPA entities (Users, Roles, Jobs, JobApplication)
├── record/          # Java records for request/response payloads
├── dto/             # Data transfer objects
├── repo/            # Spring Data JPA repositories
└── service/         # Business logic layer
```

---

## Getting Started

### Prerequisites

- Java 22+
- Maven 3.9+ (or use the included Maven Wrapper `./mvnw`)
- PostgreSQL

### 1. Clone the repository

```bash
git clone https://github.com/shafin-10/OnlineJobPortal---api.git
cd OnlineJobPortal---api/OnlineJobPortal-Backend
```

### 2. Configure PostgreSQL

Create a database named `OnlineJobPortalDB` in PostgreSQL, then update `src/main/resources/application.properties`:

```properties
spring.application.name=OnlineJobPortal

spring.datasource.url=jdbc:postgresql://localhost:5432/OnlineJobPortalDB
spring.datasource.username=your_postgres_username
spring.datasource.password=your_postgres_password

spring.jpa.hibernate.ddl-auto=update
```

### 3. Run the application

```bash
./mvnw spring-boot:run
```

The API will start on `http://localhost:8080`. CORS is configured by default for a frontend running at `http://localhost:5173`.

---

## API Endpoints

### Authentication

| Method | Endpoint | Description | Auth Required |
| --- | --- | --- | --- |
| `POST` | `/api/register` | Register a new user (`EMPLOYEER` or `JOBSEEKER`) | No |
| `POST` | `/api/login` | Authenticate user and receive a JWT `accessToken` | No |

**Register Example (`POST /api/register`):**
```json
{
  "name": "sara",
  "email": "sara@gmail.com",
  "password": "yourpassword",
  "roles": "EMPLOYEER"
}
```

**Login Example (`POST /api/login`):**
```json
{
  "email": "sara@gmail.com",
  "password": "yourpassword"
}
```

**Login Response:**
```json
{
  "accessToken": "<jwt-token>"
}
```

For authenticated endpoints, include the header:
```http
Authorization: Bearer <jwt-token>
```

### Jobs

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/jobs` | Get all job listings |
| `GET` | `/api/jobs/{id}` | Get job details by ID |
| `GET` | `/api/searchJobs?search={keyword}` | Search jobs by title (case-insensitive) |
| `POST` | `/api/jobs` | Create a new job listing (uses logged-in user) |
| `PUT` | `/api/jobs/{id}` | Update a job listing (`ROLE_EMPLOYEER`) |
| `DELETE` | `/api/jobs/{id}` | Delete a job listing (`ROLE_EMPLOYEER`) |

### Job Applications

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/application/{id}` | Apply to a job by job ID (prevents duplicate applications) |
| `DELETE` | `/api/application/{id}` | Delete/withdraw an application by application ID |
| `GET` | `/api/applicants/{jobId}` | List all users who applied to a specific job |

### Users, Employers & Job Seekers

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/users` | Get all users |
| `GET` | `/api/users/{id}` | Get user by ID |
| `GET` | `/api/users/current` | Get the currently authenticated user |
| `PUT` | `/api/users/{id}` | Update a user |
| `DELETE` | `/api/users/{id}` | Delete a user |
| `GET` | `/api/employers` | List all employers |
| `GET` | `/api/postedJobs/{id}` | Get all jobs posted by an employer |
| `GET` | `/api/jobseekers` | List all job seekers |
| `GET` | `/api/jobseekers/{id}` | Get all job applications submitted by a job seeker |

---

## Data Model

- **Users** `1 ── *` **Roles**: Each user can hold role(s) (`ROLE_EMPLOYEER`, `ROLE_JOBSEEKER`, `ROLE_ADMIN`).
- **Users** `1 ── *` **Jobs**: Employers own the job listings they post.
- **Users** `1 ── *` **JobApplication** `* ── 1` **Jobs**: Connects job seekers to the jobs they apply for, storing application status and timestamp.
