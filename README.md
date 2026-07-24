# ReguScan

**Open-source EU AI Act compliance scanner** — crawl any website, detect embedded AI systems, classify risk under EU Regulation 2024/1689, map compliance gaps, and generate actionable remediation guidance.

> ⚠️ **Not legal advice.** ReguScan provides technical compliance guidance to accelerate internal review. It does not certify EU AI Act compliance.

---

## What It Does

| Stage | Description |
|-------|-------------|
| **Crawl** | Playwright headless browser collects DOM, scripts, network requests, and screenshots as structured evidence |
| **Detect** | 50+ signature patterns identify AI systems (chatbots, HR AI, recommendation engines, generated content, etc.) |
| **Classify** | Groq LLM maps each system to EU AI Act risk tiers (Prohibited / High-risk / Limited / Minimal) with structured reasoning |
| **Analyze** | Maps risk tiers to specific EU AI Act obligations (Art. 5, 9, 10, 12, 13, 14, 50, 51+) with severity ratings |
| **Report** | Generates scored HTML reports with gap summaries, fine exposure estimates, and evidence attachments — streamed live via WebSocket |

---

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| **Frontend** | Next.js 16, React 18, TypeScript, Tailwind CSS, Clerk Auth, TanStack Query, Zustand, Radix UI |
| **Backend** | FastAPI, Pydantic v2, SQLAlchemy 2.0, Alembic, Celery, Redis, PostgreSQL |
| **Crawling & AI** | Playwright, Groq LLM |
| **Observability** | Sentry, SlowAPI (rate limiting) |

---

## Quick Start

### Prerequisites
- Docker Desktop
- Python 3.12+
- Node.js 20+
- Clerk, Groq, PostgreSQL, and Redis credentials

### Setup

```bash
# Clone and enter
git clone https://github.com/Angel-ai1612/ReguScan.git
cd reguscan

# Configure environment
cp backend/.env.example backend/.env
cp frontend/.env.local.example frontend/.env.local
# Edit both files with your credentials

# Start all services
docker compose up -d --build

# Run migrations
docker compose exec api alembic upgrade head
```

### Service URLs (Local)

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| API Health | http://localhost:8000/health |
| API Docs | http://localhost:8000/docs |
| Celery Monitor | http://localhost:5555 |

---

## Environment Variables

### Backend (`backend/.env`)
```env
SECRET_KEY=<your-secret>
CLERK_SECRET_KEY=<clerk-secret>
CLERK_JWKS_URL=<jwks-url>
CLERK_ISSUER=<issuer>
CLERK_JWT_AUDIENCE=<audience>
GROQ_API_KEY=<groq-key>
DATABASE_URL=postgresql+asyncpg://postgres:postgres@db:5432/reguscan
DATABASE_URL_SYNC=postgresql://postgres:postgres@db:5432/reguscan
REDIS_URL=redis://redis:6379/0
CELERY_BROKER_URL=redis://redis:6379/1
CELERY_RESULT_BACKEND=redis://redis:6379/2
APP_ENV=local
DEBUG=true
```

