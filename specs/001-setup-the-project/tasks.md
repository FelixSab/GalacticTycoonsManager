# Implementation Tasks: Project and Development Infrastructure Setup

**Feature:** 001-setup-the-project  
**Created:** 2025-10-07  
**Status:** Ready for Implementation  
**Total Estimated Time:** 80-100 hours (2 weeks)

## Task Organization

Tasks are organized by user story to enable independent implementation and testing. Each user story represents a complete, deliverable increment.

**User Stories:**
1. **US1:** First-Time Setup (Critical/P1)
2. **US2:** Daily Development Workflow (Critical/P1)
3. **US3:** Running Tests (High/P2)
4. **US4:** Deploying Changes (High/P2)

---

## Phase 1: Repository Setup & Project Initialization

**Purpose:** Initialize the repository structure and install foundational tools.

**Duration:** 2-3 hours

---

### T001 [Setup] Initialize Git Repository Structure
**Owner:** DevOps/Lead Developer  
**Estimate:** 30 minutes  
**Priority:** P0 (Blocker)

**Description:** Set up the core repository structure following the architecture defined in plan.md.

**Steps:**
1. Create directory structure:
```bash
mkdir -p src/{AppHost,Api,Web}
mkdir -p tests/{Api.Tests,Api.IntegrationTests,Web.Tests}
mkdir -p docs
mkdir -p docker
mkdir -p .github/workflows
```

2. Move existing `.specify/` and `specs/` directories (already exist)

**Acceptance Criteria:**
- [ ] All directories created as specified
- [ ] Directory structure matches plan.md architecture
- [ ] No files in directories yet (just structure)

**Dependencies:** None

**Deliverables:**
- Complete project directory structure

---

### T002 [Setup] Create Root Configuration Files
**Owner:** DevOps/Lead Developer  
**Estimate:** 30 minutes  
**Priority:** P0 (Blocker)

**Description:** Create root-level configuration files for the monorepo.

**Files to Create:**
1. `.gitignore` (already exists, verify completeness)
2. `.editorconfig` (code style consistency)
3. `global.json` (.NET SDK version pinning)
4. `Directory.Build.props` (shared MSBuild properties)

**Content:**

`.editorconfig`:
```ini
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

[*.{cs,csx}]
indent_size = 4

[*.md]
trim_trailing_whitespace = false
```

`global.json`:
```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature"
  }
}
```

`Directory.Build.props`:
```xml
<Project>
  <PropertyGroup>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <TreatWarningsAsErrors>false</TreatWarningsAsErrors>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
  </PropertyGroup>
</Project>
```

**Acceptance Criteria:**
- [ ] All configuration files created
- [ ] .NET SDK version matches installed version
- [ ] EditorConfig rules apply to all file types

**Dependencies:** T001

**Deliverables:**
- `.editorconfig`
- `global.json`
- `Directory.Build.props`

---

### T003 [Setup] Create Solution File
**Owner:** DevOps/Lead Developer  
**Estimate:** 15 minutes  
**Priority:** P0 (Blocker)

**Description:** Create a .NET solution file to organize all projects.

**Steps:**
```bash
dotnet new sln -n GalacticTycoonsManager
```

**Acceptance Criteria:**
- [ ] Solution file created: `GalacticTycoonsManager.sln`
- [ ] Solution file is in repository root
- [ ] Solution can be opened without errors

**Dependencies:** T001, T002

**Deliverables:**
- `GalacticTycoonsManager.sln`

---

## Phase 2: Foundational Infrastructure (Blocking Prerequisites)

**Purpose:** Set up foundational components that ALL user stories depend on.

**Duration:** 6-8 hours

---

### T004 [Foundation] Install .NET Aspire Workload
**Owner:** DevOps/Lead Developer  
**Estimate:** 15 minutes  
**Priority:** P0 (Blocker)

**Description:** Install .NET Aspire workload for orchestration capabilities.

**Steps:**
```bash
dotnet workload install aspire
```

**Acceptance Criteria:**
- [ ] Aspire workload installed successfully
- [ ] `dotnet workload list` shows Aspire
- [ ] No installation errors

**Dependencies:** T002 (global.json must specify .NET 10)

**Deliverables:**
- Aspire workload installed on development machine

---

### T005 [Foundation] Initialize AppHost Project
**Owner:** DevOps/Lead Developer  
**Estimate:** 30 minutes  
**Priority:** P0 (Blocker)

**Description:** Create the .NET Aspire AppHost project for orchestration.

**Steps:**
```bash
cd src/AppHost
dotnet new aspire-apphost -n AppHost
cd ../..
dotnet sln add src/AppHost/AppHost.csproj
```

**Acceptance Criteria:**
- [ ] AppHost project created in `src/AppHost/`
- [ ] Project added to solution
- [ ] `Program.cs` contains Aspire builder setup
- [ ] Project builds without errors

**Dependencies:** T003, T004

**Deliverables:**
- `src/AppHost/AppHost.csproj`
- `src/AppHost/Program.cs`
- `src/AppHost/appsettings.json`

---

### T006 [Foundation] Initialize API Project
**Owner:** Backend Developer  
**Estimate:** 45 minutes  
**Priority:** P0 (Blocker)

**Description:** Create the ASP.NET Core Web API project.

**Steps:**
```bash
cd src/Api
dotnet new webapi -n Api --use-controllers
cd ../..
dotnet sln add src/Api/Api.csproj
```

**Package Installations:**
```bash
cd src/Api
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Swashbuckle.AspNetCore
dotnet add package Serilog.AspNetCore
```

**Acceptance Criteria:**
- [ ] API project created in `src/Api/`
- [ ] Project added to solution
- [ ] NuGet packages installed
- [ ] Project builds without errors
- [ ] Swagger endpoint available at `/swagger`

**Dependencies:** T003

**Deliverables:**
- `src/Api/Api.csproj`
- `src/Api/Program.cs`
- `src/Api/appsettings.json`
- `src/Api/Controllers/` directory

---

### T007 [Foundation] Initialize React Frontend Project
**Owner:** Frontend Developer  
**Estimate:** 45 minutes  
**Priority:** P0 (Blocker)

**Description:** Create the React + Vite frontend project with TypeScript.

**Steps:**
```bash
cd src/Web
npm create vite@latest . -- --template react-ts
npm install
```

**Acceptance Criteria:**
- [ ] Vite project created in `src/Web/`
- [ ] TypeScript configured
- [ ] `package.json` exists with dependencies
- [ ] `npm run dev` starts development server
- [ ] Application loads at `http://localhost:5173`

**Dependencies:** T001

**Deliverables:**
- `src/Web/package.json`
- `src/Web/vite.config.ts`
- `src/Web/tsconfig.json`
- `src/Web/src/` directory with initial components

---

### T008 [Foundation] Configure Tailwind CSS and shadcn/ui
**Owner:** Frontend Developer  
**Estimate:** 45 minutes  
**Priority:** P0 (Blocker)

**Description:** Install and configure Tailwind CSS and shadcn/ui component library.

**Steps:**
```bash
cd src/Web

# Install Tailwind
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# Initialize shadcn/ui
npx shadcn-ui@latest init

# Configuration prompts:
# - TypeScript: Yes
# - Style: Default
# - Base color: Slate
# - CSS variables: Yes
```

**Tailwind Configuration (`tailwind.config.js`):**
```javascript
/** @type {import('tailwindcss').Config} */
export default {
  darkMode: ["class"],
  content: [
    './pages/**/*.{ts,tsx}',
    './components/**/*.{ts,tsx}',
    './app/**/*.{ts,tsx}',
    './src/**/*.{ts,tsx}',
  ],
  theme: {
    extend: {},
  },
  plugins: [require("tailwindcss-animate")],
}
```

**Acceptance Criteria:**
- [ ] Tailwind CSS installed and configured
- [ ] shadcn/ui initialized
- [ ] `src/components/ui/` directory exists
- [ ] Tailwind styles apply to components
- [ ] No console errors when running dev server

**Dependencies:** T007

**Deliverables:**
- `tailwind.config.js`
- `postcss.config.js`
- `src/components/ui/` directory
- `src/lib/utils.ts`

---

### T009 [Foundation] Setup Database Context and Models
**Owner:** Backend Developer  
**Estimate:** 1 hour  
**Priority:** P0 (Blocker)

**Description:** Create Entity Framework Core DbContext and initial entity models from data-model.md.

**Files to Create:**

`src/Api/Data/ApplicationDbContext.cs`:
```csharp
using Microsoft.EntityFrameworkCore;
using Api.Models;

namespace Api.Data;

public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }

    public DbSet<Configuration> Configurations => Set<Configuration>();
    public DbSet<AuditLog> AuditLogs => Set<AuditLog>();
    public DbSet<HealthCheckRecord> HealthChecks => Set<HealthCheckRecord>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        modelBuilder.Entity<Configuration>(entity =>
        {
            entity.ToTable("configuration");
            entity.HasKey(e => e.Id);
            entity.HasIndex(e => e.Key).IsUnique();
            entity.Property(e => e.CreatedAt).HasDefaultValueSql("now()");
            entity.Property(e => e.UpdatedAt).HasDefaultValueSql("now()");
        });

        modelBuilder.Entity<AuditLog>(entity =>
        {
            entity.ToTable("audit_log");
            entity.HasKey(e => e.Id);
            entity.HasIndex(e => e.EventType);
            entity.HasIndex(e => e.CreatedAt);
            entity.Property(e => e.EventData).HasColumnType("jsonb");
            entity.Property(e => e.CreatedAt).HasDefaultValueSql("now()");
        });

        modelBuilder.Entity<HealthCheckRecord>(entity =>
        {
            entity.ToTable("health_check");
            entity.HasKey(e => e.Id);
            entity.HasIndex(e => new { e.ServiceName, e.CheckedAt });
            entity.Property(e => e.Details).HasColumnType("jsonb");
            entity.Property(e => e.CheckedAt).HasDefaultValueSql("now()");
        });
    }
}
```

