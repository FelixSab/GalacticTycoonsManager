---
description: Create or update the project constitution from interactive or provided principle inputs, ensuring all dependent templates stay in sync.
---

## User Input

```text
{user_input}
```

You **MUST** consider the user input before proceeding (if not empty).

## Outline

You are updating the project constitution at `.specify/memory/constitution.md`. This file contains project principles and governance. Your job is to (a) collect/derive concrete values, (b) fill the template precisely, and (c) propagate any amendments across dependent artifacts.

Follow this execution flow:

### 1. Load the existing constitution
- Read `.specify/memory/constitution.md`
- Identify all placeholder tokens if present (format: `[ALL_CAPS_IDENTIFIER]`)
- Note current version number

**IMPORTANT**: The user might require less or more principles than currently exist. If a number is specified, respect that and update accordingly.

### 2. Collect/derive values for updates
- If user input supplies a value, use it
- Otherwise infer from existing repo context (README, docs, prior versions)
- For governance dates:
  * `RATIFICATION_DATE` is the original adoption date (if unknown, ask or mark TODO)
  * `LAST_AMENDED_DATE` is today if changes are made, otherwise keep previous
- `CONSTITUTION_VERSION` must increment according to semantic versioning:
  * **MAJOR:** Backward incompatible governance/principle removals or redefinitions
  * **MINOR:** New principle/section added or materially expanded guidance
  * **PATCH:** Clarifications, wording, typo fixes, non-semantic refinements
- If version bump type is ambiguous, propose reasoning before finalizing

### 3. Draft the updated constitution content
- Replace every placeholder with concrete text (no bracketed tokens unless intentionally deferred)
- Preserve heading hierarchy
- Ensure each Principle section:
  * Succinct name line
  * Paragraph or bullet list capturing non-negotiable rules
  * Explicit rationale if not obvious
  * Implementation rules/checklist
- Ensure Governance section lists:
  * Amendment procedure
  * Versioning policy
  * Compliance review expectations

### 4. Consistency propagation checklist
Verify and update dependent templates:

- [ ] Read `.specify/templates/plan-template.md` - ensure "Constitution Check" aligns with updated principles
- [ ] Read `.specify/templates/spec-template.md` - ensure scope/requirements alignment
- [ ] Read `.specify/templates/tasks-template.md` - ensure task categorization reflects principles
- [ ] Read each command file in `.specify/templates/commands/*.md` - verify no outdated references
- [ ] Read any runtime guidance docs (e.g., `README.md`, `docs/`) - update references to changed principles

### 5. Produce a Sync Impact Report
Prepend as an HTML comment at top of the constitution file:

```
<!--
Sync Impact Report:
Version: {old_version} → {new_version}
Change Type: {major|minor|patch}
Modified Principles:
  - {principle_name}: {brief change description}
Added Sections:
  - {section_name}
Removed Sections:
  - {section_name}
Templates Status:
  ✅ {file_path} - Updated
  ⚠ {file_path} - Pending manual review
Follow-up TODOs:
  - {action item if any}
-->
```

### 6. Validation before final output
- [ ] No remaining unexplained bracket tokens
- [ ] Version line matches report
- [ ] Dates in ISO format YYYY-MM-DD
- [ ] Principles are declarative, testable, and free of vague language
- [ ] All principle sections have rationale and implementation rules

### 7. Write the completed constitution
- Overwrite `.specify/memory/constitution.md`

### 8. Output a final summary to the user
Include:
- New version and bump rationale
- Any files flagged for manual follow-up
- Suggested commit message (e.g., `docs: amend constitution to vX.Y.Z (principle additions + governance update)`)

## Formatting & Style Requirements

- Use Markdown headings exactly as in the template (do not demote/promote levels)
- Wrap long rationale lines to keep readability (<100 chars ideally)
- Keep a single blank line between sections
- Avoid trailing whitespace

## Special Cases

- If user supplies partial updates (e.g., only one principle revision), still perform validation and version decision steps
- If critical info missing (e.g., ratification date truly unknown), insert `TODO(<FIELD_NAME>): explanation` and include in the Sync Impact Report under deferred items
- Do not create a new template; always operate on the existing `.specify/memory/constitution.md` file

## Conflict Resolution

When principles conflict in application:
1. Security and data privacy override all other principles
2. Refer to the conflict resolution hierarchy in the constitution
3. Document the decision and rationale

---

*This command ensures constitutional integrity and cross-template consistency*

