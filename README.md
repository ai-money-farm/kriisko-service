# Kriisko-Service

AI-powered field service CRM for HVAC, plumbing, and electrical contractors.  
Open-source backend + proprietary AI agents. A ServiceTitan alternative.

## Architecture

```
┌─────────────────────────────────────────┐
│  Proprietary AI Layer (Hermes Agents)    │
│  ┌───────────┐ ┌──────────┐ ┌────────┐  │
│  │ AI CSR    │ │ Dispatch │ │ Esti-  │  │
│  │ (calls)   │ │ AI       │ │ mates  │  │
│  └─────┬─────┘ └────┬─────┘ └───┬────┘  │
│        │             │           │       │
│        └─────────────┼───────────┘       │
│                      │ REST API           │
├──────────────────────┼───────────────────┤
│  Open Source Backend │ (AGPL-3.0)        │
│  ┌───────────────────▼─────────────────┐ │
│  │  Beveren FSM + ERPNext              │ │
│  │  (Dispatching, Work Orders, CRM)    │ │
│  └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | ERPNext 15 + Beveren Field Service Management (Python/Frappe) |
| Database | MariaDB |
| AI Agents | Hermes agent personas (CSR, dispatch, estimates, reviews) |
| Frontend | React (web) + Capacitor (iOS/Android) |
| Integration | ServiceTitan API (migration), QuickBooks API (accounting) |

## Project Structure

```
src/
  backend/     - ERPNext/Frappe customizations
  frontend/    - React web app + PWA
  agents/      - Hermes agent personas
  integrations/ - ServiceTitan, QuickBooks connectors
docs/          - Architecture, decisions, scope
scripts/       - Dev tooling, deployment
config/        - Environment configs
```

## License

- **Backend** (ERPNext + Beveren FSM): AGPL-3.0 — open source, modifications must be shared with users
- **AI Agents & Frontend**: Proprietary — Kris's IP, communicates with backend via standard REST API

## Getting Started

```bash
# Clone
git clone https://github.com/ai-money-farm/kriisko-service.git

# Backend (requires Python 3.11+, Node 18+)
cd src/backend
bench init --frappe-branch version-15 frappe-bench
bench get-app field_service_management

# Frontend
cd src/frontend
npm install && npm run dev
```
