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

## Best Practices

### Running Commands (CRITICAL)

**Python/Backend:** Always run from `apps/api` directory or use `--directory` flag:
```bash
# Correct - run from api directory
cd apps/api && uv run python -m src.main

# Correct - use --directory flag from anywhere
uv run --directory apps/api pytest
uv run --directory apps/api python -c "from src.agents import example; print(example)"

# WRONG - will fail with import errors
uv run python apps/api/src/main.py
python apps/api/src/main.py
```

**Frontend:** Always run from `apps/web` directory for shadcn and local commands:
```bash
# Correct
cd apps/web && npx shadcn@latest add button
cd apps/web && pnpm add some-package

# Using turbo from project root is also correct
pnpm dev:web
```

### Frontend (React/TanStack/Tailwind/shadcn)

**Component Organization:**
- shadcn/ui primitives go in `components/ui/` (auto-generated, don't modify heavily)
- App-specific components go in `src/components/`
- Page components live in route files in `src/routes/`

**Styling Best Practices:**
- Use Tailwind utilities directly, avoid custom CSS unless necessary
- Use `cn()` helper from `lib/utils` for conditional classes
- Prefer shadcn/ui variants over custom styling: `<Button variant="outline">` not custom classes
- Don't use `@apply` in CSS - use utilities directly in JSX

**TanStack Router:**
- Use `createFileRoute` for all routes - the path is derived from filename
- Use `loader` for data fetching, not `useEffect` in components
- Use `Link` component, not `<a>` tags for internal navigation
- Route params: `$paramName` in filename → `Route.useParams()` in component

**State Management:**
- Local state: `useState` for component-specific state
- Server state: TanStack Query (if added) or loader data
- Form state: Use `react-hook-form` with shadcn/ui Form components
- Avoid prop drilling - use composition or context sparingly

**Don't Reinstall:**
- React, ReactDOM (comes with TanStack Start)
- Tailwind CSS, PostCSS (comes with TanStack Start)
- Vite (comes with TanStack Start)
- Adding these causes version conflicts

### Backend (Python/FastAPI/LangChain/LangGraph)

**Running Python Code:**
- Always use `uv run` - never use bare `python` command
- Run tests: `uv run --directory apps/api pytest`
- Run scripts: `uv run --directory apps/api python -m src.module`
- Interactive: `cd apps/api && uv run python`

**FastAPI Patterns:**
- Use `APIRouter` with prefixes for route organization
- Use Pydantic models for request/response validation
- Use dependency injection for shared resources (db, auth, etc.)
- Return proper HTTP status codes with `HTTPException`

**LangChain/LangGraph Patterns:**
- Define state with `TypedDict` for type safety
- Use `@tool` decorator for agent tools
- Keep agent definitions in `src/agents/`, chains in `src/chains/`
- Use LCEL (`|` operator) for chain composition
- Store prompts as constants or in separate files, not inline

**Environment Variables:**
- Load with `python-dotenv` at app startup
- Never commit `.env` - use `.env.example` as template
- Access via `os.getenv("VAR_NAME")` with defaults

**Testing:**
- Use `pytest` with `httpx.AsyncClient` for API tests
- Test files in `tests/` directory, named `test_*.py`
- Use fixtures for common setup (app client, mock data)

---

## Bootstrap Instructions

When user says "bootstrap", "setup project", or "initialize":

### CRITICAL: Path Handling
**NEVER use `$(pwd)` in commands.** Always use the `$PROJECT_DIR` variable set in Step 1. This prevents path resolution bugs when the working directory changes during the bootstrap process.

Before EVERY bash command, verify you are using `$PROJECT_DIR`, not `$(pwd)` or relative paths.

### Platform Handling
- **macOS/Linux/WSL:** Use bash commands as written
- **Windows (Git Bash):** Use `$TEMP` instead of `/tmp`
- **Windows (PowerShell):** Translate commands (see Troubleshooting section)

### Step 1: Clear directory for create-turbo

`create-turbo` requires a **completely empty directory**. Move template files to restore later:

```bash
PROJECT_DIR="/absolute/path/to/project"
mkdir -p /tmp/template-backup
mv "$PROJECT_DIR/CLAUDE.md" "$PROJECT_DIR/CLAUDE.template.md" "$PROJECT_DIR/README.template.md" "$PROJECT_DIR/.gitignore" "$PROJECT_DIR/.claude" "$PROJECT_DIR/README.md" /tmp/template-backup/ 2>/dev/null || true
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
mv /tmp/template-backup/CLAUDE.md /tmp/template-backup/CLAUDE.template.md /tmp/template-backup/README.template.md /tmp/template-backup/.claude "$PROJECT_DIR/"
cat /tmp/template-backup/.gitignore >> "$PROJECT_DIR/.gitignore"
```

### Step 4: Setup frontend
```bash
rm -rf "$PROJECT_DIR/apps/web" "$PROJECT_DIR/apps/docs"
npx giget@latest gh:tanstack/router/examples/react/start-basic "$PROJECT_DIR/apps/web" --force
```

Run shadcn commands from the web directory:
```bash
cd "$PROJECT_DIR/apps/web" && npx shadcn@latest init -y -d && npx shadcn@latest add button card input form -y && cd "$PROJECT_DIR"
```

Then edit `apps/web/package.json`: change `"name"` to `"web"`.

### Step 5: Setup Python backend

**Important:** Verify you're in the project root first:
```bash
cd "$PROJECT_DIR" && pwd
```

Then initialize the Python backend:
```bash
uv init "$PROJECT_DIR/apps/api"
uv add fastapi uvicorn langchain langchain-openai langgraph python-dotenv --directory "$PROJECT_DIR/apps/api"
uv add ruff pytest pyright httpx --dev --directory "$PROJECT_DIR/apps/api"
```

**Verify correct location:** After uv init, check that `apps/api/pyproject.toml` exists (not nested inside `apps/web/`):
```bash
ls "$PROJECT_DIR/apps/api/pyproject.toml" && echo "✓ Correct location"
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

Create `.env.example` files for both apps.

### Step 8: Clean up template files
Replace bootstrap files with clean project versions and remove template files:
```bash
mv -f "$PROJECT_DIR/CLAUDE.template.md" "$PROJECT_DIR/CLAUDE.md"
mv -f "$PROJECT_DIR/README.template.md" "$PROJECT_DIR/README.md"
rm -rf /tmp/template-backup 2>/dev/null || true
```

**Verify cleanup:** Ensure no `.template.md` files remain:
```bash
ls "$PROJECT_DIR"/*.template.md 2>/dev/null && echo "⚠ Template files still exist - remove them manually" || echo "✓ Template files cleaned up"
```

### Step 9: Review and update documentation
After bootstrap completes, review and update both files:

**CLAUDE.md** - Verify and adjust:
- Project structure matches what was actually created
- Context7 library IDs are still relevant
- Add any project-specific conventions discovered during setup

**README.md** - Update:
- Replace "Project Name" with actual project name
- Add project description
- Verify ports and commands match actual configuration
- Add any project-specific setup steps (API keys, databases, etc.)

---

## Bootstrap Troubleshooting

### create-turbo "conflicting files" error
Directory must be completely empty. Run `ls -la` to see remaining files, then remove them (`.git/`, `.DS_Store` are safe to delete).

### TanStack Start CLI hangs
Use `npx giget@latest gh:tanstack/router/examples/react/start-basic apps/web --force` instead.

### uv creates folder in wrong location
This happens when `$(pwd)` is used instead of `$PROJECT_DIR` after a `cd` command changed the working directory.

**To fix:**
1. Find the incorrectly created folder: `find "$PROJECT_DIR" -name "pyproject.toml" -type f`
2. Remove it completely: `rm -rf /path/to/wrong/api/folder`
3. Also check for nested `apps/` folders: `find "$PROJECT_DIR" -type d -name "apps" | grep -v "^$PROJECT_DIR/apps$"`
4. Return to project root: `cd "$PROJECT_DIR"`
5. Re-run with absolute path: `uv init "$PROJECT_DIR/apps/api"`

**Prevention:** Always use `$PROJECT_DIR` variable, never `$(pwd)` or relative paths

### Windows: Commands not found
Use WSL2 (recommended), Git Bash, or translate to PowerShell:
- `mkdir -p` → `New-Item -ItemType Directory -Force`
- `mv` → `Move-Item`
- `rm -rf` → `Remove-Item -Recurse -Force`
- `cat >> file` → `Get-Content | Add-Content`
- `/tmp` → `$env:TEMP`
