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

## Project Structure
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

### Python imports not working
Ensure all directories have `__init__.py` files.

### CORS errors
Add CORS middleware to `src/main.py`:
```python
from fastapi.middleware.cors import CORSMiddleware
app.add_middleware(CORSMiddleware, allow_origins=["http://localhost:3000", "http://localhost:5173"], allow_credentials=True, allow_methods=["*"], allow_headers=["*"])
```

### Windows users
Use WSL2 (recommended), Git Bash, or translate commands to PowerShell:
- `rm -rf` → `Remove-Item -Recurse -Force`
- `mkdir -p` → `New-Item -ItemType Directory -Force`
- `mv` → `Move-Item`
- `cat >> file` → `Get-Content | Add-Content`
