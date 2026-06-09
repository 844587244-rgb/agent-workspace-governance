# Agent Workspace Governance

Agent workspaces are starting to sprawl.

People add skills, MCP servers, workflows, prompts, automations, memories, templates, scripts, and design assets. A few weeks later, the agent no longer knows what to read, what to trust, what to ignore, or whether it should create yet another tool.

This repo contains a reusable skill that gives agents a governance layer before they add more durable capabilities.

```text
Classify before creating.
Search before adding.
Register before using.
Validate before trusting.
```

## What This Is

`agent-workspace-governance` is a local agent skill for managing long-lived agent workspace assets.

It helps an agent decide whether a new request should become:

- a new skill
- an update to an existing skill
- a workflow
- an automation
- a memory or preference
- a script
- a reference document
- a design asset
- a document index
- or just a one-off draft that should not be persisted

The goal is not to add more tools. The goal is to stop the workspace from becoming an unmanaged pile of tools.

## The Problem

Modern agent workflows often break down in predictable ways:

- A user installs multiple overlapping skills and forgets which one should trigger.
- A useful prompt becomes buried in chat history instead of becoming a reusable workflow.
- A design reference is treated like a skill, even though it should be indexed as an asset.
- A new document supersedes an older one, but the agent still reads the stale file.
- An automation exists, but nobody remembers its schedule, output, or skip conditions.
- A preference is saved globally even though it only applies to one project.

These are not execution problems. They are governance problems.

## When To Use This Skill

Use it before creating, installing, updating, or making reusable any durable agent capability:

- "Create a new skill for this"
- "Make this workflow reusable"
- "Install this skill"
- "Remember this preference"
- "Add this to my agent workspace"
- "Organize my Markdown docs"
- "Create an asset index"
- "Add this design system"
- "Turn this repeated task into an automation"

Do not use it for disposable drafts or one-off analysis unless the user explicitly asks to persist the result.

## How It Works

The skill asks a small intake checklist before writing anything durable:

```text
Type: skill / workflow / automation / memory / preference / script / template / design asset / document index / project asset / one-off
Reuse: one-time / likely reusable / durable
Trigger: user / agent / automation / project script / external tool
Existing entry: path, name, or none found
Registry target: where this will be indexed
Validation: command, dry-run, checklist, or manual verification
```

Then it follows a seven-step workflow:

1. Classify the request.
2. Search existing related assets.
3. Route it to the correct asset type.
4. Create or update the smallest durable artifact.
5. Register it in an asset map or index.
6. Validate it with the lightest useful check.
7. Report what changed and what remains unresolved.

## Example

A user says:

```text
I found another design skill. Add it to my workspace.
```

Without governance, the agent may install it immediately.

With this skill, the agent should first ask:

- Does this duplicate an existing design skill?
- Is it actually a workflow, or just a design reference?
- Should it update the design router instead of becoming a new skill?
- Is there a `DESIGN.md`, component library, screenshot set, or template that should be registered as an asset?
- How will future sessions know when to use it?

See [examples/design-skill-routing.md](examples/design-skill-routing.md) for a concrete walkthrough.

## Install

Copy this folder into your agent skills directory.

For Codex-style local skills:

```bash
cp -R agent-workspace-governance ~/.codex/skills/
```

Then start a new agent session so the skill list can refresh.

## Structure

```text
agent-workspace-governance/
├── SKILL.md
├── README.md
├── examples/
│   └── design-skill-routing.md
└── references/
    ├── asset-map-template.md
    ├── governance-framework.md
    └── skill-template.md
```

## Recommended Setup

Create an asset map for your own workspace using:

```text
references/asset-map-template.md
```

That map becomes the registry for:

- skills
- workflows
- automations
- design assets
- document indexes
- scripts
- stable preferences
- current authoritative sources

## What This Is Not

This is not:

- a skill marketplace
- an installer
- an MCP registry
- a memory database
- a recommendation engine

It is a routing and governance skill. It helps the agent decide when not to create another tool.

## License

MIT
