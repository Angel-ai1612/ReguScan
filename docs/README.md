# ReguScan Documentation

## Overview

ReguScan is an open-source EU AI Act compliance scanner that crawls websites, detects embedded AI systems, classifies their risk under EU Regulation 2024/1689, maps compliance gaps, and generates actionable remediation guidance.

## Table of Contents

- [Quick Start](#quick-start)
- [Architecture](#architecture)
- [Configuration](#configuration)
- [Development](#development)
- [Deployment](#deployment)
- [API Reference](#api-reference)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)

---

## Quick Start

### Prerequisites

- Docker Desktop
- Python 3.12+
- Node.js 20+
- Accounts/credentials for: Clerk, Groq, PostgreSQL, Redis

### Local Development Setup

```bash
# 1. Clone the repository
git clone https://github.com/Angel-ai1612/ReguScan.git
cd ReguScan

# 2. Configure environment variables
cp backend/.env.example backend/.env
cp frontend/.env.local.example frontend/.env.local

# 3. Edit both files with your credentials (see Configuration section)

# 4. Start all services
docker compose up -d --build

# 5. Run database migrations
docker compose exec api alembic upgrade head

# 6. Verify services are running
docker compose ps
```

### Service URLs (Local)

| Service | URL |
|---------|-----|
| Frontend Dashboard | http://localhost:3000 |
| API Health Check | http://localhost:8000/health |
| API Documentation (Swagger) | http://localhost:8000/docs |
| Celery Monitor (Flower) | http://localhost:5555 |

---

## Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Frontend      │     │   Backend API   │     │   Celery Workers│
│   (Next.js 16)  │◄───►│   (FastAPI)     │◄───►│   (Python)      │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                              │        │
                              ▼        ▼
                      ┌─────────────┐ ┌─────────────┐
                      │ PostgreSQL  │ │    Redis    │
                      │  (Primary)  │ │ (Cache/Queue)│
                      └─────────────┘ └─────────────┘
```

### Components

| Component | Technology | Purpose |
|-----------|------------|---------|
| Frontend | Next.js 16, React 18, TypeScript | Dashboard, auth, scan management |
| API | FastAPI, Pydantic v2, SQLAlchemy 2.0 | REST API, WebSocket, auth |
| Workers | Celery, Playwright, Groq LLM | Crawl → Detect → Classify → Analyze → Report |
| Database | PostgreSQL + AsyncPG | Persistent storage |
| Cache/Queue | Redis | Celery broker, pub/sub, caching |

### Pipeline Stages

1. **Crawl** (`crawler.py`) - Playwright headless browser collects DOM, scripts, network requests, screenshots
2. **Detect** (`detector.py`) - 50+ signature patterns identify AI systems
3. **Classify** (`classifier.py`) - Groq LLM maps detections to EU AI Act risk tiers
4. **Analyze** (`gap_analyzer.py`) - Maps risk tiers to specific EU AI Act obligations
5. **Report** (`report_generator.py`) - Generates scored HTML reports with evidence
6. **Notify** (`notifier.py`) - Streams progress via WebSocket, sends completion email

---

## Configuration

### Backend Environment Variables (`backend/.env`)

```env
# Core
SECRET_KEY=<your-secret-key>
APP_ENV=local
DEBUG=true

# Clerk Authentication
CLERK_SECRET_KEY=<clerk-secret>
CLERK_JWKS_URL=<jwks-url>
CLERK_ISSUER=<issuer>
CLERK_JWT_AUDIENCE=<audience>

# Groq LLM
GROQ_API_KEY=<groq-api-key>

# Database
DATABASE_URL=postgresql+asyncpg://postgres:postgres@db:5432/reguscan
DATABASE_URL_SYNC=postgresql://postgres:postgres@db:5432/reguscan

# Redis
REDIS_URL=redis://redis:6379/0
CELERY_BROKER_URL=redis://redis:6379/1
CELERY_RESULT_BACKEND=redis://redis:6379/2

# Optional Integrations
RESEND_API_KEY=              # Transactional email
R2_ACCOUNT_ID=               # Cloudflare R2 storage
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
PINECONE_API_KEY=            # Vector search
SENTRY_DSN=                  # Error tracking
RAZORPAY_CHECKOUT_ENABLED=false
```

### Frontend Environment Variables (`frontend/.env.local`)

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=<clerk-publishable>
CLERK_SECRET_KEY=<clerk-secret>
```

---

## Development

### Project Structure

```
reguscan/
├── backend/                    # FastAPI application
│   ├── app/
│   │   ├── api/v1/endpoints/  # Route handlers
│   │   ├── core/              # Settings, auth, Redis, plans, URL safety
│   │   ├── db/                # SQLAlchemy sessions
│   │   ├── models/            # ORM models
│   │   ├── schemas/           # Pydantic schemas
│   │   ├── services/          # Business logic
│   │   ├── tasks/             # Celery pipeline
│   │   └── utils/             # Async helpers
│   ├── alembic/               # Database migrations
│   ├── tests/                 # pytest suite
│   └── pyproject.toml
├── frontend/                   # Next.js 16 application
│   ├── app/                   # App router pages & layouts
│   │   ├── (auth)/            # Sign-in / sign-up
│   │   ├── (dashboard)/       # Dashboard, scans, settings, billing
│   │   ├── demo-ai-target/    # Deterministic AI demo page
│   │   └── pricing/           # Pricing page
│   ├── components/            # UI components
│   ├── lib/                   # Typed API client & utilities
│   ├── types/                 # TypeScript definitions
│   └── middleware.ts          # Clerk route protection
├── assets/                     # SVG animations and diagrams
├── docs/                       # Documentation
├── infra/docker/              # Docker infrastructure configs
├── docker-compose.yml         # Local development stack
└── render.yaml                # Render Blueprint for production
```

### Common Commands

```bash
# Backend tests
docker compose exec -T api pytest tests -q

# Frontend type-check
docker compose exec -T frontend npm run type-check

# Follow logs
docker compose logs -f api
docker compose logs -f worker

# Database migrations
docker compose exec api alembic revision --autogenerate -m "description"
docker compose exec api alembic upgrade head

# Shell access
docker compose exec api bash
docker compose exec worker bash
docker compose exec frontend sh
```

### Code Style

- **Backend**: Black, isort, mypy, ruff
- **Frontend**: ESLint, Prettier, TypeScript strict mode

---

## Deployment

### Backend → Render (Blueprint)

1. Push to GitHub
2. Create Render Blueprint from repository
3. Configure environment variables in Render dashboard
4. Deploy
5. Run migrations: `alembic upgrade head` (via Render shell)

### Frontend → Vercel

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=<key>
CLERK_SECRET_KEY=<key>
NEXT_PUBLIC_API_URL=https://<api-domain>
NEXT_PUBLIC_WS_URL=wss://<api-domain>
```

### CI/CD → GitHub Actions

Configure secrets:
- `RENDER_API_KEY`
- `RENDER_SERVICE_ID`
- `VERCEL_TOKEN`
- `VERCEL_ORG_ID`
- `VERCEL_PROJECT_ID`

---

## API Reference

### Authentication

All API endpoints require Clerk JWT authentication via `Authorization: Bearer <token>` header.

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Health check |
| POST | `/api/v1/scans` | Create new scan |
| GET | `/api/v1/scans` | List user scans |
| GET | `/api/v1/scans/{id}` | Get scan details |
| GET | `/api/v1/scans/{id}/report` | Get scan report |
| WS | `/api/v1/scans/{id}/ws` | Real-time scan progress |
| GET | `/api/v1/websites` | List monitored websites |
| POST | `/api/v1/websites` | Add website to monitor |
| GET | `/api/v1/billing/plans` | Get available plans |
| POST | `/api/v1/billing/checkout` | Create Razorpay checkout |

### WebSocket Events

| Event | Payload | Description |
|-------|---------|-------------|
| `scan.started` | `{scan_id}` | Scan initiated |
| `scan.progress` | `{stage, progress, message}` | Pipeline stage update |
| `scan.completed` | `{scan_id, report_id}` | Scan finished |
| `scan.failed` | `{scan_id, error}` | Scan failed |

---

## Testing

### Demo Target

Test the scanner against a deterministic AI target:

1. Deploy frontend to Vercel
2. Scan: `https://<your-domain>/demo-ai-target`
3. Verify pipeline: crawl → detect → classify → analyze → report

Local test page: `frontend/app/demo-ai-target/page.tsx`

### Running Tests

```bash
# Backend unit/integration tests
docker compose exec -T api pytest tests -q -v

# Frontend type checking
docker compose exec -T frontend npm run type-check

# Lint checks
docker compose exec -T api ruff check .
docker compose exec -T frontend npm run lint
```

---

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| Database connection refused | Ensure `docker compose ps` shows `db` healthy; check `DATABASE_URL` |
| Redis connection failed | Verify `REDIS_URL`, `CELERY_BROKER_URL` point to Redis container |
| Clerk auth fails | Check `CLERK_JWKS_URL`, `CLERK_ISSUER`, `CLERK_JWT_AUDIENCE` match Clerk dashboard |
| Groq API errors | Verify `GROQ_API_KEY` has credits; check rate limits |
| Playwright crawl fails | Ensure target URL is public (SSRF protection blocks localhost/private IPs) |
| Celery tasks stuck | Check `docker compose logs worker`; verify Redis connectivity |

### SSRF Protection

ReguScan blocks scans of:
- `localhost`, `127.0.0.1`, `::1`
- Private IP ranges (10.x, 172.16-31.x, 192.168.x)
- Cloud metadata endpoints (169.254.169.254)
- DNS rebinding targets

**Do not disable** these protections for production use.

### Logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f api
docker compose logs -f worker
docker compose logs -f frontend
docker compose logs -f db
```

---

## Security

### Implemented Safeguards

- ✅ Clerk JWT verification (issuer, JWKS, audience, authorized party, expiry)
- ✅ Fail-closed production auth when verification settings missing
- ✅ Tenant-isolated scan WebSocket access
- ✅ SSRF protection (blocks localhost, private IPs, metadata endpoints)
- ✅ Jinja2 auto-escaping for HTML report generation
- ✅ Backend-enforced scan quota checks before Celery dispatch
- ✅ Role-based mutation policy (owner, admin, compliance-manager)
- ✅ Razorpay & Clerk webhook signature verification
- ✅ `.env.example` files use placeholders only

### Pre-Production Checklist

- [ ] Rotate any secrets from local `.env` files
- [ ] Review hosting dashboard environment variables
- [ ] Run authenticated browser smoke test
- [ ] Run public scan against deployed demo target
- [ ] Confirm email/report behavior enabled/disabled as intended

---

## License

MIT License - see [LICENSE](../LICENSE) for details.