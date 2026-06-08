---
name: tdd-plan
description: Creates PLAN.md by breaking requirements into TDD-ready stories with testable acceptance criteria. Use this skill whenever the user wants to plan stories for test-driven development, write acceptance criteria, produce a PLAN.md, or structure requirements before implementation begins. Triggers on "write the plan", "plan the stories", "define acceptance criteria", or /tdd-plan. Also activates automatically when another skill detects PLAN.md is missing.
---

# TDD Plan Workflow

## Triggers

- "write the plan"
- "plan the stories"
- "define acceptance criteria"
- "break this into stories"
- `/tdd-plan`

---

## Steps

**Step 1 — Gather requirements**

Read requirements, user stories, or acceptance criteria from the conversation or any referenced files. If none exist, ask:
> "Please describe the features you want to build, or share any existing user stories or requirements."

---

**Step 2 — Identify stories**

Group requirements into discrete, independently deliverable **stories**. Each story should:
- Deliver one coherent piece of user-visible behaviour.
- Be small enough to implement in one sitting (typically 2–5 ACs).
- Have a short, descriptive name (e.g., "Subtotal Calculation").

Order stories from foundational (core data/calculation) to integrative (combined behaviour). A story that depends on another must come after it.

---

**Step 3 — Define acceptance criteria**

For each story, write 2–5 acceptance criteria. Each AC must:
- Describe one specific, testable behaviour.
- Name concrete inputs and expected outputs where possible.
- Be phrased as a behaviour statement, not an implementation detail (no class names, method names, or algorithms).

Good: *"Given a policyholder aged 66, the premium includes an age surcharge."*
Bad: *"The AgeSurchargeCalculator.apply() method returns a non-zero BigDecimal."*

---

**Step 4 — Draft PLAN.md**

Write `PLAN.md` to the project root using this exact format:

```markdown
# <Project Name> — Implementation Plan

## Story 1 — <Story Name>

<One-sentence story description>

- [ ] AC1: <behaviour statement with concrete inputs/outputs>
- [ ] AC2: <behaviour statement>
- [ ] AC3: <behaviour statement>

## Story 2 — <Story Name>

...
```

Rules:
- All ACs start unchecked (`- [ ]`).
- No implementation details in ACs.

---

**Step 5 — Review with the user**

Present the draft and ask:
> "Does this plan capture everything you need? Should any stories be added, removed, or reordered?"

---

**Step 6 — Finalise**

Incorporate feedback and write the final `PLAN.md`. Tell the user what they can do next without prescribing a specific step.
