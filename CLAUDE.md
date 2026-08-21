@AGENTS.md

**All project rules live in [`AGENTS.md`](AGENTS.md)** — the single source of truth for every AI
assistant. This file adds ONLY Claude Code-specific operational guidance.

## Current State

This repo contains a **completed clone of profitphones.com** — a dark-themed, green-accented
landing page for a phone-farm automation product. Single-page app at `/` with 12 section
components, 3 of which are client components (Navbar, CalculatorSection, FaqSection).

## Quick Reference

```bash
npm run dev          # Dev server (Next.js 16, http://localhost:3000)
npm run build        # Production build (standalone output)
npm run lint         # ESLint
npm run typecheck    # TypeScript strict check
npm run check        # lint + typecheck + build (the quality gate)
```

There are no test suites — quality is enforced by `npm run check` (lint + typecheck + build).

## Tech Stack

- **Next.js 16** (App Router, React 19, TypeScript strict, standalone output)
- **shadcn/ui** (`base-nova` style, `@base-ui/react` primitives, not Radix)
- **Tailwind CSS v4** with oklch design tokens in `globals.css`
- **Node.js 24** (`.nvmrc`)

## Project Structure

```text
src/
  app/
    layout.tsx         # Root layout (Inter font, metadata)
    page.tsx           # Home — imports all 12 section components
    globals.css        # Tailwind v4 + oklch color tokens + custom animations
  components/
    ui/button.tsx      # shadcn/ui button (only shadcn component so far)
    Navbar.tsx         # Fixed header with scroll behavior, mobile menu
    HeroSection.tsx    # Hero with badge, headline, CTA, trust signals
    StatsSection.tsx   # Three stats cards
    ProblemsSection.tsx
    HowItWorksSection.tsx
    WhatInsideSection.tsx
    ComparisonSection.tsx
    CalculatorSection.tsx  # "use client" — interactive range slider
    TestimonialsSection.tsx
    CtaSection.tsx
    PricingSection.tsx
    FaqSection.tsx         # "use client" — accordion expand/collapse
    Footer.tsx
  lib/utils.ts         # cn() utility (clsx + tailwind-merge)
  types/               # Empty placeholder
  hooks/               # Empty placeholder
public/
  images/              # Empty placeholder (.gitkeep)
  videos/              # Empty placeholder (.gitkeep)
  seo/                 # Empty placeholder (.gitkeep)
docs/
  research/            # INSPECTION_GUIDE.md (imported by AGENTS.md)
  design-references/   # Screenshots
scripts/
  sync-agent-rules.sh  # Regenerate platform agent configs from AGENTS.md
  sync-skills.mjs      # Regenerate /clone-website skill for all 13 platforms
  recon.mjs            # Playwright recon script for target site extraction
```

Images are currently served from remote URLs (profitphones.com, randomuser.me) rather than
downloaded locally — `next.config.ts` has `remotePatterns` for these hosts.

## Available Skill

**`/clone-website <url1> [<url2> ...]`** — the core skill. Reverse-engineers and rebuilds
websites as pixel-perfect clones. Requires browser MCP. Dispatches parallel builder agents in
worktrees. Source of truth: `.claude/skills/clone-website/SKILL.md`.

## Multi-Platform Sync Workflow

This repo supports 13+ AI coding platforms. Two sync scripts keep configs in sync:

1. **After editing `AGENTS.md`**: run `bash scripts/sync-agent-rules.sh` to regenerate
   `.github/copilot-instructions.md`, `.clinerules`, `.continue/rules/project.md`,
   `.amazonq/rules/project.md`.

2. **After editing `.claude/skills/clone-website/SKILL.md`**: run `node scripts/sync-skills.mjs`
   to regenerate the skill for Codex, Copilot, Cursor, Windsurf, Gemini, OpenCode, Augment,
   Continue, and Amazon Q.

Forgetting to run these after edits will cause platform configs to drift.

## Worktree Isolation

When launching builder agents (via the `/clone-website` skill or manually), each agent works in
its own git worktree branch. Merge all worktrees at the end, resolving conflicts with full
context of what each agent built.

## CI

GitHub Actions CI (`.github/workflows/ci.yml`) runs on push/PR to `master`:
checkout → setup Node 24 → `npm ci` → lint → typecheck → build.

## Docker

- `Dockerfile` — multi-stage production build (Node 24, standalone output)
- `Dockerfile.dev` — development container with hot reload
- `docker-compose.yml` — `app` (prod, port 3000) + `dev` (dev, port 3001)

## No Environment Variables Needed

The app has no backend integrations — no `.env` file is required. The `.gitignore` has patterns
for `.env` files in case they are added later.
