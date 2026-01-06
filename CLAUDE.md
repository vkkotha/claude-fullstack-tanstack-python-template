# Fullstack React + Python Agent Stack

## Tech Stack
- **Frontend:** React 19, TanStack Start, Tailwind CSS v4, shadcn/ui
- **Backend:** Python 3.12+, FastAPI, LangChain, LangGraph
- **Monorepo:** Turborepo + pnpm
- **Python Tooling:** uv

## Context7 Library IDs (for live documentation)
When you need up-to-date framework docs, query Context7 with these IDs:
- TanStack Start: `/websites/tanstack_start`
- TanStack Router: `/tanstack/router`
- shadcn/ui: `/websites/ui_shadcn`
- LangChain: `/websites/langchain_oss_python`
- LangGraph: `/llmstxt/langchain-ai_github_io_langgraph_llms-full_txt`
- FastAPI: `/fastapi/fastapi`
- Tailwind CSS: `/tailwindlabs/tailwindcss`

## Project Structure (after bootstrap)
```
.
├── apps/
│   ├── web/                    # React frontend (TanStack Start)
│   │   ├── src/
│   │   │   ├── routes/         # File-based routing
│   │   │   ├── components/     # App-specific components
│   │   │   └── lib/            # Utilities
│   │   ├── components/ui/      # shadcn/ui components
│   │   └── package.json
│   │
│   └── api/                    # Python backend (FastAPI + LangGraph)
│       ├── src/
│       │   ├── main.py         # FastAPI entry point
│       │   ├── agents/         # LangGraph agents
│       │   ├── chains/         # LangChain chains
│       │   └── routes/         # API route handlers
│       ├── pyproject.toml
│       └── .env.example
│
├── packages/                   # Shared packages (optional)
├── turbo.json                  # Turborepo config
├── pnpm-workspace.yaml
└── package.json
```

## Frontend Conventions

### Routing (TanStack Start)
- File-based routing in `src/routes/`
- Route files: `index.tsx`, `about.tsx`, `$slug.tsx` (dynamic)
- Use `createFileRoute` for route definitions
- Data fetching with loaders

### Components
- shadcn/ui components in `components/ui/`
- Import: `import { Button } from "@/components/ui/button"`
- App components in `src/components/`

### Styling
- Tailwind CSS utility-first approach
- Use `cn()` utility for conditional classes
- CSS variables for theming (shadcn convention)
- Responsive: `sm:`, `md:`, `lg:`, `xl:` prefixes

### API Client
- Create API client in `lib/api.ts`
- Use fetch with proper error handling
- Type-safe request/response with TypeScript

## Backend Conventions

### FastAPI Structure
- Entry point: `src/main.py`
- Route handlers in `src/routes/`
- Use routers for organization: `APIRouter(prefix="/api/v1")`

### LangGraph Agents
- Agent definitions in `src/agents/`
- Each agent is a StateGraph
- Use `@tool` decorator for agent tools
- State management with TypedDict

### LangChain Patterns
- Chains in `src/chains/`
- Use LCEL (LangChain Expression Language)
- Prompt templates in separate files or constants

### Environment Variables
- Store in `.env` (never commit)
- Document in `.env.example`
- Load with `python-dotenv`

## What TanStack Start Template Already Includes (DON'T reinstall)
- React 19
- Tailwind CSS v4 + @tailwindcss/vite
- TypeScript + Vite
- tailwind-merge

## Bootstrap Instructions

When user says "bootstrap", "setup project", or "initialize":

**IMPORTANT:** Use absolute paths throughout. Use `giget` for TanStack Start (avoids interactive prompts).

### Step 1: Pre-flight - Move template files temporarily
```bash
# Save template files before Turborepo init (it conflicts with existing files)
mkdir -p /tmp/template-backup
mv CLAUDE.md .gitignore .claude /tmp/template-backup/ 2>/dev/null || true
```

### Step 2: Initialize Turborepo monorepo
```bash
npx create-turbo@latest /absolute/path/to/project --example basic --package-manager pnpm
```

### Step 3: Restore template files
```bash
mv /tmp/template-backup/CLAUDE.md /absolute/path/to/project/
mv /tmp/template-backup/.claude /absolute/path/to/project/
# Merge .gitignore (Turborepo creates one too)
cat /tmp/template-backup/.gitignore >> /absolute/path/to/project/.gitignore
```

### Step 4: Remove default Turborepo apps
```bash
rm -rf /absolute/path/to/project/apps/web /absolute/path/to/project/apps/docs
```

