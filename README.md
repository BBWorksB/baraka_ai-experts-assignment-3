# AI Experts Assignment (Python)

This assignment evaluates your ability to:

- set up a small Python project to run reliably (locally + in Docker),
- pin dependencies for reproducible installs,
- write focused tests to reproduce a bug,
- implement a minimal, reviewable fix.

## Running Tests Locally

Install dependencies:
```bash
pip install -r requirements.txt
```

Run the test suite:
```bash
python -m pytest -v
```

## Running Tests with Docker

Build the image:
```bash
docker build -t ai-assignment .
```

Run the tests:
```bash
docker run --rm ai-assignment
```

## What was done

### 1) Dockerfile
Created `Dockerfile` using `python:3.13-slim`, installing pinned
dependencies and running pytest by default.

### 2) requirements.txt
All dependencies pinned to exact versions including transitive
dependencies.

### 3) Bug Fix
Found and fixed a bug in `app/http_client.py` where a dict-typed
`oauth2_token` bypassed the refresh logic, resulting in requests being
sent without an Authorization header.

See `Explanation.md` for full details.

### 4) Tests
Added a regression test in `tests/test_http_client.py` that verifies:
- the Authorization header is correctly set after a dict token triggers refresh
- the token object is replaced with a proper `OAuth2Token` instance