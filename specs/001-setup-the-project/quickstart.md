# Quickstart Guide - Development Environment Setup

**Created:** 2025-10-07  
**Target Audience:** Developers  
**Estimated Time:** 10 minutes

## Overview

This guide will walk you through setting up the complete Galactic Tycoons Manager development environment on your local machine. By the end, you'll have a running application with hot-reload capabilities for both frontend and backend.

---

## Prerequisites Checklist

Before starting, ensure you have these tools installed:

### Required

- [ ] **.NET 10 SDK** (version 10.0.x RC or later)
  - Download: https://dotnet.microsoft.com/download/dotnet/10.0
  - Verify: `dotnet --version`
  - Expected: `10.0.x` or higher (RC builds are acceptable)
  - Note: .NET 8 SDK also works if you prefer LTS stability

- [ ] **Node.js** (version 20.x LTS or later)
  - Download: https://nodejs.org/
  - Verify: `node --version` and `npm --version`
  - Expected: Node `v20.x.x` or higher, npm `10.x.x` or higher

- [ ] **Docker Desktop** (for PostgreSQL)
  - Download: https://www.docker.com/products/docker-desktop
  - Verify: `docker --version`
  - Expected: Docker `20.x.x` or higher
  - **Important:** Docker Desktop must be running

- [ ] **Git** (for version control)
  - Download: https://git-scm.com/
  - Verify: `git --version`
  - Expected: Git `2.30.x` or higher

### Optional (Recommended)

- [ ] **Visual Studio Code** or **Visual Studio 2022**
  - VS Code: https://code.visualstudio.com/
  - Visual Studio: https://visualstudio.microsoft.com/

- [ ] **Visual Studio Code Extensions** (if using VS Code):
  - C# Dev Kit
  - ESLint
  - Prettier
  - Tailwind CSS IntelliSense

---

## Quick Setup (TL;DR)

For experienced developers who just want the commands:

```bash
# 1. Clone repository
git clone https://github.com/FelixSab/GalacticTycoonsManager.git
cd GalacticTycoonsManager

# 2. Install .NET Aspire workload
dotnet workload install aspire

# 3. Restore .NET dependencies
dotnet restore

# 4. Install Node.js dependencies
cd src/Web
npm install
cd ../..

# 5. Run application (starts all services via Aspire)
dotnet run --project src/AppHost

# 6. Open browser
# - Frontend: http://localhost:5173
# - API: http://localhost:5000/swagger
# - Aspire Dashboard: http://localhost:15888
```

---

## Detailed Step-by-Step Instructions

### Step 1: Clone the Repository

```bash
git clone https://github.com/FelixSab/GalacticTycoonsManager.git
cd GalacticTycoonsManager
```

**Verify:**
- You should see directories: `.specify/`, `specs/`, `README.md`, etc.

---

### Step 2: Install .NET Aspire Workload

Aspire provides orchestration for running multiple services (API, database, frontend) with a single command.

```bash
dotnet workload install aspire
```

**Expected Output:**
```
Successfully installed workload aspire
```

**Troubleshooting:**
- If you see "workload already installed", that's fine - skip to next step
- If you get permission errors on Linux/Mac, try `sudo dotnet workload install aspire`

---

### Step 3: Restore .NET Dependencies

```bash
dotnet restore
```

**Expected Output:**
```
Restore succeeded.
```

**What this does:**
- Downloads NuGet packages (Entity Framework Core, ASP.NET Core, etc.)
- Resolves project dependencies
- Prepares projects for building

---

### Step 4: Install Node.js Dependencies

```bash
cd src/Web
npm install
cd ../..
```

**Expected Output:**
```
added 1234 packages in 30s
```

**What this does:**
- Installs React, Vite, Tailwind CSS, shadcn/ui dependencies
- Sets up frontend build tooling

**Troubleshooting:**
- If you see `EACCES` permission errors, don't use `sudo npm install`
- Instead, configure npm to use a user-owned directory: https://docs.npmjs.com/resolving-eacces-permissions-errors

---

### Step 5: Start Docker Desktop

**Windows/Mac:**
- Open Docker Desktop application
- Wait for "Docker is running" status
- Verify with: `docker ps` (should show list of running containers, even if empty)

**Linux:**
```bash
sudo systemctl start docker
```

**Why:** Aspire will start a PostgreSQL container automatically, but Docker must be running first.

---

### Step 6: Run the Application

This single command starts everything:

