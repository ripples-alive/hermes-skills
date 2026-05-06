---
name: grill-with-docs
description: Use when stress-testing an engineering or product plan against an existing codebase, domain language, CONTEXT.md glossary, and ADR history; asks one sharp question at a time, checks code/docs before asking, and updates context/ADR docs as decisions crystallize.
version: 1.0.0
author: Hermes Agent, adapted from Matt Pocock
license: MIT
metadata:
  hermes:
    tags: [engineering, planning, domain-modeling, documentation, adr]
    related_skills: [writing-plans, systematic-debugging, test-driven-development]
    source: https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs
---

# Grill with Docs

## Overview

Use this skill to stress-test a plan against a codebase's existing domain language and documented decisions. The session should feel like a focused architecture/domain interview: challenge vague terminology, expose hidden dependencies, inspect code or docs before asking when possible, and capture stable decisions as they crystallize.

The goal is not to win an argument. The goal is to reach shared precision: what each term means, which boundaries matter, which decisions are already constrained by the codebase, and which trade-offs deserve durable documentation.

## When to Use

- A plan depends on existing domain language or architecture.
- You need to align new work with `CONTEXT.md`, `CONTEXT-MAP.md`, or ADR history.
- A term may mean different things in different parts of the codebase.
- A design decision may be hard to reverse and should be recorded.
- The user wants the plan challenged before implementation starts.

Do not use this for:

- Pure implementation tasks where the domain model is already clear.
- Generic brainstorming with no codebase or documentation to inspect.
- Decisions that are easy to reverse and do not need durable documentation.

## Workflow

1. **Inspect before asking.** If a question can be answered by reading the codebase or docs, do that first.
2. **Find the context structure.** Look for `CONTEXT-MAP.md`; if absent, look for root or context-local `CONTEXT.md` files.
3. **Read relevant ADRs.** Check `docs/adr/` near the root or within the active context.
4. **Challenge language.** Call out conflicts with existing glossary terms and sharpen fuzzy or overloaded words.
5. **Ask one question at a time.** Each question should include your recommended answer and why.
6. **Update docs inline.** When terminology is resolved, update `CONTEXT.md` immediately rather than batching all documentation at the end.
7. **Offer ADRs sparingly.** Create or propose an ADR only when the decision is hard to reverse, surprising without context, and the result of a real trade-off.

## Domain Awareness

### Single-context repos

Most repositories have one context:

```text
/
├── CONTEXT.md
├── docs/
│   └── adr/
└── src/
```

If `CONTEXT.md` is missing, create it lazily only when the first domain term is resolved.

### Multi-context repos

If `CONTEXT-MAP.md` exists, the repository has multiple contexts:

```text
/
├── CONTEXT-MAP.md
├── docs/adr/              # system-wide decisions
└── src/
    ├── ordering/
    │   ├── CONTEXT.md
    │   └── docs/adr/
    └── billing/
        ├── CONTEXT.md
        └── docs/adr/
```

Use the map to identify the active context. If the current topic spans contexts, ask which context owns the decision before editing docs.

## How to Grill the Plan

### Challenge against the glossary

When the user's terms conflict with `CONTEXT.md`, call it out directly:

> Your glossary defines **Cancellation** as voiding an entire order, but this plan seems to allow cancelling individual line items. Should that be **Cancellation**, **Partial Cancellation**, or a different concept?

### Sharpen fuzzy language

When a term is vague or overloaded, propose a canonical term:

> You're saying "account" — do you mean **Customer**, **User**, or **Billing Account**? I recommend **Customer** if this is the business entity that places orders.

### Discuss concrete scenarios

Stress-test relationships with specific scenarios and edge cases:

- What happens if a customer places an order and pays later?
- Can one order generate multiple invoices?
- Which context owns the customer email address?
- What if the integration retries after the domain event has already been consumed?

### Cross-reference with code

When the user claims how something works, verify the code if possible. If code and plan disagree, surface the contradiction:

> The plan says partial cancellation is allowed, but the current command handler only cancels entire orders. Which is the intended domain rule?

## Updating `CONTEXT.md`

Use the format in `references/CONTEXT-FORMAT.md`.

Rules:

- Keep definitions domain-level, not implementation-level.
- Define what a term is, not how code represents it.
- Include aliases to avoid when they prevent future ambiguity.
- Record relationships when they clarify ownership or cardinality.
- Add flagged ambiguities when a term was overloaded and then resolved.

## Creating ADRs

Use the format in `references/ADR-FORMAT.md`.

Only offer or create an ADR when all three are true:

1. **Hard to reverse** — changing later has meaningful cost.
2. **Surprising without context** — a future reader would wonder why this was done.
3. **A real trade-off** — alternatives existed and one was chosen for specific reasons.

If any condition is missing, skip the ADR.

## Common Pitfalls

1. **Asking broad questions too early.** Check code and docs first when the answer is discoverable.
2. **Writing ADRs for reversible choices.** ADRs are for decisions worth remembering, not every preference.
3. **Mixing implementation detail into domain docs.** `CONTEXT.md` should describe domain language, not class names or table schemas unless those names are also domain terms.
4. **Batching all decisions until the end.** Capture stable language and decisions as they happen.
5. **Letting the user do all the work.** Each question should include your recommended answer.

## Verification Checklist

- [ ] Relevant code and docs were checked before asking avoidable questions.
- [ ] Existing `CONTEXT.md`, `CONTEXT-MAP.md`, and ADRs were considered.
- [ ] Questions were asked one at a time and included recommended answers.
- [ ] Conflicting or overloaded terms were surfaced explicitly.
- [ ] Stable domain terms were recorded in `CONTEXT.md`.
- [ ] Hard-to-reverse, surprising trade-off decisions were captured in ADRs when warranted.

## Attribution

Adapted from [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs), MIT License.
