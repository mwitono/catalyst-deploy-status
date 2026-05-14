---
name: catalyst-project-init
description: >
  Initialize, scaffold, and set up a new Zoho Catalyst project from scratch — including project
  creation, AppSail configuration, function setup, environment variables, and folder structure.
  Use this skill whenever the user wants to start a new Catalyst project, set up Catalyst for
  the first time, scaffold a new app, initialize AppSail, create a catalyst.json, configure a
  new Catalyst environment, or asks "how do I start a Catalyst project", "set up Catalyst for
  my app", "create a new Catalyst project", "init Catalyst", or "scaffold Catalyst AppSail".
  Always use this skill before deploying — do NOT skip initialization.
---

# Catalyst Project Init

Complete guide for initializing and scaffolding a new Zoho Catalyst project from scratch.

## Quick Decision

| Goal | Path |
|---|---|
| Brand new project, nothing exists | → [Full Init Flow](#full-init-flow) |
| Project exists in console, init locally | → [Link Existing Project](#link-existing-project) |
| Add AppSail to existing Catalyst project | → [Add AppSail to Existing Project](#add-appsail-to-existing-project) |
| Add Functions to existing project | → [Add Functions](#add-functions) |
| Set up for Python app | → [references/python-scaffold.md](references/python-scaffold.md) |
| Set up for Node.js app | → [references/nodejs-scaffold.md](references/nodejs-scaffold.md) |

---

## Prerequisites

- [ ] **Node.js** installed — `node -v` (needed for CLI even if app is Python)
- [ ] **Catalyst CLI** installed — `npm install -g zcatalyst-cli`
- [ ] **Zoho account** with Catalyst access — [catalyst.zoho.com](https://catalyst.zoho.com)
- [ ] Logged in — `catalyst login`

Install CLI:
```bash
npm install -g zcatalyst-cli
catalyst login        # opens browser for Zoho auth
catalyst --version    # verify install
```

---

## Full Init Flow

### Step 1 — Create Project in Console

Before initializing locally, create the project in the Catalyst console:

1. Go to [console.catalyst.zoho.com](https://console.catalyst.zoho.com)
2. Click **New Project**
3. Enter a project name (e.g. `my-python-app`)
4. Click **Go to Project**

> You can also create the project during `catalyst init` — it will list existing projects
> and offer to create a new one.

### Step 2 — Create Local Project Folder

```bash
mkdir my-catalyst-app && cd my-catalyst-app
```

### Step 3 — Run catalyst init

```bash
catalyst init
```

**CLI prompts and recommended answers:**

| Prompt | Recommended answer |
|---|---|
| Select your project | Choose existing or create new |
| Initialize project with the following components? | Select based on your need |
| Select component — Functions? | Yes if you need serverless logic |
| Select component — Client? | Yes if you have a frontend |
| Select component — AppSail? | Yes if deploying a full web app |
| Select AppSail runtime type | Catalyst-Managed Runtime |
| Select runtime | Python / Node.js (match your app) |
| Build path | Path to your app directory (e.g. `.`) |

After init, Catalyst creates:
```
my-catalyst-app/
├── catalyst.json          # Master project config — DO NOT edit manually
├── .catalystrc            # Local auth config
├── functions/             # Serverless functions (if selected)
├── client/                # Web client (if selected)
└── app-config.json        # AppSail config (if selected)
```

### Step 4 — Configure app-config.json

Edit `app-config.json` to set your startup command and env vars:

```json
{
  "name": "my-app",
  "stack": "python",
  "command": "python app.py",
  "port": null,
  "memory": 256,
  "env_variables": {
    "ZOHO_CLIENT_ID": "",
    "ZOHO_CLIENT_SECRET": "",
    "ZOHO_REFRESH_TOKEN": "",
    "ZOHO_BOOKS_ORG_ID": "",
    "ZOHO_ACCOUNTS_URL": "https://accounts.zoho.com"
  }
}
```

For Node.js:
```json
{
  "name": "my-node-app",
  "stack": "nodejs",
  "command": "node app.js",
  "port": null,
  "memory": 256,
  "env_variables": {
    "NODE_ENV": "production"
  }
}
```

### Step 5 — Verify catalyst.json

`catalyst.json` is auto-generated. Verify it looks correct:

```json
{
  "project": {
    "project_name": "my-catalyst-app",
    "project_id": "YOUR_PROJECT_ID",
    "platform": "catalyst"
  },
  "environments": {
    "development": {
      "hostname": "catalyst.zoho.com"
    }
  }
}
```

> **Never edit `catalyst.json` manually** — use CLI commands instead.

### Step 6 — Test Locally

```bash
catalyst serve
```

This starts a local development server. Visit the URL shown in terminal.
AppSail apps will be available at the local AppSail URL printed by the CLI.

### Step 7 — Deploy

```bash
catalyst deploy
```

See [catalyst-deploy-python](https://github.com/mwitono/catalyst-deploy-python) or
[catalyst-deploy-nodejs](https://github.com/mwitono/catalyst-deploy-nodejs) for full deploy guides.

---

## Link Existing Project

If the project already exists in the Catalyst console and you want to work on it locally:

```bash
mkdir my-app && cd my-app
catalyst init
# Select the existing project from the list
```

Or pull an existing project's resources:
```bash
catalyst pull
```

This downloads functions, client, and AppSail configs from the console to your local directory.

---

## Add AppSail to Existing Project

If you already have a `catalyst.json` but no AppSail:

```bash
cd my-catalyst-project
catalyst appsail:add
```

CLI will prompt for:
- **Runtime type**: Catalyst-Managed Runtime or Docker Image
- **Runtime**: Python / Node.js / Java
- **Build path**: path to your app source
- **Service name**: a name for the AppSail service

This creates `app-config.json` in your app directory and updates `catalyst.json`.

---

## Add Functions

Add a serverless function to an existing project:

```bash
cd my-catalyst-project
catalyst functions:add
```

CLI prompts:
- **Function name**: e.g. `invoiceProcessor`
- **Stack**: Java / Node.js / Python
- **Runtime**: e.g. Node 20, Python 3.9
- **Function type**: BasicIO / AdvancedIO / Event / Cron

Function types:
| Type | Use case |
|---|---|
| BasicIO | Simple input/output, returns string |
| AdvancedIO | Full HTTP request/response handling |
| Event | Triggered by Catalyst events (Data Store, Auth) |
| Cron | Scheduled execution |
| Job | Triggered by Job Scheduling service |

---

## Project Directory Structure

Full structure after initializing all components:

```
my-catalyst-app/
├── catalyst.json                  # Master config (auto-managed)
├── .catalystrc                    # Auth config (do not commit)
│
├── functions/                     # Serverless Functions
│   ├── myFunction/
│   │   ├── index.js               # Node.js entry point
│   │   ├── catalyst-config.json   # Function config (stack, type)
│   │   └── package.json
│   └── requirements.txt           # Python deps (if Python function)
│
├── client/                        # Web Client
│   ├── index.html
│   └── clientpackage.json
│
└── my-app/                        # AppSail app directory
    ├── app-config.json            # AppSail config
    ├── app.py / app.js            # Main entry file
    └── requirements.txt / package.json
```

---

## .gitignore for Catalyst Projects

Always add this `.gitignore`:

```gitignore
# Catalyst auth — never commit
.catalystrc

# Dependencies
node_modules/
__pycache__/
*.pyc
.env

# Build outputs
dist/
build/
.next/

# OS files
.DS_Store
Thumbs.db
```

---

## Environment Variables Best Practices

| Where | Use for |
|---|---|
| `app-config.json` → `env_variables` | Dev environment values before deploy |
| Catalyst Console → Configurations | Production values (set after promoting) |
| `.env` file (local only) | Local development only — never deploy |

Never commit secrets. Use `env_variables` in `app-config.json` for dev, and set production
values directly in the console.

---

## Useful CLI Commands Reference

```bash
# Setup
npm install -g zcatalyst-cli    # Install CLI
catalyst login                   # Authenticate
catalyst --version               # Check version

# Project
catalyst init                    # Initialize new project
catalyst pull                    # Pull project from console
catalyst project:list            # List all projects

# Components
catalyst appsail:add             # Add AppSail service
catalyst functions:add           # Add a function
catalyst serve                   # Local dev server

# Deploy
catalyst deploy                  # Deploy all components
catalyst appsail:deploy          # Deploy AppSail only
catalyst deploy --only client    # Deploy client only
catalyst deploy --only functions # Deploy functions only

# Logs & Debug
catalyst logs --app <name>       # View AppSail logs
```

---

## Further Reading

- [references/python-scaffold.md](references/python-scaffold.md) — Full Python project scaffold with file templates
- [references/nodejs-scaffold.md](references/nodejs-scaffold.md) — Full Node.js project scaffold with file templates

---

*Based on Zoho Catalyst CLI documentation — last synced May 2026*
