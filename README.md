# ISAAC: Quantitative Trading Analysis Platform

**Integrated Scientific Algorithms and Calculus**

ISAAC is a trading analysis platform I'm co-developing with an experienced software engineer. It pulls real-time market data from the Alpaca Markets API and runs it through custom technical indicators, served by a Python backend.

> **Why there's no code here:** the source repository is private because it contains proprietary indicator formulas. This page covers how the system is built.

**Status:** in development. The backend features below are in place, and the user interface is in progress.

## How it fits together

```mermaid
flowchart LR
    UI["React + TypeScript frontend<br/>(in progress)"] --> API["FastAPI REST API<br/>JWT authentication"]
    API --> SVC["Service layer"]
    SVC --> IND["Custom indicators<br/>(private)"]
    SVC --> DB[("PostgreSQL<br/>via SQLAlchemy")]
    SVC --> ALP["Alpaca Markets API"]
```

## What works today

- **Real-time market data** through the Alpaca Markets API
- **Four custom technical indicators** covering momentum, trend, price action, and volume-weighted analysis
- **REST API** built with FastAPI, with automatically generated documentation
- **User authentication** with JSON Web Tokens and bcrypt
- **Database layer** using PostgreSQL and SQLAlchemy
- **Code quality checks** with linting, formatting, and pre-commit hooks

## Tech stack

| Area | Tools |
|---|---|
| Backend | Python 3.12, FastAPI, Pydantic, SQLAlchemy |
| Database | PostgreSQL |
| Frontend | React 18, TypeScript, Vite |
| Market data | Alpaca Markets API |
| Research | Jupyter notebooks |
| Code quality | Ruff, ESLint, pre-commit |

## How the backend is organized

Each layer has one job, which keeps the private indicator logic separate from the rest of the system:

- **Routers** define the API endpoints
- **Schemas** define the data going in and out
- **Services** hold the business logic
- **Models** map to the database tables
- **Indicators** hold the private calculations

## What's next

- Interactive price charts
- A full user interface
- Live updates over WebSockets
- Historical data caching
- Automated signals and alerts

## Contact

**Dylan Bennett**, co-developer. Management Information Systems and Computer Science, UNC Charlotte

[LinkedIn](https://www.linkedin.com/in/dylan-bennett-38ba37348) | dbenne39@charlotte.edu
