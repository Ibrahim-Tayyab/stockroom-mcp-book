# Stockroom MCP — Full Guide A–Z (Study Book)

**Read it live:** https://ibrahim-tayyab.github.io/stockroom-mcp-book/

This repository publishes the complete study book for Muhammad Ibrahim's
Stockroom MCP submission to Panaversity's *Build and Sell MCP Apps*
(CCDV-F Bootcamp Part I / FDE Hackathon).

![Stockroom MCP book hero](assets/hero-light.png)

## What the book covers

- **Chapter 0–1:** how to read the guide; the core concept from zero —
  MCP, MCP Apps, multi-tenancy, and the Stockroom client brief.
- **Chapter 2:** every file and folder A to Z across steps 00–21.
- **Chapter 3:** step-by-step breakdown of steps 00–21 — tools, auth
  (Better Auth/OAuth), Neon Postgres with row-level security, pgvector
  semantic search, generative UI widgets, Skills over MCP, Durable
  Objects, Queues, Workflows, Tasks, Events, security hardening,
  testing/observability, deploy-and-test, dashboard, billing, and the
  step-21 inventory/purchasing capstone (UrbanNest Furniture client
  brief), plus a roadmap beyond the bootcamp.
- **Chapter 4:** challenges, edge cases and full history.
- **Chapter 5:** complete issues & fixes index (317 deduplicated
  issues from 423 raw entries).
- Client proposal and PKR pricing, deployment evidence, genuine
  Claude/ChatGPT proof screenshots, and current status/what's left.

Source of truth in the submission repo:
https://github.com/Ibrahim-Tayyab/learn-mcp (`book/` folder).
Rebuild: `python3 build.py` (standard library only).

## Genuine mistakes we actually made

Only real ones, from the project's own issue register and audits:

1. **Step 02:** copying a step nested the folder and overwrote step
   02's README with step 01's — restored from git. A shared
   `notFoundError()` helper widened content `type` from the literal
   `"text"` to `string`, breaking tool registration (TS2769) — fixed
   with `as const`.
2. **Step 06:** the Cloudflare token lacked Hyperdrive scope, so
   Hyperdrive calls returned 403 until the permission was added.
3. **Step 07:** `resolveTier` silently fell back to the shared tier on
   *any* error (fail-open) — rewritten to fail closed.
4. **Step 10:** skill digests were first returned as bare hex; the
   extension silently dropped the skill from the list. The required
   form is `sha256:` + 64 lowercase hex.
5. **Step 16:** `requestState.verify` was passed in the wrong
   `McpServer` constructor argument, so the hook was silently dropped
   and every confirmation retry was refused.
6. **Free-tier limits:** steps 18–21 production was not deployed
   (Neon/Hyperdrive/D1 free-tier caps at 10/10); staging is live and
   production was not faked by sharing the staging database. Shared
   D1/Hyperdrive for some steps is documented as a deviation.
7. **Submission identity:** the ranked repo
   `Ibrahim-Tayyab/learn-mcp` is public but `fork=false`, while the
   form originally submitted the `jackkaha/learn-mcp` fork — flagged
   in the Dec 20 audit for Carlo to confirm/update before the
   Jan 17, 2027 deadline.
8. **Defences:** only clearly-labelled placeholder-voice reference
   audio exists; Carlo's own-voice milestone defences (steps 4, 8,
   10, 15, 18, 21) are still pending and pass/fail.
9. **New upstream requirement missed at first:** `VERIFICATION.md`
   for steps 17, 18 and 21 (added upstream Dec 18) was missing in
   the Dec 20 audit.

## Publishing

GitHub Pages serves this repo's `main` branch root (`index.html`,
`style.css`, `book.js`, `assets/`). A GitHub Actions Pages workflow
(`.github/workflows/pages.yml`, configure-pages →
upload-pages-artifact → deploy-pages) is prepared; pushing workflow
files requires a token with `workflow` scope.
