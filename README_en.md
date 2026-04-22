# GoGo Project / 走你，项目！

A **portable Agent Skill / rules package** for non-technical users, compatible with CC Switch and bundled with adapters for Codex, Claude Code, Gemini CLI, Kiro, Windsurf, Cursor, OpenCode, and Trae.  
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
- **Gemini CLI**: `.gemini/skills/gogo-project/`, plus root `GEMINI.md`
- **Kiro**: `.kiro/skills/gogo-project/`, plus `.kiro/steering/gogo-project.md`
- **Windsurf**: `.windsurf/skills/gogo-project/`
- **Cursor**: `.cursor/rules/gogo-project.mdc`, plus root `AGENTS.md`
- **OpenCode**: `.opencode/skills/gogo-project/`
- **Trae**: `.trae/project_rules.md` and `.trae/rules/project_rules.md`

If you want to drop this into an existing workspace, copy the matching directory. If you want to distribute it as a standalone skill, use the root `SKILL.md` as the canonical source.

The repository tree shown below focuses on the core skill files; the compatibility directories are generated alongside them.

## Install by Tool

The easiest way to understand this repository is to split installation into two modes:

- **Global install**: install once and reuse across many projects
- **Project install**: place it inside one specific project so it travels with that repo

Most tools support both ideas, but the exact path is not always the same.
Some tools use a `~/.xxx/skills/` directory, while others use app-level global settings.
The sections below show the most reliable setup for each tool.

### 1. CC Switch
Best if you want to import the whole skill directly into CC Switch.

This is closer to a full-package import than a typical global-vs-project choice.

What to do:
- import the whole repository, or the extracted `gogo-project/` folder, into the CC Switch Skills manager
- let CC Switch read the root `SKILL.md`, `LANGUAGE.md`, `examples.md`, `reference.md`, `agents/openai.yaml`, and `templates/`

### 2. Codex
Best if you want to use it as a Codex skill.

Global install:
- place this repository as a complete skill at `~/.codex/skills/gogo-project/`
- inside that `gogo-project/` directory, Codex should be able to see `SKILL.md`, `LANGUAGE.md`, `examples.md`, `reference.md`, `agents/`, and `templates/` directly
- this is the best fit if you want Codex to discover the skill across many projects

Project install:
- copy `.agents/skills/gogo-project/` into your project's `.agents/skills/`
- if you also want shared project-level instructions, copy `AGENTS.md` into the project root

Global example:

```text
~/.codex/
└─skills/
   └─gogo-project/
      ├─SKILL.md
      ├─LANGUAGE.md
      ├─examples.md
      ├─reference.md
      ├─agents/
      └─templates/
```

Project example:

```text
your-project/
├─.agents/
│  └─skills/
│      └─gogo-project/
└─AGENTS.md
```

### 3. Claude Code
Best if you want to use Claude Code skills and memory files together.

Global install:
- copy `.claude/skills/gogo-project/` into `~/.claude/skills/`
- if you also want always-on global memory, maintain your own `~/.claude/CLAUDE.md`
- the repository-root `CLAUDE.md` in this package is better suited to project use, so it is not ideal as a drop-in global file

Project install:
- copy `.claude/skills/gogo-project/` into your project's `.claude/skills/`
- also copy `CLAUDE.md` into the project root so Claude Code can pick up the shared project instructions more easily

Global example:

```text
~/.claude/
└─skills/
   └─gogo-project/
```

Project example:

```text
your-project/
├─.claude/
│  └─skills/
│      └─gogo-project/
└─CLAUDE.md
```

### 4. Gemini CLI
Best if you want both an on-demand skill and optional context files in Gemini CLI.

Global install:
- copy `.gemini/skills/gogo-project/` into `~/.gemini/skills/`
- Gemini CLI also supports the alias path `~/.agents/skills/gogo-project/`, so you can use the shared Agent Skills layout if you prefer
- if you want always-on global context, maintain your own `~/.gemini/GEMINI.md`

Project install:
- copy `.gemini/skills/gogo-project/` into your project's `.gemini/skills/`
- if you want Gemini CLI to carry this guidance by default inside the project, also copy `GEMINI.md` into the project root
- simple rule of thumb:
  - `SKILL.md` is for on-demand activation
  - `GEMINI.md` is for always-on context

Global example:

```text
~/.gemini/
├─skills/
│  └─gogo-project/
└─GEMINI.md
```

Project example:

