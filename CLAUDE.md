# Cooper — Claude Code Context

This file is the persistent memory for Claude Code sessions on the Cooper project.
Read this before generating any code, files, or suggestions.

---

## What Cooper Is

Cooper is a context-aware AI bug-fixing platform. It connects to Jira, loads a
team-defined rules and context layer, and runs a multi-agent pipeline to generate
a reviewable code fix. The core differentiator is the Context & Rules layer —
team conventions, design system rules, and architectural patterns injected into
every pipeline run.

---

## Monorepo Structure

```
cooper/
├── apps/
│   ├── web/        # Next.js 14+ frontend (App Router)
│   └── api/        # Express.js backend
├── .env.example
├── CLAUDE.md       # This file
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── package.json    # yarn workspaces root
```

---

## Key File Locations

| File | Purpose |
|---|---|
| `apps/api/src/pipeline/orchestrator.ts` | Pipeline flow controller — core logic |
| `apps/api/src/agents/analyzer.ts` | Opus 4.7 + extended thinking agent |
| `apps/api/src/agents/patcher.ts` | Sonnet 4.6 diff generation agent |
| `apps/api/src/agents/verifier.ts` | Deterministic tsc + ESLint runner |
| `apps/api/src/lib/anthropic.ts` | Anthropic API client + prompt caching setup |
| `apps/api/src/lib/jira.ts` | Jira REST API v3 client |
| `apps/api/src/lib/git.ts` | simple-git wrapper for branch + commit |
| `apps/api/data/rules.json` | Persisted rules store (MVP) |
| `apps/api/data/context/` | Uploaded context files directory |
| `apps/web/app/(dashboard)/tickets/` | Jira ticket browser |
| `apps/web/app/(dashboard)/rules/` | Context & Rules Manager UI |
| `apps/web/app/(dashboard)/pipeline/` | Live pipeline progress UI |
| `apps/web/app/(dashboard)/review/` | Diff viewer + apply/reject |

---

## Agent Pipeline

Three stages. Run in sequence by the orchestrator.

### Analyzer
- Model: `claude-opus-4-7` with extended thinking (`budget_tokens: 10000`)
- Input: Jira ticket + stack trace + all rules + context files (cached)
- Output JSON: `{ root_cause, files, confidence: "high"|"medium"|"low", hypothesis }`
- If confidence is `"low"` → pipeline halts, returns `needs_human` status

### Patcher
- Model: `claude-sonnet-4-6` with extended thinking (`budget_tokens: 3000`)
- Input: Analyzer output + actual file contents + rules
- Output: unified diff string (directly applicable with `git apply`)
- Touches only files specified by Analyzer

### Verifier
- Not an LLM — deterministic shell execution
- Runs `tsc --noEmit` then `eslint` on changed files
- On failure: sends errors back to Patcher, retries up to 3 times
- Output: `{ passed: boolean, errors: string[] }`

### Prompt Caching
Rules and context files are identical across all pipeline runs.
Always use `cache_control: { type: "ephemeral" }` on these blocks in the system prompt.
Dynamic content (ticket description, file contents) goes in the user message — never cached.

### SSE Events
The orchestrator streams progress via SSE. Event names:
`stage` | `analyzer_done` | `patcher_done` | `verifier_done` | `retry` | `complete` | `error`

---

## Code Rules — Follow These When Generating Code

**TypeScript**
- Strict mode always. No `any` — use `unknown` and narrow.
- All API responses must be typed. Define interfaces in a `types/` file, not inline.
- Use `zod` for runtime validation on all API request bodies.

**React / Next.js**
- App Router only. No Pages Router patterns.
- Server components by default. Add `"use client"` only when necessary.
- No raw hex colors anywhere — use Tailwind utility classes only.
- No `useState` for data that crosses component boundaries — use server state or context.

**Express / API**
- All routes use async/await with a top-level try/catch.
- Validate request body with Zod before any business logic.
- SSE endpoints must set correct headers and handle client disconnect.

**General**
- Conventional commits for all commit messages.
- Named exports only — no default exports except Next.js page components.
- No barrel files (`index.ts` re-exports) unless explicitly asked.
- Keep agent files single-responsibility — one agent per file.

---

## What NOT to Touch

- `apps/api/src/pipeline/orchestrator.ts` — pipeline flow logic; changes here affect all runs
- `LICENSE` — never modify
- `apps/api/data/rules.json` — only modified via the Rules API, never directly in code
- Prompt caching strategy in `apps/api/src/lib/anthropic.ts` — changing this affects cost significantly

---

## Running Locally

```bash
yarn install
cp .env.example .env   # fill in values
yarn dev               # starts both web (3000) and api (3001)
```

---

## Environment Variables

| Variable | Description |
|---|---|
| `ANTHROPIC_API_KEY` | Anthropic API key |
| `JIRA_BASE_URL` | https://yourworkspace.atlassian.net |
| `JIRA_API_TOKEN` | Jira API token |
| `JIRA_USER_EMAIL` | Jira account email |
| `REPO_PATH` | Absolute local path to the codebase Cooper fixes |
| `PORT` | API port (default: 3001) |

---

## MVP Boundaries

Build only what is in scope. Do not add:
- Auth / user roles
- Multi-repo support
- GitHub PR creation
- Slack integration
- Billing logic
- Rule versioning

When in doubt, keep it simple and ask.
