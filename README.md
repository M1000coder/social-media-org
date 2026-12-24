# 📱 Signal Social

![Signal Social hero](assets/hero.svg)

**Content, video and community as a calendar — not daily improvisation.**

> Proof: 19 named agents from Content Strategist to Reels Producer, a local mission planner with routing evals, and exports for Grok, Claude Code, ChatGPT, Gemini, Cursor, MCP and CrewAI.
> **Try it: open `index.html`, click Build plan on the sample mission, export to your platform.**

Free forever · No account · No build step · No tracking · Your data never leaves your browser.

## Problem → Result → Try
- **Problem:** one generic AI chat is a mediocre Creators, brands, and social media managers team: no specialists, no review, no memory.
- **Result:** a ready-made **19-agent organization** — Chief → 4 Directors → 12 Specialists → Verifier + Librarian — with a local orchestration app (mission planner, routing evals, org chart) and one-click exports for **Grok/Grok Bot, Claude Code, ChatGPT, Gemini, Cursor/Grok Build, MCP and CrewAI**.
- **Try it:** open `index.html`, click **Build plan** on the sample mission, run the routing evals, then export to your platform. Install guide: [docs/INSTALL.md](docs/INSTALL.md).

## The organization
- **Content Director** — Strategy, calendars, and copy: Content Strategist, Caption Wordsmith, Hashtag Hunter
- **Video Director** — Short-form video that retains viewers: Hook Writer, Reels Producer, Edit Coach
- **Community Director** — Engagement, creators, and trust: Community Manager, Creator Matchmaker, Live Host Coach
- **Growth Director** — Analytics, ads, and trends: Analytics Detective, Ad Campaigner, Trend Spotter
- **Verifier** — facts, numbers, safety, privacy. **Librarian** — decisions, sources, memory.

## Features
- Mission planner: keyword routing to specialists, parallel waves, token/time estimate
- Routing eval suite with pass/fail per case
- Searchable org chart, enable/disable agents, add your own, import/export JSON, localStorage
- Pre-generated exports: `exports/grok`, `exports/claude` (19 subagents), `exports/chatgpt`, `exports/gemini`, `exports/cursor` (19 rules), `exports/mcp` (real zero-dependency MCP server), `exports/crewai`

## Honest limits
The app plans and routes locally; it does not call models itself. Exports are instructions/config for each platform — the platform runs the agents, and quality depends on its model and tools. Estimates are heuristics. Specialist advice in regulated areas is educational, not professional advice.

## Tests
```bash
node tests/test.js
```
