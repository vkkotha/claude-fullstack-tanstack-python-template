# Claude Fullstack React + Python Template

A vibe coding template for Claude Code with full framework understanding. This template contains only Claude context files - no scaffolded code. Claude will bootstrap your project fresh each time.

## Tech Stack

- **Frontend:** React 19 + TanStack Start + Tailwind v4 + shadcn/ui
- **Backend:** Python + FastAPI + LangChain + LangGraph
- **Monorepo:** Turborepo + pnpm
- **Python Tooling:** uv

## Quick Start

### Option 1: Clone and Start Fresh (Any Git Server)

```bash
git clone <this-repo-url> my-project
cd my-project
rm -rf .git
git init
claude
```

Then say: **"Bootstrap this project according to CLAUDE.md"**

### Option 2: Download as ZIP

1. Download this repository as ZIP
2. Extract to your project folder
3. Open terminal in that folder
4. Run `git init`
5. Run `claude`
6. Say: **"Bootstrap this project according to CLAUDE.md"**

### Option 3: GitHub CLI (if available)

```bash
gh repo create my-project --template <this-repo> --clone
cd my-project
claude
```

Then say: **"Bootstrap this project according to CLAUDE.md"**

### Option 4: Copy Files Manually

Copy these files to your new project:
- `CLAUDE.md`
- `.claude/settings.local.json`
- `.gitignore`

Then run `claude` and say **"Bootstrap this project"**

## What's Included

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Framework knowledge, conventions, and bootstrap instructions for Claude |
| `.claude/settings.local.json` | Best practice permissions for React + Python development |
| `.gitignore` | Standard ignores for Node.js + Python projects |
| `README.md` | This file |

## What Claude Will Create

When you say "Bootstrap this project", Claude will:

1. **Create Turborepo monorepo** - Unified build system for both apps
2. **Setup React frontend** (`apps/web/`)
   - TanStack Start for routing and SSR (includes Tailwind v4)
   - shadcn/ui component library
3. **Setup Python backend** (`apps/api/`)
   - FastAPI for REST API
   - LangChain for LLM integrations
   - LangGraph for stateful agents
4. **Configure development tooling**
   - TypeScript, ESLint, Prettier for frontend
   - pytest, ruff for Python
   - Concurrent dev server scripts

**Note:** Claude uses `giget` for non-interactive TanStack Start setup and handles file conflicts automatically.

## After Bootstrap

### Start Development
```bash
pnpm dev
```

### Add Frontend Components
```bash
cd apps/web
npx shadcn@latest add [component]
```

### Add Backend Dependencies
```bash
cd apps/api
uv add [package]
```

### Create New Page
Create file: `apps/web/src/routes/[name].tsx`

### Create New Agent
Create file: `apps/api/src/agents/[name].py`

## Permissions Included

The `.claude/settings.local.json` includes best-practice permissions:

**Allowed:**
- Node.js tools: npm, npx, pnpm, node, tsc, eslint, prettier, vitest
- Python tools: uv, python, pip, pytest, ruff, uvicorn
- Git read operations: status, diff, log, branch, show
- File operations on source directories

**Denied (for security):**
- Reading/writing `.env` files (protect secrets)
- Destructive commands (`rm -rf /`, `sudo`)
- Network tools (`curl`, `wget`, `ssh`)

## Requirements

- Node.js 18+
- Python 3.12+
- pnpm (`npm install -g pnpm`)
- uv (`pip install uv` or `brew install uv`)
- Claude Code CLI

## Context7 Integration

The CLAUDE.md includes Context7 library IDs so Claude can query up-to-date documentation:

- TanStack Start, Router
- shadcn/ui
- Tailwind CSS
- FastAPI
- LangChain
- LangGraph

## Troubleshooting

See the Troubleshooting section in [CLAUDE.md](CLAUDE.md#troubleshooting) for common issues and fixes:
- Turborepo "conflicting files" error
- TanStack Start CLI hanging
- uv creating folders in wrong location
- CORS errors between frontend and backend

## License

MIT
