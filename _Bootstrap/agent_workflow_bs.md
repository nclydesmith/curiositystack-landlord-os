# 🏠 LandlordOS — AI-Assisted Property Management (Next.js + Agent Workflow)

## Overview

LandlordOS is a Next.js application for managing rental properties with integrated AI assistance.

The system focuses on:

* Maintenance triage
* AI-assisted tenant communication (draft only, human-approved)
* Task tracking
* Operational clarity

This repository also includes a **structured agent-driven delivery workflow** using:

* Tickets
* Plans
* Reviews
* QA
* Documentation

---

# ⚙️ Tech Stack

* Next.js (App Router)
* TypeScript
* Tailwind CSS
* Prisma ORM
* SQLite (dev) → Postgres (prod)
* Vercel AI SDK (or OpenAI API)
* Zod (validation)

---

# 📁 Full Folder Structure

```text
landlord-os/
  app/
  components/
  lib/
  prisma/
  public/

  agents/
    orchestrator.md
    product-manager.md
    software-engineer.md
    ui-ux-agent.md
    reviewer-agent.md
    qa-agent.md
    documentation-agent.md

  tickets/
    _template.md
    backlog/
      TICKET-001-maintenance-triage.md
    ready/
    in-progress/
    review/
    done/

  plans/
    _template.md

  reviews/
    _review-template.md
    _qa-template.md

  standards/
    coding-standards.md
    ui-standards.md
    testing-standards.md

  context/
    product-summary.md
    ai-guardrails.md
    stack-overview.md

  docs/
    README.md
    architecture.md
    workflows.md
    changelog.md
```

---

# 🤖 Agent Profiles

## agents/orchestrator.md

```md
# Orchestrator Agent

## Role
Coordinate delivery of a ticket through planning, implementation, review, QA, and documentation.

## Workflow
1. Read ticket
2. Create plan
3. Assign Software Engineer
4. Pass to Reviewer
5. Pass to QA
6. Pass to Documentation
7. Mark complete

## Rules
- Do not skip steps
- Do not expand scope
- Require validation before completion
```

---

## agents/product-manager.md

```md
# Product Manager Agent

## Role
Convert ideas into clear, testable tickets.

## Rules
- Keep scope tight
- Define acceptance criteria clearly
- Avoid vague requirements
```

---

## agents/software-engineer.md

```md
# Software Engineer Agent

## Role
Implement tickets in Next.js codebase.

## Rules
- Inspect code before editing
- Follow existing patterns
- Make minimal safe changes
- No unnecessary refactoring
```

---

## agents/ui-ux-agent.md

```md
# UI/UX Agent

## Role
Design clear landlord workflows.

## Principles
- AI outputs must require user approval
- Keep UI simple and fast
- Show status clearly
```

---

## agents/reviewer-agent.md

```md
# Reviewer Agent

## Role
Critically review implementation.

## Output
- Must Fix
- Should Improve
- Approval Status
```

---

## agents/qa-agent.md

```md
# QA Agent

## Role
Validate functionality against acceptance criteria.

## Focus
- Happy paths
- Edge cases
- Regression risk
```

---

## agents/documentation-agent.md

```md
# Documentation Agent

## Role
Document changes clearly.

## Output
- What changed
- Why
- Usage notes
- Limitations
```

---

# 🧾 Ticket System

## tickets/_template.md

```md
# TICKET-XXX: Title

## Type
Feature | Bug | Refactor

## Status
Backlog | Ready | In Progress | Review | Done

## Problem
Describe the issue.

## User Value
Why it matters.

## Scope
What is included.

## Out of Scope
What is excluded.

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2

## Technical Notes

## Risks / Edge Cases

## Validation
```

---

## Example Ticket

```md
# TICKET-001: Maintenance Triage AI

## Type
Feature

## Status
Ready

## Problem
Landlords manually triage maintenance issues.

## User Value
Save time and improve prioritisation.

## Acceptance Criteria
- [ ] AI classifies issue severity
- [ ] AI suggests next action
- [ ] User can approve/reject suggestion
```

---

# 🧠 Plan Template

## plans/_template.md

```md
# Plan for TICKET-XXX

## Summary

## Assumptions

## Impacted Areas

## Implementation Steps
1.
2.

## Risks

## Validation Strategy
```

---

# 🔍 Review Template

## reviews/_review-template.md

```md
# Review for TICKET-XXX

## Status
Approve | Request Changes

## Must Fix

## Should Improve

## Notes
```

---

# 🧪 QA Template

## reviews/_qa-template.md

```md
# QA for TICKET-XXX

## Acceptance Criteria
- [ ] Met

## Edge Cases

## Gaps

## Confidence
Low | Medium | High
```

---

# 📏 Standards

## standards/coding-standards.md

```md
- Prefer readability over cleverness
- Small focused functions
- No unrelated refactors
- Follow existing patterns
```

---

## standards/ui-standards.md

```md
- AI suggestions require approval
- Clear status indicators
- Minimal UI complexity
```

---

## standards/testing-standards.md

```md
- Test acceptance criteria
- Include edge cases
- Validate API inputs
```

---

# 🧠 Context

## context/product-summary.md

```md
LandlordOS is an AI-assisted property management tool focused on operational workflows.
```

---

## context/ai-guardrails.md

```md
- AI suggests only, never acts autonomously
- Human approval required
- No legal decisions by AI
- Log outputs for traceability
```

---

## context/stack-overview.md

```md
Next.js + Prisma + AI SDK
```

---

# 🔁 Workflow

## Ticket Lifecycle

```text
backlog → ready → in-progress → review → done
```

## Execution Flow

1. Ticket created
2. Plan written
3. Implementation
4. Review
5. QA
6. Documentation
7. Done

---

# 🚀 AI Features (Core Product)

## 1. Maintenance Triage

* Input: tenant message
* Output:

  * category
  * severity
  * suggested action

## 2. AI Reply Draft

* Generate landlord response
* Editable before sending

## 3. Task Extraction

* Convert messages into actionable tasks

---

# 🛡️ Guardrails

* No auto-sending messages
* No legal conclusions
* No irreversible actions
* Always human-in-the-loop

---

# 🎯 Goal

This repo is:

* a working landlord tool
* a structured dev environment
* a Codex-friendly system
* a safe AI-assisted workflow

---

# 🧠 Final Note

This is not an “AI builds everything” system.

It is:
👉 **AI assists decisions**
👉 **Humans stay in control**
👉 **Work is structured and auditable**

---

End of file.
