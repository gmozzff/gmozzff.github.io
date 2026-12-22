# gmozzff.github.io

Personal Reverse Engineering & Binary Exploitation (Pwn) blog built with **Jekyll + Chirpy**, customized with a dark crimson theme.

## Quick Deploy to GitHub Pages

1. Push all files to the `main` branch of `https://github.com/gmozzff/gmozzff.github.io`.
2. In your GitHub repo, open **Settings -> Pages -> Build and deployment -> Source** and select **GitHub Actions**.
3. Wait ~1–2 minutes for the **Build and Deploy** workflow in the **Actions** tab to turn green, then visit `https://gmozzff.github.io`.

## Adding a New Post

Create a Markdown file inside `_posts/` named `YYYY-MM-DD-your-post-slug.md`:

```markdown
---
title: "CTF Writeup Title"
date: 2026-12-16 20:00:00 +0700
categories: [CTF Writeups, Pwn]
tags: [ctf, pwn, rop]
---

Write your content here...
```

## Feeds and Archive Pages

Chirpy generates the Atom feed at [feed.xml](https://gmozzff.github.io/feed.xml). The site also builds a sitemap and category/tag archive pages from post front matter. Use short, specific `description` values in post front matter so search and social previews describe each note directly.

## Optional Custom Wallpaper

Drop any dark wallpaper image at `assets/img/bg/bg.jpg` and uncomment the `background-image: ... url('/assets/img/bg/bg.jpg')` line in `assets/css/jekyll-theme-chirpy.scss`.
