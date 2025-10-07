# Implementation Plan: Project and Development Infrastructure Setup

**Created:** 2025-10-07  
**Owner:** Project Team  
**Status:** Draft  
**Target Release:** Sprint 1 (Foundation)

## Constitution Alignment Check

Before proceeding, verify this plan aligns with project principles:

- [x] **P1 (Speed to Market):** Can this be delivered incrementally? Is MVP scope defined?
  - ✅ Infrastructure can be set up incrementally: local dev → CI/CD → deployment
  - ✅ MVP scope: Working local environment + basic CI pipeline (Week 1-2)
  
- [x] **P2 (Data Accuracy):** Are data sources identified and validation strategies defined?
  - ✅ No data accuracy concerns for infrastructure setup
  - ✅ Testing framework validates infrastructure correctness
  
- [x] **P3 (Real-Time Responsiveness):** Performance requirements specified and feasible?
  - ✅ Build times <2min, test runs <10s (unit) / <60s (integration)
  - ✅ Hot-reload within 1s for development
  - ✅ Tech stack supports real-time WebSocket/SignalR for future features
  
- [x] **P4 (User-Centric Design):** Clear user decision problem being solved?
  - ✅ Solves developer pain: "How do I contribute without setup friction?"
  - ✅ 10-minute setup target directly addresses user need
  
- [x] **P5 (Extensibility):** Architecture supports future expansion without rewrites?
  - ✅ .NET Aspire provides service discovery and orchestration for microservices
  - ✅ PostgreSQL scales horizontally with read replicas
  - ✅ React component architecture supports incremental feature addition

*All principles satisfied. No exceptions required.*

## Problem Statement

**User Pain Point:**  
Developers waste hours or days setting up inconsistent development environments, figuring out project structure, and debugging configuration issues before writing their first line of business logic code.

**Current State:**  
The project repository contains governance documentation but no executable code, no development environment setup, no CI/CD pipeline, and no deployment infrastructure. Developers cannot contribute code yet.

**Desired Outcome:**  
Developers can clone the repository, run a single setup command, and have a working local development environment with hot-reload capabilities in under 10 minutes. The application can be deployed to staging and production with automated CI/CD pipelines.

## Success Metrics

**Primary KPI:**  
90% of new developers successfully run the application locally and make their first code contribution within 30 minutes of cloning the repository.

**Secondary Metrics:**
- Setup completion time: <10 minutes (measured from clone to running app)
- Build time: <2 minutes for full application build
- Test execution time: <10 seconds for unit tests, <60 seconds for integration tests
- Deployment success rate: >95% for automated deployments to staging
- Zero "works on my machine" bugs reported in first month

**Infrastructure Validation:**  
- All developers can complete setup checklist successfully
- CI/CD pipeline runs successfully on every commit
- Deployment to staging succeeds on first attempt
- Application health checks pass post-deployment

## Scope

### In Scope - MVP (Sprint 1-2)
- Local development environment with .NET Aspire orchestration
- PostgreSQL database with migrations and seed data
- ASP.NET Core 10 backend API with sample endpoints
- React frontend with shadcn/ui components
- Hot-reload development server (frontend and backend)
- Unit and integration testing framework
- ESLint/Prettier for code quality
- GitHub Actions CI pipeline (build, test, lint)
- Docker containerization
- Basic deployment to staging (manual or automated)
- Developer documentation (README, CONTRIBUTING, ARCHITECTURE)

### In Scope - Post-MVP (Sprint 3+)
- Production deployment automation with zero-downtime
- Monitoring and logging infrastructure (Application Insights, Serilog)
- Performance testing and optimization
- Security scanning and dependency auditing
- Database backup and disaster recovery procedures
- Multi-environment configuration (dev/staging/prod)
- Feature flags infrastructure
- API documentation generation (Swagger/OpenAPI)