`src/Api/Models/` (Create all entity models from data-model.md)

**Acceptance Criteria:**
- [ ] `ApplicationDbContext` created
- [ ] All entity models created (Configuration, AuditLog, HealthCheckRecord)
- [ ] DbContext registered in `Program.cs`
- [ ] Project builds without errors

**Dependencies:** T006

**Deliverables:**
- `src/Api/Data/ApplicationDbContext.cs`
- `src/Api/Models/Configuration.cs`
- `src/Api/Models/AuditLog.cs`
- `src/Api/Models/HealthCheckRecord.cs`

---

### T010 [Foundation] Configure Aspire Orchestration
**Owner:** DevOps/Lead Developer  
**Estimate:** 1 hour  
**Priority:** P0 (Blocker)

**Description:** Configure Aspire AppHost to orchestrate all services (PostgreSQL, API, React).

**Update `src/AppHost/Program.cs`:**
```csharp
var builder = DistributedApplication.CreateBuilder(args);

var postgres = builder.AddPostgres("postgres")
                      .WithPgAdmin();

var api = builder.AddProject<Projects.Api>("api")
                 .WithReference(postgres);

var web = builder.AddNpmApp("web", "../Web")
                 .WithReference(api)
                 .WithHttpEndpoint(port: 5173, env: "PORT");

builder.Build().Run();
```

**Acceptance Criteria:**
- [ ] Aspire orchestrates PostgreSQL container
- [ ] Aspire orchestrates API project
- [ ] Aspire orchestrates React/Vite project
- [ ] Service discovery configured
- [ ] `dotnet run --project src/AppHost` starts all services
- [ ] Aspire dashboard accessible at `http://localhost:15888`

**Dependencies:** T005, T006, T007, T009

**Deliverables:**
- Updated `src/AppHost/Program.cs`

---

### T011 [Foundation] Create Initial Database Migration
**Owner:** Backend Developer  
**Estimate:** 30 minutes  
**Priority:** P0 (Blocker)

**Description:** Create and apply initial EF Core migration for database schema.

**Steps:**
```bash
cd src/Api
dotnet ef migrations add InitialCreate --output-dir Data/Migrations
dotnet ef database update
```

**Acceptance Criteria:**
- [ ] Migration files created in `src/Api/Data/Migrations/`
- [ ] Migration applies successfully
- [ ] Database tables created (configuration, audit_log, health_check)
- [ ] Migration can be rolled back (`dotnet ef database update 0`)

**Dependencies:** T009, T010 (PostgreSQL must be running)

**Deliverables:**
- `src/Api/Data/Migrations/{timestamp}_InitialCreate.cs`
- `src/Api/Data/Migrations/ApplicationDbContextModelSnapshot.cs`

---

## Phase 3: User Story 1 - First-Time Setup (Critical/P1)

**Goal:** Enable new developers to set up and run the application in under 10 minutes.

**Duration:** 8-10 hours

---

### T012 [US1] Configure Vite Proxy for API Requests
**Owner:** Frontend Developer  
**Estimate:** 30 minutes  
**Priority:** P1

**Description:** Configure Vite to proxy `/api/*` requests to the backend during development.

**Update `src/Web/vite.config.ts`:**
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import path from "path"

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:5000',
        changeOrigin: true,
        secure: false,
      },
      '/health': {
        target: 'http://localhost:5000',
        changeOrigin: true,
      }
    }
  }
})
```

**Acceptance Criteria:**
- [ ] API requests from React app proxy to backend
- [ ] No CORS issues during development
- [ ] Proxy configuration documented

**Dependencies:** T007, T010

**Deliverables:**
- Updated `src/Web/vite.config.ts`

---

### T013 [US1] Implement Health Check Endpoints
**Owner:** Backend Developer  
**Estimate:** 1 hour  
**Priority:** P1

**Description:** Implement health check endpoints as specified in `contracts/health.md`.

**Files to Create:**

`src/Api/Controllers/HealthController.cs`:
```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Diagnostics.HealthChecks;

namespace Api.Controllers;

[ApiController]
public class HealthController : ControllerBase
{
    private readonly HealthCheckService _healthCheckService;

    public HealthController(HealthCheckService healthCheckService)
    {
        _healthCheckService = healthCheckService;
    }

    [HttpGet("/health")]
    public async Task<IActionResult> GetHealth()
    {
        var healthReport = await _healthCheckService.CheckHealthAsync();
        
        return healthReport.Status == HealthStatus.Healthy
            ? Ok(new { status = "Healthy", timestamp = DateTime.UtcNow })
            : StatusCode(503, new { status = "Unhealthy", timestamp = DateTime.UtcNow });
    }

    [HttpGet("/health/ready")]
    public async Task<IActionResult> GetReadiness()
    {
        var healthReport = await _healthCheckService.CheckHealthAsync();
        
        var response = new
        {
            status = healthReport.Status.ToString(),
            timestamp = DateTime.UtcNow,
            checks = healthReport.Entries.ToDictionary(
                e => e.Key,
                e => new
                {
                    status = e.Value.Status.ToString(),
                    duration_ms = (int)e.Value.Duration.TotalMilliseconds,
                    description = e.Value.Description
                }),
            total_duration_ms = (int)healthReport.TotalDuration.TotalMilliseconds
        };

        return healthReport.Status == HealthStatus.Healthy
            ? Ok(response)
            : StatusCode(503, response);
    }
}
```

**Update `src/Api/Program.cs`:**
```csharp
builder.Services.AddHealthChecks()
    .AddNpgSql(
        builder.Configuration.GetConnectionString("DefaultConnection")!,
        name: "database",
        timeout: TimeSpan.FromSeconds(5));
```

**Acceptance Criteria:**
- [ ] `/health` endpoint returns 200 when healthy
- [ ] `/health/ready` endpoint checks database connectivity
- [ ] Health checks complete within timeout
- [ ] Response format matches specification

**Dependencies:** T006, T009

**Deliverables:**
- `src/Api/Controllers/HealthController.cs`
- Updated `src/Api/Program.cs`

---

### T014 [US1] Create README with Setup Instructions
**Owner:** Tech Writer/Lead Developer  
**Estimate:** 2 hours  
**Priority:** P1

**Description:** Create comprehensive README based on `quickstart.md` specification.

**Sections to Include:**
1. Project overview
2. Prerequisites checklist (.NET 10 SDK, Node.js 20, Docker, Git)
3. Quick setup commands (5-step process)
4. Detailed step-by-step instructions
5. Verification steps
6. Troubleshooting common issues
7. Project structure explanation
8. Next steps for contributors

**Acceptance Criteria:**
- [ ] README.md exists in repository root
- [ ] All prerequisites listed with version requirements
- [ ] Setup completes in <10 minutes following instructions
- [ ] Includes verification commands
- [ ] Troubleshooting section covers 5+ common issues

**Dependencies:** T001-T013 (all foundational tasks)

**Deliverables:**
- `README.md`

---

### T015 [US1] Create CONTRIBUTING Guide
**Owner:** Tech Writer/Lead Developer  
**Estimate:** 1.5 hours  
**Priority:** P1

**Description:** Document contribution workflow and code standards.

**Sections to Include:**
1. How to contribute (fork, branch, PR process)
2. Code style guidelines (references EditorConfig)
3. Commit message conventions
4. Testing requirements
5. Code review process
6. Issue reporting guidelines

**Acceptance Criteria:**
- [ ] CONTRIBUTING.md exists in repository root
- [ ] Development workflow documented
- [ ] Code standards reference EditorConfig
- [ ] PR template mentioned/created
- [ ] Links to relevant documentation

**Dependencies:** T002, T014

**Deliverables:**
- `CONTRIBUTING.md`
- `.github/pull_request_template.md` (optional)

---

### T016 [US1] Create ARCHITECTURE Documentation
**Owner:** Lead Developer/Architect  
**Estimate:** 2 hours  
**Priority:** P1

**Description:** Document system architecture and design decisions.

**Content from `plan.md` and `research.md`:**
1. High-level architecture diagram
2. Technology stack rationale
3. Project structure explanation
4. Data flow diagrams
5. Design decisions and trade-offs
6. Extension points for future features

**Acceptance Criteria:**
- [ ] `docs/ARCHITECTURE.md` created
- [ ] Diagrams included (ASCII or images)
- [ ] Technology choices explained
- [ ] Design patterns documented
- [ ] References constitution principles

**Dependencies:** T001-T013

**Deliverables:**
- `docs/ARCHITECTURE.md`

---

### T017 [US1] Add Seed Data for Development
**Owner:** Backend Developer  
**Estimate:** 45 minutes  
**Priority:** P1

**Description:** Create database seed data for local development.

**Create `src/Api/Data/DbInitializer.cs`:**
```csharp
using Api.Data;
using Api.Models;
using System.Text.Json;

namespace Api.Data;

