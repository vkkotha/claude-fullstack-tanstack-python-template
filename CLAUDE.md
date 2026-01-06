# Fullstack React + Python Agent Stack

## Tech Stack
- **Frontend:** React 19, TanStack Start, Tailwind CSS v4, shadcn/ui
- **Backend:** Python 3.12+, FastAPI, LangChain, LangGraph
- **Monorepo:** Turborepo + pnpm
- **Python Tooling:** uv

## Context7 Library IDs
- TanStack Start: `/websites/tanstack_start`
- TanStack Router: `/tanstack/router`
- shadcn/ui: `/websites/ui_shadcn`
- LangChain: `/websites/langchain_oss_python`
- LangGraph: `/llmstxt/langchain-ai_github_io_langgraph_llms-full_txt`
- FastAPI: `/fastapi/fastapi`
- Tailwind CSS: `/tailwindlabs/tailwindcss`

## Project Structure (after bootstrap)
```
apps/
├── web/                    # React frontend (TanStack Start)
│   ├── src/routes/         # File-based routing
│   ├── src/components/     # App components
│   └── components/ui/      # shadcn/ui components
└── api/                    # Python backend (FastAPI + LangGraph)
    ├── src/main.py         # FastAPI entry point
    ├── src/agents/         # LangGraph agents
    ├── src/chains/         # LangChain chains
    └── src/routes/         # API route handlers
```

---

## Bootstrap Instructions

When user says "bootstrap", "setup project", or "initialize":

### Platform Handling
- **macOS/Linux/WSL:** Use bash commands as written
- **Windows (Git Bash):** Use `$TEMP` instead of `/tmp`
- **Windows (PowerShell):** Translate commands (see Troubleshooting section)

### Step 1: Clear directory for create-turbo

`create-turbo` requires a **completely empty directory**. Move template files to restore later:

```bash
PROJECT_DIR="/absolute/path/to/project"
mkdir -p /tmp/template-backup
mv "$PROJECT_DIR/CLAUDE.md" "$PROJECT_DIR/.gitignore" "$PROJECT_DIR/.claude" "$PROJECT_DIR/README.md" /tmp/template-backup/ 2>/dev/null || true
ls -la "$PROJECT_DIR"
```

**Check the output:**
- If only `.` and `..` → proceed to Step 2
- If files remain (`.git/`, `.DS_Store`, etc.) → ask user: "These files remain: [list]. Can I remove them?"

### Step 2: Initialize Turborepo
```bash
npx create-turbo@latest "$PROJECT_DIR" --example basic --package-manager pnpm
```

### Step 3: Restore template files
```bash
mv /tmp/template-backup/CLAUDE.md /tmp/template-backup/.claude "$PROJECT_DIR/"
cat /tmp/template-backup/.gitignore >> "$PROJECT_DIR/.gitignore"
```

### Step 4: Setup frontend
```bash
rm -rf "$PROJECT_DIR/apps/web" "$PROJECT_DIR/apps/docs"
npx giget@latest gh:tanstack/router/examples/react/start-basic "$PROJECT_DIR/apps/web" --force
cd "$PROJECT_DIR/apps/web"
npx shadcn@latest init -y -d
npx shadcn@latest add button card input form -y
```
Then edit `apps/web/package.json`: change `"name"` to `"web"`.

### Step 5: Setup Python backend
```bash
uv init "$PROJECT_DIR/apps/api"
uv add fastapi uvicorn langchain langchain-openai langgraph python-dotenv --directory "$PROJECT_DIR/apps/api"
uv add ruff pytest pyright httpx --dev --directory "$PROJECT_DIR/apps/api"
```

Create `apps/api/package.json`:
```json
{
  "name": "api",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "uv run uvicorn src.main:app --reload --host 0.0.0.0 --port 8000",
    "build": "echo 'No build step'",
    "lint": "uv run ruff check src",
    "test": "uv run pytest",
    "check-types": "uv run pyright src"
  }
}
```

Create backend structure:
- `apps/api/src/__init__.py`, `main.py` (with CORS), `agents/__init__.py`, `chains/__init__.py`, `routes/__init__.py`
- `apps/api/tests/__init__.py`, `test_main.py`

