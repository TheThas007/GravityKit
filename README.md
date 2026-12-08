# GravityKit — AI Coding Agents, Skills & Frontend Design Framework

**GravityKit** is an open-source, drop-in **AI software development framework** for **Antigravity, Gemini, Claude Code, and modern AI coding agents**. It bundles **7 specialized read-only audit & QA subagents**, **24 curated frontend design, GSAP/Three.js animation, and WCAG accessibility skills**, and **strict minimal-change guardrails** (`GEMINI.md` & `AGENTS.md`) to stop AI slop and prevent uncontrolled code edits.

[![Agents](https://img.shields.io/badge/AGENTS-7%20SPECIALIZED-18181B?style=for-the-badge&logo=github&logoColor=white)](#-specialized-agent-roster)
[![Skills](https://img.shields.io/badge/SKILLS-24%20CURATED-3178C6?style=for-the-badge&logo=sparkles&logoColor=white)](#-included-skills-24)
[![Policy](https://img.shields.io/badge/POLICY-MINIMAL%20CHANGE-22C55E?style=for-the-badge&logo=shield&logoColor=white)](#-governance--safety-rules)
[![License: MIT](https://img.shields.io/badge/LICENSE-MIT-F59E0B?style=for-the-badge)](./LICENSE)

> **If GravityKit helps your AI coding workflow, give it a ⭐ Star on GitHub so more developers can discover it!**

### Quick Navigation
[Why GravityKit?](#what-is-gravitykit-used-for) · [Directory Structure](#directory-structure) · [7 Specialized Agents](#specialized-agent-roster) · [24 Curated Skills](#included-skills-24) · [Safety Rules](#governance--safety-rules) · [Quick Start](#quick-start) · [FAQ](#frequently-asked-questions)

---

## What is GravityKit Used For?

When working with AI coding agents on real projects, two problems happen constantly:
1. **Generic, templated output** ("AI slop" UI, weak animations, poor accessibility).
2. **Uncontrolled edits** (unrelated files modified, accidental refactors, broken features).

**GravityKit solves both** by dropping a ready-to-use `.agents/` toolkit + strict project rules directly into any repository:
- **Anti-slop frontend & motion engineering**: Build agency-grade interfaces, Apple-style scroll video websites, GSAP/Lenis/Three.js/GLSL animations, and WCAG-compliant UIs.
- **Read-only specialist audits**: Run dedicated Security, UI/UX, Functional QA, SEO, Performance, and Git-Diff Guardian subagents that inspect and report without touching source files.
- **Strict change control**: Enforces a Minimal Change Policy, file protection, pre/post Git diff verification, and mandatory structured final reports.

---

## Directory Structure

```text
GravityKit/
├── .agents/
│   ├── agents/                     # 7 specialized agent definitions
│   │   ├── project-manager.md
│   │   ├── security-auditor.md
│   │   ├── ui-ux-auditor.md
│   │   ├── functional-tester.md
│   │   ├── seo-auditor.md
│   │   ├── performance-auditor.md
│   │   └── code-change-guardian.md
│   └── skills/                     # 24 curated domain skills
├── AGENTS.md                       # Agent roster & delegation protocol
├── GEMINI.md                       # Minimal Change Policy & audit rules
├── ANTIGRAVITY-FRAMEWORK-README.md # Framework installation notes
└── README.md
```

---

## Specialized Agent Roster

| Agent | Role | Mode |
| :--- | :--- | :--- |
| **`project-manager`** | Coordinates tasks, enforces minimal scope, delegates to specialists, and delivers final reports. | Coordinator |
| **`security-auditor`** | Audits authentication, authorization, input validation, dependency vulnerabilities, and secret exposure. | Read-Only |
| **`ui-ux-auditor`** | Audits responsive design, visual consistency, WCAG accessibility, and browser layout quality. | Read-Only |
| **`functional-tester`** | Tests buttons, navigation, forms, links, dropdowns, menus, and end-to-end user interactions. | Read-Only |
| **`seo-auditor`** | Audits metadata, sitemaps, `robots.txt`, canonical URLs, structured data, and semantic HTML. | Read-Only |
| **`performance-auditor`** | Audits Core Web Vitals, image optimization, JS bundle size, loading, and animation performance. | Read-Only |
| **`code-change-guardian`** | Inspects Git diffs, verifies requested scope, and blocks unrelated edits or unauthorized refactoring. | Read-Only |

---

## Included Skills (24)

### Frontend Design & UI Systems
- `taste-skill` / `taste-skill-v1` — Anti-slop frontend design direction for landing pages, portfolios, and redesigns
- `anthropic-frontend-design` — Distinctive, intentional visual design & typography
- `frontend-design-brain` — Purposeful motion, micro-interactions, visual hierarchy, and SaaS aesthetics
- `impeccable` — Full-spectrum UI/UX critique, polish, typography, spacing, and design-system refinement
- `soft-skill` — High-end agency visual design standards
- `minimalist-skill` — Warm monochrome editorial interfaces & flat bento grids
- `brutalist-skill` — Industrial brutalist & Swiss typographic terminal UI
- `redesign-skill` — Audit-first upgrades for existing websites without breaking functionality
- `stitch-skill` — Semantic `DESIGN.md` design-system generation

### Motion, 3D & Scroll-Driven Video
- `ultimate-animation-skill-pack` — 11-module animation system (CSS, GSAP ScrollTrigger, Framer Motion, Three.js / R3F, GLSL shaders, particles, Lenis, Lottie/Rive, Theatre.js, glassmorphism)
- `premium-web-animations` — Lenis smooth scroll + Motion/Framer Motion + GSAP ScrollTrigger for React/Vite
- `gpt-tasteskill` — Advanced GSAP ScrollTrigger choreography & layout variance
- `apple-scroll-video-website` — 60 FPS Apple-style continuous video/canvas scroll animation blueprint
- `antigravity-video-websites-skill` — Convert videos into scroll-driven canvas frame websites

### Image-to-Code & Brand Direction
- `image-to-code-skill` — Section-by-section visual design generation and faithful code implementation
- `imagegen-frontend-web` — Conversion-aware website design reference generation
- `imagegen-frontend-mobile` — App-native iOS/Android mobile screen concept generation
- `brandkit` — Brand-guidelines boards, logo systems, and identity decks

### Quality, Accessibility & Architecture
- `antigravity-wcag-audit-patterns` — WCAG 2.2 accessibility auditing & remediation playbook
- `antigravity-unslop-ui-audit` — Static frontend design linter & contrast checks
- `vercel-web-design-guidelines` — Web Interface Guidelines compliance review
- `api-auth-patterns` — JWT, Bearer auth, REST, GraphQL, gRPC, WebSockets, Webhooks, and MCP patterns
- `output-skill` — Enforces complete, unabridged code generation without placeholder truncation

---

## Governance & Safety Rules

Defined in [`GEMINI.md`](./GEMINI.md) and [`AGENTS.md`](./AGENTS.md):
- **Strict Minimal Change Policy**: Modify only the requested element or behavior — no unrelated refactors or global style churn.
- **File Protection**: Inspect files and `git status` before editing; never delete or rename files without explicit permission.
- **Read-Only Audits**: All 6 audit/testing agents strictly inspect and report without modifying project source code.
- **Mandatory Final Report**: Every completed task ends with files modified, changes performed, tests executed, results, remaining issues, and scope compliance.

---

## Quick Start

### Option 1: Clone as a Starter Workspace
```bash
git clone https://github.com/TheThas007/GravityKit.git
cd GravityKit
```

### Option 2: Add GravityKit to an Existing Project
Copy the following into your project root:
- `.agents/`
- `AGENTS.md`
- `GEMINI.md`

Antigravity automatically discovers `.agents/`, `GEMINI.md`, and `AGENTS.md` when opened in your workspace, and project-local rules take priority over global defaults.

---

## Frequently Asked Questions

### How does GravityKit stop AI coding agents from breaking unrelated files?
`GEMINI.md` enforces a **Strict Minimal Change Policy**, file protection checks, and mandatory pre/post `git diff` verification. Combined with the read-only `code-change-guardian` subagent, unauthorized refactoring and scope creep are blocked automatically.

### Can I use GravityKit skills for frontend design, GSAP, and Three.js animations?
Yes. GravityKit includes 24 production-grade skills covering anti-slop UI design (`taste-skill`, `impeccable`, `soft-skill`, `minimalist-skill`, `brutalist-skill`), GSAP ScrollTrigger & Lenis smooth scroll (`premium-web-animations`, `ultimate-animation-skill-pack`), Apple-style scroll video websites (`apple-scroll-video-website`), WCAG 2.2 accessibility (`antigravity-wcag-audit-patterns`), and API authentication patterns (`api-auth-patterns`).

### How do I install GravityKit in an existing repository?
Copy `.agents/`, `AGENTS.md`, and `GEMINI.md` into the root of your repository. Antigravity automatically discovers and applies them with project-local priority.

---

## License

Licensed under the [MIT License](./LICENSE). Free to use, fork, and customize for personal and commercial projects.

## Author

**Selvanantham Thasmilan** — [GitHub](https://github.com/TheThas007) · [Portfolio](https://thasz.netlify.app/)