public static class DbInitializer
{
    public static async Task SeedAsync(ApplicationDbContext context)
    {
        if (!context.Configurations.Any())
        {
            context.Configurations.AddRange(
                new Configuration
                {
                    Key = "api.rate_limit.requests_per_minute",
                    Value = "60",
                    Description = "API rate limit per client IP"
                },
                new Configuration
                {
                    Key = "feature.profit_calculator.enabled",
                    Value = "true",
                    Description = "Enable profit calculator feature"
                }
            );
            await context.SaveChangesAsync();
        }

        context.AuditLogs.Add(new AuditLog
        {
            EventType = "database.initialized",
            EventData = JsonDocument.Parse($$"""{"timestamp": "{{DateTimeOffset.UtcNow:O}}"}"""),
            Severity = "INFO",
            Source = "DbInitializer"
        });

        await context.SaveChangesAsync();
    }
}
```

**Call from `Program.cs`:**
```csharp
// After app.Build()
using (var scope = app.Services.CreateScope())
{
    var context = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
    await DbInitializer.SeedAsync(context);
}
```

**Acceptance Criteria:**
- [ ] Seed data initializer created
- [ ] Configuration seed data matches spec
- [ ] Seed runs automatically on startup
- [ ] Seed is idempotent (can run multiple times)

**Dependencies:** T009, T011

**Deliverables:**
- `src/Api/Data/DbInitializer.cs`
- Updated `src/Api/Program.cs`

---

### T018 [US1] Create Verification Script
**Owner:** DevOps/Lead Developer  
**Estimate:** 1 hour  
**Priority:** P1

**Description:** Create script to verify setup completion.

**Create `verify-setup.ps1` (PowerShell - cross-platform):**
```powershell
# Verification script
Write-Host "Verifying Galactic Tycoons Manager setup..." -ForegroundColor Cyan

# Check .NET SDK
$dotnetVersion = dotnet --version
if ($LASTEXITCODE -eq 0) {
    Write-Host "✓ .NET SDK: $dotnetVersion" -ForegroundColor Green
} else {
    Write-Host "✗ .NET SDK not found" -ForegroundColor Red
    exit 1
}

# Check Node.js
$nodeVersion = node --version
if ($LASTEXITCODE -eq 0) {
    Write-Host "✓ Node.js: $nodeVersion" -ForegroundColor Green
} else {
    Write-Host "✗ Node.js not found" -ForegroundColor Red
    exit 1
}

# Check Docker
docker ps | Out-Null
if ($LASTEXITCODE -eq 0) {
    Write-Host "✓ Docker is running" -ForegroundColor Green
} else {
    Write-Host "✗ Docker not running" -ForegroundColor Red
    exit 1
}

# Check if Aspire is running (attempt to connect)
try {
    $response = Invoke-WebRequest -Uri "http://localhost:15888" -TimeoutSec 2 -ErrorAction SilentlyContinue
    Write-Host "✓ Aspire dashboard accessible" -ForegroundColor Green
} catch {
    Write-Host "✗ Aspire dashboard not accessible (run 'dotnet run --project src/AppHost')" -ForegroundColor Yellow
}

# Check API health
try {
    $response = Invoke-RestMethod -Uri "http://localhost:5000/health" -TimeoutSec 2
    if ($response.status -eq "Healthy") {
        Write-Host "✓ API health check passed" -ForegroundColor Green
    }
} catch {
    Write-Host "✗ API health check failed" -ForegroundColor Yellow
}

# Check frontend
try {
    $response = Invoke-WebRequest -Uri "http://localhost:5173" -TimeoutSec 2 -ErrorAction SilentlyContinue
    Write-Host "✓ Frontend accessible" -ForegroundColor Green
} catch {
    Write-Host "✗ Frontend not accessible" -ForegroundColor Yellow
}

Write-Host "`nSetup verification complete!" -ForegroundColor Cyan
```

**Acceptance Criteria:**
- [ ] Script checks all prerequisites
- [ ] Script checks running services
- [ ] Script provides clear pass/fail indicators
- [ ] Script runs on Windows/Mac/Linux

**Dependencies:** T010, T013

**Deliverables:**
- `verify-setup.ps1`
- `verify-setup.sh` (Bash equivalent)

---

### ✅ Checkpoint: US1 Complete

**Verification Criteria:**
- [ ] New developer clones repository
- [ ] Follows README instructions
- [ ] Runs `dotnet run --project src/AppHost`
- [ ] All services start successfully
- [ ] Frontend loads at http://localhost:5173
- [ ] API health check returns healthy at http://localhost:5000/health
- [ ] Aspire dashboard shows all services running
- [ ] Setup completes in <10 minutes
- [ ] `verify-setup` script passes all checks

**Deliverables:** Working local development environment with documentation

---

## Phase 4: User Story 2 - Daily Development Workflow (Critical/P1)

**Goal:** Enable developers to iterate quickly with hot-reload and immediate feedback.

**Duration:** 10-12 hours

---

### T019 [US2] Configure Hot-Reload for Backend
**Owner:** Backend Developer  
**Estimate:** 30 minutes  
**Priority:** P1

**Description:** Ensure ASP.NET Core hot-reload is enabled and configured.

**Update `src/Api/Properties/launchSettings.json`:**
```json
{
  "profiles": {
    "https": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": false,
      "applicationUrl": "http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development",
        "DOTNET_WATCH_RESTART_ON_RUDE_EDIT": "true"
      }
    }
  }
}
```

**Acceptance Criteria:**
- [ ] Backend code changes reflect without manual restart
- [ ] Hot-reload latency <5 seconds
- [ ] Logs show "Hot reload succeeded" messages
- [ ] Rude edits trigger automatic restart

**Dependencies:** T006

**Deliverables:**
- Updated `src/Api/Properties/launchSettings.json`

---

### T020 [US2] Verify Vite Hot-Reload Configuration
**Owner:** Frontend Developer  
**Estimate:** 15 minutes  
**Priority:** P1

**Description:** Verify and document Vite hot-reload is working correctly.

**Test:**
1. Start `npm run dev` in src/Web
2. Make a change to `App.tsx`
3. Verify change appears in browser within 1 second
4. Document hot-reload behavior

**Acceptance Criteria:**
- [ ] Frontend changes reflect within 1 second
- [ ] No full page reload required
- [ ] Browser console shows HMR (Hot Module Replacement) messages
- [ ] Works for all file types (.tsx, .ts, .css)

**Dependencies:** T007

**Deliverables:**
- Hot-reload verification documentation (in README or docs/)

---

### T021 [US2] Setup Frontend ESLint Configuration
**Owner:** Frontend Developer  
**Estimate:** 45 minutes  
**Priority:** P1

**Description:** Configure ESLint for React/TypeScript with project standards.

**Install:**
```bash
cd src/Web
npm install -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin eslint-plugin-react eslint-plugin-react-hooks
```

**Create `src/Web/.eslintrc.json`:**
```json
{
  "env": {
    "browser": true,
    "es2021": true
  },
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended"
  ],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": "latest",
    "sourceType": "module",
    "ecmaFeatures": {
      "jsx": true
    }
  },
  "plugins": [
    "react",
    "@typescript-eslint"
  ],
  "rules": {
    "react/react-in-jsx-scope": "off",
    "@typescript-eslint/no-unused-vars": ["warn", { "argsIgnorePattern": "^_" }]
  },
  "settings": {
    "react": {
      "version": "detect"
    }
  }
}
```

**Add to `package.json` scripts:**
```json
"scripts": {
  "lint": "eslint . --ext .ts,.tsx",
  "lint:fix": "eslint . --ext .ts,.tsx --fix"
}
```

**Acceptance Criteria:**
- [ ] ESLint configured for TypeScript/React
- [ ] `npm run lint` runs without errors on initial code
- [ ] ESLint errors show in VS Code
- [ ] Auto-fix works for common issues

**Dependencies:** T007

**Deliverables:**
- `src/Web/.eslintrc.json`
- Updated `src/Web/package.json`

---

### T022 [US2] Setup Frontend Prettier Configuration
**Owner:** Frontend Developer  
**Estimate:** 30 minutes  
**Priority:** P1

**Description:** Configure Prettier for consistent code formatting.

**Install:**
```bash
cd src/Web
npm install -D prettier eslint-config-prettier eslint-plugin-prettier
```

**Create `src/Web/.prettierrc.json`:**
```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false
}
```

**Add to `package.json` scripts:**
```json
"scripts": {
  "format": "prettier --write \"src/**/*.{ts,tsx,css,json}\"",
  "format:check": "prettier --check \"src/**/*.{ts,tsx,css,json}\""
}
```

**Acceptance Criteria:**
- [ ] Prettier configured
- [ ] `npm run format` formats all files
- [ ] Prettier integrates with ESLint (no conflicts)
- [ ] VS Code formats on save

**Dependencies:** T021

**Deliverables:**
- `src/Web/.prettierrc.json`
- Updated `src/Web/package.json`

---

### T023 [US2] Setup Backend Code Formatting
**Owner:** Backend Developer  
**Estimate:** 30 minutes  
**Priority:** P1

**Description:** Configure dotnet-format for consistent C# code style.

**Create `src/.editorconfig` (C#-specific rules):**
```ini
[*.cs]
dotnet_sort_system_directives_first = true
dotnet_separate_import_directive_groups = false

# Code style rules
csharp_prefer_braces = true:warning
csharp_using_directive_placement = outside_namespace:warning

# Naming conventions
dotnet_naming_rule.interface_should_be_begins_with_i.severity = suggestion
dotnet_naming_rule.interface_should_be_begins_with_i.symbols = interface
dotnet_naming_rule.interface_should_be_begins_with_i.style = begins_with_i