```text
your-project/
├─.gemini/
│  └─skills/
│      └─gogo-project/
└─GEMINI.md
```

### 5. Cursor
Best if you want to use it through Cursor Rules.

Global install:
- Cursor's global guidance does not live in a `skills/` folder
- instead, use `Cursor Settings > Rules` and add the shared guidance as **User Rules**
- note that User Rules are plain text, not `.mdc` files

Project install:
- copy `.cursor/rules/gogo-project.mdc` into your project's `.cursor/rules/`
- if you want to keep one shared instruction file for the repo, also copy `AGENTS.md`

Global entry point:
- `Cursor Settings > Rules` -> `User Rules`

Project example:

```text
your-project/
├─.cursor/
│  └─rules/
│      └─gogo-project.mdc
└─AGENTS.md
```

### 6. Kiro
Best if you want both a Kiro skill and a steering file.

Global install:
- copy `.kiro/skills/gogo-project/` into `~/.kiro/skills/`
- also copy `.kiro/steering/gogo-project.md` into `~/.kiro/steering/`

Project install:
- copy `.kiro/skills/gogo-project/` into your project's `.kiro/skills/`
- also copy `.kiro/steering/gogo-project.md` into your project's `.kiro/steering/`

Global example:

```text
~/.kiro/
├─skills/
│  └─gogo-project/
└─steering/
   └─gogo-project.md
```

Project example:

```text
your-project/
└─.kiro/
   ├─skills/
   │  └─gogo-project/
   └─steering/
      └─gogo-project.md
```

### 7. Windsurf
Best if you want to use it as a Windsurf skill.

Global install:
- copy `.windsurf/skills/gogo-project/` into `~/.codeium/windsurf/skills/`
- this is the best fit if you want to reuse the skill across multiple workspaces

Project install:
- copy `.windsurf/skills/gogo-project/` into your project's `.windsurf/skills/`
- if you also want a shared project-level instruction file, copy `AGENTS.md`

Global example:

```text
~/.codeium/
└─windsurf/
   └─skills/
      └─gogo-project/
```

Project example:

```text
your-project/
├─.windsurf/
│  └─skills/
│      └─gogo-project/
└─AGENTS.md
```

### 8. OpenCode
Best if you want to use it as a native OpenCode skill.

Global install:
- copy `.opencode/skills/gogo-project/` into `~/.config/opencode/skills/`
- OpenCode also supports `~/.agents/skills/` and `~/.claude/skills/`, so a shared global Agent Skills layout can often be reused

Project install:
- copy `.opencode/skills/gogo-project/` into your project's `.opencode/skills/`
- the official OpenCode docs also say it can discover `.agents/skills/` and `.claude/skills/`, so existing Codex or Claude-style installs can often be reused
- but if you are installing it specifically for OpenCode, `.opencode/skills/` is the clearest native path

Global example:

```text
~/.config/
└─opencode/
   └─skills/
      └─gogo-project/
```

Project example:

```text
your-project/
└─.opencode/
   └─skills/
      └─gogo-project/
```

### 9. Trae
Best if you want to use it as project rules in Trae.

For now, the safest documented setup is the **project install**.
During this compatibility pass, I did not find a global skills/rules path solid enough to recommend as a standard install target, so the instructions below stay project-scoped on purpose.

Project install:
- start by copying `.trae/project_rules.md` into your project's `.trae/`
- if your Trae version prefers `.trae/rules/project_rules.md`, use the bundled file at that path instead
- if you are not sure which path your version uses, the simplest option is to copy both

Project example:

```text
your-project/
└─.trae/
   ├─project_rules.md
   └─rules/
      └─project_rules.md
```

### Quick choice
If you just want the short version:

- want one install for many projects: look at the **global install** for `Codex`, `Claude Code`, `Gemini CLI`, `Kiro`, `Windsurf`, and `OpenCode`
- want something that ships with a repo: use the **project install** for each tool
- `Cursor`: global goes through `User Rules`, project goes through `.cursor/rules/`
- `Trae`: prefer the project install for now

## Default Technical Assumptions

If the user does not specify a stack, the skill defaults to a typical mid-sized web application setup:

- **Frontend**: Next.js + TypeScript + Tailwind + shadcn/ui
- **Backend**: Node.js / Next.js API
- **Database**: PostgreSQL
- **Data access**: Prisma
- **Authentication**: login + roles and permissions
- **Deployment**: Docker-capable