Add to `pyproject.toml`:
```toml
[tool.pytest.ini_options]
testpaths = ["tests"]

[tool.ruff]
line-length = 100

[tool.pyright]
pythonVersion = "3.13"
typeCheckingMode = "basic"
```

### Step 6: Configure Turborepo

Update `turbo.json`:
```json
{
  "$schema": "https://turborepo.com/schema.json",
  "tasks": {
    "build": { "dependsOn": ["^build"], "outputs": [".output/**", "dist/**"] },
    "dev": { "cache": false, "persistent": true },
    "lint": {}, "test": {}, "check-types": {}
  }
}
```

Update root `package.json` scripts:
```json
{
  "scripts": {
    "dev": "turbo run dev",
    "dev:web": "turbo run dev --filter=web",
    "dev:api": "turbo run dev --filter=api",
    "build": "turbo run build",
    "lint": "turbo run lint",
    "test": "turbo run test",
    "stop": "npx kill-port 3000 8000"
  }
}
```

### Step 7: Finalize
```bash
cd "$PROJECT_DIR" && pnpm install
```

Create `.env.example` files for both apps. Replace `README.md` with project-specific docs.

After bootstrap, remove this Bootstrap section from CLAUDE.md - it's only needed for initial setup.

---

## Conventions

### Frontend
- **Routing:** File-based in `src/routes/` using `createFileRoute`
- **Components:** shadcn/ui in `components/ui/`, app components in `src/components/`
- **Styling:** Tailwind utilities, `cn()` for conditional classes
- **DON'T reinstall:** React, Tailwind, Vite (already in TanStack Start template)

### Backend
- **Entry:** `src/main.py` with FastAPI + CORS middleware
- **Routes:** `APIRouter(prefix="/api/v1/...")` in `src/routes/`
- **Agents:** `StateGraph` in `src/agents/`, use `@tool` decorator
- **Chains:** LCEL patterns in `src/chains/`
- **Env:** `.env` (never commit), document in `.env.example`

---

## Common Tasks

### Add frontend page
```tsx
// apps/web/src/routes/example.tsx
import { createFileRoute } from '@tanstack/react-router'
export const Route = createFileRoute('/example')({ component: Example })
function Example() { return <div>Content</div> }
```

### Add shadcn component
```bash
cd apps/web && npx shadcn@latest add [component]
```

### Add API endpoint
```python
# apps/api/src/routes/example.py
from fastapi import APIRouter
router = APIRouter(prefix="/api/v1/example")

@router.get("/")
async def get_items():
    return {"items": []}
```

### Add LangGraph agent
```python
# apps/api/src/agents/example.py
from langgraph.graph import StateGraph
from typing import TypedDict

class AgentState(TypedDict):
    messages: list

def create_agent():
    graph = StateGraph(AgentState)
    # Add nodes and edges
    return graph.compile()
```

---

## Troubleshooting

### create-turbo "conflicting files" error
Directory must be completely empty. Run `ls -la` to see remaining files, then remove them (`.git/`, `.DS_Store` are safe to delete).

### TanStack Start CLI hangs
Use `npx giget@latest gh:tanstack/router/examples/react/start-basic apps/web --force` instead.

### uv creates folder in wrong location
Always use absolute paths: `uv init /full/path` and `uv add --directory /full/path`

### Python imports not working
Ensure all directories have `__init__.py` files.

### CORS errors
Add CORS middleware to `src/main.py`:
```python
from fastapi.middleware.cors import CORSMiddleware
app.add_middleware(CORSMiddleware, allow_origins=["http://localhost:3000", "http://localhost:5173"], allow_credentials=True, allow_methods=["*"], allow_headers=["*"])
```

### Windows: Commands not found
Use WSL2 (recommended), Git Bash, or translate to PowerShell:
- `mkdir -p` → `New-Item -ItemType Directory -Force`
- `mv` → `Move-Item`
- `rm -rf` → `Remove-Item -Recurse -Force`
- `cat >> file` → `Get-Content | Add-Content`
- `/tmp` → `$env:TEMP`
