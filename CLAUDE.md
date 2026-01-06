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
│   │   ├── app/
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
- File-based routing in `app/routes/`
- Route files: `index.tsx`, `about.tsx`, `$slug.tsx` (dynamic)
- Use `createFileRoute` for route definitions
- Data fetching with loaders

### Components
- shadcn/ui components in `components/ui/`
- Import: `import { Button } from "@/components/ui/button"`
- App components in `app/components/`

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

## Bootstrap Instructions

When user says "bootstrap", "setup project", or "initialize":

1. **Initialize Turborepo monorepo:**
   ```bash
   npx create-turbo@latest . --example basic
   ```

2. **Setup frontend in apps/web:**
   ```bash
   cd apps/web
   npx create-start@latest . --template basic
   pnpm add tailwindcss @tailwindcss/vite -D
   npx shadcn@latest init
   npx shadcn@latest add button card input form
   ```

3. **Setup backend in apps/api:**
   ```bash
   mkdir -p apps/api
   cd apps/api
   uv init
   uv add fastapi uvicorn langchain langchain-openai langgraph python-dotenv
   ```

4. **Configure Turborepo** (`turbo.json`):
   ```json
   {
     "tasks": {
       "dev": { "persistent": true, "cache": false },
       "build": { "dependsOn": ["^build"], "outputs": [".output/**", "dist/**"] },
       "lint": { "dependsOn": ["^lint"] },
       "test": { "dependsOn": ["^test"] }
     }
   }
   ```

5. **Create .env.example files** for both apps

6. **Update root package.json** with scripts to run both apps

## Common Tasks

### Add a new frontend page
Create file: `apps/web/app/routes/[page-name].tsx`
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
