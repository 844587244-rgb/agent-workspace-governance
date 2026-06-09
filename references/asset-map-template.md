# Agent Asset Map

Use this file as the main routing index for a personal or team agent workspace.

## Purpose

This map answers:

- What assets exist?
- Which one is authoritative?
- When should each asset be used?
- Where should new durable assets be registered?

## Workspace Entrypoints

| Area | Path or URL | Purpose | Authority |
|---|---|---|---|
| Main memory | `$MEMORY_HOME/START_HERE.md` | New session entrypoint | Current |
| Current priorities | `$MEMORY_HOME/current.md` | Active goals and priorities | Current |
| Workflow index | `$MEMORY_HOME/workflows/INDEX.md` | Process entrypoints | Current |
| Project index | `$MEMORY_HOME/projects/INDEX.md` | Project context | Current |

## Workflows

| Workflow | Path | Trigger | Authority | Maintenance |
|---|---|---|---|---|
| Example PRD workflow | `$MEMORY_HOME/workflows/prd.md` | PRD, requirements, review materials | Current | Update when writing rules change |

## Skills

| Skill | Path | Use | Status | Validation |
|---|---|---|---|---|
| agent-workspace-governance | `skills/agent-workspace-governance` | Govern durable agent workspace assets | Current | Frontmatter + registry check |

## Automations

| Automation | ID or Path | Schedule/Event | Output | Status | Skip Conditions |
|---|---|---|---|---|---|
| Example weekly report | `automations/weekly-report` | Weekly | Markdown report | Active | Skip if no source changes |

## Design And Creative Assets

| Asset | Path or URL | Type | Used By | Status |
|---|---|---|---|---|
| Example design system | `assets/design-system/DESIGN.md` | Design asset | UI generation skill | Current |

## Document And Knowledge Assets

| Asset | Path or URL | Type | Related Workflow | Authority |
|---|---|---|---|---|
| Example doc index | `$MEMORY_HOME/projects/document-index.md` | Document index | PRD / reporting | Current |

## Preferences

| Preference | Scope | Source | Updated | Status |
|---|---|---|---|---|
| Example tone preference | Writing | User confirmed | YYYY-MM-DD | Current |

## Pending Assets

Do not let this section grow indefinitely.

| Candidate | Type | Why Pending | Decision Needed |
|---|---|---|---|
| Example new design skill | Skill candidate | Overlaps existing design route | Decide reuse vs new skill |

## Registration Rule

Every durable asset must have:

```text
Name / Path / Type / Trigger or Use / Authority Status / Maintenance / Validation
```
