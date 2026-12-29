# byhyesung.com

Hyesung Ji's projects and posts. Jekyll on GitHub Pages, DNS on Cloudflare.

## How to update

| To do this | Edit this file |
|---|---|
| Add or edit a project | `_data/projects.yml` (copy the format at the top) |
| Show a project on the home page | Add `featured: true` to it |
| Add a role line or big numbers to a project | `role`, `stats` in `_data/projects.yml` |
| Change the robot replay on the home page | `python3 scripts/render_hero.py <frames> site` in the `wlgptjd333` profile repo |
| Add a filter category | `_data/categories.yml` |
| Change the intro, links, or "Now" | `_data/profile.yml` |
| Write a post | Add `_posts/YYYY-MM-DD-title.md` |
| Change a project's color | `color` in `_data/projects.yml` |
| Change a project's drawing | `_includes/art.html`, one SVG per project `id` |
| Change page colors | Tokens at the top of `assets/css/site.css` |
| Change the link preview image | Edit `scripts/share.html`, capture it at 1200×630 as `assets/img/share.png` |

Edit a file on GitHub and commit — the site updates in a minute or two. Works from a phone too.

One short phrase per project, no full stop. If a number needs explaining, leave it out.

### Post format

```markdown
---
title: Post title
description: One-line summary (optional)
tags: [Notes]
---

Write the body in Markdown.
```

Put images in `assets/img/` and use `![alt text](/assets/img/file.png)`.
Obsidian `[[wikilinks]]` and `![[embeds]]` need to be turned into normal Markdown links first.

## Addresses

| Address | Served from |
|---|---|
| `byhyesung.com` | This repository |
| `www.byhyesung.com` | Redirects to the above |
| `coinfloat.byhyesung.com` | `coin-float` repository (its own custom domain) |
| `byhyesung.com/<repo>/` | GitHub Pages of any other repository without its own domain |

To give a project its own subdomain: set `name.byhyesung.com` under that repository's Settings → Pages → Custom domain, then add `CNAME name → wlgptjd333.github.io` (DNS only) in Cloudflare.

## Local preview

With Docker Desktop running:

```bash
docker compose up
```

Open http://127.0.0.1:4000. The first run takes a few minutes to install.