dotnet_naming_style.begins_with_i.required_prefix = I
dotnet_naming_style.begins_with_i.capitalization = pascal_case
```

**Add script (create `format-code.ps1`):**
```powershell
dotnet format GalacticTycoonsManager.sln
```

**Acceptance Criteria:**
- [ ] EditorConfig rules enforce C# style
- [ ] `dotnet format` runs without errors
- [ ] Code style consistent across all C# files
- [ ] Format script works on Windows/Mac/Linux

**Dependencies:** T006

**Deliverables:**
- `src/.editorconfig`
- `format-code.ps1`

---

### T024 [US2] Create Development Workflow Documentation
**Owner:** Tech Writer/Lead Developer  
**Estimate:** 1.5 hours  
**Priority:** P1

**Description:** Document common development tasks and workflows.

**Create `docs/DEVELOPMENT.md`:**

**Sections:**
1. Starting the application
2. Making code changes
3. Running tests
4. Code formatting and linting
5. Database migrations
6. Adding dependencies
7. Debugging
8. Common tasks (adding shadcn component, creating API endpoint, etc.)

**Acceptance Criteria:**
- [ ] All common tasks documented
- [ ] Each task has step-by-step instructions
- [ ] Examples provided for each task
- [ ] Troubleshooting tips included

**Dependencies:** T019-T023

**Deliverables:**
- `docs/DEVELOPMENT.md`

---

### T025 [US2] Implement Configuration API Endpoints
**Owner:** Backend Developer  
**Estimate:** 2 hours  
**Priority:** P1

**Description:** Implement configuration management endpoints from `contracts/configuration.md`.

**Create `src/Api/Controllers/ConfigurationController.cs`:**
```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Api.Data;
using Api.Models;

namespace Api.Controllers;

[ApiController]
[Route("api/v1/[controller]")]
public class ConfigurationController : ControllerBase
{
    private readonly ApplicationDbContext _context;

    public ConfigurationController(ApplicationDbContext context)
    {
        _context = context;
    }

    [HttpGet]
    public async Task<ActionResult<ApiResponse<List<ConfigurationDto>>>> GetAll()
    {
        var configurations = await _context.Configurations
            .Where(c => !c.IsSensitive)
            .OrderBy(c => c.Key)
            .ToListAsync();

        return Ok(new ApiResponse<List<ConfigurationDto>>
        {
            Data = configurations.Select(MapToDto).ToList(),
            Metadata = new Metadata { Timestamp = DateTimeOffset.UtcNow }
        });
    }

    [HttpGet("{key}")]
    public async Task<ActionResult<ApiResponse<ConfigurationDto>>> Get(string key)
    {
        var config = await _context.Configurations
            .FirstOrDefaultAsync(c => c.Key == key && !c.IsSensitive);

        if (config == null)
            return NotFound(new { error = "Configuration not found" });

        return Ok(new ApiResponse<ConfigurationDto>
        {
            Data = MapToDto(config),
            Metadata = new Metadata { Timestamp = DateTimeOffset.UtcNow }
        });
    }

    private static ConfigurationDto MapToDto(Configuration config) => new()
    {
        Key = config.Key,
        Value = config.Value,
        Description = config.Description,
        UpdatedAt = config.UpdatedAt
    };
}

public record ConfigurationDto
{
    public string Key { get; init; } = string.Empty;
    public string Value { get; init; } = string.Empty;
    public string? Description { get; init; }
    public DateTimeOffset UpdatedAt { get; init; }
}

public record ApiResponse<T>
{
    public T Data { get; init; } = default!;
    public Metadata Metadata { get; init; } = new();
}

public record Metadata
{
    public DateTimeOffset Timestamp { get; init; }
    public string Version { get; init; } = "1.0.0";
}
```

**Acceptance Criteria:**
- [ ] GET /api/v1/configuration returns all non-sensitive configs
- [ ] GET /api/v1/configuration/{key} returns single config
- [ ] Response format matches specification
- [ ] Sensitive configurations are excluded
- [ ] Endpoints documented in Swagger

**Dependencies:** T006, T009, T017

**Deliverables:**
- `src/Api/Controllers/ConfigurationController.cs`
- Updated Swagger documentation

---

### T026 [US2] Create API Client for Frontend
**Owner:** Frontend Developer  
**Estimate:** 1.5 hours  
**Priority:** P1

**Description:** Create TypeScript API client for calling backend endpoints.

**Create `src/Web/src/services/api.ts`:**
```typescript
const API_BASE_URL = import.meta.env.VITE_API_URL || '/api/v1';

interface ApiResponse<T> {
  data: T;
  metadata: {
    timestamp: string;
    version: string;
  };
}

interface ApiError {
  error: {
    code: string;
    message: string;
  };
}

class ApiClient {
  private async request<T>(
    endpoint: string,
    options: RequestInit = {}
  ): Promise<T> {
    const response = await fetch(`${API_BASE_URL}${endpoint}`, {
      ...options,
      headers: {
        'Content-Type': 'application/json',
        ...options.headers,
      },
    });

    if (!response.ok) {
      const error: ApiError = await response.json();
      throw new Error(error.error.message);
    }

    const result: ApiResponse<T> = await response.json();
    return result.data;
  }

  async get<T>(endpoint: string): Promise<T> {
    return this.request<T>(endpoint, { method: 'GET' });
  }

  async post<T>(endpoint: string, body: any): Promise<T> {
    return this.request<T>(endpoint, {
      method: 'POST',
      body: JSON.stringify(body),
    });
  }

  async put<T>(endpoint: string, body: any): Promise<T> {
    return this.request<T>(endpoint, {
      method: 'PUT',
      body: JSON.stringify(body),
    });
  }

  async delete<T>(endpoint: string): Promise<T> {
    return this.request<T>(endpoint, { method: 'DELETE' });
  }
}

export const api = new ApiClient();

// Type definitions
export interface Configuration {
  key: string;
  value: string;
  description?: string;
  updatedAt: string;
}

// API methods
export const configurationApi = {
  getAll: () => api.get<Configuration[]>('/configuration'),
  getByKey: (key: string) => api.get<Configuration>(`/configuration/${key}`),
};
```

**Create `.env.development` and `.env.production`:**
```
# .env.development
VITE_API_URL=/api/v1

# .env.production
VITE_API_URL=https://api.galactictycoons.app/api/v1
```

**Acceptance Criteria:**
- [ ] API client handles requests/responses
- [ ] Error handling implemented
- [ ] TypeScript types defined
- [ ] Environment variables for API URL
- [ ] Client can call configuration endpoints

**Dependencies:** T007, T012, T025

**Deliverables:**
- `src/Web/src/services/api.ts`
- `src/Web/.env.development`
- `src/Web/.env.production`

---

### T027 [US2] Create Database Migration Guide
**Owner:** Backend Developer/Tech Writer  
**Estimate:** 1 hour  
**Priority:** P1

**Description:** Document database migration workflow.

**Add section to `docs/DEVELOPMENT.md`:**

```markdown
## Database Migrations

### Creating a Migration

```bash
cd src/Api
dotnet ef migrations add MigrationName
```

### Applying Migrations

```bash
# Apply all pending migrations
dotnet ef database update

# Apply specific migration
dotnet ef database update MigrationName

# Rollback to previous migration
dotnet ef database update PreviousMigrationName

# Rollback all migrations
dotnet ef database update 0
```

### Viewing Migration SQL

```bash
# Generate SQL script for review
dotnet ef migrations script
dotnet ef migrations script --output migrations.sql
```

### Best Practices

1. Always review generated migration code
2. Test migrations locally before committing
3. Never modify applied migrations
4. Use descriptive migration names
5. Include both up and down migrations
```

**Acceptance Criteria:**
- [ ] Migration commands documented
- [ ] Best practices listed
- [ ] Examples provided
- [ ] Rollback procedure documented

**Dependencies:** T009, T011, T024

**Deliverables:**
- Updated `docs/DEVELOPMENT.md` with migrations section

---

### ✅ Checkpoint: US2 Complete

**Verification Criteria:**
- [ ] Developer makes a change to React component → sees update in <1s
- [ ] Developer makes a change to C# code → sees update in <5s
- [ ] `npm run lint` runs without errors
- [ ] `npm run format` formats code correctly
- [ ] `dotnet format` formats C# code correctly
- [ ] Configuration API endpoints work
- [ ] Frontend can fetch data from API
- [ ] Database migrations can be created and applied
- [ ] All development tasks documented

**Deliverables:** Fully functional development workflow with hot-reload and tooling

---

## Phase 5: User Story 3 - Running Tests (High/P2)

**Goal:** Enable developers to run tests quickly and confidently.

**Duration:** 12-15 hours

---

### T028 [US3] Setup Backend Unit Test Project
**Owner:** Backend Developer  
**Estimate:** 1 hour  
**Priority:** P2

**Description:** Create xUnit test project for API unit tests.

**Steps:**
```bash
cd tests/Api.Tests
dotnet new xunit -n Api.Tests
cd ../..
dotnet sln add tests/Api.Tests/Api.Tests.csproj
cd tests/Api.Tests
dotnet add reference ../../src/Api/Api.csproj
dotnet add package FluentAssertions
dotnet add package Moq
dotnet add package Microsoft.EntityFrameworkCore.InMemory
```

**Acceptance Criteria:**
- [ ] Test project created
- [ ] Project added to solution
- [ ] Test dependencies installed
- [ ] Project builds without errors
- [ ] `dotnet test` runs (0 tests initially)

**Dependencies:** T006

**Deliverables:**
- `tests/Api.Tests/Api.Tests.csproj`
- `tests/Api.Tests/Usings.cs`

---

### T029 [US3] Create Example Unit Tests
**Owner:** Backend Developer  
**Estimate:** 2 hours  
**Priority:** P2

**Description:** Create example unit tests demonstrating testing patterns.

**Create `tests/Api.Tests/Controllers/ConfigurationControllerTests.cs`:**
```csharp
using Api.Controllers;
using Api.Data;
using Api.Models;
using FluentAssertions;
using Microsoft.EntityFrameworkCore;

