---
description: Generate an actionable task list from a specification or plan
---

## User Input

```text
{user_input}
```

## Outline

You are creating a detailed, actionable task list for implementing a feature in the Galactic Tycoons Manager project.

Follow this execution flow:

### 1. Identify the source
- If user references a spec: Read `.specify/specs/[feature-slug]-spec.md`
- If only a plan exists: Read `.specify/plans/[feature-slug].md`
- If starting from scratch: Extract requirements from user input

### 2. Load required context
- Read `.specify/templates/tasks-template.md` (structural guide)
- Read `.specify/memory/constitution.md` (principles)
- Review source document (spec or plan) for all requirements

### 3. Decompose requirements into tasks

Break down the feature into atomic, actionable tasks following these rules:

**Task Granularity:**
- Each task should be completable in 2-8 hours
- If a task would take longer, break it into sub-tasks
- Tasks must have a clear definition of "done"

**Task Categories (mapped to principles):**
- **[CORE]** - Essential MVP functionality (P1)
- **[DATA]** - Data accuracy & validation (P2)
- **[PERF]** - Performance & real-time features (P3)
- **[UX]** - User experience & design (P4)
- **[ARCH]** - Architecture & extensibility (P5)
- **[TEST]** - Testing & quality assurance
- **[DEPLOY]** - Deployment & infrastructure
- **[DOCS]** - Documentation

**Priority Levels:**
- **P0:** Blocker - prevents MVP/release (must complete first)
- **P1:** Critical - core functionality (MVP scope)
- **P2:** Important - enhances value significantly (post-MVP)
- **P3:** Nice-to-have - can defer if time constrained

### 4. Structure the task list

Organize tasks into phases:

**Phase 1: Foundation & Data Pipeline**
- Data models and schemas (P2)
- API setup with versioning (P5)
- Database infrastructure
- Core data ingestion

**Phase 2: Core Frontend & MVP Features**
- UI foundation (P4)
- Real-time data display (P3)
- Primary user features (P1)
- Core calculations (P2)

**Phase 3: Quality Assurance & Optimization**
- Unit and integration tests (P2)
- Performance optimization (P3)
- Data accuracy validation (P2)
- Usability testing (P4)

**Phase 4: Deployment & Documentation**
- CI/CD pipeline (P5)
- Production infrastructure (P5)
- Monitoring setup (P3)
- User and technical documentation (P4)

**Phase 5: Post-MVP Enhancements** (if applicable)
- Extended features based on user feedback
- Performance improvements
- UX refinements

### 5. Write each task with this format

```markdown
- [ ] [CATEGORY] Task description | Est: [hours]h | Priority: [P0-P3] | Owner: [Name or TBD]
  - Acceptance: [Specific, testable completion criteria]
  - Depends on: [Task IDs if dependencies exist]
```

**Example:**
```markdown
- [ ] [DATA] Implement profit calculation engine | Est: 6h | Priority: P0 | Owner: TBD
  - Acceptance: Formula (output_price * output_qty - sum(input_prices * input_qty)) / time returns correct values for 10+ test cases
  - Depends on: T6 (Price API endpoint)
```

### 6. Ensure principle compliance

Verify each principle is supported by tasks:

**P1 (Speed to Market):**
- MVP scope achievable in 1-2 sprints
- Clear separation of P0/P1 (MVP) from P2/P3 (post-MVP)
- No unnecessary dependencies blocking parallel work

**P2 (Data Accuracy):**
- Every calculation has corresponding test task
- Data validation tasks included
- Reference data verification task included

**P3 (Real-Time Responsiveness):**
- Performance optimization tasks included
- Caching implementation tasks
- Performance testing tasks with specific targets

**P4 (User-Centric Design):**
- UI/UX tasks prioritized early (to get feedback)
- Responsive design tasks included
- Usability testing task included

**P5 (Extensibility):**
- Architecture setup tasks use versioning
- Database migrations support schema evolution
- CI/CD infrastructure as code

### 7. Add task dependencies

- Identify which tasks must complete before others can start
- Use task IDs (T1, T2, ...) for reference
- Avoid circular dependencies
- Maximize parallel work (minimize sequential dependencies)

### 8. Estimate and track progress

- Provide time estimates for each task (be realistic, include buffer)
- Calculate totals by category and priority
- Include a progress tracking section
- Add a blockers & risks table

### 9. Create the task file
- File location: `.specify/tasks/[feature-slug]-tasks.md`
  * Match the spec/plan filename if one exists
- If directory doesn't exist, create it

### 10. Output summary to user
Provide:
- Path to created task list
- Total task count and estimated hours
- MVP tasks vs. post-MVP breakdown
- Critical path (longest dependency chain)
- Suggested next step: "Review task list, assign owners, and begin implementation"

## Task Quality Guidelines

**Good task:**
```markdown
- [ ] [DATA] Create database schema for price history | Est: 4h | Priority: P0 | Owner: TBD
  - Acceptance: Migration creates `price_history` table with columns (id, material_id, price, timestamp, source), includes indexes on material_id and timestamp, migration runs without errors
  - Depends on: T1 (Data models defined)
```

**Bad task (too vague):**
```markdown
- [ ] Set up database | Est: 5h | Priority: P0
  - Acceptance: Database works
```

**Bad task (too large):**
```markdown
- [ ] Build entire frontend | Est: 40h | Priority: P0
  - Acceptance: UI is done
```

## Notes

- Task lists are working documents - update as implementation progresses
- Check off completed tasks, add new ones as discovered
- Adjust estimates based on actual time spent
- Use blockers table to track impediments
- Conduct retrospective after completion

---

*This command creates actionable implementation task lists aligned with project principles*

