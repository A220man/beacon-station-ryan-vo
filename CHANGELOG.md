# Changelog

## 1.14.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

- auth-oidc: fixed real RS256 JWT signature validation in `backend/app/core/auth.py` (use `jose.jwk.construct` instead of the non-existent `jwt.algorithms.RSAAlgorithm.from_jwk`); repaired the signature-verification tests in `backend/tests/test_oidc.py`. Backend suite: 29 passed.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

### Added
- `created_by` field on Plan, Task, and LedgerEntry models for ownership tracking
- API responses now include `created_by` field
- Frontend types updated with `created_by` field
- Service layer populates `created_by` from authenticated user context

### Changed
- Plan, Task, and LedgerEntry SQLAlchemy models extended with optional `created_by` column
- PlanService.create_plan, add_task, add_ledger_entry accept and store `user_id`
- PlanResponse, TaskResponse, LedgerEntryResponse include `created_by` field

### Security
- No hardcoded secrets; all credentials via environment variables
- Frontend tokens in memory only, no localStorage persistence

### Known Limitations
- SQLite only; PostgreSQL recommended for production
- Agent Teams orchestration API stubbed; requires CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
- LLM integration adapters not yet implemented (planned)
- Single-user demo credentials in Keycloak realm export


## 1.0.0 — 2026-10-22

### Added
- FastAPI backend with SQLite persistence (SQLAlchemy async)
- React + TypeScript + Vite frontend with dashboard, plan management, task execution, ledger views
- Plan CRUD with split markdown storage (overview.md + tasks/task-XXX.md)
- Task management with status transitions (pending → in_progress → completed/failed)
- Execution ledger with test result parsing for node --test, pytest, jest, vitest, cargo test, go test
- Token estimation for plans and tasks
- OIDC authentication via Keycloak (PKCE, HttpOnly cookies, role-based access)
- Docker Compose with backend, frontend, Keycloak, persistent volumes
- CI workflow (backend tests, frontend typecheck/build/test, Docker builds)
- Comprehensive README with architecture diagram, API reference, deployment docs
- MIT License

### Security
- Demo mode for local development (refused in production)
- No hardcoded secrets; all credentials via environment variables
- Frontend tokens in memory only, no localStorage persistence

### Known Limitations
- SQLite only; PostgreSQL recommended for production
- Agent Teams orchestration API stubbed; requires CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
- LLM integration adapters not yet implemented (planned)
- Single-user demo credentials in Keycloak realm export
## Unreleased

- auth-oidc: replaced skip-based placeholder tests in `backend/tests/test_oidc.py` with real assertions that `OIDCValidator.validate_token` raises HTTP 401 for missing, empty, and malformed tokens outside demo mode (7 tests passing).