namespace Api.Tests.Controllers;

public class ConfigurationControllerTests
{
    [Fact]
    public async Task GetAll_ReturnsAllNonSensitiveConfigurations()
    {
        // Arrange
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(databaseName: "TestDb_GetAll")
            .Options;

        using var context = new ApplicationDbContext(options);
        context.Configurations.AddRange(
            new Configuration { Key = "test.public", Value = "value1", IsSensitive = false },
            new Configuration { Key = "test.secret", Value = "secret", IsSensitive = true }
        );
        await context.SaveChangesAsync();

        var controller = new ConfigurationController(context);

        // Act
        var result = await controller.GetAll();

        // Assert
        result.Value.Should().NotBeNull();
        result.Value!.Data.Should().HaveCount(1);
        result.Value.Data[0].Key.Should().Be("test.public");
    }

    [Fact]
    public async Task Get_WithExistingKey_ReturnsConfiguration()
    {
        // Arrange
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(databaseName: "TestDb_Get")
            .Options;

        using var context = new ApplicationDbContext(options);
        context.Configurations.Add(
            new Configuration { Key = "test.key", Value = "test.value", IsSensitive = false }
        );
        await context.SaveChangesAsync();

        var controller = new ConfigurationController(context);

        // Act
        var result = await controller.Get("test.key");

        // Assert
        result.Value.Should().NotBeNull();
        result.Value!.Data.Key.Should().Be("test.key");
        result.Value.Data.Value.Should().Be("test.value");
    }

    [Fact]
    public async Task Get_WithNonExistingKey_ReturnsNotFound()
    {
        // Arrange
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(databaseName: "TestDb_GetNotFound")
            .Options;

        using var context = new ApplicationDbContext(options);
        var controller = new ConfigurationController(context);

        // Act
        var result = await controller.Get("nonexistent.key");

        // Assert
        result.Result.Should().BeOfType<Microsoft.AspNetCore.Mvc.NotFoundObjectResult>();
    }
}
```

**Acceptance Criteria:**
- [ ] Example tests created for ConfigurationController
- [ ] Tests use Arrange-Act-Assert pattern
- [ ] Tests use FluentAssertions for readable assertions
- [ ] Tests use in-memory database
- [ ] All tests pass
- [ ] Tests run in <10 seconds

**Dependencies:** T025, T028

**Deliverables:**
- `tests/Api.Tests/Controllers/ConfigurationControllerTests.cs`

---

### T030 [US3] Setup Backend Integration Test Project
**Owner:** Backend Developer  
**Estimate:** 1.5 hours  
**Priority:** P2

**Description:** Create integration test project using Testcontainers.

**Steps:**
```bash
cd tests/Api.IntegrationTests
dotnet new xunit -n Api.IntegrationTests
cd ../..
dotnet sln add tests/Api.IntegrationTests/Api.IntegrationTests.csproj
cd tests/Api.IntegrationTests
dotnet add reference ../../src/Api/Api.csproj
dotnet add package FluentAssertions
dotnet add package Microsoft.AspNetCore.Mvc.Testing
dotnet add package Testcontainers.PostgreSql
```

**Create `tests/Api.IntegrationTests/DatabaseFixture.cs`:**
```csharp
using Testcontainers.PostgreSql;

namespace Api.IntegrationTests;

public class DatabaseFixture : IAsyncLifetime
{
    private readonly PostgreSqlContainer _container = new PostgreSqlBuilder()
        .WithImage("postgres:16")
        .WithDatabase("testdb")
        .WithUsername("test")
        .WithPassword("test")
        .Build();

    public string ConnectionString => _container.GetConnectionString();

    public async Task InitializeAsync()
    {
        await _container.StartAsync();
    }

    public async Task DisposeAsync()
    {
        await _container.DisposeAsync();
    }
}
```

**Acceptance Criteria:**
- [ ] Integration test project created
- [ ] Testcontainers configured
- [ ] DatabaseFixture creates PostgreSQL container
- [ ] Project builds without errors
- [ ] Can start PostgreSQL container

**Dependencies:** T006, T028

**Deliverables:**
- `tests/Api.IntegrationTests/Api.IntegrationTests.csproj`
- `tests/Api.IntegrationTests/DatabaseFixture.cs`

---

### T031 [US3] Create Example Integration Tests
**Owner:** Backend Developer  
**Estimate:** 2 hours  
**Priority:** P2

**Description:** Create example integration tests with real database.

**Create `tests/Api.IntegrationTests/HealthEndpointTests.cs`:**
```csharp
using FluentAssertions;
using Microsoft.AspNetCore.Mvc.Testing;
using System.Net;

namespace Api.IntegrationTests;

public class HealthEndpointTests : IClassFixture<WebApplicationFactory<Program>>, IClassFixture<DatabaseFixture>
{
    private readonly HttpClient _client;
    private readonly DatabaseFixture _fixture;

    public HealthEndpointTests(WebApplicationFactory<Program> factory, DatabaseFixture fixture)
    {
        _fixture = fixture;
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task Health_ReturnsHealthy()
    {
        // Act
        var response = await _client.GetAsync("/health");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);
        var content = await response.Content.ReadAsStringAsync();
        content.Should().Contain("Healthy");
    }

    [Fact]
    public async Task HealthReady_WithDatabaseAvailable_ReturnsHealthy()
    {
        // Arrange - Use real database from Testcontainers
        // (Database connection would be configured via environment variable)

        // Act
        var response = await _client.GetAsync("/health/ready");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);
        var content = await response.Content.ReadAsStringAsync();
        content.Should().Contain("Healthy");
    }
}
```

**Acceptance Criteria:**
- [ ] Integration tests created
- [ ] Tests use real PostgreSQL via Testcontainers
- [ ] Tests verify health endpoints
- [ ] All tests pass
- [ ] Tests run in <60 seconds

**Dependencies:** T013, T030

**Deliverables:**
- `tests/Api.IntegrationTests/HealthEndpointTests.cs`

---

### T032 [US3] Setup Frontend Test Project
**Owner:** Frontend Developer  
**Estimate:** 1 hour  
**Priority:** P2

**Description:** Configure Vitest and React Testing Library for frontend tests.

**Install:**
```bash
cd src/Web
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

**Create `src/Web/vitest.config.ts`:**
```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

**Create `src/Web/src/test/setup.ts`:**
```typescript
import '@testing-library/jest-dom';
```

**Add to `package.json` scripts:**
```json
"scripts": {
  "test": "vitest",
  "test:ui": "vitest --ui",
  "test:coverage": "vitest --coverage"
}
```

**Acceptance Criteria:**
- [ ] Vitest configured
- [ ] React Testing Library installed
- [ ] Test setup file created
- [ ] `npm test` runs (0 tests initially)

**Dependencies:** T007

**Deliverables:**
- `src/Web/vitest.config.ts`
- `src/Web/src/test/setup.ts`
- Updated `src/Web/package.json`

---

### T033 [US3] Create Example Frontend Tests
**Owner:** Frontend Developer  
**Estimate:** 1.5 hours  
**Priority:** P2

**Description:** Create example frontend tests demonstrating testing patterns.

**Create `src/Web/src/App.test.tsx`:**
```typescript
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import App from './App';

describe('App', () => {
  it('renders without crashing', () => {
    render(<App />);
    expect(screen.getByRole('main')).toBeInTheDocument();
  });

  it('displays the application title', () => {
    render(<App />);
    expect(screen.getByText(/Galactic Tycoons Manager/i)).toBeInTheDocument();
  });
});
```

**Create `src/Web/src/services/api.test.ts`:**
```typescript
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { api } from './api';

// Mock fetch
global.fetch = vi.fn();

describe('ApiClient', () => {
  beforeEach(() => {
    vi.resetAllMocks();
  });

  it('makes GET request with correct URL', async () => {
    const mockData = { key: 'test', value: 'data' };
    (global.fetch as any).mockResolvedValueOnce({
      ok: true,
      json: async () => ({ data: mockData, metadata: { timestamp: new Date().toISOString() } }),
    });

    const result = await api.get('/configuration/test');

    expect(global.fetch).toHaveBeenCalledWith(
      '/api/v1/configuration/test',
      expect.objectContaining({ method: 'GET' })
    );
    expect(result).toEqual(mockData);
  });

  it('throws error on failed request', async () => {
    (global.fetch as any).mockResolvedValueOnce({
      ok: false,
      json: async () => ({ error: { code: 'ERROR', message: 'Test error' } }),
    });

    await expect(api.get('/test')).rejects.toThrow('Test error');
  });
});
```

**Acceptance Criteria:**
- [ ] Example component tests created
- [ ] Example API client tests created
- [ ] Tests use React Testing Library
- [ ] All tests pass
- [ ] Tests run in <10 seconds

**Dependencies:** T007, T026, T032

**Deliverables:**
- `src/Web/src/App.test.tsx`
- `src/Web/src/services/api.test.ts`

---

### T034 [US3] Create Testing Documentation
**Owner:** Tech Writer/Lead Developer  
**Estimate:** 1.5 hours  
**Priority:** P2

**Description:** Document testing strategy and how to write/run tests.

**Add section to `docs/DEVELOPMENT.md`:**

```markdown
## Testing

### Running Tests