### Step 5: Setup frontend with giget (non-interactive)
```bash
# Use giget instead of create-start to avoid interactive prompts
npx giget@latest gh:tanstack/router/examples/react/start-basic /absolute/path/to/project/apps/web --force

# Update package.json name to "web"
# (Edit apps/web/package.json: change "name" to "web")
```

### Step 6: Initialize shadcn/ui
```bash
cd /absolute/path/to/project/apps/web
npx shadcn@latest init -y -d
npx shadcn@latest add button card input form -y
```

### Step 7: Setup Python backend
```bash
# IMPORTANT: Use absolute path with --directory flag
uv init /absolute/path/to/project/apps/api
uv add fastapi uvicorn langchain langchain-openai langgraph python-dotenv --directory /absolute/path/to/project/apps/api
uv add ruff pytest pyright httpx --dev --directory /absolute/path/to/project/apps/api
```

Then add tool configuration to `pyproject.toml`:
```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]

[tool.ruff]
line-length = 100
target-version = "py313"

[tool.ruff.lint]
select = ["E", "F", "I", "W"]

[tool.pyright]
pythonVersion = "3.13"
typeCheckingMode = "basic"
```

### Step 8: Create backend package.json (for Turborepo integration)
Create `apps/api/package.json`:
```json
{
  "name": "api",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "uv run uvicorn src.main:app --reload --host 0.0.0.0 --port 8000",
    "build": "echo 'No build step for Python API'",
    "lint": "uv run ruff check src",
    "lint:fix": "uv run ruff check --fix src",
    "format": "uv run ruff format src",
    "test": "uv run pytest",
    "check-types": "uv run pyright src"
  }
}
```

This allows Turborepo to manage the Python project alongside the frontend.

### Step 9: Create backend structure
Create these files:
- `apps/api/src/__init__.py`
- `apps/api/src/main.py` (FastAPI app with CORS)
- `apps/api/src/agents/__init__.py`
- `apps/api/src/chains/__init__.py`
- `apps/api/src/routes/__init__.py`
- `apps/api/tests/__init__.py`
- `apps/api/tests/test_main.py` (basic health check test)

Example `test_main.py`:
```python
from fastapi.testclient import TestClient
from src.main import app

client = TestClient(app)

def test_root():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json()["status"] == "ok"
```

### Step 10: Configure Turborepo (`turbo.json`)
```json
{
  "$schema": "https://turborepo.com/schema.json",
  "ui": "tui",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["$TURBO_DEFAULT$", ".env*"],
      "outputs": [".output/**", "dist/**"]
    },
    "lint": { "dependsOn": ["^lint"] },
    "check-types": { "dependsOn": ["^check-types"] },
    "dev": { "cache": false, "persistent": true },
    "test": { "dependsOn": ["^test"] }
  }
}
```

### Step 11: Update root package.json scripts
```json
{
  "scripts": {
    "build": "turbo run build",
    "dev": "turbo run dev",
    "dev:web": "turbo run dev --filter=web",
    "dev:api": "turbo run dev --filter=api",
    "stop": "lsof -ti:3000,8000 | xargs kill -9 2>/dev/null || echo 'No servers running'",
    "stop:web": "lsof -ti:3000 | xargs kill -9 2>/dev/null || echo 'No web server running'",
    "stop:api": "lsof -ti:8000 | xargs kill -9 2>/dev/null || echo 'No API server running'",
    "lint": "turbo run lint",
    "format": "prettier --write \"**/*.{ts,tsx,md}\"",
    "check-types": "turbo run check-types",
    "test": "turbo run test"
  }
}
```

Now all scripts (including Python) run through Turborepo with proper caching.
The `stop` scripts kill processes by port since Turborepo doesn't have a built-in stop command.

### Step 12: Install dependencies
```bash
cd /absolute/path/to/project
pnpm install
```

### Step 13: Create .env.example files for both apps

### Step 14: Replace default README.md
Replace the Turborepo default README with project-specific documentation (see README Template below).

### Step 15: Update CLAUDE.md for the bootstrapped project
After bootstrap is complete, **replace the bootstrap instructions** in CLAUDE.md with project-specific context. Remove the "Bootstrap Instructions" section and keep only:
- Tech Stack
- Context7 Library IDs
- Project Structure
- Frontend/Backend Conventions
- Common Tasks
- Code Style Preferences
- Error Handling
- Troubleshooting

The bootstrap instructions are only needed when starting fresh from the template.

---

## README Template (for Step 13)