### Frontend (`frontend/.env.local`)
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=<clerk-publishable>
CLERK_SECRET_KEY=<clerk-secret>
```

### Optional Integrations
```env
RESEND_API_KEY=              # Transactional email
R2_ACCOUNT_ID=               # Cloudflare R2 storage
PINECONE_API_KEY=            # Vector search
SENTRY_DSN=                  # Error tracking
RAZORPAY_CHECKOUT_ENABLED=false  # Payment gating
```

---

## EU AI Act Risk Tiers

| Tier | Regulation | Examples | Key Obligations |
|------|------------|----------|-----------------|
| **Prohibited** | Art. 5 | Social scoring, banned biometrics, emotion recognition (workplace/education), manipulative systems | Ban — fines up to €35M / 7% global turnover |
| **High-risk** | Annex III | HR/recruitment AI, credit scoring, biometrics, fraud detection, critical infrastructure | Governance, risk management, data governance, logging, transparency, human oversight |
| **Limited-risk** | Art. 50 | Chatbots, AI-generated content, recommendation systems | Transparency & labeling — users must know they're interacting with AI |
| **Minimal-risk** | Art. 4 / general | Internal tools, basic automation, non-user-facing AI | AI literacy, documentation, periodic review |

> **Art. 6(3) Exceptions:** Systems performing narrow procedural tasks, improving human activity, or detecting patterns without replacing human judgment may be excluded from high-risk classification. ReguScan evaluates this during classification.

---

## Scan Reports Include

- **Detected AI systems** — evidence-backed with screenshots, DOM traces, network logs
- **Risk classification** — per-system tier with LLM reasoning and confidence scores
- **Compliance gap map** — specific EU AI Act obligations per system with severity ratings
- **Remediation guidance** — actionable steps including code snippets where applicable
- **Compliance score** — 0–100 with crawl-quality awareness (incomplete crawls flagged as *needs-review*)
- **Fine exposure estimate** — potential penalty range based on identified violations
- **Evidence gallery** — screenshots, network logs, script captures for auditability

---

## Project Structure

```
reguscan/
├── backend/                 # FastAPI application
│   ├── app/
│   │   ├── api/v1/endpoints/   # Route handlers
│   │   ├── core/               # Settings, auth, Redis, plans, URL safety
│   │   ├── db/                 # SQLAlchemy sessions
│   │   ├── models/             # ORM models
│   │   ├── schemas/            # Pydantic schemas
│   │   ├── services/           # Business logic
│   │   ├── tasks/              # Celery pipeline (crawl → detect → classify → gap → report)
│   │   └── utils/              # Async helpers
│   ├── alembic/                # Database migrations
│   ├── tests/                  # pytest suite
│   └── pyproject.toml
├── frontend/                 # Next.js 16 application
│   ├── app/                  # App router pages & layouts
│   │   ├── (auth)/           # Sign-in / sign-up
│   │   ├── (dashboard)/      # Dashboard, scans, settings, billing
│   │   ├── demo-ai-target/   # Deterministic AI demo page
│   │   └── pricing/          # Pricing page
│   ├── components/           # UI components
│   ├── lib/                  # Typed API client & utilities
│   ├── types/                # TypeScript definitions
│   └── middleware.ts         # Clerk route protection
├── assets/                   # Static assets
├── docs/                     # Documentation
├── infra/docker/             # Docker configs
├── docker-compose.yml        # Local development stack
└── render.yaml               # Render Blueprint for production
```

---

## Security

**Implemented:**
- ✅ Clerk JWT verification with issuer, JWKS, audience, authorized party, expiry
- ✅ Fail-closed production auth when verification settings missing
- ✅ Tenant-isolated scan WebSocket access
- ✅ SSRF protection — blocks localhost, private IPs, metadata endpoints, DNS rebinding
- ✅ HTML report rendering with Jinja2 auto-escaping
- ✅ Backend-enforced scan quotas before Celery dispatch
- ✅ Role-based mutation policy (owner, admin, compliance-manager)
- ✅ Razorpay & Clerk webhook signature verification
- ✅ `.env.example` files use placeholders only

**Before Production:**
- 🔄 Rotate any secrets from local `.env` files
- 🔄 Review hosting dashboard environment variables
- 🔄 Run authenticated browser smoke test
- 🔄 Scan deployed demo target
- 🔄 Confirm email/report behavior enabled/disabled correctly

---

## Deployment

### Backend → Render (Blueprint)
1. Push to GitHub
2. Create Render Blueprint from repository
3. Configure environment variables in Render dashboard
4. Deploy
5. Run `alembic upgrade head` after first deploy

### Frontend → Vercel
```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=<key>
CLERK_SECRET_KEY=<key>
NEXT_PUBLIC_API_URL=https://<api-domain>
NEXT_PUBLIC_WS_URL=wss://<api-domain>
```

### CI/CD → GitHub Actions
Configure secrets: `RENDER_API_KEY`, `RENDER_SERVICE_ID`, `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`

---

## Demo Target

ReguScan includes a deterministic AI-signal demo page for pipeline validation:

- `frontend/app/demo-ai-target/page.tsx` — Next.js route
- `docs/demo-ai-target.html` — Standalone HTML version

After deploying the frontend, scan `https://<your-domain>/demo-ai-target` to validate the full pipeline.

> ⚠️ Never weaken SSRF protections. Do not scan localhost, private IPs, Docker-internal hosts, or cloud metadata addresses.

---

## Plans

| Plan | Websites | Scans/Month | Gap Visibility | Status |
|------|----------|-------------|----------------|--------|
| **Free** | 1 | 1 total | Top 3 gaps | Available |
| **Starter** | 3 | 10/month | Full | Razorpay-gated |
| **Pro** | 10 | 100/month | Full | Razorpay-gated |
| **Enterprise** | Unlimited | Unlimited | Full | Contact sales |

*PDF reports and public API access on the roadmap.*

---

## Development Commands

```bash
# Backend tests
docker compose exec -T api pytest tests -q

# Frontend type-check
docker compose exec -T frontend npm run type-check

# Follow logs
docker compose logs -f api
docker compose logs -f worker
```

---

## License

MIT — see [LICENSE](LICENSE) for details.