**Backend Unit Tests:**
```bash
dotnet test tests/Api.Tests/
```

**Backend Integration Tests:**
```bash
dotnet test tests/Api.IntegrationTests/
```

**Frontend Tests:**
```bash
cd src/Web
npm test          # Watch mode
npm test run      # Run once
npm test:coverage # With coverage
```

**All Tests:**
```bash
dotnet test       # All backend tests
cd src/Web && npm test run  # Frontend tests
```

### Writing Tests

**Backend Unit Tests:**
- Use xUnit framework
- Follow Arrange-Act-Assert pattern
- Use FluentAssertions for readability
- Use InMemory database for testing
- Example: `tests/Api.Tests/Controllers/ConfigurationControllerTests.cs`

**Backend Integration Tests:**
- Use Testcontainers for real database
- Test full HTTP request/response cycle
- Verify database interactions
- Example: `tests/Api.IntegrationTests/HealthEndpointTests.cs`

**Frontend Tests:**
- Use Vitest and React Testing Library
- Test user interactions, not implementation
- Mock API calls
- Example: `src/Web/src/App.test.tsx`

### Test Coverage

Aim for:
- 80%+ coverage for business logic
- 100% coverage for critical paths (health checks, configuration)
- Integration tests for all API endpoints
```

**Acceptance Criteria:**
- [ ] All test commands documented
- [ ] How to write tests explained
- [ ] Examples referenced
- [ ] Coverage targets specified

**Dependencies:** T029, T031, T033

**Deliverables:**
- Updated `docs/DEVELOPMENT.md` with testing section

---

### T035 [US3] Setup Code Coverage Reporting
**Owner:** DevOps/Backend Developer  
**Estimate:** 1 hour  
**Priority:** P2

**Description:** Configure code coverage collection and reporting.

**Install:**
```bash
dotnet tool install --global coverlet.console
dotnet tool install --global dotnet-reportgenerator-globaltool
```

**Create `coverage.ps1` script:**
```powershell
# Run tests with coverage
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura /p:CoverletOutput=./coverage/

# Generate HTML report
reportgenerator -reports:"**/coverage.cobertura.xml" -targetdir:"coverage-report" -reporttypes:Html

Write-Host "Coverage report generated in coverage-report/index.html"
```

**Frontend coverage (update `package.json`):**
```json
"scripts": {
  "test:coverage": "vitest --coverage"
}
```

**Add to `.gitignore`:**
```
coverage/
coverage-report/
*.cobertura.xml
```

**Acceptance Criteria:**
- [ ] Coverage tools installed
- [ ] Coverage script generates report
- [ ] HTML report viewable in browser
- [ ] Coverage reports excluded from Git

**Dependencies:** T028, T029, T032, T033

**Deliverables:**
- `coverage.ps1`
- Updated `.gitignore`

---

### ✅ Checkpoint: US3 Complete

**Verification Criteria:**
- [ ] `dotnet test` runs all backend tests in <10s (unit) + <60s (integration)
- [ ] `npm test run` (in src/Web) runs all frontend tests in <10s
- [ ] All tests pass
- [ ] Test coverage reports generate successfully
- [ ] Coverage >80% for implemented features
- [ ] Testing documentation complete
- [ ] Example tests demonstrate patterns for team

**Deliverables:** Complete testing framework with examples and documentation

---

## Phase 6: User Story 4 - Deploying Changes (High/P2)

**Goal:** Enable automated deployments to staging after merging to main.

**Duration:** 10-12 hours

---

### T036 [US4] Create Dockerfile for API
**Owner:** DevOps/Backend Developer  
**Estimate:** 1 hour  
**Priority:** P2

**Description:** Create optimized Dockerfile for API deployment.

**Create `docker/Dockerfile.api`:**
```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /source

# Copy csproj and restore dependencies
COPY src/Api/*.csproj ./src/Api/
RUN dotnet restore src/Api/Api.csproj

# Copy everything else and build
COPY src/Api/. ./src/Api/
WORKDIR /source/src/Api
RUN dotnet publish -c Release -o /app --no-restore

# Build runtime image
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app ./

# Install curl for health checks
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:5000/health || exit 1

ENTRYPOINT ["dotnet", "Api.dll"]
```

**Acceptance Criteria:**
- [ ] Dockerfile builds successfully
- [ ] Multi-stage build minimizes image size
- [ ] Health check configured
- [ ] Image runs without errors
- [ ] API accessible from container

**Dependencies:** T006

**Deliverables:**
- `docker/Dockerfile.api`

---

### T037 [US4] Create Dockerfile for Frontend
**Owner:** DevOps/Frontend Developer  
**Estimate:** 1 hour  
**Priority:** P2

**Description:** Create optimized Dockerfile for frontend deployment.

**Create `docker/Dockerfile.web`:**
```dockerfile
FROM node:20-alpine AS build
WORKDIR /app

# Copy package files and install dependencies
COPY src/Web/package*.json ./
RUN npm ci

# Copy source and build
COPY src/Web/. ./
RUN npm run build

# Production image with nginx
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY docker/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
```

**Create `docker/nginx.conf`:**
```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # API proxy (for production without separate domain)
    location /api/ {
        proxy_pass http://api:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

**Acceptance Criteria:**
- [ ] Dockerfile builds successfully
- [ ] Multi-stage build minimizes image size
- [ ] Nginx serves static files
- [ ] Health check configured
- [ ] Frontend accessible from container

**Dependencies:** T007, T008

**Deliverables:**
- `docker/Dockerfile.web`
- `docker/nginx.conf`

---

### T038 [US4] Create Docker Compose Configuration
**Owner:** DevOps/Lead Developer  
**Estimate:** 1 hour  
**Priority:** P2

**Description:** Create docker-compose.yml for local multi-container testing.

**Create `docker/docker-compose.yml`:**
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: galactictycoons
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  api:
    build:
      context: ..
      dockerfile: docker/Dockerfile.api
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ConnectionStrings__DefaultConnection: "Host=postgres;Port=5432;Database=galactictycoons;Username=postgres;Password=postgres"
    ports:
      - "5000:5000"
    depends_on:
      postgres:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 5s
      retries: 3

  web:
    build:
      context: ..
      dockerfile: docker/Dockerfile.web
    ports:
      - "8080:80"
    depends_on:
      - api
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost/"]
      interval: 30s
      timeout: 3s
      retries: 3

volumes:
  postgres-data:
```

**Acceptance Criteria:**
- [ ] All services defined
- [ ] Health checks configured
- [ ] Dependencies specified
- [ ] `docker compose up` starts all services
- [ ] Application accessible at http://localhost:8080

**Dependencies:** T036, T037

**Deliverables:**
- `docker/docker-compose.yml`

---

### T039 [US4] Create GitHub Actions CI Workflow
**Owner:** DevOps/Lead Developer  
**Estimate:** 2 hours  
**Priority:** P2

**Description:** Create CI workflow to run tests and builds on PRs and pushes.

**Create `.github/workflows/ci.yml`:**
```yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Setup .NET
      uses: actions/setup-dotnet@v4
      with:
        dotnet-version: '10.0.x'
    
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '20'
    
    - name: Restore .NET dependencies
      run: dotnet restore
    
    - name: Build .NET
      run: dotnet build --no-restore --configuration Release
    
    - name: Run .NET unit tests
      run: dotnet test tests/Api.Tests/ --no-build --configuration Release --verbosity normal
    
    - name: Run .NET integration tests
      run: dotnet test tests/Api.IntegrationTests/ --no-build --configuration Release --verbosity normal
    
    - name: Install Node dependencies
      working-directory: ./src/Web
      run: npm ci
    
    - name: Lint frontend
      working-directory: ./src/Web
      run: npm run lint
    
    - name: Test frontend
      working-directory: ./src/Web
      run: npm test run
    
    - name: Build frontend
      working-directory: ./src/Web
      run: npm run build
    
    - name: Upload coverage reports
      uses: actions/upload-artifact@v4
      with:
        name: coverage-reports
        path: |
          tests/**/coverage.cobertura.xml
          src/Web/coverage/
```

**Acceptance Criteria:**
- [ ] CI runs on push to main
- [ ] CI runs on pull requests
- [ ] All tests execute in CI
- [ ] Build succeeds in CI
- [ ] CI completes in <5 minutes
- [ ] Failed CI blocks PR merge

**Dependencies:** T028-T035

**Deliverables:**
- `.github/workflows/ci.yml`

---

### T040 [US4] Create GitHub Actions Deploy Workflow
**Owner:** DevOps/Lead Developer  
**Estimate:** 2 hours  
**Priority:** P2

**Description:** Create deployment workflow for staging environment.

**Create `.github/workflows/deploy.yml`:**
```yaml
name: Deploy to Staging

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    needs: build-and-test  # Only deploy if tests pass
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Build Docker images
      run: |
        docker build -f docker/Dockerfile.api -t api:${{ github.sha }} .
        docker build -f docker/Dockerfile.web -t web:${{ github.sha }} .
    
    - name: Login to Container Registry
      # This step depends on chosen hosting platform
      # Example for Railway, Azure, etc. would go here
      run: echo "Container registry login would happen here"
    
    - name: Push images
      run: |
        echo "Pushing images to registry..."
        # docker push commands would go here
    
    - name: Deploy to staging
      run: |
        echo "Deploying to Railway/Azure/etc..."
        # Platform-specific deployment commands
    
    - name: Run smoke tests
      run: |
        echo "Running smoke tests against staging..."
        curl -f https://staging.galactictycoons.app/health || exit 1
    
    - name: Notify deployment status
      if: always()
      run: |
        echo "Notification would be sent to Slack/Discord"
