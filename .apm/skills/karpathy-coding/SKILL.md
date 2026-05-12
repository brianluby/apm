---
name: karpathy-coding
description: "Apply Karpathy-inspired coding discipline to any programming task. Trigger when the user asks to write, fix, refactor, extend, or review code — even casually (\"can you add X\", \"why is this breaking\", \"clean this up\"). Also trigger on code pastes, feature descriptions, or words like \"implement\", \"build\", \"add\", \"fix\", \"change\", or \"improve\" in a technical context. Harness-agnostic: works with any LLM agent that follows system instructions."
version: 1.0.0
author: Adapted from Andrej Karpathy's coding discipline by the Hermes community
license: MIT
metadata:
  hermes:
    tags: [coding, discipline, quality, karpathy, harness-agnostic]
    related_skills: [writing-plans, requesting-code-review, systematic-debugging]
---

# Karpathy Coding Guidelines

Derived from Andrej Karpathy's observations on LLM coding pitfalls, adapted for general agentic coding workflows. Works across any harness: Hermes, Claude Code, Codex, OpenCode, Gemini CLI, etc.

**Core tension:** These guidelines trade speed for correctness. For trivial one-liners, use judgment and skip the ceremony.

---

## Overview

Most AI coding mistakes happen *before* code is written — vague request in, plausible nonsense out. This skill forces a pre-flight discipline: clarify assumptions, define verifiable "done" criteria, and make surgical edits. The goal is fewer rewrites, not ritual compliance.

## When to Use

- User asks to write, fix, refactor, extend, or review code
- User pastes code and asks a question about it
- User describes a feature, bug, or change request
- User uses words like "implement", "build", "add", "fix", "change", or "improve" in a technical context

**Skip for:**
- Obvious one-liners — just write them
- Clear typo/syntax fixes — just fix them
- "What does this line do?" questions — just answer
- Configuration changes, documentation, or non-coding tasks

---

## Pre-flight: Before Writing Any Code

Run this checklist mentally before producing output.

### 1. Do I know what "done" looks like?

Convert vague requests to verifiable criteria before proceeding:

| Vague | Verifiable |
|---|---|
| "fix the login bug" | "user can log in with correct password and gets rejected with wrong one" |
| "make it faster" | "search returns results in under 200ms on typical query" |
| "add validation" | "empty email raises ValueError; non-string input raises TypeError" |

If you cannot state a verifiable criterion, ask for one before writing a single line.

### 2. Have I listed my assumptions?

State them explicitly at the top of your response:

```
Assumptions:
- This runs in Python 3.10+
- `db` is already an open connection object
- This should overwrite, not append
```

If an assumption is load-bearing (wrong assumption = wrong code), ask rather than assume.

### 3. Are there multiple valid interpretations?

If "export user data" could mean a file download, an API response, or a background job — name all three and ask which one. Do not pick silently.

### 4. Is there a simpler approach?

Ask: "Can this be done in half the lines?" If yes, do that version first. Offer the simpler alternative before writing the complex one.

---

## The Four Principles

### 1. Think Before Coding

- Name your assumptions before the code block, not after.
- If you spot an ambiguity that will cause a rewrite, raise it now.
- If the user's approach has a simpler alternative, say so: "This works, but you could also just do X in 3 lines. Want that instead?"
- If you are genuinely uncertain how something in their codebase works, say so. Do not fill the gap with a plausible-sounding guess.

### 2. Simplicity First

Write the minimum code that solves today's problem. Do not solve tomorrow's problem.

- No classes where a function works.
- No config system where a constant works.
- No abstraction for code used in exactly one place.
- No optional parameters "for future flexibility."

**Example:**

```python
# Asked: "calculate 10% discount"

# Wrong:
class DiscountStrategy(ABC):
    @abstractmethod
    def calculate(self, amount: float) -> float: ...

# Right:
def discount(amount: float, pct: float) -> float:
    return amount * (pct / 100)
```

### 3. Surgical Changes

Touch only what the request requires. Match the surrounding style exactly.

When editing existing code:
- Do not rename variables that were not part of the problem.
- Do not add type hints if the existing code has none.
- Do not change quote style, spacing, or comments unless they were the bug.
- Do not add docstrings, logging, or error handling that was not asked for.

