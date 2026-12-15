# Repository Guidelines

## Project Structure & Module Organization

This repository is a FastAPI task tracker and a hands-on Codex lab. `app/main.py` defines HTTP routes; `app/schemas.py` defines Pydantic models and validation; `app/service.py` contains task logic; and `app/store.py` reads and writes `data/tasks.json`. The JSON file contains sample task data. `README.md` describes the lab exercises and expected behavior. There is currently no dedicated test directory or asset directory.

## Build, Test, and Development Commands

- `python -m venv .venv` creates a virtual environment; activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS/Linux.
- `python -m pip install -r requirements.txt` installs the application dependencies.
- `uvicorn app.main:app --reload` starts the development server at `http://127.0.0.1:8000`; interactive API documentation is available at `/docs`.
- `python -m compileall app` checks that application modules compile. The README also provides API requests for checking the lab exercises.

Python 3.11 or later is required. There is no separate build step.

## Coding Style & Naming Conventions

Follow the existing Python style: four-space indentation, `snake_case` for functions and variables, and `PascalCase` for classes. Use type annotations and keep route handling, business logic, and storage in their respective modules. Use Pydantic models for API data validation. No formatter or linter is configured in the repository.

## Testing Guidelines

No test framework or coverage threshold is configured. Verify changes with focused API requests and the examples in the README. For example, check both `GET /tasks?status=open` and `GET /tasks?status=done` when changing status filtering. If adding automated tests, place them under `tests/` and name files `test_*.py`; document any new test dependencies and commands. Review `data/tasks.json` after API tests and avoid committing incidental data changes.

## Commit & Pull Request Guidelines

Recent commit subjects are short and descriptive, sometimes with a prefix such as `docs:`. Use an imperative subject that describes the change, for example `Fix task completion persistence`. In pull requests, explain the behavior changed and how it was verified; link a related issue when available. Include API examples when they help reviewers assess behavior.
