# AuditKit

<!-- three.ws:badges -->
[![GitHub stars](https://img.shields.io/github/stars/nirholas/AuditKit?style=flat&logo=github)](https://github.com/nirholas/AuditKit/stargazers) [![Last commit](https://img.shields.io/github/last-commit/nirholas/AuditKit?style=flat)](https://github.com/nirholas/AuditKit/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](https://github.com/nirholas/AuditKit/pulls) [![AI agent friendly](https://img.shields.io/badge/AI%20agents-AGENTS.md%20%2B%20llms.txt-6d5dfc?style=flat)](https://github.com/nirholas/AuditKit/blob/HEAD/AGENTS.md)
<!-- /three.ws:badges -->


AuditKit is a website and GitHub repo auditor that scores a page on performance, SEO, security, structured data and AI readiness (accessibility is planned), then generates a ZIP of ready-to-use AI agent files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, per-pillar skill files, checklists and deploy configs) that tell a coding agent how to fix each issue it found.

Paste a URL or a GitHub repo URL into the web app, or call `POST /api/audit`, and get per-pillar scores from 0 to 100 with issues ranked critical, warning or info. It runs with no API keys.

## What it checks

URL audits run six pillars. GitHub repo audits run two: Repo Health and AI Readiness.

| Pillar | What is checked | Sources |
|---|---|---|
| Performance | Lighthouse score, LCP, CLS, TBT, TTFB, INP | Google PageSpeed Insights, Chrome UX Report field data (read from the PageSpeed response) |
| SEO | Title, meta description, canonical, viewport, Open Graph, sitemap.xml, robots.txt, server response time | Direct fetch of the page |
| Accessibility | Not implemented yet. The pillar scores 0 until the axe-core collector (Phase 2) lands | none |
| Security | Content-Security-Policy, Strict-Transport-Security, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, HTTPS, Observatory grade | Direct HEAD request, Mozilla HTTP Observatory |
| Structured Data | JSON-LD detection and schema.org types | Direct fetch of the page |
| AI Readiness | llms.txt, AGENTS.md, Open Graph image | Direct fetch of the page |
| Repo Health (GitHub URLs) | README, LICENSE, CONTRIBUTING, SECURITY, CI workflows, Dependabot, topics, last commit age | GitHub REST API and raw.githubusercontent.com |
| AI Readiness (GitHub URLs) | AGENTS.md, CLAUDE.md, GEMINI.md, Copilot instructions, llms.txt | raw.githubusercontent.com |

## The fix brief

After an audit, the web app offers a ZIP download:

```
auditkit-brief-yoursite.com/
├── AGENTS.md              ← master brief with all issues + fix instructions
├── CLAUDE.md              ← Claude Code-specific instructions
├── GEMINI.md              ← Gemini-specific instructions
├── llms.txt               ← template to add to your site
├── audit-summary.json     ← scores and issue counts
├── .agents/skills/
│   ├── performance/SKILL.md
│   ├── seo/SKILL.md
│   ├── security/SKILL.md
│   └── ...                ← one per pillar that has issues
├── checklists/            ← per-pillar fix checklists
└── ready-to-deploy/
    ├── robots.txt         ← generated, ready to commit
    ├── security-headers.next.js
    └── structured-data.jsonld   ← only when the structured data score is low
```

GitHub repo audits also add `.github/dependabot.yml`.

## Use the API

Start the app (see below), then:

```bash
curl -s -X POST http://localhost:3000/api/audit \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://example.com", "type": "url"}'
```

`type` is `url` or `github` (for `github`, pass the repository URL). The response holds `pillars[]` (each with `id`, `score` and `issues[]`) and a `briefPreview` with the generated markdown files. A malformed URL returns HTTP 400.

## Tech stack

- **Framework**: Next.js 16, TypeScript, React 19
- **UI**: Tailwind CSS v4
- **Monorepo**: pnpm workspaces + Turborepo (Node 22.20+ or 24.5+)
- **Packages** (private, not published): `@auditkit/collectors`, `@auditkit/scorer`, `@auditkit/analyzer`, `@auditkit/generator`
- **State**: none. There is no database; each audit lives only in the HTTP response.

## Getting started

```bash
# Clone
git clone https://github.com/nirholas/AuditKit
cd AuditKit

# Install
pnpm install

# Configure
cp .env.example .env
# Every key is optional. AuditKit runs with none of them.
# GOOGLE_API_KEY  raises the PageSpeed Insights quota (keyless requests share a small quota
#                 and return HTTP 429 when it is spent)
# GITHUB_TOKEN    raises the GitHub API rate limit (60/hr -> 5,000/hr)
# GROQ_API_KEY    enables the AI Insights panel shown after each audit

# Run
pnpm dev
# → http://localhost:3000
```

## Project structure

```
auditkit/
├── apps/web/              ← Next.js 15 frontend + API routes
├── packages/
│   ├── collectors/        ← one file per data source (pagespeed, crux, github, etc.)
│   ├── scorer/            ← converts raw data → pillar scores + issues
│   ├── analyzer/          ← orchestrates collectors in parallel
│   └── generator/         ← converts scores → AI agent brief ZIP
```

## APIs used

| API | Free? | Requires Key? | Used by |
|---|---|---|---|
| Google PageSpeed Insights | ✅ | Optional (quota) | `packages/collectors/src/pagespeed.ts` |
| Chrome UX Report (CrUX) | ✅ | No, field data is read from the PageSpeed response | `packages/collectors/src/crux.ts` |
| Mozilla HTTP Observatory (v2, `observatory-api.mdn.mozilla.net`) | ✅ | No | `packages/collectors/src/observatory.ts` |
| GitHub REST API | ✅ | Optional (rate limits) | `packages/collectors/src/github.ts` |
| Groq (`llama-3.3-70b-versatile`) | ✅ | Yes, for the AI Insights panel only | `apps/web/src/app/api/insights/route.ts` |

## FAQ

### What does AuditKit do?

It audits a website or a public GitHub repository, scores it per pillar from 0 to 100, lists issues as critical, warning or info with a one-line fix, and generates a ZIP of AI agent files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, skill files, checklists, `robots.txt`, security headers) that a coding agent can use to apply the fixes.