```bash
dotnet run --project src/AppHost
```

**What Happens:**
1. Aspire AppHost starts
2. PostgreSQL container is pulled and started (first time only, ~30 seconds)
3. ASP.NET Core API starts and connects to PostgreSQL
4. React (Vite) development server starts
5. Services discover each other automatically

**Expected Output:**
```
info: Aspire.Hosting.DistributedApplication[0]
      Aspire app host listening on: http://localhost:15888
info: Aspire.Hosting.Postgres[0]
      PostgreSQL container starting...
info: Aspire.Hosting.Postgres[0]
      PostgreSQL container started on port 5432
info: Projects.Api[0]
      Now listening on: http://localhost:5000
info: NpmApp.web[0]
      Local:   http://localhost:5173/
```

**Troubleshooting:**
- **Port already in use:** Another app is using 5000 or 5173
  - Solution: Stop the conflicting app or change ports in `src/AppHost/Program.cs`
- **Docker not found:** Docker Desktop isn't running
  - Solution: Start Docker Desktop and wait 30 seconds
- **Permission denied:** Docker socket requires permissions (Linux)
  - Solution: Add user to docker group: `sudo usermod -aG docker $USER` (log out/in)
- **.NET 10 RC issues:** If you encounter RC-specific bugs
  - Solution: Install .NET 8 LTS as fallback: https://dotnet.microsoft.com/download/dotnet/8.0

---

### Step 7: Verify Everything is Running

Open these URLs in your browser:

#### 1. Aspire Dashboard (Service Overview)
**URL:** http://localhost:15888

**What you'll see:**
- List of all services (postgres, api, web)
- Service status (green = healthy)
- Logs, traces, and metrics in real-time

**Verify:**
- All services show "Running" status
- No red errors in logs

#### 2. Frontend (React App)
**URL:** http://localhost:5173

**What you'll see:**
- Galactic Tycoons Manager homepage
- UI components styled with Tailwind CSS

**Verify:**
- Page loads without errors
- No console errors in browser DevTools (F12)

#### 3. Backend API (Swagger)
**URL:** http://localhost:5000/swagger

**What you'll see:**
- Interactive API documentation
- List of available endpoints (/health, /api/v1/configuration, etc.)

**Verify:**
- Try the `/health` endpoint (click "Try it out" → "Execute")
- Response should be `{"status":"Healthy",...}`

