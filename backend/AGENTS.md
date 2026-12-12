# Backend Guidelines (`backend/AGENTS.md`)

Applies to Python, FastAPI, `psycopg`, Pydantic, and Excel export modules.

## Code Quality & Structure Standards
- **Layered separation:** Keep HTTP routing thin (`routers/`), business logic & calculations pure (`services/`), and SQL queries isolated (`repositories/` or `db/`). Avoid mixing SQL strings, HTTP exceptions, and Excel formatting inside route handlers.
- **Modern FastAPI & Pydantic v2:** Use `Annotated[..., Depends(...)]`, explicit response models, and typed Pydantic v2 schemas. Do **not** introduce FastAPI Cloud defaults or serve frontend assets via FastAPI (Nginx handles frontend delivery and reverse proxying).
- **Parameterized SQL only:** All `psycopg` queries must use parameterized placeholders (`%s` / `%(name)s`). Never interpolate user input into SQL strings.
- **Explicit error handling:** Catch narrow exceptions; never silence failures with bare `except:` or swallowed `except Exception: pass`.
- **Excel export parity:** Keep spreadsheet layout, sheet names, formulas, number formats, rounding, and column ordering locked against golden-master `openpyxl` tests.

## Dynamic References to Protect During Dead-Code Cleanup
Never mark the following as dead without verifying runtime/OpenAPI usage:
- `@router.*` / `@app.*` endpoints, `Depends(...)` providers, middleware, lifespan/exception handlers.
- Pydantic `BaseModel` / `BaseSettings` fields, `@field_validator`, `@model_validator`, `Field(alias=...)`.
- SQL column names read dynamically from `psycopg` row dicts.
- Applied database migrations (never delete historical migration files).

## Required Verification Commands
Adjust paths to match your repo layout before running:
```bash
pytest
ruff check .
deptry .
vulture . vulture_whitelist.py --min-confidence 80
oasdiff breaking docs/contracts/openapi-baseline.json openapi-current.json
```
