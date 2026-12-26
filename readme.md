# FastAPI Revision and Learning

A collection of small Python files for revising FastAPI and related backend concepts. The examples cover basic routes, request and response data, dependencies, error handling, middleware, database access, authentication building blocks, background work, async programming, and WebSockets.

> These are learning snippets, not one complete application. Several files are intentionally minimal and some need corrections or supporting definitions before they can run. See [Notes and known gaps](#notes-and-known-gaps).

## Topics covered

### FastAPI application and routes

- [`main.py`](main.py) creates a `FastAPI` app, defines a Pydantic `Student` request model, and shows a GET route and a POST route. The GET handler is asynchronous and awaits `asyncio.sleep`; the POST handler accepts and returns a validated `Student`.
- [`path_and_query_para.py`](path_and_query_para.py) demonstrates a typed path parameter (`employee_id`) and query parameters (`department`, `limit`) for filtering/pagination-style inputs.
- [`response_model.py`](response_model.py) uses a Pydantic `EmployeeResponse` as `response_model` to shape the response and omit an extra `password` field returned by the function.

### Validation and errors

- [`httpexception.py`](httpexception.py) looks up a student by ID and raises `HTTPException` with status 404 when the ID is missing.
- [`staus_code_error.py`](staus_code_error.py) demonstrates a not-found employee error and includes notes on common HTTP status codes: 200, 201, 204, 400, 401, 403, 404, 422, and 500.

### Dependencies and middleware

- [`depends.py`](depends.py) sketches dependency injection using `Depends` to provide a student name.
- [`middleware.py`](middleware.py) sketches HTTP middleware that measures request processing time and attaches it to a response header.
- [`corsmiddleware.py`](corsmiddleware.py) configures `CORSMiddleware`, including allowed origins, credentials, methods, and headers.

### Database and project structure

- [`sqlalchemy.py`](sqlalchemy.py) sketches creating a SQLAlchemy record, adding and committing it, refreshing it, rolling back on failure, and closing a database session in `finally`.
- [`structure.py`](structure.py) contains a suggested layout separating routes, models, schemas, services, database setup, configuration, and the application entry point.

### Authentication and password security

- [`OAuth2.py`](OAuth2.py) uses `OAuth2PasswordBearer` as a dependency to read a bearer token on an employees route.
- [`jwt.py`](jwt.py) builds an HS256 JWT access token with a subject and a 30-minute expiration.
- [`password_hash_bcrypy.py`](password_hash_bcrypy.py) hashes passwords with bcrypt and verifies a password against its stored hash.

### Background work, async, and real-time communication

- [`BackgroundTasks.py`](BackgroundTasks.py) schedules a welcome-email placeholder with FastAPI `BackgroundTasks` after registration responds.
- [`async.py`](async.py) runs two async tasks concurrently with `asyncio.gather`.
- [`await.py`](await.py) runs two blocking functions sequentially with `time.sleep`, as a comparison with the async example.
- [`two_way_comm.py`](two_way_comm.py) accepts a WebSocket connection and echoes received text with a server-side prefix.

### Testing

- [`test.py`](test.py) sketches a pytest-style endpoint test that checks the response status and JSON message. It assumes a configured `client` and matching `/employees` endpoint.

## Running examples

Use Python 3.10 or newer and install the dependencies used by the examples:

```bash
python -m pip install fastapi "uvicorn[standard]" pydantic sqlalchemy bcrypt PyJWT pytest httpx
```

Run the main FastAPI example from the project directory:

```bash
uvicorn main:app --reload
```

Then open `http://127.0.0.1:8000/docs` for the generated interactive API documentation. The `/docs` page and routes only apply to the module being served. For example, run the student 404 example with:

```bash
uvicorn httpexception:app --reload
```

Run the standalone async comparison scripts directly:

```bash
python async.py
python await.py
```

Other route examples can be run by replacing `main` with the relevant filename stem in the Uvicorn command, once the gaps below have been fixed. Do not run multiple examples on the same port at the same time.

## Notes and known gaps

This repository is a revision workspace, so not every file is a complete, runnable application. A few examples reference missing setup or contain small mistakes to revisit while learning:

- `depends.py` assigns `app = FastAPI` instead of constructing it with `FastAPI()`. Its dependency is only a placeholder value, not a database connection.
- `middleware.py` calls `start_time()` even though `start_time` is a number, and uses `response.header` instead of `response.headers`.
- `path_and_query_para.py` uses `raise` with a dictionary; it should return a dictionary for the intended response.
- `sqlalchemy.py` references `SessionLocal`, `Student`, and `student` without defining/importing them, and imports `session` rather than showing a complete SQLAlchemy setup.
- `test.py` does not define a test client or an app fixture; its expected endpoint and message must be supplied by the application under test.
- `OAuth2.py` demonstrates token extraction only; it does not validate the token or identify a user. `jwt.py` is a token-creation helper with a placeholder secret, not a complete login flow.
- `corsmiddleware.py` permits `https://localhost:8000`; set allowed origins to the actual frontend origin when using it.
- `BackgroundTasks.py` prints a placeholder message rather than sending email. Use a durable task queue for long-running or critical jobs.

## Suggested learning order

1. Start with `main.py`, then try the path/query parameter and response model examples.
2. Add HTTP errors and status codes, then explore dependencies and middleware.
3. Review the database session lifecycle and proposed project structure.
4. Study bearer-token extraction, JWT creation, and password hashing as separate building blocks.
5. Finish with background tasks, async versus blocking code, WebSockets, and the test sketch.

## Project files

```text
FastAPI_Revision/
|-- main.py
|-- path_and_query_para.py
|-- response_model.py
|-- httpexception.py
|-- staus_code_error.py
|-- depends.py
|-- middleware.py
|-- corsmiddleware.py
|-- sqlalchemy.py
|-- structure.py
|-- OAuth2.py
|-- jwt.py
|-- password_hash_bcrypy.py
|-- BackgroundTasks.py
|-- async.py
|-- await.py
|-- two_way_comm.py
|-- test.py
`-- readme.md
```
