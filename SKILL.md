---
name: agent-workspace-governance
description: Use when a user wants to create, install, update, organize, or make reusable any agent skill, workflow, automation, memory rule, preference, document index, script, template, design asset, or other long-lived agent capability. Prevents asset sprawl by requiring classification, deduplication, routing, registration, and validation before adding durable assets.
metadata:
  short-description: Govern agent skills, workflows, automations, memory, and reusable assets
---

# Agent Workspace Governance

This skill prevents an agent workspace from becoming a pile of unmanaged skills, prompts, workflows, automations, memories, scripts, and assets.

Use it before creating or modifying any durable agent asset.

## Core Principle

```text
Classify before creating.
Search before adding.
Register before using.
Validate before trusting.
```

## When To Use

Use this skill when the user says or implies:

- create a skill / make a skill / install a skill / update this skill
- make this workflow reusable
- remember this preference permanently
- add an automation / scheduled report / reminder workflow
- organize my agent assets
- create an index / asset map / document registry
- add a design system / template / reusable prompt / script
- turn this repeated task into a reusable agent capability

Do not use this skill for one-off drafts, temporary notes, or disposable analysis unless the user asks to make them reusable.

## Required References

Read only what is needed:

```text
references/governance-framework.md
references/asset-map-template.md
references/skill-template.md
```

## Intake Gate

Before creating or updating a durable asset, answer:

```text
Type: skill / workflow / automation / memory / preference / script / template / design asset / document index / project asset / one-off
Reuse: one-time / likely reusable / durable
Trigger: user / agent / automation / project script / external tool
Existing entry: path, name, or none found
Registry target: where this will be indexed
Validation: command, dry-run, checklist, or manual verification
```

If these answers are unclear, keep the output as a draft and do not write it into the long-term system yet.

## Workflow

1. **Classify** the requested addition.
2. **Search** for existing related assets before adding anything new.
3. **Route** it to the correct asset type and location.
4. **Create or update** the smallest durable artifact that solves the problem.
5. **Register** it in an asset map or index.
6. **Validate** it with the lightest useful check.
7. **Report** what changed, where it was registered, and what remains unresolved.

## Routing Rules

- If it defines how the agent should work repeatedly, it may be a skill or workflow.
- If it is only reference material, it should be an asset or reference, not a skill.
- If it runs on a schedule or event, it is an automation.
- If it records a stable fact or user preference, it belongs in memory or a preference registry.
- If it is executable and deterministic, put it in a script instead of writing long instructions.
- If it is a design system, template, image, or example file, register it as an asset.
- If an existing route already covers it, update the route instead of creating a duplicate.

## Skill Creation Rule

Create a new skill only when all are true:

- The task will repeat.
- The trigger is clear.
- Existing skills do not cover it cleanly.
- The workflow has stable steps or standards.
- There is a validation method.

Use the smallest structure that works:

```text
skill-name/
├── SKILL.md
├── references/
├── scripts/
└── assets/
```

Only `SKILL.md` is mandatory. Add `references/`, `scripts/`, or `assets/` only when they genuinely reduce context bloat or improve repeatability.

## Validation

Before finalizing, check:

- New skill has `name` and `description` frontmatter.
- New workflow has a trigger, steps, owner, and success criteria.
- New automation has schedule/event, output, skip conditions, and failure behavior.
- New asset is registered with name, path, type, trigger/use, authority status, and maintenance method.
- New script has a help command, dry run, or minimal fixture.
- No duplicate route was created without explanation.

## Output

Keep the response concise:

```text
Created/updated:
Registered in:
Validation:
Still unresolved:
```

Never print secrets, tokens, cookies, or private credentials.