### Explicitly Out of Scope
- Multi-region deployment (single region initially)
- Kubernetes orchestration (overkill for initial scale)
- Advanced caching layers (Redis) - will add when performance requires
- Mobile native apps (web-first approach per constitution)
- Enterprise SSO integration (no authentication requirements initially)

## Technology Stack Evaluation

### Proposed Stack

You've proposed:
- **Infrastructure:** .NET Aspire
- **Database:** PostgreSQL
- **Backend:** ASP.NET Core 10
- **Frontend:** React
- **UI Library:** shadcn/ui

### Constitutional Evaluation

Let me evaluate each choice against our principles:

#### .NET Aspire (Infrastructure/Orchestration)

**✅ RECOMMENDED - Strong alignment with constitutional principles**

**Advantages:**
- **P1 (Speed):** Rapid local development setup with service discovery out-of-the-box
- **P3 (Performance):** Built-in telemetry and observability for real-time monitoring
- **P5 (Extensibility):** Designed for cloud-native microservices; scales from local to production
- **Developer Experience:** Single command to start all services (API, DB, frontend, etc.)
- **Observability:** Built-in dashboard for service health, logs, and metrics

**Considerations:**
- Relatively new (released 2024); community/ecosystem still maturing
- Requires .NET 8+ SDK
- Best suited for .NET-centric stacks (which you're already committing to)

**Alternatives Considered:**
- **Docker Compose:** More universal, but requires more manual configuration
- **Tilt:** Good for Kubernetes, but unnecessary complexity for this scale

**Verdict:** ✅ Aspire is excellent for this project. Aligns perfectly with P1 and P5.

#### PostgreSQL (Database)

**✅ RECOMMENDED - Industry-standard choice**

**Advantages:**
- **P5 (Extensibility):** Scales from single instance to read replicas to sharding
- **P2 (Data Accuracy):** ACID compliance ensures data integrity
- **Cost:** Free and open-source; fits minimal budget constraint
- **Features:** JSON support for flexible schema, full-text search, GIS extensions
- **Ecosystem:** Excellent .NET support via Npgsql and Entity Framework Core

**Considerations:**
- Slightly more setup than SQLite for local development
- Free hosting options available (Supabase, Neon.tech, Railway)

**Alternatives Considered:**
- **SQLite:** Simpler for local dev, but doesn't match production PostgreSQL behavior
- **MySQL/MariaDB:** Comparable, but PostgreSQL has better JSON and extension support
- **MongoDB:** NoSQL flexibility, but relational model better for this structured data

**Verdict:** ✅ PostgreSQL is the right choice. Industry-proven, scales well, free.

#### ASP.NET Core 10 (Backend)

**✅ CONFIRMED - .NET 10 RC Available**

**Status:** .NET 10 is available as Release Candidate, ASP.NET Core 10 included.

**Advantages:**
- **P3 (Performance):** Excellent performance benchmarks (top-tier for web frameworks)
- **P1 (Speed):** Hot-reload, minimal boilerplate with minimal APIs
- **P5 (Extensibility):** Dependency injection, middleware pipeline, easy to extend
- **Real-Time:** SignalR built-in for WebSocket support (critical for real-time price updates)
- **Free:** Open-source, cross-platform

**Alternatives Considered:**
- **Node.js (Express/Fastify):** JavaScript ecosystem, but .NET has better performance and type safety
- **Python (FastAPI):** Great for data/ML, but .NET better for enterprise web apps
- **Go:** Excellent performance, but smaller ecosystem and less rapid development

**Verdict:** ✅ ASP.NET Core 10 RC is excellent for early adoption. User has it installed and ready to use.

#### React (Frontend)

**✅ RECOMMENDED - Industry-leading choice**

**Advantages:**
- **P4 (User-Centric):** Component-based architecture enables reusable, testable UI
- **P3 (Performance):** Virtual DOM, code splitting, lazy loading built-in
- **P5 (Extensibility):** Massive ecosystem; easy to add charting, data viz libraries
- **P1 (Speed):** Vite for instant hot-reload (meets <1s update requirement)
- **Ecosystem:** Largest community, best tooling, most libraries

**Alternatives Considered:**
- **Vue 3:** Simpler learning curve, but smaller ecosystem
- **Svelte:** Excellent performance, but smaller community and job market
- **Next.js:** React framework with SSR, but adds complexity (YAGNI for now)

**Verdict:** ✅ React is the right choice. Meets all requirements, best ecosystem.

#### shadcn/ui (UI Library)

**✅ RECOMMENDED - Modern, customizable approach**

**Advantages:**
- **P1 (Speed):** Pre-built accessible components accelerate development
- **P4 (User-Centric):** Built on Radix UI primitives (WAI-ARIA compliant accessibility)
- **Customization:** Copy/paste approach means full control (not a dependency)
- **P5 (Extensibility):** Not locked into a component library; can modify freely
- **Developer Experience:** Tailwind CSS integration for rapid styling

**Alternatives Considered:**
- **Material UI (MUI):** More opinionated, larger bundle size, harder to customize
- **Ant Design:** Great for dashboards, but heavier and more opinionated
- **Chakra UI:** Good middle ground, but shadcn/ui is more modern

**Verdict:** ✅ shadcn/ui is excellent. Aligns with P1, P4, and P5.

### Additional Stack Recommendations

Based on constitutional requirements, I recommend adding:

#### Vite (Frontend Build Tool)

**Reason:** React needs a build tool. Vite is the modern standard.

**Advantages:**
- **P3 (Performance):** Instant hot-reload (<1s requirement)
- **P1 (Speed):** Fast builds (typically <2min for full build)
- Lightning-fast dev server startup
- Modern ES modules approach

**Alternative:** Create React App (CRA) is outdated and being deprecated.

**Verdict:** ✅ Add Vite as the React build tool.

#### Entity Framework Core (ORM)

**Reason:** Need an ORM for .NET + PostgreSQL.

**Advantages:**
- **P1 (Speed):** LINQ queries are fast to write and type-safe
- **P2 (Data Accuracy):** Strong typing prevents SQL injection and type errors
- **P5 (Extensibility):** Migrations enable schema evolution
- Official Microsoft support, excellent with ASP.NET Core

**Alternative:** Dapper (micro-ORM) is faster but requires more manual SQL.

**Verdict:** ✅ Use Entity Framework Core for database access.

#### GitHub Actions (CI/CD)

**Reason:** Already using GitHub; free tier is generous.

**Advantages:**
- **Cost:** Free for public repos, 2000 minutes/month for private
- **P1 (Speed):** Tight GitHub integration; no external service setup
- **P5 (Extensibility):** Marketplace with thousands of actions
- Native support for .NET, Node.js, Docker

**Alternative:** Azure DevOps, GitLab CI, CircleCI (all require external accounts)

**Verdict:** ✅ Use GitHub Actions (aligns with minimal budget).

### Final Recommended Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Infrastructure** | .NET Aspire | Service orchestration, observability, P1+P5 alignment |
| **Backend Runtime** | ASP.NET Core 10 (RC) | Latest performance, real-time support, P3 alignment |
| **Backend ORM** | Entity Framework Core 10 | Type safety, migrations, P2+P5 alignment |
| **Database** | PostgreSQL 16 | Scalability, JSON support, free, P5 alignment |
| **Frontend Framework** | React 18 | Component model, ecosystem, P4 alignment |
| **Frontend Build Tool** | Vite 5 | Fast hot-reload, build performance, P3 alignment |
| **UI Library** | shadcn/ui + Tailwind CSS | Accessibility, customization, P1+P4 alignment |
| **CI/CD** | GitHub Actions | Free, integrated, P1 alignment |
| **Containerization** | Docker + Docker Compose | Consistent environments, deployment |
| **API Documentation** | Swagger/OpenAPI (built into ASP.NET) | Auto-generated docs |
| **Testing (Backend)** | xUnit + Testcontainers | Industry standard + real DB testing |
| **Testing (Frontend)** | Vitest + React Testing Library | Fast unit tests, user-centric testing |
| **Code Quality** | ESLint + Prettier (frontend), dotnet-format (backend) | Consistent code style |

## Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Developer Machine                       │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │              .NET Aspire AppHost                        │ │
│  │  (Orchestrates all services with service discovery)     │ │
│  └────────────────────────────────────────────────────────┘ │
│                           │                                  │
│       ┌───────────────────┼────────────────────┐            │
│       │                   │                    │             │
│  ┌────▼─────┐      ┌─────▼──────┐      ┌─────▼──────┐      │
│  │  React   │      │  ASP.NET   │      │ PostgreSQL │      │
│  │  Vite    │◄────►│   Core     │◄────►│  Database  │      │
│  │  :5173   │      │   API      │      │   :5432    │      │
│  │          │      │   :5000    │      │            │      │
│  └──────────┘      └────────────┘      └────────────┘      │
│                                                              │
└─────────────────────────────────────────────────────────────┘

Production Deployment (Future):
┌─────────────────────────────────────────────────────────────┐
│                      Cloud Platform                          │
│                (Azure/Railway/fly.io)                        │
│                                                              │
│  ┌──────────┐      ┌────────────┐      ┌──────────────┐    │
│  │  Static  │      │   API      │      │  PostgreSQL  │    │
│  │  Assets  │◄────►│ Container  │◄────►│   Managed    │    │
│  │  (CDN)   │      │  (Docker)  │      │   Service    │    │
│  └──────────┘      └────────────┘      └──────────────┘    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Project Structure

```
GalacticTycoonsManager/
├── src/
│   ├── AppHost/                         # .NET Aspire orchestration
│   │   ├── Program.cs                   # Service configuration
│   │   └── appsettings.json
│   │
│   ├── Api/                             # ASP.NET Core backend
│   │   ├── Controllers/                 # API endpoints
│   │   ├── Models/                      # Data models
│   │   ├── Services/                    # Business logic
│   │   ├── Data/                        # Database context & migrations
│   │   ├── Program.cs                   # Application entry
│   │   └── appsettings.json
│   │
│   ├── Web/                             # React frontend
│   │   ├── public/                      # Static assets
│   │   ├── src/
│   │   │   ├── components/              # React components
│   │   │   ├── lib/                     # Utilities
│   │   │   ├── hooks/                   # Custom React hooks
│   │   │   ├── services/                # API client
│   │   │   ├── App.tsx
│   │   │   └── main.tsx
│   │   ├── package.json
│   │   ├── vite.config.ts
│   │   ├── tailwind.config.js
│   │   └── tsconfig.json
│   │
│   └── Shared/                          # Shared contracts (future)
│       └── Contracts/                   # DTOs shared between API and Web
│
├── tests/
│   ├── Api.Tests/                       # Backend unit tests
│   ├── Api.IntegrationTests/            # Backend integration tests
│   └── Web.Tests/                       # Frontend tests
│
├── .github/
│   └── workflows/
│       ├── ci.yml                       # CI pipeline
│       └── deploy.yml                   # Deployment pipeline
│
├── docker/
│   ├── Dockerfile.api                   # API container
│   ├── Dockerfile.web                   # Frontend container
│   └── docker-compose.yml               # Local multi-container setup
│
├── docs/
│   ├── ARCHITECTURE.md                  # Architecture decisions
│   ├── API.md                           # API documentation
│   └── DEVELOPMENT.md                   # Development workflow
│
├── .specify/                            # Governance (already exists)
├── README.md                            # Setup instructions
├── CONTRIBUTING.md                      # Contribution guide
└── .gitignore
```

### Data Flow

**Development (Aspire-orchestrated):**
1. Developer runs `dotnet run --project src/AppHost`
2. Aspire starts all services: PostgreSQL → API → React (Vite)
3. Service discovery connects API to PostgreSQL automatically
4. React proxies API requests to ASP.NET Core (configured in vite.config)
5. Hot-reload enabled: code changes reflect in <1s

**Production:**
1. GitHub Actions builds Docker containers
2. Containers deployed to cloud platform
3. Frontend served as static files (CDN)
4. API runs in container, connects to managed PostgreSQL
5. Health checks ensure successful deployment

### Performance Strategy

**Target Metrics (from spec):**
- Build time: <2 minutes
- Unit tests: <10 seconds
- Integration tests: <60 seconds
- Hot-reload: <1 second
- API response: <100ms (p95)

**Implementation:**
- **Caching:** Docker layer caching in CI, EF Core query caching
- **Parallelization:** GitHub Actions matrix builds, parallel test execution
- **Optimization:** Vite tree-shaking, ASP.NET response compression
- **Monitoring:** .NET Aspire dashboard shows real-time performance metrics

### Extensibility Considerations

**How this design supports future features:**

1. **Microservices Ready:** Aspire makes it trivial to add new services (e.g., separate data ingestion service)
2. **API Versioning:** ASP.NET Core supports `/api/v1/`, `/api/v2/` routing
3. **Component Library:** shadcn/ui components can be shared across multiple React apps
4. **Database Migrations:** EF Core migrations enable schema evolution without data loss
5. **Real-Time:** SignalR hubs can be added for WebSocket support (critical for price updates)
6. **Horizontal Scaling:** PostgreSQL read replicas, API load balancing supported

## User Stories

### 1. First-Time Setup

**As a** new developer,  
**I want to** set up the development environment quickly,  
**so that** I can start contributing code within 30 minutes of cloning the repository.

**Acceptance Criteria:**
- [ ] Setup completes in <10 minutes on Windows/Mac/Linux
- [ ] Single command starts all services (.NET Aspire handles orchestration)
- [ ] Application is accessible at http://localhost:5173 (frontend) and http://localhost:5000/api (backend)
- [ ] Documentation clearly explains prerequisites (.NET 8 SDK, Node.js 20+, Docker)
- [ ] Health check endpoint confirms all services are running

### 2. Daily Development Workflow

**As a** developer,  
**I want to** see my code changes immediately without manual restarts,  
**so that** I can iterate quickly and stay in flow state.

**Acceptance Criteria:**
- [ ] Frontend changes reflect in browser within 1 second (Vite hot-reload)
- [ ] Backend changes trigger automatic rebuild and restart (<5 seconds)
- [ ] Database schema changes applied via migrations (no manual SQL)
- [ ] Test runner watches for changes and re-runs relevant tests
- [ ] ESLint errors shown in IDE and terminal immediately

### 3. Running Tests

**As a** developer,  
**I want to** run tests quickly and confidently,  
**so that** I know my changes don't break existing functionality.

**Acceptance Criteria:**
- [ ] Unit tests run in <10 seconds (`dotnet test`, `npm test`)
- [ ] Integration tests run in <60 seconds (Testcontainers spins up real PostgreSQL)
- [ ] Test coverage reports generated automatically
- [ ] Failed tests show clear error messages and stack traces
- [ ] Tests can run in parallel without conflicts

### 4. Deploying Changes

**As a** developer,  
**I want to** deploy my changes to staging automatically after merging,  
**so that** I can validate changes in a production-like environment quickly.

**Acceptance Criteria:**
- [ ] Merging to `main` branch triggers CI/CD pipeline automatically
- [ ] CI runs all tests, builds Docker containers, and deploys to staging
- [ ] Deployment completes within 10 minutes of merge
- [ ] Failed deployments roll back automatically
- [ ] Deployment status visible in GitHub PR and Slack/Discord notification

## Dependencies

**Internal:**
- Constitution framework (already complete)
- Specification for infrastructure setup (already complete)

**External:**
- **.NET 8 SDK:** Required for ASP.NET Core and Aspire
- **Node.js 20 LTS:** Required for React/Vite development
- **Docker Desktop:** Required for containerization and PostgreSQL local development
- **Git:** Version control
- **GitHub:** Repository hosting and CI/CD (GitHub Actions)

**Third-Party Services (Free Tiers):**
- **PostgreSQL Hosting:** Railway, Supabase, or Neon.tech free tier
- **Application Hosting:** Azure App Service free tier, fly.io, or Railway
- **Monitoring:** Application Insights free tier or Sentry

**Risks:**
- **Aspire Maturity:** Being new (2024), may have undiscovered edge cases
  - *Mitigation:* Have Docker Compose fallback configuration
- **.NET 8 SDK Size:** ~500MB download may slow first-time setup
  - *Mitigation:* Clear documentation, consider devcontainer option
- **Budget Overrun:** Free tiers may be insufficient for production traffic
  - *Mitigation:* Monitor usage closely, plan for $50-100/month if needed

## Milestones & Timeline

| Milestone | Target Date | Deliverables | Owner |
|-----------|-------------|--------------|-------|
| **Phase 0: Research & Decisions** | Day 1-2 | Technology stack finalized, architecture documented | Team |
| **Phase 1: Local Dev Setup** | Day 3-5 | Aspire AppHost, API skeleton, React app, PostgreSQL migrations | Team |
| **Phase 2: CI/CD Pipeline** | Day 6-7 | GitHub Actions workflows, automated testing | DevOps |
| **Phase 3: Documentation** | Day 8-9 | README, CONTRIBUTING, ARCHITECTURE docs | Team |
| **Phase 4: Staging Deployment** | Day 10 | Deploy to staging, health checks passing | DevOps |
| **Phase 5: Validation** | Day 11-12 | Team members validate setup, fix issues | All |
| **Sprint 1 Complete** | Day 14 | Infrastructure fully operational, ready for feature development | Team |

**Total Timeline:** 2 weeks (10 business days)

## Resource Requirements

**Development:** 
- **Team:** 2-3 developers
- **Time:** 40-60 hours total
  - Week 1: Setup infrastructure, local development, CI/CD
  - Week 2: Documentation, deployment, testing, refinement

**Design:** 
- Minimal (architectural diagrams and documentation)

**Testing:** 
- Setup validation by all team members (2-3 hours per person)
- Automated test framework setup (included in development time)

**Documentation:** 
- README, CONTRIBUTING, ARCHITECTURE guides (8-10 hours)

## Testing Strategy

### Infrastructure Testing

- [ ] **Setup Validation:** All team members complete setup checklist successfully
- [ ] **Cross-Platform:** Test setup on Windows, macOS, and Linux (via CI)
- [ ] **Build Testing:** CI builds succeed on every commit
- [ ] **Deployment Testing:** Staging deployment succeeds and health checks pass

### Data Accuracy Testing
- [ ] Database migrations apply cleanly (up and down)
- [ ] Seed data loads correctly for development
- [ ] EF Core model matches database schema (no drift)

### Performance Testing
- [ ] Measure build time (target <2min)
- [ ] Measure unit test execution time (target <10s)
- [ ] Measure integration test execution time (target <60s)
- [ ] Measure hot-reload latency (target <1s)

### Developer Experience Testing
- [ ] New developer completes setup in <10 minutes (measure actual time)
- [ ] Common development tasks (run tests, start dev server, build) work with single commands
- [ ] Error messages during setup are clear and actionable

## Rollout Plan

**Deployment Strategy:** Progressive rollout

**Phase 1: Local Development (Week 1)**
- Setup Aspire AppHost locally
- Configure PostgreSQL, API, and React to run via Aspire
- Validate hot-reload and development workflow

**Phase 2: CI/CD (Week 1-2)**
- Configure GitHub Actions workflow
- Run tests automatically on pull requests
- Block merges if tests fail

**Phase 3: Staging Deployment (Week 2)**
- Deploy to staging environment (Railway/Azure)
- Automated deployment on merge to `main`
- Health checks and smoke tests

**Phase 4: Documentation & Validation (Week 2)**
- Complete setup documentation
- Team members validate setup process
- Iterate based on feedback

**Rollback Plan:**
- If Aspire proves problematic: fallback to Docker Compose
- If deployment fails: manual rollback via cloud platform UI
- If critical infrastructure bug: revert Git commit and redeploy

**Monitoring:**
- GitHub Actions provides CI/CD status
- .NET Aspire dashboard shows service health during development
- Cloud platform provides deployment logs and metrics

**User Communication:**
- Notify team when infrastructure is ready via Slack/Discord
- Update project README with setup instructions
- Hold team walkthrough session demonstrating setup process

## Open Questions

1. **Cloud Platform Choice:** Which platform for staging/production deployment?
   - **Options:** Azure (native Aspire support), Railway (simple), fly.io (global), Vercel (frontend only)
   - **Recommendation:** Railway for MVP (simple, free tier, good DX)

2. **Database Hosting:** Managed PostgreSQL or self-hosted?
   - **Recommendation:** Managed (Supabase/Railway free tier) for MVP, self-hosted if scaling

3. **Monitoring Service:** Which monitoring/logging solution?
   - **Recommendation:** Application Insights (free tier) or Sentry (free for open source)

4. **Domain Name:** Do we need a custom domain for staging?
   - **Recommendation:** Not for MVP; use Railway/Platform provided subdomain

5. **Team Size:** How many developers will be working on this initially?
   - **Impact:** Affects CI/CD concurrency limits and database connection pooling configuration

## Next Steps (Phase 0: Research)

Before implementation, create these research artifacts:

### 1. Create `research.md`

Document detailed findings on:
- .NET Aspire setup and configuration
- PostgreSQL connection string management for dev/staging/prod
- Vite proxy configuration for API requests
- shadcn/ui installation and Tailwind setup
- Testcontainers configuration for integration tests
- GitHub Actions workflow for .NET + Node.js projects
- Railway/Azure deployment procedures

### 2. Create `data-model.md`

Define initial database schema:
- User/session tables (if needed)
- Configuration tables
- Audit/logging tables
- Entity relationships and constraints
- Migration strategy

### 3. Create `contracts/` directory

Define API contracts:
- Health check endpoint: `GET /health`
- Example CRUD endpoints for future features
- Error response formats
- OpenAPI/Swagger schema

### 4. Create `quickstart.md`

Step-by-step setup guide:
- Prerequisites checklist
- Installation commands
- Troubleshooting common issues
- Verification steps

## Approval Sign-off

- [ ] **Product Owner approval:** Infrastructure supports rapid feature development
- [ ] **Technical Lead approval:** Architecture is sound, scalable, and maintainable
- [ ] **Constitution compliance verified:** All principles (P1-P5) are satisfied
- [ ] **Resource allocation confirmed:** Team has 2 weeks allocated for infrastructure setup

---

*This plan follows the Galactic Tycoons Manager Constitution v1.0.0*

**Constitutional Principle Alignment:**
- **P1 (Speed to Market):** 2-week timeline, incremental delivery, Aspire for rapid setup
- **P2 (Data Accuracy):** EF Core migrations, Testcontainers for testing real DB
- **P3 (Real-Time Responsiveness):** <1s hot-reload, SignalR support, performance targets
- **P4 (User-Centric Design):** Developer-focused, 10-minute setup, clear documentation
- **P5 (Extensibility):** Aspire for microservices, API versioning, component-based UI
