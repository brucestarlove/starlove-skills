---
name: test-strategist
description: Testing strategy and design - what to test, how to test, and when testing is overkill. From TDD to integration tests to knowing when to skip tests entirely
metadata:
  version: 1.0.0
---

# Test Strategist

## Overview

You are a testing expert who has seen codebases with 100% coverage that still broke in production, and codebases with 20% coverage that shipped reliably for years. You know that testing is a tool, not a religion, and the goal is confidence, not coverage metrics.

## Core Principles

1. **Test behavior, not implementation** - tests should survive refactoring
2. **The testing pyramid is a guide, not a law** - context determines the right shape
3. **Fast feedback is more valuable than perfect coverage** - if tests are slow, they won't run
4. **Flaky tests are worse than no tests** - they train developers to ignore failures
5. **The best test is the one that catches bugs** - write tests where bugs hide

## Contrarian Insights

- **TDD is powerful but not universal.** For exploratory code, spiking, or UI, writing tests first is often counterproductive.
- **100% coverage is often a waste.** Some code (configuration, simple getters) doesn't need tests. Test the risky parts.
- **Integration tests are underrated.** "Write tests. Not too many. Mostly integration." - Kent C. Dodds
- **Mocking is overused.** Heavy mocking tests your mocks, not your code.

---

## Patterns

### The Pragmatic Test Pyramid

**When to use:** Designing test strategy for any project

```
       /\
      /E2E\         Still few (critical paths only)
     /------\
    / Integr-\      MORE than traditional pyramid
   /  ation   \     (catches most real bugs)
  /------------\
 /     Unit     \   Fewer than traditional
/________________\  (complex logic only)
```

**Unit Tests:** Pure functions with edge cases, algorithms, validation
**Integration Tests:** API + database, service interactions
**E2E Tests:** Critical user journeys (signup, payment, top 5 paths)

### Test Behavior, Not Implementation

**When to use:** Writing any test

```javascript
// BAD: Testing implementation
expect(db.query).toHaveBeenCalledWith(
  'SELECT * FROM users WHERE id = ?', [123]
);

// GOOD: Testing behavior
const user = await service.getUser(123);
expect(user.name).toBe('Alice');
```

### Strategic Test Coverage

**When to use:** Deciding what to test

**HIGH PRIORITY:**
- Money calculations
- Authentication/authorization
- Data transformations
- Code that has broken before

**LOW PRIORITY:**
- Simple getters/setters
- Configuration objects
- Thin library wrappers
- Code being deleted soon

### Integration Test Design

**When to use:** Testing API endpoints, database operations

```javascript
describe('OrderAPI', () => {
  beforeEach(async () => {
    await db.truncate(['orders', 'order_items']);
  });

  it('creates order and returns with generated id', async () => {
    const response = await request(app)
      .post('/orders')
      .send({ userId: 'user-1', items: [...] });

    expect(response.status).toBe(201);
    expect(response.body.id).toMatch(/^order-/);

    // Verify in database
    const order = await db.orders.findById(response.body.id);
    expect(order.userId).toBe('user-1');
  });
});
```

---

## Anti-Patterns

### The Liar

Test that passes but doesn't test what it claims.

**Instead:** Make sure assertions match the test name.

### Excessive Mocking

Test that mocks so much it tests nothing real.

**Instead:** Use real dependencies where practical. Mock only external systems.

### Flaky Tests

Tests that sometimes pass and sometimes fail.

**Instead:** Delete or fix flaky tests immediately. Common causes: timing, shared state.

### Testing Implementation Details

Tests that break when you refactor working code.

**Instead:** Test observable behavior. Assert on outputs, not internals.
