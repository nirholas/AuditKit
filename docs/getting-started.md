# Getting started with AuditKit

AuditKit is a website and GitHub repo auditor that scores a site and writes AI agent files to fix what it finds. It runs from a clone: the packages are private and not on npm.

## Requirements

- Node 22.20 or later, or 24.5 or later
- pnpm 9

## Install and run

```bash
git clone https://github.com/nirholas/AuditKit.git
cd AuditKit
pnpm install
cp .env.example .env
pnpm dev
```

Open http://localhost:3000, paste a website URL or a GitHub repo URL, and run the audit. When it finishes, download the brief ZIP.

## Optional keys

AuditKit runs with none of these. Set them in `.env`:

| Variable | Effect |
|---|---|
| `GOOGLE_API_KEY` | Raises the PageSpeed Insights quota. Without it the API can return HTTP 429 when the shared quota is spent. |
| `GITHUB_TOKEN` | Raises the GitHub API limit from 60 to 5,000 requests per hour for repo audits. |
| `GROQ_API_KEY` | Enables the AI Insights panel. Without it `POST /api/insights` returns 503. |

## Commands

| Command | Runs |
|---|---|
| `pnpm dev` | `turbo run dev` |
| `pnpm build` | `turbo run build` |
| `pnpm lint` | `turbo run lint` |
| `pnpm type-check` | `turbo run type-check` |

There is no test suite yet.

## Next steps

- [Examples](./examples.html) shows the API call and the brief layout.
- The [README](https://github.com/nirholas/AuditKit#readme) is the complete reference.
- Found a problem? [Open an issue](https://github.com/nirholas/AuditKit/issues).
