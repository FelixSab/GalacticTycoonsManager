# .specify Directory

This directory contains the project governance framework and structured workflow templates for the Galactic Tycoons Manager project.

## Directory Structure

```
.specify/
├── memory/                      # Persistent project knowledge
│   └── constitution.md          # Project principles and governance (v1.0.0)
├── templates/                   # Reusable document templates
│   ├── plan-template.md         # Strategic planning template
│   ├── spec-template.md         # Feature specification template
│   ├── tasks-template.md        # Implementation task list template
│   └── commands/                # Workflow command definitions
│       ├── constitution.md      # Constitution update workflow
│       ├── plan.md              # Plan creation workflow
│       ├── spec.md              # Specification creation workflow
│       └── tasks.md             # Task list generation workflow
├── plans/                       # Strategic feature plans
├── specs/                       # Detailed feature specifications
└── tasks/                       # Implementation task lists
```

## What This System Does

The `.specify` system provides a structured, principle-driven workflow for:

1. **Governance:** Constitution defines immutable principles that guide all decisions
2. **Planning:** Transform ideas into strategic plans with scope and success metrics
3. **Specification:** Convert plans into detailed, implementable specifications
4. **Execution:** Break specs into atomic, actionable tasks with dependencies

## The Workflow

### 1. Constitution (Foundation)

**File:** `memory/constitution.md`  
**Purpose:** Define the unchanging principles that govern the project

The constitution contains:
- 5 core principles (Speed to Market, Data Accuracy, Real-Time Responsiveness, User-Centric Design, Extensibility)
- Governance procedures
- Amendment process
- Conflict resolution hierarchy

**When to update:** When principles need amendment (rare) or to add new governance rules

### 2. Plans (Strategy)

**Location:** `plans/[feature-name].md`  
**Purpose:** Strategic thinking about features before diving into details

Plans answer:
- What user problem are we solving?
- What's the MVP vs. post-MVP scope?
- How do we measure success?
- What's the high-level technical approach?
- What are the risks and dependencies?

**When to create:** At the start of any significant feature or initiative

**Command:** Use the `plan` command workflow defined in `templates/commands/plan.md`

### 3. Specifications (Design)

**Location:** `specs/[feature-name]-spec.md`  
**Purpose:** Detailed design of how a feature will work

Specs answer:
- Exact functional and non-functional requirements
- UI/UX details with mockups
- API contracts and data schemas
- Business logic and algorithms
- Testing strategy
- Deployment approach

**When to create:** After a plan is approved and before implementation begins

**Command:** Use the `spec` command workflow defined in `templates/commands/spec.md`

### 4. Tasks (Execution)

**Location:** `tasks/[feature-name]-tasks.md`  
**Purpose:** Actionable, atomic tasks for implementation

Tasks provide:
- Checklist of 2-8 hour tasks
- Dependencies between tasks
- Priority levels
- Time estimates
- Acceptance criteria

**When to create:** After a spec is complete and team is ready to implement

**Command:** Use the `tasks` command workflow defined in `templates/commands/tasks.md`

## Example: Building a Profit Calculator

### Step 1: Create a Plan
```
User idea: "I want to see which recipes are most profitable"
    ↓
Create: plans/profit-calculator.md
    ↓
Defines:
  - User problem: Can't easily compare recipe profitability
  - MVP scope: Display profit/hour for all recipes with current prices
  - Success metric: Users identify top 3 recipes in <30 seconds
  - Tech approach: Backend calculation service, real-time price polling
```

### Step 2: Write a Specification
```
From plan → Create: specs/profit-calculator-spec.md
    ↓
Defines:
  - FR-1: Display recipe list with profit/hour calculation
  - FR-2: Update in real-time when prices change
  - NFR-1: Calculations accurate within 0.1%
  - NFR-2: Page load <2s, update latency <2s
  - API: GET /api/v1/recipes/profitability
  - Formula: (output_price × output_qty - Σ(input_price × input_qty)) / time
  - UI mockup: Sortable table with recipe name, profit/hour, inputs, outputs
```

### Step 3: Generate Tasks
```
From spec → Create: tasks/profit-calculator-tasks.md
    ↓
Generates:
  - [DATA] Define recipe data model (4h, P0)
  - [ARCH] Create /api/v1/recipes endpoint (5h, P0)
  - [CORE] Implement profit calculation (6h, P0)
  - [DATA] Unit tests for calculations (5h, P0)
  - [UX] Build recipe table component (6h, P0)
  - [PERF] Add caching layer (6h, P1)
  - [TEST] Integration tests (6h, P1)
  - [DEPLOY] Deploy to production (4h, P1)
  ... 30+ more tasks with dependencies and priorities
```

