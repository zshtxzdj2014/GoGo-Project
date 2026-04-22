# GoGo Project / 走你，项目！

A **portable Agent Skill / rules package** for non-technical users, compatible with CC Switch and bundled with adapters for Codex, Claude Code, Kiro, Windsurf, Cursor, and Trae.  
Users can describe a project idea in plain language, and the skill turns it into a **practical, development-ready project plan**.

Example:

> I want to build a pet clinic management system for receptionists and doctors, with appointments, medical records, billing, and pet profiles.

The skill helps refine the idea and outputs a structured plan, including:

- Project positioning
- Core modules
- Page / route suggestions
- Backend service suggestions
- Data model suggestions
- Roles and permissions
- Recommended implementation order

---

## Features

- **Beginner-friendly**: no technical terms required
- **One-sentence start**: users describe the idea first, the skill asks follow-up questions if needed
- **Plain-language guidance**: it does not force users to choose frameworks, databases, or API styles upfront
- **Layered output**: starts with a base plan, then expands only when needed
- **Structured output**: readable for non-technical users, useful for developers
- **Output mode support**: the same request can be produced in different styles depending on the use case
- **Language localization support**: can follow the user’s language automatically or output in Chinese, English, bilingual, or mixed localized form

---

## Output Modes

Users can ask for different output styles:

### 1. Ready-to-use Mode
Best for:
- direct copy/paste
- direct submission
- direct GitHub upload
- final delivery

Features:
- final content only
- no advisory text
- no author notes
- no naming notes, license suggestions, or customization notes

### 2. Discussion Mode
Best for:
- exploring options
- reviewing suggestions
- iterating before finalizing

Features:
- includes light suggestions
- can point out missing details
- can suggest reasonable next steps

### 3. Detailed Planning Mode
Best for:
- more complete product planning
- further breakdown into pages, data, APIs, and implementation order
- handoff to a product or engineering team

Features:
- fuller structure
- deeper breakdown
- more suitable for implementation planning

If not specified, the default mode is **Ready-to-use Mode**.

---

## Language and Localization

Users can also specify the output language, for example:

- Use Chinese
- Use English
- Give me a bilingual version
- Make it suitable for an overseas team
- Keep local business terms in Chinese, but write the rest in English

Default behavior:

- The skill follows the user’s language by default
- If the user explicitly requests a language, that request takes priority
- If the user asks for bilingual output, the skill provides both Chinese and English
- If the user wants an overseas-team-friendly version, the skill uses more natural international product terminology instead of literal translation
- If some local business terms should not be translated literally, the skill can keep the original term and add clarification

Full language-following and localization rules are documented in:
- `LANGUAGE.md`

---

## Usage

### 1. Import into CC Switch
Import this repository as a skill into CC Switch Skills Manager.

Core files:

- `SKILL.md`
- `LANGUAGE.md`
- `examples.md`
- `reference.md`
- `agents/openai.yaml`
- `templates/*.md`

---

### 2. Start with plain language
Example:

```text
I want to build a pet clinic management system for receptionists and doctors, with appointments, medical records, billing, and pet profiles.
```

If the input is incomplete, the skill asks simple follow-up questions, such as:

- Who is this project for?
- What are the top 3 features you want?
- Is this admin-only, or should end users also use it?
- Do you need login, payments, file uploads, notifications, or reports?

---

### 3. Choose output mode and language
Users can also specify preferences like:

```text
Give me the ready-to-use version.
```

```text
Start with discussion mode.
```

```text
Give me the detailed planning version.
```

```text
Output in English.
```

```text
Give me a bilingual version.
```

```text
Keep local business terms in Chinese, but write everything else in English.
```

Defaults:
- Output mode: **Ready-to-use Mode**
- Output language: **follow the user’s language**

---

## Repository Structure

```text
gogo-project/
│  README.md
│  README_en.md
│  LANGUAGE.md
│  examples.md
│  reference.md
│  SKILL.md
│
├─agents
│      openai.yaml
│
└─templates
        approval-flow.md
        api-outline.md
        backend-service.md
        data-design.md
        data-pipeline.md
        data-quality-checklist.md
        data-task.md
        evidence-gap.md
        feature-flag-checklist.md
        frontend-project.md
        implementation-plan.md
        incident-analysis.md
        incident-timeline.md
        internal-tool-blueprint.md
        internal-tool.md
        launch-plan.md
        metric-dictionary.md
        ownership-routing.md
        page-list.md
        permission-matrix.md
        priority-rules.md
        product-requirements.md
        project-bootstrap.md
        regression-test.md
        release-plan.md
        report-schema.md
        review-findings.md
        risk-categories.md
        rollback-observability.md
        rollout-plan.md
        route-plan.md
        smoke-test.md
        test-matrix.md
        test-plan.md
        triage-board.md
```

---

## Multi-Tool Compatibility

This repository now ships multiple integration layers:

- **Portable Agent Skill**: root `SKILL.md`
- **Codex**: `.agents/skills/gogo-project/`
- **Claude Code**: `.claude/skills/gogo-project/`, plus root `CLAUDE.md`
- **Kiro**: `.kiro/skills/gogo-project/`, plus `.kiro/steering/gogo-project.md`
- **Windsurf**: `.windsurf/skills/gogo-project/`
- **Cursor**: `.cursor/rules/gogo-project.mdc`, plus root `AGENTS.md`
- **Trae**: `.trae/project_rules.md` and `.trae/rules/project_rules.md`

If you want to drop this into an existing workspace, copy the matching directory. If you want to distribute it as a standalone skill, use the root `SKILL.md` as the canonical source.

The repository tree shown below focuses on the core skill files; the compatibility directories are generated alongside them.

## Default Technical Assumptions

If the user does not specify a stack, the skill defaults to a typical mid-sized web application setup:

- **Frontend**: Next.js + TypeScript + Tailwind + shadcn/ui
- **Backend**: Node.js / Next.js API
- **Database**: PostgreSQL
- **Data access**: Prisma
- **Authentication**: login + roles and permissions
- **Deployment**: Docker-capable
