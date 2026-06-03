# Contributing to Cooper

Internal team guide. Cooper is a private project — these conventions keep the codebase
consistent as it grows.

---

## Branch Naming

```
<type>/<short-description>
```

| Type | When to use |
|---|---|
| `feat/` | New feature or UI screen |
| `fix/` | Bug fix |
| `agent/` | Changes to the AI pipeline or agents |
| `rules/` | Changes to the Context & Rules layer |
| `chore/` | Deps, config, tooling, non-functional changes |
| `docs/` | Documentation only |

Examples:
```
feat/jira-ticket-browser
fix/verifier-tsc-path
agent/patcher-retry-logic
rules/add-api-category
chore/upgrade-anthropic-sdk
```

---

## Commit Messages

Conventional commits. Always.

```
<type>(scope): <short description>

[optional body]
```

Types: `feat` | `fix` | `chore` | `docs` | `refactor` | `test` | `perf`

Scopes: `web` | `api` | `pipeline` | `agents` | `jira` | `rules` | `git` | `deps`

Examples:
```
feat(web): add priority filter to ticket browser
fix(agents): handle low confidence early return in orchestrator
chore(deps): upgrade anthropic sdk to 0.30.0
refactor(pipeline): extract retry logic into separate function
docs(claude): update agent pipeline section in CLAUDE.md
```

Rules:
- Present tense. "add" not "added".
- No period at the end of the subject line.
- Keep subject under 72 characters.
- Body is optional but useful for agent/pipeline changes.

---

## Pull Request Process

1. Branch off `main`
2. Keep PRs focused — one concern per PR
3. Self-review your diff before opening
4. PR title follows the same conventional commit format
5. Add a short description of what changed and why
6. Link the Jira ticket if the PR is fixing a tracked bug
7. At least one approval before merging to `main`
8. Squash merge preferred to keep history clean

---

## Code Style

ESLint + Prettier are enforced. Run before pushing:

```bash
yarn lint
yarn format
```

Key rules (also in CLAUDE.md):
- TypeScript strict mode. No `any`.
- Zod validation on all API request bodies.
- Named exports only (except Next.js page components).
- No raw hex colors — Tailwind classes only.
- App Router patterns only in Next.js — no Pages Router.

---

## Adding a New Rules Category

Rules are stored in `apps/api/data/rules.json` and managed via the Rules API.

To add a new category (e.g. "Testing"):

1. Add the category key to the `RuleCategory` type in `apps/api/src/types/rules.ts`
2. Update the category filter UI in `apps/web/app/(dashboard)/rules/`
3. Update `CLAUDE.md` to document the new category
4. Do not hardcode category logic in the pipeline — categories are metadata only

---

## Adding a New Agent

Each agent lives in `apps/api/src/agents/`. To add a new agent:

1. Create `apps/api/src/agents/<name>.ts`
2. Export a single async function: `run<Name>(input: <NameInput>): Promise<<NameOutput>`
3. Define input/output types in `apps/api/src/types/agents.ts`
4. Wire it into the orchestrator in `apps/api/src/pipeline/orchestrator.ts`
5. Add a corresponding SSE event for pipeline progress
6. Document it in CLAUDE.md under the Agent Pipeline section

Do not add LLM calls outside of the `agents/` directory.

---

## Local Dev

```bash
yarn install
cp .env.example .env    # fill in all values
yarn dev                # web on :3000, api on :3001
```

---

## Questions

Slack or just ask Joel.
