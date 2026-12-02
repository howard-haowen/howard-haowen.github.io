---
id: ai-seo-optimization
title: "AI SEO Optimization for Personal Brand & LLM Citations"
category: project
status: active
tags: [seo, ai, schema, llms-txt, indexing]
created: "2026-12-01T18:27:51"
updated: "2026-12-02T15:12:19"
---

## compiled_truth

## Goal and Scope
Ensure AI answer engines (ChatGPT, Perplexity, Claude, Gemini, Google AI Overviews) accurately identify Haowen Jiang (Customer Success Engineer & AI Engineer at IBM, Rice Linguistics Ph.D.) and cite `https://hw.is-a.dev/`.

## Key Implementations & Decisions

### 1. Crawler Policy (`layouts/robots.txt`)
- Allows search and user-triggered AI crawlers (`*` / `Allow: /`).
- Blocks model training crawlers via multi-`User-agent` group (`GPTBot`, `ClaudeBot`, `anthropic-ai`, `CCBot`, `meta-externalagent`, `Google-Extended`, `Applebot-Extended`).

### 2. Entity Disambiguation & Schema
- Single `Person` schema with `@id: https://hw.is-a.dev/#person` emitted on home and `/profile/` via `layouts/_partials/jsonld_person.html`.
- `layouts/_partials/templates/schema_json.html` overrides PaperMod's home schema to prevent duplicate `Organization`/`Person` without `@id`.
- `/profile/` outputs `ProfilePage` schema linking `mainEntity` to `#person`, with `dateModified`.

### 3. Metadata & Content
- `hugo.yaml` `params.description`: concise entity definition.
- Core pages (`profile.md`, `work.md`, `publications.md`, `speaking.md`) have explicit `description` and manual `lastmod: 2026-11-26`.
- `profile.md`: Definition paragraph in intro. Latest role added: `Customer Success Engineer, Strategic Client Unit, IBM`.
- Decision: Experience list deliberately omits employment years (owner decision).

### 4. Agent Discovery (`llms.txt` & `llms-full.txt`)
- `static/llms.txt`: Absolute URLs, structured `Key facts` and `Contact`.
- `layouts/index.llmsfull.txt`: Includes About, Key facts, and plain text content for core pages, talks, and certifications.

### 5. Search Engine Indexing Status
- **Google Search Console**: Verified via HTML meta tag (`auDg26XpSFiFMy_V0vG1NZiU_r0quz8u28K3kknzOvw`), `sitemap.xml` submitted, URL inspection index requests sent for 5 key pages (`/`, `/profile/`, `/work/`, `/publications/`, `/speaking/`).
- **Bing Webmaster Tools**: Temporarily shelved (import from GSC failed; manual verification postponed).
- **Brave Search**: Temporarily shelved.


## timeline

- time: 2026-12-01T18:27:51
  kind: decision
  summary: "Created this page: AI SEO Optimization for Personal Brand & LLM Citations"
  source: created via brain create-page
  affects: [ai-seo-optimization]

- time: 2026-12-01T18:28:05
  kind: decision
  summary: "Record AI SEO implementations, decisions, and current Google/Bing/Brave indexing status"
  source: brain update-truth
  affects: [ai-seo-optimization]

- time: 2026-12-02T15:12:19
  kind: note
  summary: "Page names changed 2026-12-02: work.md is now projects.md (/projects/); publications.md and speaking.md merged into research.md (/research/). Old URLs are aliases; indexing requests above refer to the old URLs."
  source: site-navigation-ia
  affects: [ai-seo-optimization]
