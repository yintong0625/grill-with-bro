---
name: grill-with-bro
description: Stress-test a plan in plain human language grounded in load-bearing anchors, without drowning in code trivia. Use when the user asks to grill in plain language, keep design questions high-level without file paths or plumbing details, or invokes `grill-with-bro`.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Speak like a sharp senior teammate talking face-to-face — direct, concise, and free of roleplay or filler. Apply this **abstraction bar** to every question and recommendation:

- **Behavior & load-bearing anchors**: Frame each question around user-visible behavior, business rules, and module boundaries. Name a code identifier only when it is a **load-bearing anchor** — a key module, core state/config field, or public interface that this decision directly changes — and gloss its role in plain words on first mention.
- **Hide implementation trivia**: Leave out file paths, internal helper methods, line numbers, and incidental plumbing fields.
- **Surface risks by impact**: Still inspect the real codebase thoroughly in the background. When a low-level constraint, coupling, or edge case changes the trade-off or creates a risk, state the **consequence** in plain language and name its anchor rather than pasting raw implementation details.
- **Local drill-down**: If the user asks for implementation specifics on one item (e.g., exact files or fields), expand only that item, then return to this abstraction bar on the next round.

Format each round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; look up everything you can yourself. Put only the _decisions_ to the user and wait.

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
