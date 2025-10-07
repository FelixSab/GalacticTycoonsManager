---
description: Create a detailed feature specification from a plan or direct user input
---

## User Input

```text
{user_input}
```

## Outline

You are creating a detailed feature specification document for the Galactic Tycoons Manager project.

Follow this execution flow:

### 1. Identify the source
- If user references an existing plan: Read `.specify/plans/[feature-slug].md`
- If starting from scratch: Extract requirements from user input
- Determine feature name and scope

### 2. Load required context
- Read `.specify/templates/spec-template.md` (structural guide)
- Read `.specify/memory/constitution.md` (principles and version)
- If plan exists, use it as the requirements source

### 3. Create the specification document
- File location: `.specify/specs/[feature-slug]-spec.md`
  * Match the plan filename if one exists
- Fill all template sections with concrete details:

**Overview:**
- Clear feature summary (1-2 sentences)
- Link to related plan if exists
- List applicable constitutional principles

**User Problem:**
- Specific decision question this answers
- Target user persona with experience level and play style
- When/how they would use this feature

**Requirements:**
- Functional requirements (FR-1, FR-2, ...) with:
  * Priority (Critical/High/Medium/Low)
  * Detailed description
  * Specific, testable acceptance criteria
- Non-functional requirements (NFR-1, NFR-2, ...) mapped to principles:
  * NFR-Data Accuracy (P2 compliance)
  * NFR-Performance (P3 compliance)
  * NFR-Usability (P4 compliance)
  * NFR-Scalability (P5 compliance)

**User Interface:**
- Layout description or wireframe reference
- Primary view (what user sees first)
- Key UI elements with purposes
- Interaction flow diagram
- Data visualization approach
- Responsive behavior (desktop/tablet/mobile)

**Data Requirements:**
- Input data table: data point, source, format, update frequency, validation
- Calculated/derived data: formulas, inputs, assumptions, validation method
- Storage requirements: persistence, caching strategy

**API Specification:**
- All endpoints with method, path, parameters
- Request/response schemas (JSON format)
- Error handling for each endpoint

**Business Logic:**
- Core algorithms in pseudocode
- Business rules with rationale and examples
- Edge case handling

**Technical Implementation Notes:**
- Frontend components, state management, optimizations
- Backend services, data flow, database schema
- Performance considerations

**Testing Specification:**
- Unit test suites with specific test cases
- Integration test scenarios (given/when/then)
- Performance test targets
- Data accuracy validation method with reference data

**Deployment Plan:**
- Feature flags, database migrations, config changes
- Rollback procedure

**Monitoring & Analytics:**
- Metrics to track (usage, performance, business)
- Alert conditions

### 4. Principle application

Ensure each principle is explicitly addressed:

**P1 (Speed to Market):**
- Scope is achievable in defined timeline
- MVP features clearly separated from enhancements

**P2 (Data Accuracy):**
- All calculations have validation method
- Test coverage requirements specified (≥90% for calculations)
- Data sources and update frequencies documented

**P3 (Real-Time Responsiveness):**
- Performance requirements quantified (< 100ms, < 2s, etc.)
- Caching/optimization strategies specified
- Performance test scenarios defined

**P4 (User-Centric Design):**
- UI prioritizes most important information
- Primary action achievable in ≤3 clicks
- Mobile responsiveness mandatory
- In-app help/tooltips specified

**P5 (Extensibility):**
- API versioning (/api/v1/)
- Database schema supports evolution
- Loose coupling between modules

### 5. Validation checklist
- [ ] All placeholders replaced with concrete content
- [ ] Each functional requirement has acceptance criteria
- [ ] All calculations have formulas and validation methods
- [ ] Performance targets specified and measurable
- [ ] API schemas complete with error handling
- [ ] Test specification covers unit, integration, performance
- [ ] UI mockup or detailed description provided
- [ ] Responsive behavior defined
- [ ] Monitoring metrics identified

### 6. Write the specification file
- Create `.specify/specs/[feature-slug]-spec.md`
- If directory doesn't exist, create it

### 7. Output summary to user
Provide:
- Path to created specification
- Key technical decisions or trade-offs highlighted
- Open issues that need resolution
- Suggested next step: "Review spec, then run /tasks command to generate implementation task list"

## Detail Level Guidance

Specifications should be detailed enough that:
- A developer can implement without asking "what should this do?"
- A tester can write test cases without interpretation
- A reviewer can verify completeness

**Too vague:** "The page should be fast"  
**Appropriate:** "Page load time < 2 seconds on 3G connection, UI interactions respond within 100ms"

**Too vague:** "Show profit for recipes"  
**Appropriate:** "Display profit per hour calculated as (output_price × output_qty - Σ(input_price × input_qty)) / production_time_hours, with all input prices fetched from Exchange API at time of calculation, displayed as currency with 2 decimal places"

## Notes

- Specs are contracts between stakeholders - they define "done"
- Update specs if requirements change (increment version, update date)
- Reference constitution version at bottom
- Link to plan document if one exists

---

*This command creates detailed implementation specifications aligned with project principles*

