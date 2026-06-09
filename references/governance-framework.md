# Agent Workspace Governance Framework

## Why This Exists

Agent workspaces naturally accumulate:

- skills
- workflows
- automations
- memory files
- scripts
- templates
- design systems
- document indexes
- project assets
- user preferences

Without governance, the user eventually cannot answer:

- What assets do I already have?
- Which skill should trigger for this task?
- Is this new thing actually different from an existing skill?
- Which document or asset is authoritative?
- Did we register and validate this, or did it only exist in a chat?

This framework keeps reusable agent capabilities discoverable, non-duplicative, and maintainable.

## The Operating Rule

```text
Classify before creating.
Search before adding.
Register before using.
Validate before trusting.
```

## Asset Types

| Type | What It Means | Common Location |
|---|---|---|
| Skill | Triggerable reusable agent behavior | `skills/<skill-name>/SKILL.md` |
| Workflow | Stable process or operating rule | `workflows/*.md` |
| Automation | Scheduled or event-driven agent run | `automations/` |
| Memory | Durable facts, preferences, decisions | `memory/` |
| Script | Repeatable executable action | `scripts/` |
| Reference | Long documentation or source material | `references/` |
| Asset | Template, image, design system, example file | `assets/` or an asset library |
| Index | Map that makes other assets findable | `asset-map.md`, `INDEX.md` |

## Decision Tree

Ask these questions before adding anything:

1. Will this be reused?
2. Is there already an asset that covers it?
3. Is this behavior, knowledge, executable logic, or static material?
4. Who or what should trigger it?
5. What is the source of truth?
6. How will a future agent find it?
7. How can we verify it works?

If there is no future reuse, do not add it to the durable system.

## Common Mistakes

### Mistake: Turning Every Useful Thing Into A Skill

Not every reusable thing is a skill.

- A design system is usually an asset.
- A long policy doc is usually a reference.
- A scheduled report is usually an automation.
- A stable preference is memory.
- A deterministic command should be a script.

### Mistake: Adding A New Skill When A Route Update Is Enough

If an existing skill can handle the task with a clearer trigger or an added reference, update that skill or the asset map instead of creating another one.

### Mistake: No Registry

If a skill, workflow, or asset is not registered, future agents may not know it exists.

### Mistake: No Validation

Instructions without validation become folklore. Every durable asset needs at least one check, even if it is only a manual checklist.

## Minimum Registration Fields

Every durable asset should be registered with:

```text
Name
Path or URL
Type
Trigger or use case
Authority status
Maintenance method
Validation method
```

## Review Rhythm

Do not rely only on periodic cleanup. Governance should happen at write time.

Use periodic review only to catch drift:

- duplicate skills
- stale references
- broken paths
- abandoned automations
- conflicting preferences
- assets with no owner or trigger

For most individual users and small teams, a monthly lightweight review is enough.
