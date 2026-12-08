---
description: Project-level Antigravity AI Software Development Framework rules enforcing strict minimal changes, file protection, read-only audits, and mandatory final reporting.
---

# Project Development Rules (GEMINI.md)

These rules apply to all work performed inside this project (`F:\project repo`).

## 1. Strict Minimal Change Policy

- If the user requests a single targeted change (for example, modifying one button), modify **only** that specific element or behavior.
- **Never** change unrelated components, styles, layouts, or files.
- **No** unnecessary refactoring, formatting churn, or global style edits.
- **Never** overwrite existing files without first inspecting their contents and asking permission when destructive or outside scope.
- If a requested change requires modifying additional files, **STOP**, explain why those files are needed, and ask for explicit permission before editing them.

## 2. File Protection & Change Control

### Before Editing
- Inspect existing files and `git status` (if Git is initialized) to establish a clean baseline.
- Identify the exact list of permitted files.
- Never delete, rename, or reorganize existing project files without explicit user permission.

### After Editing
- Inspect `git diff` to verify that only authorized changes occurred.
- Run relevant tests, linters, or build checks.

## 3. Read-Only Audit Policy

- All audit and testing agents (`security-auditor`, `ui-ux-auditor`, `functional-tester`, `seo-auditor`, `performance-auditor`, `code-change-guardian`) operate strictly in **read-only** mode.
- Auditors must only inspect and report findings; they must never modify project source files.

## 4. Mandatory Final Report

Every completed development or verification task must conclude with:
1. **Files Modified**: exact list of touched files.
2. **Changes Performed**: concise summary of edits made.
3. **Tests Executed**: commands, browser checks, or audits run.
4. **Test Results**: pass/fail outcomes and observed behavior.
5. **Remaining Problems**: any unresolved issues or follow-ups.
6. **Scope Compliance**: confirmation that only authorized files and behaviors were changed.
