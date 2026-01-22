---
name: feature-dev
description: Guided feature development with codebase understanding and architecture focus. A systematic 7-phase approach to building new features that integrate seamlessly with existing code.
metadata:
  version: 1.0.0
---

# Feature Development

## Overview

A comprehensive, structured workflow for feature development with specialized agents for codebase exploration, architecture design, and quality review.

Building features requires more than just writing code. You need to:
- **Understand the codebase** before making changes
- **Ask questions** to clarify ambiguous requirements
- **Design thoughtfully** before implementing
- **Review for quality** after building

## Command: `/feature-dev`

Launches a guided feature development workflow with 7 distinct phases.

**Usage:**
```bash
/feature-dev Add user authentication with OAuth
```

Or simply:
```bash
/feature-dev
```

## The 7-Phase Workflow

### Phase 1: Discovery
**Goal:** Understand what needs to be built

- Clarifies the feature request if unclear
- Asks what problem you're solving
- Identifies constraints and requirements
- Summarizes understanding and confirms

### Phase 2: Codebase Exploration
**Goal:** Understand existing patterns and architecture

- Uses code-explorer agent to find relevant files
- Identifies existing patterns to follow
- Finds integration points
- Documents architectural constraints

### Phase 3: Clarifying Questions
**Goal:** Resolve ambiguities before designing

- Identifies underspecified requirements
- Asks about edge cases
- Clarifies business rules
- Gets explicit decisions on trade-offs

### Phase 4: Architecture Design
**Goal:** Design the solution before coding

- Uses code-architect agent to propose design
- Considers multiple approaches
- Evaluates trade-offs
- Gets approval on approach

### Phase 5: Implementation
**Goal:** Build the feature

- Implements according to approved design
- Follows existing patterns
- Writes clean, maintainable code
- Tracks progress with todo list

### Phase 6: Quality Review
**Goal:** Ensure code quality

- Uses code-reviewer agent
- Checks for bugs and edge cases
- Verifies pattern compliance
- Suggests improvements

### Phase 7: Completion
**Goal:** Wrap up and document

- Summarizes what was built
- Documents any follow-up items
- Notes architectural decisions made

## Core Principles

- **Ask clarifying questions**: Identify all ambiguities, edge cases, and underspecified behaviors before implementing
- **Understand before acting**: Read and comprehend existing code patterns first
- **Simple and elegant**: Prioritize readable, maintainable, architecturally sound code
- **Use TodoWrite**: Track all progress throughout the workflow
