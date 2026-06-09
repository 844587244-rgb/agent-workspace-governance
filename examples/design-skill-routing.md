# Example: Design Skill Routing

## Scenario

A user says:

```text
I found a new design skill. Add it to my agent workspace.
```

This is a common failure point for agent workspaces. Design capabilities often overlap:

- prototype strategy
- UI generation
- redesign
- image-to-code
- design-system references
- component libraries
- visual taste prompts
- screenshot QA

Without governance, the agent may install every new design-related asset as another skill. Over time, nobody knows which skill should trigger.

## Step 1: Classify

Ask what the new thing actually is:

| Question | Possible Answer |
|---|---|
| Is it executable behavior? | Maybe a skill |
| Is it a repeatable process? | Maybe a workflow |
| Is it a design system or style guide? | Design asset |
| Is it a screenshot, template, or component example? | Asset |
| Is it only inspiration? | Reference |
| Does it run validation? | Script or QA workflow |

Do not call it a skill just because it is useful.

## Step 2: Search Existing Routes

Before adding anything, search the current workspace map:

```text
design
prototype
figma
image-to-code
redesign
DESIGN.md
```

Look for existing routes such as:

| Existing Route | Purpose |
|---|---|
| Prototype strategy | Decide fidelity and prototyping method |
| Open design workflow | Turn product intent into UI direction |
| Image-to-code | Implement from screenshots or mockups |
| Redesign workflow | Improve an existing page or app |
| Design system assets | Provide tokens, layout rules, and style constraints |
| Browser QA | Validate the rendered page |

## Step 3: Decide The Correct Action

Use this decision rule:

| If The New Thing Is... | Do This |
|---|---|
| A new visual reference | Register it as a design asset |
| A design system file | Register it as a `DESIGN.md` or design-system asset |
| A better version of an existing workflow | Update the existing skill or route |
| A narrow style pack | Register it as optional style context |
| A validation command | Add it as a script or QA workflow |
| A genuinely new repeatable behavior | Create a new skill |

## Step 4: Create Only If Needed

Create a new skill only when all are true:

- The task will repeat.
- The trigger is clear.
- Existing routes do not cover it cleanly.
- The workflow has stable steps.
- There is a validation method.

If any condition is missing, keep it as a reference or pending asset.

## Step 5: Register

Add the final decision to the workspace asset map:

```text
Name / Path / Type / Trigger or Use / Authority Status / Maintenance / Validation
```

Example:

| Name | Path | Type | Trigger | Authority | Validation |
|---|---|---|---|---|---|
| Enterprise SaaS DESIGN.md | `assets/design/enterprise-saas/DESIGN.md` | Design asset | Internal tools and dashboards | Current | Lint or manual review |

## Outcome

The agent does not blindly add a new design skill.

It either:

- updates an existing route
- registers a design asset
- adds a reference
- creates a script
- or creates a new skill only when the new behavior is genuinely distinct

This keeps the design workspace understandable as it grows.
