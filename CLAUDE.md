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
**NEVER use `$(pwd)` in commands.** Shell variables don't persist between separate bash invocations.

**For EVERY bash command, you MUST either:**
1. **Inline the full path directly** (preferred): Use the literal path like `/Users/name/project` instead of `$PROJECT_DIR`
2. **Set and use variable in same command**: `PROJECT_DIR=/full/path && command using "$PROJECT_DIR"`

**Example - CORRECT:**
```bash
# Option 1: Inline the path (preferred)
uv init /Users/vijkotha1/projects/myproject/apps/api

# Option 2: Set and use in same command
PROJECT_DIR=/Users/vijkotha1/projects/myproject && uv init "$PROJECT_DIR/apps/api"
```

**Example - WRONG (variable won't exist):**
```bash
# First command sets variable
PROJECT_DIR=/Users/vijkotha1/projects/myproject
# Second command in separate invocation - $PROJECT_DIR is empty!
uv init "$PROJECT_DIR/apps/api"  # Fails: uv init "/apps/api"
```

### Platform Handling
- **macOS/Linux/WSL:** Use bash commands as written
- **Windows (Git Bash):** Use `$TEMP` instead of `/tmp` in all commands
- **Windows (PowerShell):** See "Windows PowerShell Commands" section below for translated commands

### Step 1: Clear directory for create-turbo

`create-turbo` requires a **completely empty directory**. Move template files to restore later.

**Replace `/absolute/path/to/project` with actual path in ALL commands below.**

```bash
PROJECT_DIR="/absolute/path/to/project" && mkdir -p /tmp/template-backup && mv "$PROJECT_DIR/CLAUDE.md" "$PROJECT_DIR/CLAUDE.template.md" "$PROJECT_DIR/README.template.md" "$PROJECT_DIR/.gitignore" "$PROJECT_DIR/.claude" "$PROJECT_DIR/README.md" /tmp/template-backup/ 2>/dev/null || true && ls -la "$PROJECT_DIR"
```

**Check the output:**
- If only `.` and `..` → proceed to Step 2
- If files remain (`.git/`, `.DS_Store`, etc.) → ask user: "These files remain: [list]. Can I remove them?"

### Step 2: Initialize Turborepo
```bash
PROJECT_DIR="/absolute/path/to/project" && npx create-turbo@latest "$PROJECT_DIR" --example basic --package-manager pnpm
```

### Step 3: Restore template files
```bash
PROJECT_DIR="/absolute/path/to/project" && mv /tmp/template-backup/CLAUDE.md /tmp/template-backup/CLAUDE.template.md /tmp/template-backup/README.template.md /tmp/template-backup/.claude "$PROJECT_DIR/" && cat /tmp/template-backup/.gitignore >> "$PROJECT_DIR/.gitignore"
```

### Step 4: Setup frontend
```bash
PROJECT_DIR="/absolute/path/to/project" && rm -rf "$PROJECT_DIR/apps/web" "$PROJECT_DIR/apps/docs" && npx giget@latest gh:tanstack/router/examples/react/start-basic "$PROJECT_DIR/apps/web" --force
```

Run shadcn commands from the web directory:
```bash
PROJECT_DIR="/absolute/path/to/project" && cd "$PROJECT_DIR/apps/web" && npx shadcn@latest init -y -d && npx shadcn@latest add button card input form -y
```

Then edit `apps/web/package.json`: change `"name"` to `"web"`.

### Step 5: Setup Python backend

Initialize the Python backend:
```bash
PROJECT_DIR="/absolute/path/to/project" && uv init "$PROJECT_DIR/apps/api" && uv add fastapi uvicorn langchain langchain-openai langgraph python-dotenv --directory "$PROJECT_DIR/apps/api" && uv add ruff pytest pyright httpx --dev --directory "$PROJECT_DIR/apps/api"
```

**Verify correct location:** After uv init, check that `apps/api/pyproject.toml` exists (not nested inside `apps/web/`):
```bash
PROJECT_DIR="/absolute/path/to/project" && ls "$PROJECT_DIR/apps/api/pyproject.toml" && echo "✓ Correct location"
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
PROJECT_DIR="/absolute/path/to/project" && cd "$PROJECT_DIR" && pnpm install
```

Create `.env.example` files for both apps.

### Step 8: Clean up template files
Replace bootstrap files with clean project versions and remove template files:
```bash
PROJECT_DIR="/absolute/path/to/project" && mv -f "$PROJECT_DIR/CLAUDE.template.md" "$PROJECT_DIR/CLAUDE.md" && mv -f "$PROJECT_DIR/README.template.md" "$PROJECT_DIR/README.md" && rm -rf /tmp/template-backup 2>/dev/null || true
```

**Verify cleanup:** Ensure no `.template.md` files remain:
```bash
PROJECT_DIR="/absolute/path/to/project" && ls "$PROJECT_DIR"/*.template.md 2>/dev/null && echo "⚠ Template files still exist - remove them manually" || echo "✓ Template files cleaned up"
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

## Windows PowerShell Commands

For Windows users not using WSL or Git Bash, here are the PowerShell equivalents:

**Replace `C:\path\to\project` with your actual project path.**

### Step 1 (PowerShell):
```powershell
$PROJECT_DIR = "C:\path\to\project"
New-Item -ItemType Directory -Force -Path "$env:TEMP\template-backup"
Move-Item -Path "$PROJECT_DIR\CLAUDE.md", "$PROJECT_DIR\CLAUDE.template.md", "$PROJECT_DIR\README.template.md", "$PROJECT_DIR\.gitignore", "$PROJECT_DIR\.claude", "$PROJECT_DIR\README.md" -Destination "$env:TEMP\template-backup\" -ErrorAction SilentlyContinue
Get-ChildItem -Path $PROJECT_DIR -Force
```

### Step 2 (PowerShell):
```powershell
$PROJECT_DIR = "C:\path\to\project"
npx create-turbo@latest $PROJECT_DIR --example basic --package-manager pnpm
```

### Step 3 (PowerShell):
```powershell
$PROJECT_DIR = "C:\path\to\project"
Move-Item -Path "$env:TEMP\template-backup\CLAUDE.md", "$env:TEMP\template-backup\CLAUDE.template.md", "$env:TEMP\template-backup\README.template.md", "$env:TEMP\template-backup\.claude" -Destination "$PROJECT_DIR\"
Get-Content "$env:TEMP\template-backup\.gitignore" | Add-Content "$PROJECT_DIR\.gitignore"
```

### Step 4 (PowerShell):
```powershell
$PROJECT_DIR = "C:\path\to\project"
Remove-Item -Recurse -Force "$PROJECT_DIR\apps\web", "$PROJECT_DIR\apps\docs" -ErrorAction SilentlyContinue
npx giget@latest gh:tanstack/router/examples/react/start-basic "$PROJECT_DIR\apps\web" --force
Set-Location "$PROJECT_DIR\apps\web"
npx shadcn@latest init -y -d
npx shadcn@latest add button card input form -y
```

### Step 5 (PowerShell):
```powershell
$PROJECT_DIR = "C:\path\to\project"
uv init "$PROJECT_DIR\apps\api"
uv add fastapi uvicorn langchain langchain-openai langgraph python-dotenv --directory "$PROJECT_DIR\apps\api"
uv add ruff pytest pyright httpx --dev --directory "$PROJECT_DIR\apps\api"
```

### Step 7 (PowerShell):
```powershell
$PROJECT_DIR = "C:\path\to\project"
Set-Location $PROJECT_DIR
pnpm install
```

### Step 8 (PowerShell):
```powershell
$PROJECT_DIR = "C:\path\to\project"
Move-Item -Force -Path "$PROJECT_DIR\CLAUDE.template.md" -Destination "$PROJECT_DIR\CLAUDE.md"
Move-Item -Force -Path "$PROJECT_DIR\README.template.md" -Destination "$PROJECT_DIR\README.md"
Remove-Item -Recurse -Force "$env:TEMP\template-backup" -ErrorAction SilentlyContinue
```

**Note:** PowerShell variables persist within the same session, but each Claude Code bash invocation is separate. Set `$PROJECT_DIR` at the start of each command block.

---

## Bootstrap Troubleshooting

### create-turbo "conflicting files" error
Directory must be completely empty. Run `ls -la` to see remaining files, then remove them (`.git/`, `.DS_Store` are safe to delete).

### TanStack Start CLI hangs
Use `npx giget@latest gh:tanstack/router/examples/react/start-basic apps/web --force` instead.

### uv creates folder in wrong location
This happens when the path variable isn't set in the same command, or `$(pwd)` is used after a `cd` changed directories.

**To fix:** (replace `/absolute/path/to/project` with actual path)
```bash
PROJECT_DIR="/absolute/path/to/project" && find "$PROJECT_DIR" -name "pyproject.toml" -type f
```
Then remove wrongly created folders and re-run:
```bash
PROJECT_DIR="/absolute/path/to/project" && rm -rf "$PROJECT_DIR/apps/web/apps" && uv init "$PROJECT_DIR/apps/api"
```

**Prevention:** Always set `PROJECT_DIR=` at the start of EVERY bash command

### Variable not persisting between commands
Shell variables don't persist across separate bash tool invocations. Each command must set the variable:
```bash
# WRONG - variable is lost
PROJECT_DIR=/path/to/project   # Command 1
ls "$PROJECT_DIR"               # Command 2 - $PROJECT_DIR is empty!

# CORRECT - set and use in same command
PROJECT_DIR=/path/to/project && ls "$PROJECT_DIR"
```

### `tree` command not found (macOS)
`tree` is not installed by default on macOS. Use `find` or `ls` instead:
```bash
# Instead of: tree -L 2
find . -maxdepth 2 -type f | head -50

# Or use ls recursively
ls -la apps/
ls -la apps/web/
ls -la apps/api/
```

### Windows: Commands not found
Use WSL2 (recommended), Git Bash, or translate to PowerShell.

**Command translation reference:**
| Bash | PowerShell |
|------|------------|
| `mkdir -p dir` | `New-Item -ItemType Directory -Force -Path dir` |
| `mv src dest` | `Move-Item -Path src -Destination dest` |
| `mv -f src dest` | `Move-Item -Force -Path src -Destination dest` |
| `rm -rf dir` | `Remove-Item -Recurse -Force dir` |
| `cat file >> dest` | `Get-Content file \| Add-Content dest` |
| `ls -la` | `Get-ChildItem -Force` |
| `cd dir && cmd` | `Set-Location dir; cmd` |
| `/tmp` | `$env:TEMP` |
| `2>/dev/null` | `-ErrorAction SilentlyContinue` |
| `cmd \|\| true` | `cmd -ErrorAction SilentlyContinue` |
| `find . -name "*.txt"` | `Get-ChildItem -Recurse -Filter "*.txt"` |
| `$(pwd)` | `$PWD` or `Get-Location` |

**Path format:** Use backslashes `\` or forward slashes `/` (PowerShell accepts both)
