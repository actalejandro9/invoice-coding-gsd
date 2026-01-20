---
description: Start TDD workflow - write tests first, then implement
allowed-tools: Bash(npm run test:*), Bash(npm test), Read, Edit, Write
---

# TDD Workflow for: $ARGUMENTS

Follow strict Test-Driven Development:

## Phase 1: Red (Write Failing Tests)
1. Understand the feature requirements from $ARGUMENTS
2. Write test cases based on expected input/output pairs
3. Be explicit: I am doing TDD - do NOT create mock implementations
4. Run tests and CONFIRM they fail
5. Commit the tests: "test: add tests for [feature]"

## Phase 2: Green (Minimal Implementation)
1. Write the minimal code to make tests pass
2. Run tests after each change
3. Keep going until ALL tests pass
4. Do NOT add extra functionality

## Phase 3: Refactor
1. Clean up the implementation
2. Ensure tests still pass
3. Commit: "feat: implement [feature]"

## Verification
Use subagents to verify the implementation doesn't overfit tests.
