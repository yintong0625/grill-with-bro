# grill-with-bro

**Plain-language design-tree interrogation for AI agents** — grounded in load-bearing anchors, free of code trivia.

[English](README.md) · [简体中文](README.zh-CN.md) · ![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

---

## Why `grill-with-bro`?

In AI-assisted development, engineers increasingly shift from memorizing every file path and plumbing field to focusing on **behavior, trade-offs, and the few load-bearing fields that actually matter**.

Different alignment tasks call for different levels of detail:

- **`grilling`** is built for thorough, code-level alignment — great when you want to inspect exact files, functions, and schema columns as you decide.
- **`bro`** is built for pure, jargon-free restatement — great when you want a quick plain-language takeaway with zero code symbols.
- **`grill-with-bro`** sits between them for a specific everyday workflow: design-tree alignment framed around user-visible behavior and the few **load-bearing anchors** (key modules and core fields) you need to sign off, while keeping file paths and plumbing details out of the way until you ask.

In short, the agent still inspects the real codebase thoroughly in the background, then filters each question to that middle layer.

---

## How it works

```mermaid
flowchart LR
    Code["Agent inspects<br/>full codebase in background"] --> Filter["Abstraction Filter<br/>Keep: behavior, load-bearing anchors, real risks<br/>Drop: file paths, helpers, plumbing"]
    Filter --> Human["Plain-language round<br/>to human"]
    Human -. "User asks to drill down" .-> Expand["Expand only<br/>that item"]
    Expand -. "Next round returns to plain language" .-> Filter
```

It is **not** a dumb summary — it is full technical legwork behind a sharp communication filter, with a one-item escape hatch whenever you want to inspect the underlying code.

---

## Same-question 3-way comparison

Look at the same refund decision phrased at three different abstraction levels:

| Approach | Question | Focus & Best Fit |
| :--- | :--- | :--- |
| **Code-level (`grilling`)** | *"In `src/services/order/OrderStateMachine.ts`, inside `transitionToRefunded()`, when mutating `refund_reason_code` and `updated_by_actor_id`, should we also call `emitOrderAuditEvent()`?"* | Focuses on exact files, methods, and columns; best when you want implementation-level control upfront |
| **Pure plain language (`bro`)** | *"When a user gets a refund, should the system keep a record?"* | Strips away all code identifiers; best for quick high-level recaps or non-technical alignment |
| **Behavior + anchors (`grill-with-bro`)** | *"When a refund succeeds, the **Order** module marks `order.status` (the order's lifecycle state) as refunded — should we also emit a ledger entry for **Finance reconciliation**?"* | Frames the business trade-off in plain language while naming the key module and field being changed; best when you delegate implementation details to the agent but still want to own architectural boundaries |

---

## What stays in vs. What stays out

| ✅ Stays in | 🚫 Stays out (by default) |
| :--- | :--- |
| **User-visible behavior & business rules** — what changes for users and downstream flows | **File paths & line numbers** — omitted unless you ask to drill down |
| **Load-bearing anchors** — key modules, core state/config fields, or public interfaces directly changed by the decision (glossed in plain words on first mention) | **Internal helper methods** — private functions, wrappers, and glue logic |
| **Real technical risks, surfaced by impact** — if a low-level constraint or coupling changes the trade-off, state the *consequence* and its anchor | **Incidental plumbing fields** — audit columns, internal actor IDs, and bookkeeping fields unrelated to the decision |
| **Local drill-down on demand** — ask about one item and get exact files/fields; the next round automatically returns to plain language | **Roleplay or filler** — direct, senior-teammate tone without forced slang |

---

## Walkthrough

Starting prompt:

> *"Add partial refunds to our e-commerce order system."*

<details open>
<summary><strong>Round 1 — Plain language, anchored where it counts</strong></summary>

```markdown
❓ **Q1** - **Order status vs. refunded amount**: A partial refund leaves part of the order active, so flipping `order.status` (the order's lifecycle state) straight to `refunded` would break downstream **Shipping** and **Invoice** checks that assume `refunded` means "completely closed." Should we keep `order.status` as `paid` / `fulfilled` during partial refunds and track the total in `order.refunded_amount` (cumulative amount already returned)?

➡️ Keep `order.status` unchanged until the full amount is refunded, and track partial progress via `order.refunded_amount` (adding a derived `is_partially_refunded` signal only if the UI or downstream consumers need to filter on it).

---

❓ **Q2** - **Multiple partial refunds on one order**: Can customer support issue several partial refunds against the same order until `order.refunded_amount` hits the paid total, or is each order limited to a single partial refund?

➡️ Allow multiple partial refunds capped at the remaining paid balance — support teams regularly handle damaged items one SKU at a time, and enforcing the balance cap protects **Finance reconciliation** from over-refunds.

---

❓ **Q3** - **Finance reconciliation entry**: Whenever a partial refund succeeds, should we write an immutable entry for **Finance reconciliation** immediately, or batch-reconcile from the payment provider webhook at day-end?

➡️ Write the ledger entry immediately when the refund succeeds, keyed by the payment provider's refund ID so retries never double-count.
```

</details>

<details open>
<summary><strong>Local drill-down escape hatch</strong></summary>

You reply:

> *"Agree with Q1 and Q2. Before deciding Q3, expand on which files and fields **Finance reconciliation** actually touches."*

The agent answers **only** that drill-down with exact paths, schemas, and hooks for Finance reconciliation — and once you settle Q3, **Round 2 automatically returns to the plain-language abstraction bar** instead of sliding back into full code trivia.

</details>

---

## Installation

### Via `skills` CLI

```bash
npx skills add yintong0625/grill-with-bro
```

### Manual install

Copy [`skills/grill-with-bro/`](skills/grill-with-bro/) into your agent's skills directory (for example, `~/.agents/skills/grill-with-bro/` or `.claude/skills/grill-with-bro/`).

> [!TIP]
> The repository version leaves model-invocation **enabled** by default, with a scoped `description` so it coexists cleanly alongside the upstream `grilling` skill. If you prefer zero always-loaded context cost and want to invoke it only manually via `/grill-with-bro`, add `disable-model-invocation: true` to the frontmatter of your local `SKILL.md`.

---

## Related Skills

| Skill | Focus | Best For |
| :--- | :--- | :--- |
| **`grill-with-bro`** *(this repo)* | **Abstraction level** — plain language + load-bearing anchors | Everyday alignment when you want behavior & key fields without code trivia |
| [**`grill-with-levels`**](https://github.com/yintong0625/grill-with-levels) | **Interrogation depth** — `light` / `standard` / `brutal` tiers | Choosing how deep to walk the design tree (from quick blocker scan to adversarial red-team) |

---

## Credits

- The **design-tree + frontier** interrogation protocol is adapted from Matt Pocock's [`mattpocock/skills`](https://github.com/mattpocock/skills) (`grilling` / `grill-me`, MIT).
- The **plain-language** inspiration comes from Lauren Tan's [`cursor/plugins` (`pstack/skills/bro`)](https://github.com/cursor/plugins/tree/main/pstack/skills/bro) (MIT).

## License

[MIT](LICENSE) © 2026 yintong0625