#### 4. Database (via Aspire Dashboard)
**In Aspire Dashboard** (http://localhost:15888):
- Click "postgres" in the services list
- Click "Logs" tab
- You should see PostgreSQL startup messages

---

### Step 8: Test Hot-Reload

Hot-reload means your code changes appear instantly without restarting the server.

#### Frontend Hot-Reload Test

1. Open `src/Web/src/App.tsx` in your editor
2. Change some text (e.g., the title)
3. Save the file
4. Switch to browser (http://localhost:5173)
5. **Expected:** Change appears within 1 second

#### Backend Hot-Reload Test

1. Open `src/Api/Controllers/HealthController.cs`
2. Change the response message
3. Save the file
4. Wait 5 seconds for rebuild
5. Refresh http://localhost:5000/health
6. **Expected:** New message appears

---

### Step 9: Run Tests

Verify the test suite works:

```bash
# Run all tests
dotnet test

# Run only unit tests (fast)
dotnet test --filter Category=Unit

# Run with coverage
dotnet test --collect:"XPlat Code Coverage"
```

**Expected Output:**
```
Passed!  - Failed:     0, Passed:    12, Skipped:     0, Total:    12
```

---

## Common Development Tasks

### Starting the Application (After Initial Setup)

```bash
dotnet run --project src/AppHost
```

### Stopping the Application

Press `Ctrl+C` in the terminal where Aspire is running.

### Viewing Logs

**All Services:** Aspire Dashboard → http://localhost:15888 → Logs tab

**API Only:**
```bash
dotnet run --project src/Api
```

**Frontend Only:**
```bash
cd src/Web
npm run dev
```

### Database Migrations

**Create a new migration:**
```bash
dotnet ef migrations add MigrationName --project src/Api
```

**Apply migrations:**
```bash
dotnet ef database update --project src/Api
```

**Rollback migration:**
```bash
dotnet ef database update PreviousMigrationName --project src/Api
```

### Adding shadcn/ui Components

```bash
cd src/Web
npx shadcn-ui@latest add button
npx shadcn-ui@latest add table
# ... etc
```

### Linting & Formatting

**Frontend:**
```bash
cd src/Web
npm run lint        # Check for issues
npm run format      # Auto-fix formatting
```

**Backend:**
```bash
dotnet format       # Auto-format C# code
```

### Building for Production

```bash
# Build frontend
cd src/Web
npm run build

# Build API
dotnet build --configuration Release
```

---

## Project Structure Tour

```
GalacticTycoonsManager/
│
├── src/
│   ├── AppHost/              # .NET Aspire orchestration
│   │   └── Program.cs        # Service configuration
│   │
│   ├── Api/                  # ASP.NET Core backend
│   │   ├── Controllers/      # API endpoints
│   │   ├── Data/             # EF Core DbContext & migrations
│   │   ├── Models/           # Domain models
│   │   └── Program.cs        # API startup
│   │
│   └── Web/                  # React frontend
│       ├── src/
│       │   ├── components/   # React components
│       │   ├── lib/          # Utilities
│       │   ├── App.tsx       # Root component
│       │   └── main.tsx      # Entry point
│       └── vite.config.ts    # Build configuration
│
├── tests/
│   ├── Api.Tests/            # Unit tests
│   └── Api.IntegrationTests/ # Integration tests
│
├── .specify/                 # Project governance
│   ├── memory/
│   │   └── constitution.md   # Project principles
│   └── templates/            # Document templates
│
└── specs/                    # Feature specifications
    └── 001-setup-the-project/
        ├── spec.md           # Requirements
        ├── plan.md           # Implementation plan
        ├── research.md       # Technology decisions
        └── data-model.md     # Database schema
```

---

## Troubleshooting

### Issue: Port 5000 Already in Use

**Symptoms:**
```
Failed to bind to address http://localhost:5000: address already in use
```

**Solution:**
```bash
# Find what's using the port
# Windows:
netstat -ano | findstr :5000

# Mac/Linux:
lsof -i :5000

# Kill the process or change the port in src/AppHost/Program.cs
```

### Issue: Docker PostgreSQL Won't Start

**Symptoms:**
```
Error: Cannot connect to Docker daemon
```

**Solution:**
1. Ensure Docker Desktop is running
2. Wait 30 seconds for Docker to fully start
3. Verify with: `docker ps`
4. Restart Docker Desktop if needed

### Issue: npm install Fails

**Symptoms:**
```
EACCES: permission denied
```

**Solution:**
Don't use `sudo`. Instead:
```bash
# Configure npm to use user-owned directory
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### Issue: Entity Framework Migrations Fail

**Symptoms:**
```
Unable to create migration: No DbContext found
```

**Solution:**
```bash
# Specify the project explicitly
dotnet ef migrations add MigrationName --project src/Api --startup-project src/Api
```

### Issue: Hot-Reload Not Working

**Frontend:**
- Hard refresh browser: `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (Mac)
- Check Vite output for errors
- Verify file is saved (some editors have autosave delays)

**Backend:**
- ASP.NET Core hot-reload requires .NET 8+
- Check `dotnet --version` is 10.x or higher (8.x also works)
- Some changes (like adding new files) require manual restart
- If using .NET 10 RC and encountering hot-reload issues, this is a known RC limitation

---

## Next Steps

Now that your environment is set up:

1. **Read the Architecture:** `docs/ARCHITECTURE.md`
2. **Review the Constitution:** `.specify/memory/constitution.md`
3. **Pick a Task:** Check GitHub Issues or `.specify/tasks/` for available work
4. **Make Your First Contribution:** See `CONTRIBUTING.md`

---

## Getting Help

- **Documentation:** Check `docs/` directory
- **Architecture Questions:** Read `.specify/specs/` for design decisions
- **Bugs:** Open a GitHub Issue
- **Setup Problems:** Check Troubleshooting section above

---

## Verification Checklist

Before starting development, verify:

- [ ] Aspire Dashboard loads (http://localhost:15888)
- [ ] All services show "Running" status in Aspire
- [ ] Frontend loads (http://localhost:5173)
- [ ] Backend API responds (http://localhost:5000/health)
- [ ] Hot-reload works for both frontend and backend
- [ ] Tests pass (`dotnet test`)
- [ ] No errors in Aspire Dashboard logs

**If all checkboxes are ticked, you're ready to develop!** 🎉

---

*This quickstart guide follows the Galactic Tycoons Manager Constitution v1.0.0*  
*Setup time target: <10 minutes (P1: Speed to Market compliance)*

