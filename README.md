# Prototype Playground

A personal playground of small, self-contained prototypes in one Next.js app. New prototypes are created by a coding agent following [`AGENTS.md`](./AGENTS.md) (`CLAUDE.md` imports it).

## Run

```bash
npm install
npm run dev          # http://localhost:3000 (no password in dev)
npm run check        # lint + typecheck + production build
npm run thumbnails   # capture light/dark thumbnails (see AGENTS.md for flags)
```

## Deploy (Vercel)

1. Import this repo in Vercel (framework: Next.js, defaults are fine).
2. The site is public: anyone with the link can open it without a password. To lock it again, set `SITE_IS_PUBLIC` to `false` in `lib/auth.ts` and set `SITE_PASSWORD` for Production and Preview. Without that password, a locked site can't be opened.
3. Every PR gets a preview deployment; the agent posts that link when it finishes.

Public prototypes (`"public": true` in their `metadata.json`) are also served at `/p/<slug>`, without the site chrome, and stay open if the site is locked again.

## Asking for a prototype

From any Claude Code session on this repo: *"Make a prototype that …"*. The agent branches, builds it under `app/prototypes/<slug>/`, captures thumbnails, opens a PR and replies with the preview link.
