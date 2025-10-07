---
description: Create a new project plan document using the plan template, pre-filled with project-specific context
---

## User Input

```text
{user_input}
```

## Outline

You are creating a new project plan document for a feature or epic in the Galactic Tycoons Manager project.

Follow this execution flow:

### 1. Understand the feature request
- Parse user input to identify:
  * Feature/epic name
  * User problem or pain point
  * Scope hints (what's in/out)
  * Technical constraints or preferences

### 2. Load the plan template
- Read `.specify/templates/plan-template.md`
- This is your structural guide

### 3. Load project constitution
- Read `.specify/memory/constitution.md`
- Extract current version number
- Review all principles for applicability to this plan

### 4. Create the plan document
- File location: `.specify/plans/[feature-slug].md`
  * Use kebab-case for the feature slug (e.g., `profit-calculator.md`)
- Fill in all template sections:
  * **Metadata:** Set created date to today, status to "Draft"
  * **Constitution Alignment Check:** Pre-check boxes that clearly apply, leave unchecked where uncertain
  * **Problem Statement:** Translate user input into clear problem description
  * **Success Metrics:** Propose measurable KPIs (user can refine)
  * **Scope:** Break into MVP and post-MVP based on P1 (Speed to Market)
  * **User Stories:** Create 2-5 stories with acceptance criteria
  * **Technical Approach:** Outline architecture, data sources, performance strategy
  * **Dependencies:** Identify internal/external dependencies and risks
  * **Milestones:** Propose realistic timeline (be conservative)
  * **Testing Strategy:** Ensure P2 (Data Accuracy) compliance
  * **Rollout Plan:** Include monitoring and rollback strategy

### 5. Principle-driven guidance

Apply constitutional principles to each section:

**P1 (Speed to Market):**
- MVP scope should be deliverable in 1-2 sprints
- Defer nice-to-haves to post-MVP
- Identify parallel work streams

**P2 (Data Accuracy):**
- Testing strategy must include reference data validation
- All calculations must have unit tests
- Data sources explicitly documented

**P3 (Real-Time Responsiveness):**
- Performance targets specified (< 100ms UI, < 2s updates)
- Caching/optimization strategy outlined
- Load testing included in test plan

**P4 (User-Centric Design):**
- Problem statement focuses on user decision
- Success metrics measure user outcomes
- Primary action achievable quickly

**P5 (Extensibility):**
- Architecture supports future features
- API versioning considered
- Technology choices evaluated for longevity

### 6. Validation checklist
- [ ] All template sections filled (no [PLACEHOLDER] tokens)
- [ ] Constitution alignment section completed
- [ ] Success metrics are measurable
- [ ] MVP scope is time-boxed and achievable
- [ ] Technical approach addresses performance requirements
- [ ] Testing strategy covers data accuracy
- [ ] Dependencies and risks identified

### 7. Write the plan file
- Create `.specify/plans/[feature-slug].md`
- If directory doesn't exist, create it

### 8. Output summary to user
Provide:
- Path to created plan
- Constitution principles that most heavily influence this plan
- Key open questions or decisions needed
- Suggested next steps (e.g., "Review plan, then run /spec command to create detailed specification")

## Example Flow

User: "I want to build a profit calculator that shows which recipes are most profitable"

You create: `.specify/plans/profit-calculator.md`
- Problem: Players can't easily compare recipe profitability
- MVP: Display profit/hour for all recipes with current Exchange prices
- Post-MVP: Historical trends, factory-specific calculations with upgrades
- Success metric: Users identify top 3 profitable recipes in <30 seconds
- Tech: Backend calculation service, real-time price polling, cached results
- Timeline: 2 weeks to MVP

## Notes

- Plans are living documents - they can be updated as requirements evolve
- Reference the constitution version at the bottom of each plan
- Plans feed into specs (more detailed) and tasks (execution-level)

---

*This command creates strategic planning documents aligned with project principles*

