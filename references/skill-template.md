---
name: skill-name
description: Use when the user asks to do a specific repeatable task. Include clear trigger phrases, task types, and boundaries so the agent knows when to load this skill.
metadata:
  short-description: One-line summary
---

# Skill Name

## When To Use

Use this skill when:

- The user asks for...
- The task involves...
- The workflow repeats...

Do not use this skill when:

- The task is one-off.
- Another existing skill is the authoritative route.
- The user explicitly asks not to persist or reuse the workflow.

## Required Sources

Read only the files needed for the task:

```text
references/source-a.md
references/source-b.md
```

If the source is external or project-specific, state how to resolve it.

## Workflow

1. Confirm the task type.
2. Load the minimum required context.
3. Execute the workflow.
4. Validate the result.
5. Report changes, outputs, and any unresolved issues.

## Scripts

If a deterministic action exists, prefer a script:

```text
scripts/example.sh --help
```

Do not retype large logic in the skill body when a script can do it reliably.

## Assets

Use bundled assets only when they are required:

```text
assets/template.md
assets/example.png
```

## Validation

Before final response, check:

- Required source files were read.
- The output matches the workflow.
- Any files created or updated are registered in the relevant index.
- Tests, dry-run, or manual checks were run when available.

## Output

Report:

- What was created or updated.
- Where it was saved or registered.
- What validation was run.
- What remains unresolved.
