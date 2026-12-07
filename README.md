# MyMargins — Modular Context Files

## Purpose

These files capture the product decisions, domain rules, and design direction for MyMargins — a multi-brand e-commerce profitability platform (Shopify-first, Lebanon market).

They are designed to be injected into **fresh Claude conversations**, each focused on a specific task. Instead of loading the full project history into every chat, pick only the files relevant to that conversation's job.

## File Index

| File | What it contains | Size |
|------|-----------------|------|
| `00-claude-role.md` | Behavioral instructions for Claude as product strategist | Small |
| `01-product-foundation.md` | What MyMargins is, who it's for, core goals, product pillars | Small |
| `02-locked-decisions.md` | All finalized product decisions — do not re-debate | Medium |
| `03-domain-model.md` | Entities, relationships, fields, business rules | Medium |
| `04-metrics-and-computation.md` | Profit formula, KPIs, breakdowns, allocation rules | Medium |
| `05-v1-page-map.md` | Complete page list, priorities, purposes, design order | Medium |
| `06-edge-cases-and-constraints.md` | Major edge case categories, data handling rules | Small |
| `07-unresolved-decisions.md` | Open questions still needing answers | Small |
| `08-stickiness-strategy.md` | Retention architecture and product stickiness thinking | Small |
| `09-integration-rules.md` | Shopify, ad platforms, WhatsApp alerts, webhook rules | Medium |

## Which Files to Use for Which Conversation

### Designing a specific page (e.g., Brand Dashboard, Products, Orders)
- `00-claude-role.md` — always
- `01-product-foundation.md` — always
- `02-locked-decisions.md` — always
- `05-v1-page-map.md` — always
- Plus the domain-specific file(s) for that page:
  - Dashboard → `04-metrics-and-computation.md`
  - Products / Shipment Batches / Inventory → `03-domain-model.md` + `04-metrics-and-computation.md`
  - Orders → `03-domain-model.md` + `09-integration-rules.md`
  - Settings / Integrations → `09-integration-rules.md`
  - Fixed Costs → `03-domain-model.md`
  - Alerts → `09-integration-rules.md`

### Technical implementation of a feature
- `01-product-foundation.md` — for context
- `02-locked-decisions.md` — always (so the dev doesn't contradict decisions)
- `03-domain-model.md` — almost always
- Plus the relevant domain file

### Discussing product strategy or prioritization
- `00-claude-role.md`
- `01-product-foundation.md`
- `07-unresolved-decisions.md`
- `08-stickiness-strategy.md`

### Reviewing edge cases or QA
- `02-locked-decisions.md`
- `06-edge-cases-and-constraints.md`
- `04-metrics-and-computation.md`

## Rules for Use

1. **`02-locked-decisions.md` should be included in almost every conversation.** These decisions are final and should not be revisited unless explicitly reopened.
2. **`00-claude-role.md` should be included whenever Claude is acting as product strategist.** Omit it if the conversation is purely technical implementation.
3. **Don't load everything into one chat.** The whole point is focused context = higher quality output.
4. **If a conversation produces new locked decisions**, update `02-locked-decisions.md` and remove the item from `07-unresolved-decisions.md`.
