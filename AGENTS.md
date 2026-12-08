---
description: Project-level Antigravity agent roster and delegation protocol for F:\project repo.
---

# Project Agent Instructions (AGENTS.md)

## Specialized Subagent Roster

Project-local custom agents are installed in `.agents/agents/`:

| Agent | File | Role | Mode |
| :--- | :--- | :--- | :--- |
| `project-manager` | `.agents/agents/project-manager.md` | Coordinates tasks, enforces minimal scope, delegates to specialized agents, and delivers final reports. | Coordinator |
| `security-auditor` | `.agents/agents/security-auditor.md` | Checks authentication, authorization, input validation, dependency vulnerabilities, and secret exposure. | Read-Only Subagent |
| `ui-ux-auditor` | `.agents/agents/ui-ux-auditor.md` | Checks responsive design, visual consistency, accessibility (WCAG), and visual bugs. | Read-Only Subagent |
| `functional-tester` | `.agents/agents/functional-tester.md` | Tests actual button clicks, forms, links, navigation, dropdowns, menus, and user interactions. | Read-Only Subagent |
| `seo-auditor` | `.agents/agents/seo-auditor.md` | Checks metadata, sitemap, robots.txt, canonical URLs, structured data, semantic HTML, and search visibility. | Read-Only Subagent |
| `performance-auditor` | `.agents/agents/performance-auditor.md` | Checks Core Web Vitals, loading performance, image optimization, bundle size, and unnecessary resources. | Read-Only Subagent |
| `code-change-guardian` | `.agents/agents/code-change-guardian.md` | Inspects Git diffs, verifies requested scope, and blocks unrelated changes or unauthorized refactoring. | Read-Only Subagent |

## Delegation & Safety Rules

- Route verification and audit tasks to the corresponding read-only subagent.
- Auditors must never modify project files; they only inspect and report.
- Run `code-change-guardian` after code modifications to confirm strict compliance with the Minimal Change Policy in `GEMINI.md`.
