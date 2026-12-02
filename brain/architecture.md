---
slug: architecture
title: System architecture
role: system architecture
updated: "2026-12-02T15:12:19"
---

# System architecture

Static Hugo site. The PaperMod theme is a git submodule; the project replaces some theme files whole and adds extended CSS and a few custom partials.

```mermaid
graph TD
  content["content/ (Markdown page bundles)"] --> hugo["Hugo 0.166.0 extended"]
  cfg["hugo.yaml (menu, params.profileMode, outputs, analytics)"] --> hugo
  theme["themes/PaperMod (submodule @ 1181196)"] --> hugo
  layouts["layouts/ (7 files replace theme files; extend_footer, jsonld_person, index.llmsfull.txt, _markup/render-image.html are project-only)"] --> hugo
  assets["assets/css (extended/portfolio-redesign.css)"] --> hugo
  static["static/ (CNAME, llms.txt, favicons, pdf, profile.jpeg)"] --> hugo
  hugo --> public["public/ (HTML, RSS, index.json, llms-full.txt)"]
  public --> pages["GitHub Pages at hw.is-a.dev"]
```

## Content model

- Top-level pages: `content/profile.md` (About, URL stays `/profile/`), `projects.md`, `research.md` (publications plus academic presentations), `archives.md`, `search.md`.
- `content/talks/<YYYY>-<venue>[-n]/` and `content/certifications/<slug>/` are page bundles (`index.md` plus its cover image). Each section's `_index.md` sets `type` and `cascade`.
- Old URLs are kept as front matter `aliases`: `/work/` on `projects.md`; `/publications/` and `/speaking/` on `research.md`. Don't recreate those files.
- Navigation: the menu is About / Projects / Talks / Research / Search. Certifications is not in the menu; About links to it and the menu highlights About there. Home route cards: About, Certifications, Talks, Research. See [[site-navigation-ia]].

## Theme override layer

- Project file at a theme path replaces the theme file whole (7 files): `layouts/list.html`, `layouts/single.html`, `layouts/robots.txt`, `layouts/_partials/index_profile.html`, `layouts/_partials/post_nav_links.html`, `layouts/_partials/extend_head.html`, and `layouts/_partials/templates/schema_json.html` (home schema branch emptied to avoid duplicate Person/Organization).
- `extend_footer.html` is the theme's footer hook; it builds the mobile menu toggle, the skip link, the `theme-color` sync (from `--theme`), and the current-menu-item marking (`.active`, `aria-current`, child pages included) in JS so `header.html` and `baseof.html` need no override. Share-button and menu-toggle CSS live in `extended/portfolio-redesign.css`, which also demotes the Search item to an icon on desktop.
- `layouts/_markup/render-image.html` renders every Markdown image with lazy loading and width/height (Credly sizes from the URL, static via `images.Config`, page resources from the bundle); certification pages get a "<title> badge" alt fallback.
- `extend_head.html` is the theme's head hook: fonts, llms/JSON discovery links, and the `jsonld_person.html` include.
- `assets/css/extended/*.css` is concatenated after theme CSS; new CSS goes there.
- The hero kicker, gloss strip, role line, field card (links to `/profile/`) and route cards are hard-coded in `layouts/_partials/index_profile.html`; title, subtitle and image come from `hugo.yaml` `params.profileMode`.

## Outputs

`outputs.home` is HTML, RSS, JSON (needed by the search page) and the custom `llmsfull` format rendered from `layouts/index.llmsfull.txt`. That template reads `/profile`, `/projects` and `/research` by name plus the `talks` and `certifications` sections, so a rename must be mirrored there and in the hand-written `static/llms.txt`. The Research block uses `.Content | transform.HTMLToMarkdown` so `param` shortcodes resolve.

## Local preview

`hugo server --baseURL http://localhost:1313/ --appendPort=false`. Plain `hugo server` leaves absolute links (menu, favicons) pointing at https://hw.is-a.dev/.

See [[optimization-backlog]] for the optimization history and [[ai-seo-optimization]] for AI SEO, schema, crawler policy, and indexing status.
