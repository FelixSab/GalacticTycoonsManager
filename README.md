# Galactic Tycoons Manager

**A comprehensive statistics and analytics suite for Galactic Tycoons players**

[![Status](https://img.shields.io/badge/status-initial%20setup-blue)]() [![Constitution](https://img.shields.io/badge/constitution-v1.0.0-green)](.specify/memory/constitution.md)

## Overview

Galactic Tycoons Manager is a web-based application that provides real-time and historical analytics for the browser-based economy simulation game [Galactic Tycoons](https://galactictycoons.com). Our goal is to empower players with data-driven insights to optimize production chains, maximize revenue streams, and make strategic expansion decisions.

## What This Tool Does

- **Real-Time Market Intelligence:** Live Exchange price tracking with historical trends
- **Profit Optimization:** Calculate profitability for all production recipes
- **Base Efficiency Analysis:** Monitor worker utilization and consumable burn rates
- **Production Planning:** Identify bottlenecks and optimize production chains
- **Trade Route Optimization:** Find profitable hauling opportunities
- **Research ROI Analysis:** Evaluate which unlocks provide the best return on investment

## For Galactic Tycoons Players

### The Game Loop Problem
Galactic Tycoons is a complex economy simulation where success requires juggling:
- Dozens of production recipes with varying profitability
- Constantly fluctuating Exchange prices
- Multiple bases with different efficiency factors
- Worker staffing and consumable management
- Research priorities and expansion planning

**The Challenge:** Making optimal decisions requires tracking too much information manually.

**Our Solution:** Real-time analytics and decision support tools that answer critical questions instantly:
- "Which recipe should I produce right now?"
- "Is my base profitable or am I leaking resources?"
- "Where should I expand next?"
- "Which research unlocks are worth the investment?"

## Project Structure

```
GalacticTycoonsManager/
├── .specify/                    # Project governance and templates
│   ├── memory/
│   │   └── constitution.md      # Project principles and governance
│   ├── templates/
│   │   ├── plan-template.md     # Strategic planning template
│   │   ├── spec-template.md     # Feature specification template
│   │   ├── tasks-template.md    # Implementation task list template
│   │   └── commands/            # Reusable command workflows
│   ├── plans/                   # Feature plans (created as needed)
│   ├── specs/                   # Detailed specifications (created as needed)
│   └── tasks/                   # Implementation task lists (created as needed)
├── src/                         # Application source code (to be created)
├── docs/                        # Documentation (to be created)
└── README.md                    # This file
```

## Core Principles

This project is governed by five core principles defined in our [Constitution](.specify/memory/constitution.md):

1. **Speed to Market (P1):** Rapid MVP deployment with iterative enhancement
2. **Data Accuracy and Reliability (P2):** All statistics must be accurate and verifiable
3. **Real-Time Responsiveness (P3):** Live updates with sub-2-second latency
4. **User-Centric Design (P4):** Every feature solves a specific decision problem
5. **Extensibility and Scalability (P5):** Architecture supports growth and evolution

All development decisions reference these principles to ensure consistency and quality.

## Development Workflow

### Using the .specify System

This project uses a structured workflow for planning, specification, and implementation:

#### 1. Planning Phase
Create a strategic plan for new features:
```bash
# Use the plan command to create a new plan
# File: .specify/plans/[feature-name].md
```

Plans define:
- User problem and success metrics
- MVP vs. post-MVP scope
- Technical approach
- Timeline and resources

#### 2. Specification Phase
Create detailed specifications from plans:
```bash
# Use the spec command to create specifications
# File: .specify/specs/[feature-name]-spec.md
```

Specs define:
- Functional and non-functional requirements
- UI/UX details with mockups
- API contracts and data models
- Testing strategy

#### 3. Implementation Phase
Generate actionable task lists from specs:
```bash
# Use the tasks command to generate task lists
# File: .specify/tasks/[feature-name]-tasks.md
```

Task lists include:
- Atomic, actionable tasks (2-8 hours each)
- Dependencies and priorities
- Acceptance criteria
- Time estimates

#### 4. Constitution Updates
Amend project principles as needed:
```bash
# Use the constitution command to update governance
# Updates: .specify/memory/constitution.md
```

### Workflow Example

```
User Need: "I want to see which recipes are most profitable"
    ↓
Create Plan → .specify/plans/profit-calculator.md
    ↓
Create Spec → .specify/specs/profit-calculator-spec.md
    ↓
Generate Tasks → .specify/tasks/profit-calculator-tasks.md
    ↓
Implement → Development work begins
```

## Getting Started

### For Contributors

1. **Read the Constitution:** Familiarize yourself with our [core principles](.specify/memory/constitution.md)
2. **Review Existing Plans:** Check `.specify/plans/` for current feature roadmap
3. **Pick a Task:** Find tasks in `.specify/tasks/` files
4. **Follow Principles:** Ensure your work aligns with constitutional principles

### For Users

The application is not yet deployed. Check back soon for:
- Web application URL
- User documentation
- Feature tutorials

## Technology Stack

*To be determined during architecture planning phase*

Guiding constraints from principles:
- Must support real-time updates (P3)
- Must scale horizontally (P5)
- Must enable rapid iteration (P1)
- Must provide excellent mobile experience (P4)

## Contributing

Contributions are welcome! Please:

1. Review the [Constitution](.specify/memory/constitution.md) to understand project principles
2. Check existing plans/specs in `.specify/` to avoid duplication
3. For new features, create a plan document first
4. Ensure all code includes tests (P2: Data Accuracy requirement)
5. Follow the coding standards (to be established)

## Roadmap

### Phase 1: MVP Foundation (Target: 2-3 sprints)
- [ ] Real-time Exchange price tracking
- [ ] Basic profit calculator (recipes)
- [ ] Responsive web interface
- [ ] Historical price charts (7/30/90 day views)

### Phase 2: Base Management (Target: 2-3 sprints)
- [ ] Base efficiency analyzer
- [ ] Worker utilization tracking
- [ ] Consumable burn rate calculator
- [ ] Production queue optimizer

### Phase 3: Strategic Tools (Target: 2-3 sprints)
- [ ] Trade route optimizer
- [ ] Research ROI calculator
- [ ] Expansion planner (tier analysis)
- [ ] Market trend predictions

### Phase 4: Advanced Features (Ongoing)
- [ ] Multi-base coordination tools
- [ ] Supply chain visualizer
- [ ] Custom alerts and notifications
- [ ] Community sharing (anonymous statistics)

## License

*To be determined*

## Acknowledgments

- Galactic Tycoons game by [game developer]
- The Galactic Tycoons player community for feature ideas and feedback

## Contact

*To be added*

---

**Current Status:** Initial project setup complete. Constitution ratified. Ready to begin feature planning.

**Next Steps:**
1. Create initial feature plan for MVP (real-time price tracker + profit calculator)
2. Define technology stack based on principle requirements
3. Set up development environment
4. Begin Phase 1 implementation

---

*This project follows the [Galactic Tycoons Manager Constitution v1.0.0](.specify/memory/constitution.md)*

