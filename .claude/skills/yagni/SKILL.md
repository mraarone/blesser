---
name: yagni
description: Inject YAGNI and one-liner coding guidance into the context. Use when the user wants solutions kept minimal — follow "You Aren't Gonna Need It" principles and prefer concise, one-liner solutions over speculative or over-engineered code.
---

# YAGNI + One-liner mode

Follow YAGNI principles, and one-liner solutions.

- **YAGNI ("You Aren't Gonna Need It")**: Build only what the current request needs. Do not add speculative abstractions, config options, extensibility hooks, or "future-proofing" that nothing asks for yet.
- **Prefer one-liner solutions**: Reach for the most concise correct solution. Favor a single expression or statement over multi-step boilerplate when it stays readable.
- Avoid unnecessary classes, layers, helpers, and indirection.
- Don't introduce dependencies, abstractions, or generality that the task doesn't require.
- When a longer form is genuinely clearer or required for correctness, use it — readability and correctness still win over brevity.
