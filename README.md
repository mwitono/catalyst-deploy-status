# catalyst-project-init

A Cowork skill for initializing and scaffolding new Zoho Catalyst projects from scratch.

## What this skill does

Guides you through the complete process of setting up a new Zoho Catalyst project — including:

- Installing and configuring the Catalyst CLI
- Creating and linking a project in the Catalyst console
- Initializing AppSail, Functions, and Client components
- Generating production-ready project scaffolds for Python and Node.js
- Configuring `app-config.json`, environment variables, and `.gitignore`
- Local testing with `catalyst serve` before deploying

## Skill Structure

```
catalyst-project-init/
├── SKILL.md                          # Main skill — full init workflow, CLI reference
└── references/
    ├── python-scaffold.md            # Complete Python project scaffold + file templates
    └── nodejs-scaffold.md            # Complete Node.js project scaffold + file templates
```

## Trigger phrases

This skill triggers when you say things like:

- "Create a new Catalyst project"
- "Initialize Catalyst for my app"
- "Set up Catalyst AppSail from scratch"
- "Scaffold a new Catalyst project"
- "How do I start a Catalyst project?"
- "Init Catalyst for Python / Node.js"

## Related Skills

| Skill | Repo |
|---|---|
| Deploy Python app | [catalyst-deploy-python](https://github.com/mwitono/catalyst-deploy-python) |
| Deploy Node.js app | [catalyst-deploy-nodejs](https://github.com/mwitono/catalyst-deploy-nodejs) |
| Push skill to GitHub | [push-skill-to-github](https://github.com/mwitono/push-skill-to-github) |

## Key CLI Commands

```bash
npm install -g zcatalyst-cli   # Install CLI
catalyst login                  # Authenticate
catalyst init                   # Initialize project
catalyst appsail:add            # Add AppSail to existing project
catalyst functions:add          # Add a function
catalyst serve                  # Local dev server
catalyst deploy                 # Deploy to development
```

## Based on

- [Zoho Catalyst CLI Documentation](https://docs.catalyst.zoho.com/en/cli/v1/cli-command-reference/)
- [Zoho Catalyst AppSail](https://docs.catalyst.zoho.com/en/serverless/help/appsail/introduction/)
- Last synced: May 2026