```markdown
# [Project Name]

Monorepo with React frontend and Python AI backend.

## Tech Stack
- **Frontend:** React 19, TanStack Start, Tailwind CSS v4, shadcn/ui
- **Backend:** Python 3.12+, FastAPI, LangChain, LangGraph

## Quick Start

### Prerequisites
- Node.js 18+
- Python 3.12+
- pnpm (`npm install -g pnpm`)
- uv (`pip install uv` or `brew install uv`)

### Development
\`\`\`bash
pnpm install          # Install dependencies
pnpm dev              # Start both frontend and backend
\`\`\`

### Individual Apps
\`\`\`bash
pnpm dev:web          # Frontend only (http://localhost:3000)
pnpm dev:api          # Backend only (http://localhost:8000)
\`\`\`

## Project Structure
\`\`\`
apps/
├── web/              # React frontend (TanStack Start)
│   └── src/routes/   # File-based routing
└── api/              # Python backend (FastAPI + LangGraph)
    └── src/          # API source code
\`\`\`

## Environment Variables
Copy `.env.example` to `.env` in each app and configure:
- `apps/api/.env` - API keys for LLM providers
```

---

## Common Tasks

### Add a new frontend page
Create file: `apps/web/src/routes/[page-name].tsx`
```tsx
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/[page-name]')({
  component: PageName,
})

function PageName() {
  return <div>Page content</div>
}
```

### Add a new shadcn component
```bash
cd apps/web
npx shadcn@latest add [component-name]
```

### Add a new LangGraph agent
Create file: `apps/api/src/agents/[agent-name].py`
```python
from langgraph.graph import StateGraph
from typing import TypedDict

class AgentState(TypedDict):
    messages: list
    # Add more state fields

def create_agent():
    graph = StateGraph(AgentState)
    # Add nodes and edges
    return graph.compile()
```

### Add a new API endpoint
Create file: `apps/api/src/routes/[route-name].py`
```python
from fastapi import APIRouter

router = APIRouter(prefix="/api/v1/[route-name]")

@router.get("/")
async def get_items():
    return {"items": []}
```

### Run development servers
```bash
pnpm dev  # Runs both frontend and backend concurrently
```

### Run specific app
```bash
pnpm --filter web dev    # Frontend only
pnpm --filter api dev    # Backend only
```

### Run tests
```bash
pnpm test               # All tests
pnpm --filter web test  # Frontend tests
cd apps/api && pytest   # Backend tests
```

## Code Style Preferences

### TypeScript/React
- Functional components only
- Use hooks for state and effects
- Prefer named exports
- Use TypeScript strict mode

### Python
- Type hints for all function signatures
- Use async/await for I/O operations
- Follow PEP 8 with ruff formatting
- Docstrings for public functions

## Error Handling

### Frontend
- Use error boundaries for component errors
- Handle API errors gracefully with user feedback
- Use TanStack Query for data fetching with built-in error states

### Backend
- Use FastAPI exception handlers
- Return consistent error responses
- Log errors with proper context

## Troubleshooting

### "Conflicting files" error from create-turbo
**Cause:** CLAUDE.md, .gitignore, or .claude/ exist before running create-turbo
**Fix:** Move these files to /tmp temporarily, run create-turbo, then restore them (see Step 1-3)

### TanStack Start CLI hangs or prompts for input
**Cause:** The `create-start` CLI is interactive and waits for user input
**Fix:** Use giget for non-interactive download:
```bash
npx giget@latest gh:tanstack/router/examples/react/start-basic apps/web --force
```

### uv creates folder in wrong location
**Cause:** uv uses current shell working directory, not absolute paths
**Fix:** Always use absolute paths:
```bash
uv init /absolute/path/to/apps/api
uv add package --directory /absolute/path/to/apps/api
```

### shadcn not finding project or wrong config
**Cause:** Running from wrong directory
**Fix:** Either `cd` to apps/web first, or use `--cwd` flag

### "Module not found" for Tailwind
**Cause:** Trying to install Tailwind when TanStack Start already includes it
**Fix:** Don't reinstall Tailwind - it's already in the TanStack Start template

### Python imports not working
**Cause:** Missing `__init__.py` files in package directories
**Fix:** Ensure all directories under `src/` have `__init__.py` files:
- `src/__init__.py`
- `src/agents/__init__.py`
- `src/chains/__init__.py`
- `src/routes/__init__.py`

### CORS errors when frontend calls backend
**Cause:** FastAPI not configured for CORS
**Fix:** Add CORS middleware in `src/main.py`:
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000", "http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```