```

**Note:** Actual deployment steps depend on chosen platform (Railway, Azure, etc.) and will be configured when platform is set up.

**Acceptance Criteria:**
- [ ] Deployment workflow created
- [ ] Builds Docker images
- [ ] Placeholder for platform-specific deployment
- [ ] Smoke tests after deployment
- [ ] Notifications configured

**Dependencies:** T036-T038

**Deliverables:**
- `.github/workflows/deploy.yml`

---

### T041 [US4] Create Deployment Documentation
**Owner:** Tech Writer/DevOps  
**Estimate:** 1.5 hours  
**Priority:** P2

**Description:** Document deployment procedures and troubleshooting.

**Create `docs/DEPLOYMENT.md`:**

```markdown
# Deployment Guide

## Local Deployment (Docker Compose)

### Start All Services

```bash
cd docker
docker compose up -d
```

### Stop All Services

```bash
docker compose down
```

### View Logs

```bash
docker compose logs -f
docker compose logs -f api  # API only
```

### Rebuild Images

```bash
docker compose build
docker compose up -d
```

## CI/CD Pipeline

### Continuous Integration

- Triggered on: Push to `main`, Pull Requests
- Steps:
  1. Build .NET projects
  2. Run unit tests
  3. Run integration tests
  4. Build frontend
  5. Run frontend tests and linting
- Duration: ~5 minutes
- Status: visible in GitHub PR

### Continuous Deployment

- Triggered on: Successful merge to `main`
- Target: Staging environment
- Steps:
  1. Build Docker images
  2. Push to container registry
  3. Deploy to Railway/Azure
  4. Run smoke tests
  5. Notify team
- Duration: ~10 minutes
- Rollback: Automatic on health check failure

## Staging Environment

**URL:** https://staging.galactictycoons.app
**Purpose:** Pre-production testing
**Database:** Managed PostgreSQL (Railway/Supabase)

### Accessing Logs

```bash
# Platform-specific commands here
railway logs  # If using Railway
az webapp log tail  # If using Azure
```

### Manual Deployment

```bash
# Build and push
docker build -f docker/Dockerfile.api -t api:latest .
docker build -f docker/Dockerfile.web -t web:latest .

# Deploy via platform CLI
railway up  # Railway
az webapp deploy  # Azure
```

## Troubleshooting

### Deployment Fails

1. Check CI/CD logs in GitHub Actions
2. Verify Docker images build locally
3. Check platform-specific logs
4. Verify environment variables configured
5. Check health endpoints

### Health Check Failures

```bash
# Check API health
curl https://staging.galactictycoons.app/health

# Check detailed readiness
curl https://staging.galactictycoons.app/health/ready
```

### Database Connection Issues

1. Verify connection string in platform configuration
2. Check database is running and accessible
3. Verify migrations applied
4. Check firewall rules (if applicable)

### Rollback Procedure

```bash
# Via platform CLI
railway rollback  # Railway
az webapp deployment slot swap  # Azure

# Or redeploy previous commit
git revert HEAD
git push origin main
```

## Production Deployment

**Note:** Production deployment will be configured in future sprint.

- Manual approval required
- Blue-green deployment strategy
- Database migration plan
- Monitoring and alerts configured
```

**Acceptance Criteria:**
- [ ] Local deployment documented
- [ ] CI/CD pipelines explained
- [ ] Troubleshooting guides provided
- [ ] Rollback procedure documented

**Dependencies:** T036-T040

**Deliverables:**
- `docs/DEPLOYMENT.md`

---

### T042 [US4] Configure Branch Protection Rules
**Owner:** DevOps/Lead Developer  
**Estimate:** 30 minutes  
**Priority:** P2

**Description:** Configure GitHub branch protection for main branch.

**Settings to Configure:**
- [ ] Require pull request reviews before merging
- [ ] Require status checks to pass (CI workflow)
- [ ] Require branches to be up to date before merging
- [ ] Require linear history
- [ ] Do not allow bypassing required pull requests
- [ ] Require signed commits (optional)

**Documentation:**
Add to `CONTRIBUTING.md`:
```markdown
## Branch Protection

The `main` branch is protected with the following rules:
- All changes must go through pull requests
- Pull requests must have at least 1 approval
- CI checks must pass
- Branch must be up-to-date with main before merging

Direct pushes to `main` are not allowed.
```

**Acceptance Criteria:**
- [ ] Branch protection configured in GitHub settings
- [ ] Direct pushes to main blocked
- [ ] Failed CI blocks merge
- [ ] Rules documented in CONTRIBUTING.md

**Dependencies:** T039

**Deliverables:**
- GitHub branch protection configuration
- Updated `CONTRIBUTING.md`

---

### ✅ Checkpoint: US4 Complete

**Verification Criteria:**
- [ ] Docker containers build successfully
- [ ] `docker compose up` starts all services
- [ ] Application accessible via Docker Compose
- [ ] CI workflow runs on PR creation
- [ ] CI fails if tests fail
- [ ] CI passes for valid changes
- [ ] Deployment workflow exists (with placeholders)
- [ ] Branch protection prevents direct pushes to main
- [ ] Deployment documentation complete

**Deliverables:** Complete CI/CD pipeline with Docker containerization

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose:** Final touches and cross-cutting improvements.

**Duration:** 6-8 hours

---

### T043 [Polish] Add Logging Configuration
**Owner:** Backend Developer  
**Estimate:** 1 hour  
**Priority:** P2

**Description:** Configure structured logging with Serilog.

**Update `src/Api/Program.cs`:**
```csharp
using Serilog;

// Configure Serilog
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .WriteTo.File("logs/api-.log", rollingInterval: RollingInterval.Day)
    .Enrich.FromLogContext()
    .Enrich.WithProperty("Application", "GalacticTycoonsManager.Api")
    .CreateLogger();

builder.Host.UseSerilog();

// ... rest of Program.cs

app.MapGet("/", () => "Galactic Tycoons Manager API - v1.0.0");

try
{
    Log.Information("Starting Galactic Tycoons Manager API");
    app.Run();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Application terminated unexpectedly");
}
finally
{
    Log.CloseAndFlush();
}
```

**Add to `.gitignore`:**
```
logs/
*.log
```

**Acceptance Criteria:**
- [ ] Serilog configured
- [ ] Logs written to console and file
- [ ] Structured logging with context
- [ ] Log files excluded from Git

**Dependencies:** T006

**Deliverables:**
- Updated `src/Api/Program.cs`
- Updated `.gitignore`

---

### T044 [Polish] Add Error Handling Middleware
**Owner:** Backend Developer  
**Estimate:** 1 hour  
**Priority:** P2

**Description:** Implement global error handling middleware.

**Create `src/Api/Middleware/ErrorHandlingMiddleware.cs`:**
```csharp
using System.Net;
using System.Text.Json;

namespace Api.Middleware;

public class ErrorHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ErrorHandlingMiddleware> _logger;

    public ErrorHandlingMiddleware(RequestDelegate next, ILogger<ErrorHandlingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Unhandled exception occurred");
            await HandleExceptionAsync(context, ex);
        }
    }

    private static Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        var code = HttpStatusCode.InternalServerError;
        var result = JsonSerializer.Serialize(new
        {
            error = new
            {
                code = "INTERNAL_ERROR",
                message = "An unexpected error occurred. Please try again later.",
                details = exception.Message  // Remove in production
            },
            metadata = new
            {
                timestamp = DateTimeOffset.UtcNow,
                request_id = context.TraceIdentifier
            }
        });

        context.Response.ContentType = "application/json";
        context.Response.StatusCode = (int)code;
        return context.Response.WriteAsync(result);
    }
}

public static class ErrorHandlingMiddlewareExtensions
{
    public static IApplicationBuilder UseErrorHandling(this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<ErrorHandlingMiddleware>();
    }
}
```

**Register in `Program.cs`:**
```csharp
app.UseErrorHandling();
```

**Acceptance Criteria:**
- [ ] Middleware catches unhandled exceptions
- [ ] Returns consistent error format
- [ ] Logs errors with context
- [ ] Returns proper HTTP status codes

**Dependencies:** T006, T043

**Deliverables:**
- `src/Api/Middleware/ErrorHandlingMiddleware.cs`
- Updated `src/Api/Program.cs`

---

### T045 [Polish] Add API Versioning
**Owner:** Backend Developer  
**Estimate:** 45 minutes  
**Priority:** P2

**Description:** Implement API versioning for future compatibility.

**Install:**
```bash
cd src/Api
dotnet add package Asp.Versioning.Mvc
```

**Update `Program.cs`:**
```csharp
using Asp.Versioning;

builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
    options.ApiVersionReader = new UrlSegmentApiVersionReader();
});

builder.Services.AddVersionedApiExplorer(options =>
{
    options.GroupNameFormat = "'v'VVV";
    options.SubstituteApiVersionInUrl = true;
});
```

**Update controller routes:**
```csharp
[ApiController]
[ApiVersion("1.0")]
[Route("api/v{version:apiVersion}/[controller]")]
public class ConfigurationController : ControllerBase
```

**Acceptance Criteria:**
- [ ] API versioning configured
- [ ] Routes include version (e.g., `/api/v1/configuration`)
- [ ] Swagger shows version
- [ ] Future versions can coexist

**Dependencies:** T006

**Deliverables:**
- Updated `src/Api/Program.cs`
- Updated controller routes

---

### T046 [Polish] Add CORS Configuration
**Owner:** Backend Developer  
**Estimate:** 30 minutes  
**Priority:** P2

**Description:** Configure CORS for frontend-backend communication.

**Update `Program.cs`:**
```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("DevelopmentPolicy", policy =>
    {
        policy.WithOrigins("http://localhost:5173", "http://localhost:3000")
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials();
    });

    options.AddPolicy("ProductionPolicy", policy =>
    {
        policy.WithOrigins("https://galactictycoons.app", "https://www.galactictycoons.app")
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials();
    });
});

