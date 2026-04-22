# Satisfice

A personal finance AI that tells you what "enough" means *for you*, not what "optimal" means for everyone.

## Product Thesis

Most personal finance tools optimize. Users satisfice (Herbert Simon, bounded rationality). 
Satisfice helps users discover their satisficing thresholds through structured conversation, 
then produces a plan that meets those thresholds — and explicitly names what the plan is NOT
optimizing for.

The product goal: one 15-25 minute session produces one artifact (the "Enough Statement" + 
allocation plan) that the user wants to screenshot and send to their spouse.

## Scope

IN scope:
- Single-session intake → conversation → artifact flow
- Balance sheet, cash flows, CFA-based allocation logic
- Three-agent architecture (intake, goal elicitation, plan synthesis)
- Eval framework for agent output quality

OUT of scope (do not build, do not suggest):
- Account linking (Plaid etc.)
- Ongoing tracking / dashboards
- Specific ticker picks
- Multi-user / couples mode
- Tax optimization beyond account-type selection

## Tech Stack

- Python 3.11+, FastAPI backend
- LangGraph for agent orchestration
- Anthropic SDK for Claude API
- React + Vite frontend (single page)
- uv for Python deps, pyproject.toml
- pytest for tests, ruff for format, mypy for types

## Architecture

```
backend/
  main.py              FastAPI entry
  agents/
    intake.py           Structured balance sheet + cash flow intake
    elicitation.py      Conversational satisficing interview
    planner.py          Synthesizes Enough Statement + allocation plan
  services/
    cfa_logic.py        Allocation math, break-even, horizon analysis
    artifact.py         Generates the one-page output
  models/schemas.py     Pydantic models
frontend/             React app
evals/                Agent output quality tests
docs/                 Architecture notes, decision log
```

## Domain Conventions

- All monetary values in CAD unless specified; currency field required on inputs
- Rates stored as decimals (0.05 not 5%); display layer formats to %
- Returns/volatility always annualized
- Risk tolerance expressed as max acceptable drawdown %, not questionnaire scores
- Horizon in years, not years-to-date-of-month

## Workflow

- `uv run pytest` — run tests
- `uv run ruff check .` — lint
- `uv run mypy .` — typecheck
- `uv run uvicorn backend.main:app --reload` — dev server
- Run typecheck + lint after any series of changes before committing

## Important

- NEVER output financial advice language ("you should buy X"). Always frame as 
  "plans that satisfy your stated thresholds" + tradeoff disclosure.
- The "Enough Statement" is the heart of the product. If it doesn't feel personal, 
  the elicitation agent failed. Flag this in eval output.
- The planner agent MUST include an explicit "What this plan is NOT optimizing for" 
  section in every artifact. This is the product's differentiator.
- Do not commit .env files. Secrets via environment variables only.

## References

- @docs/ARCHITECTURE.md — detailed system design (if present)
- @docs/DECISIONS.md — architectural decision log (if present)
- @evals/README.md — how to run and interpret evals (if present)