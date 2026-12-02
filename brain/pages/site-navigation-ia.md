---
id: site-navigation-ia
title: "Site navigation and information architecture (About / Work / Talks / Research)"
category: decision
status: active
tags: [navigation, ux, seo]
created: "2026-12-01T21:25:32"
updated: "2026-12-02T10:35:19"
---

## compiled_truth

Decided and implemented 2026-12-01, revised 2026-12-02.

Organising principle: one page per visitor question. Who is he and what credentials? About. What did he build? Projects. Can he speak? Talks. What is his scholarship? Research.

- Menu: About (/profile/) / Projects (/projects/) / Talks / Research / Search. "Work" was renamed to "Projects" because it only held projects and read like an employment history next to About; `/work/` is kept as an alias.
- Search is demoted to an icon on desktop via CSS (`#menu a[href$="/search/"]`); the label stays for screen readers and the mobile menu.
- `/profile/` keeps its URL; only the label and page title became "About". `jsonld_person.html` hardcodes `/profile/` and uses `.Title` as the ProfilePage name.
- Certifications are conceptually part of About: the About page has a Certifications section linking to `/certifications/` (URL unchanged), and that section highlights About in the menu. Certifications is not in the menu.
- `/research/` replaces `/publications/` and `/speaking/` (Hugo `aliases`). It holds Publications plus Academic presentations. `/talks/` is only the university applied-AI talks.
- Home route cards (4, in order): About, Certifications, Talks, Research. Projects has no home card and is reachable from the menu only.
- Home hero keeps a one-line role; the Field Card links to `/profile/`. The About me / Talks pill buttons were removed on request.
- Menu `.active` and `aria-current` are extended to child pages with JS in `extend_footer.html` (the theme's header.html only matches exact URLs and is intentionally not overridden). `/certifications/` marks About.
- `static/llms.txt` and `layouts/index.llmsfull.txt` match (About/Profile, Projects, Research). The Research section uses `.Content | transform.HTMLToMarkdown` so shortcodes resolve and link URLs survive.
- Local browsing needs `hugo server --baseURL http://localhost:1313/ --appendPort=false`; plain `hugo server` still emits hw.is-a.dev links.


## timeline

- time: 2026-12-01T21:25:32
  kind: decision
  summary: "Created this page: Site navigation and information architecture (About / Work / Talks / Research)"
  source: "navigation-flow-plan, 2026-12-01"
  affects: [site-navigation-ia]

- time: 2026-12-01T21:25:32
  kind: decision
  summary: Record the nav/IA decision after implementing it
  source: plans/navigation-flow-plan.md
  affects: [site-navigation-ia]

- time: 2026-12-02T10:35:19
  kind: decision
  summary: "Work renamed to Projects (/projects/); Certifications folded under About; home cards reordered"
  source: plans/navigation-flow-plan.md
  affects: [site-navigation-ia]