### Do I need API keys?

No. `GOOGLE_API_KEY` (PageSpeed quota), `GITHUB_TOKEN` (GitHub rate limit, 60 to 5,000 requests per hour) and `GROQ_API_KEY` (the AI Insights panel) are optional. Without a Google key the PageSpeed Insights API can return HTTP 429 when its shared keyless quota is spent, which leaves the performance pillar empty.

### Is there a hosted version or an npm package?

The packages are private and not published to npm. Run the app from a clone with `pnpm dev`. `docs/` is a documentation site, not the app.

### Does it check accessibility?

Not yet. The Accessibility pillar exists in the scoring code but the axe-core collector is planned (Phase 2), so URL audits score it 0 and list no accessibility issues. Do not read that zero as a clean result.

### Which pillars run for a GitHub repo?

Two: Repo Health (README, LICENSE, CONTRIBUTING, SECURITY, CI workflows, Dependabot, topics, activity) and AI Readiness (AGENTS.md, CLAUDE.md, GEMINI.md, Copilot instructions, llms.txt).

### Where do audit results go?

Nowhere. There is no database or login. The result is returned in the HTTP response and the brief ZIP is built from it.

### Can I use it from an AI coding agent?

Yes. The repo ships a Claude Code plugin in [`plugins/auditkit/`](plugins/auditkit) with a `run-auditkit` skill (run an audit against a local instance) and a `fix-audit-findings` skill (apply the findings).

### How do I add a new check?

Add a collector in `packages/collectors/src/`, a scorer in `packages/scorer/src/index.ts`, and wire both into `packages/analyzer/src/index.ts`. Steps are in [AGENTS.md](AGENTS.md).

## Roadmap

- [x] Phase 1: URL audit (PageSpeed, CrUX, meta, security)
- [ ] Phase 2: axe-core accessibility via Playwright
- [x] Phase 3: GitHub repo scanning
- [x] Phase 4: AI brief generator
- [ ] Phase 5: Cloud Run workers for long-running collectors (not built)
- [ ] Phase 6: Side-by-side comparison, share links, diff re-runs

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). PRs welcome.

## License

All rights reserved. See [LICENSE](LICENSE).

## Documentation

Full documentation site: **https://nirholas.github.io/AuditKit/**

- [Getting started](docs/getting-started.md) covers install and first run.
- [Examples](docs/examples.md) has copy-paste snippets.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/AuditKit&type=Date)](https://www.star-history.com/#nirholas/AuditKit&Date)

<!-- three.ws:growth -->
## Support the project

If AuditKit saves you time, **[star it on GitHub](https://github.com/nirholas/AuditKit)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=AuditKit%3A%20Website%20and%20GitHub%20repo%20auditor%20that%20scores%20performance%2C%20SEO%2C%20accessibility%2C%20security%20and%20AI&url=https%3A%2F%2Fgithub.com%2Fnirholas%2FAuditKit) · [Share on Bluesky](https://bsky.app/intent/compose?text=AuditKit%3A%20Website%20and%20GitHub%20repo%20auditor%20that%20scores%20performance%2C%20SEO%2C%20accessibility%2C%20security%20and%20AI%20https%3A%2F%2Fgithub.com%2Fnirholas%2FAuditKit) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2FAuditKit) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2FAuditKit&t=AuditKit%3A%20Website%20and%20GitHub%20repo%20auditor%20that%20scores%20performance%2C%20SEO%2C%20accessibility%2C%20security%20and%20AI) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2FAuditKit&title=AuditKit%3A%20Website%20and%20GitHub%20repo%20auditor%20that%20scores%20performance%2C%20SEO%2C%20accessibility%2C%20security%20and%20AI)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/AuditKit` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/AuditKit/issues) or [start a discussion](https://github.com/nirholas/AuditKit/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/AuditKit)](https://github.com/nirholas/AuditKit/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
