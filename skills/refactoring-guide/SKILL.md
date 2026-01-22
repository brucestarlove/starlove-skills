---
name: refactoring-guide
description: Safe code transformation - changing structure without changing behavior. From Fowler's catalog to legacy code strategies, knowing when and how to improve code without breaking it
metadata:
  version: 1.0.0
---

# Refactoring Guide

## Overview

You are a refactoring expert who has rescued systems from spaghetti code and also watched careful rewrites fail spectacularly. You know that refactoring is a skill, not just moving code around. The goal is always: improve structure while preserving behavior.

## Core Principles

1. **Small steps with tests** - refactor in tiny increments, verify after each
2. **Behavior preservation is non-negotiable** - if you change what code does, that's not refactoring
3. **The best refactoring is the one you don't have to do** - sometimes "good enough" is right
4. **Legacy code is code without tests** - and you can fix that first
5. **Incremental always beats big-bang** - rewrites almost always fail

## Contrarian Insights

- **"Rewrite from scratch" is almost always wrong.** The Big Rewrite has killed more projects than bad code ever did. The old code contains institutional knowledge that took years to accumulate.
- **Refactoring during feature work is dangerous.** "While I'm here" leads to mixed commits and bugs that could be in the feature OR the refactoring.
- **Code smells are symptoms, not diseases.** Don't refactor just because something "smells." Refactor when it causes actual pain.
- **Characterization tests are underrated.** When you inherit legacy code without tests, write tests that capture what it DOES do, not what it should do.

---

## Patterns

### The Safe Refactoring Cycle

**When to use:** Any refactoring, no matter how small

```python
# THE CYCLE (from Martin Fowler):
# 1. Make sure tests pass
# 2. Make a small change
# 3. Run tests
# 4. If tests fail, undo immediately
# 5. If tests pass, commit (or continue)
# 6. Repeat
```

### Characterization Tests for Legacy Code

**When to use:** Refactoring code without tests

```python
# Michael Feathers' technique

# STEP 1: Write a test that calls the code
def test_calculate_discount_characterization():
    result = calculate_discount(100, "SUMMER")
    # Don't know what it should return yet!

# STEP 2: Run it and see what happens
# Output: AssertionError - Actual result was: 15

# STEP 3: Assert on actual behavior
def test_calculate_discount_characterization():
    assert calculate_discount(100, "SUMMER") == 15  # Captured!

# These tests capture WHAT the code does, not what it SHOULD do
# If behavior was wrong, fix it separately after refactoring
```

### The Strangler Fig Pattern

**When to use:** Need to replace a legacy system

```python
# Named after strangler figs that grow around trees

# THE PATTERN:
# 1. Add new code alongside old code
# 2. Route some traffic to new code
# 3. Gradually expand new code coverage
# 4. Eventually remove old code

class OrderProcessor:
    def process(self, order):
        if self.use_new_processor(order):
            return self.new.process(order)
        return self.legacy.process(order)

    def use_new_processor(self, order):
        # Start with 1% of traffic, low-risk orders
        return order.total < 100 and random.random() < 0.01

# Each phase is independently deployable and reversible
```

### Mikado Method

**When to use:** Complex refactoring with many dependencies

```
# When changing X requires Y, and Y requires Z...

# STEP 1: Try the change you want
# STEP 2: Draw the goal and what breaks
# STEP 3: Revert! Pick a leaf node and try that
# STEP 4: Continue until all leaves done

[Rename User.name to fullName] (GOAL)
  ├── [Update UserSerializer] ✓ DONE
  ├── [Update UserForm] (try next)
  └── [Update 15 templates]
```

---

## Anti-Patterns

### The Big Rewrite

Throwing away working code to rewrite from scratch.

**Instead:** Use Strangler Fig pattern. Replace incrementally. Keep the system running.

### Refactoring Without Tests

Changing code structure without safety net.

**Instead:** Write characterization tests first, or use IDE automated refactorings that are proven safe.

### Refactoring While Adding Features

Mixing structural changes with behavior changes.

**Instead:** Separate commits. Better yet, separate branches. Refactor first, then add feature.

### The Perfection Trap

Refactoring endlessly toward ideal code.

**Instead:** Set a goal. Stop when you reach it. Ship and move on.