// Use appropriate policy based on environment
app.UseCors(builder.Environment.IsDevelopment() ? "DevelopmentPolicy" : "ProductionPolicy");
```

**Acceptance Criteria:**
- [ ] CORS configured for development
- [ ] CORS configured for production
- [ ] Environment-specific policies
- [ ] Frontend can call API without CORS errors

**Dependencies:** T006

**Deliverables:**
- Updated `src/Api/Program.cs`

---

### T047 [Polish] Create Component Library Documentation
**Owner:** Frontend Developer  
**Estimate:** 1 hour  
**Priority:** P2

**Description:** Document shadcn/ui components and usage patterns.

**Create `src/Web/src/components/README.md`:**
```markdown
# Component Library

This project uses [shadcn/ui](https://ui.shadcn.com/) with Tailwind CSS.

## Philosophy

Components are copied into your codebase (not installed as dependencies), giving you full control to customize them.

## Adding Components

```bash
npx shadcn-ui@latest add button
npx shadcn-ui@latest add table
npx shadcn-ui@latest add card
```

## Available Components

Check [shadcn/ui docs](https://ui.shadcn.com/docs/components) for full list.

### Commonly Used

- `button` - Buttons with variants
- `card` - Container component
- `table` - Data tables
- `form` - Form components
- `dialog` - Modals
- `dropdown-menu` - Dropdowns
- `toast` - Notifications

## Usage Example

```tsx
import { Button } from "@/components/ui/button";
import { Card, CardHeader, CardTitle, CardContent } from "@/components/ui/card";

export function Example() {
  return (
    <Card>
      <CardHeader>
        <CardTitle>Title</CardTitle>
      </CardHeader>
      <CardContent>
        <Button onClick={() => console.log('clicked')}>
          Click Me
        </Button>
      </CardContent>
    </Card>
  );
}
```

## Customization

All components are in `src/components/ui/`. Edit them directly to match design needs.

## Theming

Theme configuration is in `tailwind.config.js` and `src/index.css`.
```

**Acceptance Criteria:**
- [ ] Component usage documented
- [ ] Examples provided
- [ ] Customization explained
- [ ] Links to official docs

**Dependencies:** T008

**Deliverables:**
- `src/Web/src/components/README.md`

---

### T048 [Polish] Add Environment-Specific Configurations
**Owner:** DevOps/Lead Developer  
**Estimate:** 1 hour  
**Priority:** P2

**Description:** Create environment-specific configuration files.

**Create `src/Api/appsettings.Development.json`:**
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Information"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=galactictycoons;Username=postgres;Password=postgres"
  }
}
```

**Create `src/Api/appsettings.Production.json`:**
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Error"
    }
  },
  "AllowedHosts": "*.galactictycoons.app",
  "ConnectionStrings": {
    "DefaultConnection": "${DATABASE_URL}"
  }
}
```

**Acceptance Criteria:**
- [ ] Development settings configured
- [ ] Production settings configured
- [ ] Connection strings environment-specific
- [ ] Logging levels appropriate per environment

**Dependencies:** T006, T009

**Deliverables:**
- `src/Api/appsettings.Development.json`
- `src/Api/appsettings.Production.json`

---

### T049 [Polish] Final Documentation Review and Updates
**Owner:** Tech Writer/Lead Developer  
**Estimate:** 1.5 hours  
**Priority:** P2

**Description:** Review and update all documentation for consistency and completeness.

**Tasks:**
1. Review README.md for accuracy
2. Verify all commands work as documented
3. Update CONTRIBUTING.md with latest workflows
4. Ensure ARCHITECTURE.md reflects current state
5. Check DEVELOPMENT.md for completeness
6. Verify DEPLOYMENT.md has correct procedures
7. Update all code examples
8. Fix broken links
9. Add table of contents where helpful
10. Ensure consistent formatting

**Acceptance Criteria:**
- [ ] All documentation reviewed
- [ ] All commands verified
- [ ] No broken links
- [ ] Consistent formatting
- [ ] Up-to-date with current implementation

**Dependencies:** All previous tasks

**Deliverables:**
- Updated documentation files

---

### ✅ Final Checkpoint: All User Stories Complete

**Verification Criteria:**

**US1: First-Time Setup**
- [ ] New developer setup completes in <10 minutes
- [ ] All prerequisites documented
- [ ] Verification script passes

**US2: Daily Development Workflow**
- [ ] Hot-reload works (frontend <1s, backend <5s)
- [ ] Linting and formatting configured
- [ ] Configuration API working
- [ ] Development workflow documented

**US3: Running Tests**
- [ ] All tests pass
- [ ] Unit tests <10s, integration tests <60s
- [ ] Coverage reports generate
- [ ] Testing documented

**US4: Deploying Changes**
- [ ] CI pipeline runs and passes
- [ ] Docker containers build and run
- [ ] Deployment workflow exists
- [ ] Branch protection configured

**Polish:**
- [ ] Logging configured
- [ ] Error handling implemented
- [ ] API versioning working
- [ ] CORS configured
- [ ] All documentation complete

---

## Task Summary

### Total Tasks: 49

**By Phase:**
- Phase 1 (Setup): 3 tasks
- Phase 2 (Foundation): 8 tasks
- Phase 3 (US1 - First-Time Setup): 7 tasks
- Phase 4 (US2 - Daily Development): 9 tasks
- Phase 5 (US3 - Running Tests): 8 tasks
- Phase 6 (US4 - Deploying Changes): 7 tasks
- Phase 7 (Polish): 7 tasks

**By Priority:**
- P0 (Blocker): 11 tasks
- P1 (Critical): 16 tasks
- P2 (High): 22 tasks

**Estimated Time:**
- Phase 1: 2-3 hours
- Phase 2: 6-8 hours
- Phase 3: 8-10 hours
- Phase 4: 10-12 hours
- Phase 5: 12-15 hours
- Phase 6: 10-12 hours
- Phase 7: 6-8 hours
- **Total: 54-68 hours (approximately 2 weeks)**

## Parallel Execution Opportunities

### Phase 2 (Foundation) - After T005
- [P] T006 (API Project) + T007 (Frontend Project)
- [P] T008 (Tailwind/shadcn) after T007
- [P] T009 (Database Context) after T006

### Phase 3 (US1) - After T011
- [P] T012 (Vite Proxy) + T013 (Health Endpoints) + T014 (README)
- [P] T015 (CONTRIBUTING) + T016 (ARCHITECTURE)
- [P] T017 (Seed Data) + T018 (Verification Script)

### Phase 4 (US2) - After T018
- [P] T019 (Backend Hot-Reload) + T020 (Frontend Hot-Reload)
- [P] T021 (ESLint) + T022 (Prettier) + T023 (dotnet-format)
- [P] T025 (Configuration API) + T026 (API Client)

### Phase 5 (US3) - After T027
- [P] T028 (Backend Unit Tests) + T030 (Integration Tests) + T032 (Frontend Tests)
- [P] T029 (Example Unit Tests) + T031 (Example Integration Tests) + T033 (Example Frontend Tests)

### Phase 6 (US4) - After T035
- [P] T036 (API Dockerfile) + T037 (Web Dockerfile)
- [P] T039 (CI Workflow) + T040 (Deploy Workflow) + T041 (Docs)

### Phase 7 (Polish) - After T042
- [P] T043 (Logging) + T044 (Error Handling) + T045 (API Versioning) + T046 (CORS)
- [P] T047 (Component Docs) + T048 (Environment Configs)

## Dependencies Visualization

```
T001 (Init Repo)
  ↓
T002 (Config Files)
  ↓
T003 (Solution File)
  ├→ T004 (Aspire Workload)
  │    ↓
  │  T005 (AppHost)
  │
  ├→ T006 (API Project) ──→ T009 (DbContext) ──→ T011 (Migrations)
  │                                                   ↓
  └→ T007 (Frontend) ──→ T008 (Tailwind)          T010 (Aspire Config)
                                                      ↓
                                            [US1 Tasks: T012-T018]
                                                      ↓
                                            [US2 Tasks: T019-T027]
                                                      ↓
                                            [US3 Tasks: T028-T035]
                                                      ↓
                                            [US4 Tasks: T036-T042]
                                                      ↓
                                            [Polish: T043-T049]
```

## Implementation Strategy

### Week 1: Foundation + US1 + US2
- Days 1-2: Setup and Foundation (T001-T011)
- Days 3-4: US1 - First-Time Setup (T012-T018)
- Day 5: US2 - Daily Development (T019-T024)

### Week 2: US2 + US3 + US4 + Polish
- Days 6-7: US2 continued + US3 start (T025-T031)
- Days 8-9: US3 + US4 (T032-T040)
- Day 10: US4 + Polish (T041-T049)

### MVP Scope
Minimum viable product includes:
- Phase 1: Setup
- Phase 2: Foundation
- Phase 3: US1 (First-Time Setup)
- Essential from US2: T019-T024 (Hot-reload and tooling)

This provides a working local development environment that new developers can use immediately.

---

*This task list follows the Galactic Tycoons Manager Constitution v1.0.0*  
*Tasks organized by user story for independent implementation and testing*  
*Estimated 2-week timeline with parallel execution opportunities identified*

