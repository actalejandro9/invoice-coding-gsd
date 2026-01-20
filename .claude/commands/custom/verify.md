---
description: Verify implementation works correctly
allowed-tools: Bash(npm run test:*), Bash(npm test), Bash(npm run build), Bash(npm run lint)
---

# Verify Implementation: $ARGUMENTS

Run complete verification suite:

## 1. Lint Check
Run `npm run lint` and fix any issues.

## 2. Type Check
Run `npm run build` to verify TypeScript compilation.

## 3. Test Suite
Run `npm test` and ensure all tests pass.

## 4. Manual Verification
If applicable, describe how to manually verify the feature works.

## 5. Report
Summarize verification results:
- Lint: PASS/FAIL
- Types: PASS/FAIL
- Tests: PASS/FAIL (X/Y passing)
- Manual: PASS/FAIL/N/A
