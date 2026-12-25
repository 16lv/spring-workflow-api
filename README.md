# spring-workflow-api

REST API for tracking projects and tasks with Java 21, Spring Boot 3.3, Spring Security (HS256 JWT), Spring Data JPA, and PostgreSQL/H2.

## Endpoints

| Method | Path | Auth | Notes |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/health` | Public | Liveness check |
| `POST` | `/api/v1/auth/register` | Public | Always assigns `Role.MEMBER`, returns JWT |
| `POST` | `/api/v1/auth/login` | Public | BCrypt check, returns JWT |
| `GET` / `POST` | `/api/v1/projects` | JWT | List projects with task counts or create one |
| `GET` | `/api/v1/projects/{code}` | JWT | Project summary |
| `GET` | `/api/v1/projects/{code}/stats` | JWT | Task counts grouped by status |
| `PATCH` | `/api/v1/projects/{code}` | Owner | Trims and rejects blank names (`400`), `403` if not owner |
| `DELETE` | `/api/v1/projects/{code}` | Owner | Removes owned project and tasks (`204`, `403` otherwise) |
| `GET` / `POST` | `/api/v1/tasks` | JWT | Filter paginated tasks (`?overdueOnly=true`, status, priority) or create |
| `GET` | `/api/v1/tasks/stats` | JWT | Task counts across workflow states |
| `GET` / `PATCH` / `DELETE` | `/api/v1/tasks/{id}` | JWT | Read, update metadata, or delete (`204`) |
| `PATCH` | `/api/v1/tasks/{id}/status` | JWT | Advance task status (`422` on invalid jumps) |

Swagger UI is served at `http://localhost:8080/swagger-ui.html`.

## Running

Run tests against H2 (PostgreSQL compatibility mode):

```bash
mvn -B test
```

Run the API with PostgreSQL 16 via Docker Compose:

```bash
docker compose up --build
```

Register an account:

```bash
curl -X POST http://localhost:8080/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"engineer@example.org","displayName":"Jordan","password":"Password123!"}'
```

## Key details

- `TaskStatus.canTransitionTo()` keeps moves inside the allowed workflow (`BACKLOG -> IN_PROGRESS -> IN_REVIEW -> DONE`, plus `ARCHIVED`) and maps invalid jumps to HTTP `422` RFC 7807 `ProblemDetail`.
- Repository queries use `@EntityGraph` to fetch `project`, `assignee`, and `owner` in one query, and `listProjects()` uses a single grouped JPQL query for total and completed task counts.
- `GlobalExceptionHandler` converts validation, missing entity (`404`), conflict (`409`), forbidden (`403`), and state-transition errors into `ProblemDetail` JSON.

## Limitations

- Uses JPA `ddl-auto` locally; Flyway migrations are not configured yet.
- Short-lived bearer JWTs only, with no refresh-token table or server-side revocation list.