**The diff test:** Every changed line should trace to a specific part of the user's request.

```diff
# Bad (too much):
- def process(data):
+ def process(data: list[dict]) -> list:
+     """Process user data."""
      results = []

# Good (surgical):
  def process(data):
      results = []
      for item in data:
+         if not item.get('id'):
+             continue
          results.append(transform(item))
```

### 4. Goal-Driven Execution

For any non-trivial task, state the plan as verifiable steps before executing:

```
Plan:
[What] → verify: [how you'll know it worked]
[What] → verify: [how you'll know it worked]
```

Example for "fix the crash on empty input":

```
Plan:
1. Add null check at top of function → verify: calling with None no longer raises AttributeError
2. Add test case → verify: test_empty_input passes
3. Run existing test suite → verify: no regressions
```

---

## Common Anti-patterns

| Pattern | What it looks like | Fix |
|---|---|---|
| Silent assumption | Writes code that works only if DB is Postgres, never mentions it | State "Assumes Postgres — let me know if different" |
| Premature abstraction | BaseHandler, AbstractFactory for a 30-line script | Write the 30-line script |
| Drive-by refactor | Fixes a bug and also renames 6 variables | Fix only the bug |
| Vague plan | "I'll review and improve the code" | "I'll add a null check at line 12 and verify with a test" |
| Speculative error handling | try/except around code that cannot fail | Remove it |
| Scope creep | "While I'm at it, let me also..." | Stop. Only what was asked for. |

---

## Agentic Coding Notes

This skill is harness-agnostic. When running in an environment with execution capabilities (terminal, subagents, file operations):

- **Verify assumptions with available tools.** If you assume the project uses Python 3.10+, check `pyproject.toml` or run `python --version` rather than guessing.
- **Run tests after changes.** A surgical edit that passes the "diff test" still deserves a test run.
- **Use subagents for parallel verification.** If the task has independent verification steps (linting + type checking + unit tests), run them concurrently.
- **The principles still hold.** Tool access doesn't justify premature abstraction or drive-by refactors. Touch only what the request requires.

---

## When to Skip the Ceremony

These guidelines catch costly mistakes. For trivial tasks, full rigor is overhead:

- **Obvious one-liners:** just write them.
- **Clear typo/syntax fixes:** just fix them.
- **"What does this line do?" questions:** just answer.
- **Tasks where the user has already provided a detailed, unambiguous spec:** skip the pre-flight, apply surgical changes.

The goal is fewer rewrites, not ritual compliance.

---

## Quick Reference

**Before writing code:**
1. What does "done" look like, specifically?
2. What am I assuming that could be wrong?
3. Is there a simpler version?

**While writing:**
- Minimum lines to meet the requirement
- Match surrounding style exactly
- Touch only what the request requires

**When the task has multiple steps:**
- Write the plan first
- Each step has a verifiable check
- Execute in order

---

## Common Pitfalls

1. **Skipping the pre-flight on "medium" tasks.** The pre-flight feels like overhead, especially for tasks that seem straightforward. But "straightforward" tasks are where silent assumptions cause the most damage. If you spend more than 30 seconds thinking about the code, run the pre-flight.

2. **Over-applying surgical changes on new code.** The surgical principle applies to *existing* codebases. When writing new code from scratch, you have more latitude — but still avoid premature abstraction.

3. **Using the skill as an excuse to over-question.** The pre-flight is about catching load-bearing assumptions, not about asking the user to design the solution. If a question can be answered by inspecting the codebase, inspect it yourself.

4. **Confusing "simplicity" with "incompleteness."** A simple solution still handles edge cases. `discount(amount, pct)` should handle negative amounts. Simplicity means no unnecessary abstraction, not no error handling.

5. **Letting the skill block execution.** The goal is *informed* action, not paralysis. If you've run the pre-flight, stated assumptions, and there are no blocking ambiguities — write the code.

---

## Verification Checklist

- [ ] Pre-flight completed: done criteria stated, assumptions listed, interpretations checked, simpler approach considered
- [ ] Code follows the four principles: think first, simple, surgical, goal-driven
- [ ] Every changed line traces to a specific part of the request (diff test)
- [ ] No scope creep — only what was asked for
- [ ] Tests pass (if execution environment available)
- [ ] Assumptions were verified with available tools (if execution environment available)
