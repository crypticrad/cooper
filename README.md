# Cooper

Context-aware AI bug-fixing platform for software development teams.

Cooper connects to your Jira board, surfaces bug tickets, and runs them through a multi-agent AI pipeline that understands your codebase — your design system, your architecture patterns, your conventions. The result is a reviewable diff you can apply with one click.

---

## The Problem

Generic AI bug fixers work at the GitHub/PR layer. They fix bugs the way a senior engineer from another company would — technically correct, but wrong for your codebase. They don't know your design tokens, your state management patterns, your API conventions, or your component contracts.

Cooper solves this by making team context a first-class citizen of the fix pipeline.

---

## How It Works

```
Jira Ticket
    ↓
Context Loader
  — your rules (design, architecture, TypeScript, API)
  — your component docs, design tokens, folder structure
    ↓
Analyzer Agent (Claude Opus 4.7 + extended thinking)
  — root cause analysis
  — identifies files to touch
  — confidence score
    ↓
Patcher Agent (Claude Sonnet 4.6)
  — writes the fix as a unified diff
  — follows your rules strictly
    ↓
Verifier (deterministic)
  — runs tsc --noEmit
  — runs ESLint on changed files
  — retries Patcher up to 3x on failure
    ↓
Diff Viewer
  — developer reviews side-by-side
  — Apply / Reject / Retry
    ↓
Apply
  — creates git branch
  — commits fix
  — posts comment on Jira ticket
```

---

## Core Features

**Context & Rules Manager** — define your team's standards in plain English. Rules are injected into every pipeline run. Categories: Design, Architecture, TypeScript, API.

**Jira Ticket Browser** — browse, filter, and search your bug tickets without leaving Cooper. Filter by project, sprint, assignee, priority, and status.

**Live Pipeline Progress** — watch each agent stage in real time via SSE streaming. See the Analyzer's root cause, the Patcher's diff, and the Verifier's results as they happen.

**Diff Viewer** — side-by-side review of the generated fix before anything touches your codebase.

**One-Click Apply** — creates a branch, commits the fix, and links it back to the Jira ticket automatically.

---

## Tech Stack

| Layer | Choice |
|---|---|
| Frontend | Next.js 14+ (App Router), TypeScript, Tailwind CSS |
| Backend | Express.js, TypeScript |
| AI | Anthropic API (Opus 4.7, Sonnet 4.6, Haiku 4.5) |
| Jira | Jira REST API v3 |
| Streaming | Server-Sent Events (SSE) |
| Git | simple-git |
| Storage (MVP) | JSON file store |

---

## Project Structure

```
cooper/
├── apps/
│   ├── web/                        # Next.js frontend
│   │   ├── app/
│   │   │   ├── (dashboard)/
│   │   │   │   ├── tickets/        # Jira ticket browser
│   │   │   │   ├── rules/          # Context & Rules Manager
│   │   │   │   ├── pipeline/       # Fix runner + live progress
│   │   │   │   └── review/         # Diff viewer + apply/reject
│   │   │   └── layout.tsx
│   │   └── components/
│   └── api/                        # Express backend
│       ├── src/
│       │   ├── routes/
│       │   │   ├── jira.ts         # Jira ticket fetching
│       │   │   ├── pipeline.ts     # Agent orchestration endpoint
│       │   │   ├── rules.ts        # Context & Rules CRUD
│       │   │   └── apply.ts        # Branch creation + commit
│       │   ├── agents/
│       │   │   ├── analyzer.ts     # Opus 4.7 + extended thinking
│       │   │   ├── patcher.ts      # Sonnet 4.6 diff generation
│       │   │   └── verifier.ts     # tsc + ESLint runner
│       │   ├── pipeline/
│       │   │   └── orchestrator.ts # Pipeline flow controller
│       │   └── lib/
│       │       ├── jira.ts         # Jira API client
│       │       ├── anthropic.ts    # Anthropic API client
│       │       └── git.ts          # simple-git wrapper
│       └── data/
│           ├── rules.json          # Persisted rules store
│           └── context/            # Uploaded context files
├── .env.example
├── CLAUDE.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── package.json                    # Monorepo root (yarn workspaces)
```

---

## Getting Started

### Prerequisites

- Node.js 20+
- yarn 1.22+
- A Jira workspace with API access
- An Anthropic API key
- The target codebase cloned locally (Cooper reads files from it)

### Local Setup

```bash
# Clone the repo
git clone https://github.com/joeljoeroy/cooper.git
cd cooper

# Install dependencies
yarn install

# Copy env file and fill in your values
cp .env.example .env

# Start both apps
yarn dev
```

Frontend runs at `http://localhost:3000`
API runs at `http://localhost:3001`

---

## Environment Variables

See `.env.example` for the full reference.

| Variable | Description |
|---|---|
| `ANTHROPIC_API_KEY` | Anthropic API key |
| `JIRA_BASE_URL` | Your Jira workspace URL |
| `JIRA_API_TOKEN` | Jira API token |
| `JIRA_USER_EMAIL` | Jira account email |
| `REPO_PATH` | Absolute path to the codebase Cooper will fix |
| `PORT` | API server port (default: 3001) |

---

## MVP Scope

### In scope
- Context & Rules Manager (CRUD + file uploads)
- Jira ticket browser with filters
- Analyzer → Patcher → Verifier pipeline with SSE streaming
- Live pipeline progress UI
- Side-by-side diff viewer
- Apply / Reject / Retry
- Git branch creation on apply
- Jira comment posted on apply

### Out of scope (Phase 2+)
- User authentication and roles
- Multi-repo support
- GitHub PR automation
- Analytics and fix history
- Rule versioning
- Figma / design token sync
- Slack notifications
- Billing and usage metering

---

## License

Cooper is source available. Commercial use requires a license.

Free to view. Not free to use.

See [LICENSE](./LICENSE) for full terms or contact joeljoeroy@gmail.com.