### Step 4: Implement
```
Teams work through task list:
  ✅ Check off completed tasks
  ⏳ Track progress
  🚧 Identify blockers
  📊 Monitor estimates vs. actuals
```

## Benefits of This System

### For Developers
- **Clarity:** Know exactly what to build and why
- **Focus:** Tasks are small and achievable
- **Autonomy:** All decisions trace back to principles
- **Quality:** Testing and validation built into every spec

### For Product Owners
- **Alignment:** Features explicitly tied to principles
- **Transparency:** Progress visible through task completion
- **Trade-offs:** Clear framework for evaluating competing priorities
- **Consistency:** All features follow the same planning process

### For the Project
- **Maintainability:** Future developers understand decision rationale
- **Scalability:** Process works for 1 person or 100 people
- **Adaptability:** Constitution can evolve as project needs change
- **Documentation:** Plans/specs/tasks form natural documentation

## Quick Reference

### Creating a New Feature

1. **Idea Phase:** Understand user problem
2. **Planning:** `Use plan command → plans/[name].md`
3. **Design:** `Use spec command → specs/[name]-spec.md`
4. **Execution:** `Use tasks command → tasks/[name]-tasks.md`
5. **Implementation:** Work through tasks, check off completed
6. **Retrospective:** Update constitution if principles need refinement

### Amending the Constitution

1. **Proposal:** Document proposed change with rationale
2. **Discussion:** Allow appropriate time for review (48h patch, 7d major)
3. **Approval:** Consensus from maintainers
4. **Update:** `Use constitution command → memory/constitution.md`
5. **Propagate:** Update all dependent templates and docs
6. **Communicate:** Announce change to team

### Principle Application

Every decision should reference principles:

**Example:** "Should we add this feature?"
- P1 (Speed): Does it fit MVP timeline?
- P2 (Accuracy): Can we validate the data?
- P3 (Performance): Will it maintain responsiveness?
- P4 (User-Centric): Does it solve a user decision problem?
- P5 (Extensibility): Does it block future enhancements?

If a feature violates a principle, either:
1. Modify the feature to comply
2. Defer the feature
3. If truly necessary, propose a constitutional amendment

## Command Workflows

Each command file in `templates/commands/` defines a specific workflow:

- **constitution.md:** Update project principles and governance
- **plan.md:** Create strategic feature plans
- **spec.md:** Generate detailed specifications
- **tasks.md:** Break specs into actionable tasks

These commands are designed to be executed by AI assistants or followed manually. They ensure consistency and completeness across all project artifacts.

## Best Practices

### DO:
✅ Create a plan before writing code  
✅ Reference constitution principles in every document  
✅ Break large tasks into 2-8 hour chunks  
✅ Update documents when requirements change  
✅ Use the templates consistently  
✅ Link related documents (plan → spec → tasks)  

### DON'T:
❌ Skip the planning phase for "small" features  
❌ Leave placeholders in completed documents  
❌ Create tasks that span multiple days  
❌ Ignore principle conflicts without documentation  
❌ Create new document formats (use templates)  
❌ Let documents become stale (update or archive)  

## Maintenance

### Regular Reviews
- **Monthly:** Review open plans/specs/tasks, archive completed
- **Quarterly:** Constitution compliance review
- **Annually:** Major constitution review and amendment cycle

### Document Lifecycle
- **Draft:** Initial creation, under review
- **Approved:** Reviewed and ready for implementation
- **In Progress:** Active implementation
- **Completed:** Implementation finished, moved to archive
- **Archived:** Historical reference, no longer active

### Archiving
When features are complete:
1. Mark plan/spec/tasks as "Completed"
2. Move to appropriate archive directory
3. Keep for historical reference and learning

## Getting Help

### For New Contributors
1. Read `memory/constitution.md` first
2. Review 1-2 completed plan/spec/task sets as examples
3. Start with small tasks to learn the system
4. Ask questions referencing specific principles

### For Questions
- "Should I do X?" → Check constitution principles
- "How do I document Y?" → Use appropriate template
- "What's the priority of Z?" → Refer to principle hierarchy

---

*This system is designed to scale from solo projects to large teams. Start simple, grow as needed.*

**Version:** 1.0.0 (aligned with Constitution v1.0.0)  
**Last Updated:** 2025-10-07

