# Hackthic — Astro blog

A fast, content-first personal tech and learning journal built with Astro.

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Astro.

## Add a post
Create a Markdown file in `src/content/blog/`, for example `my-first-post.md`:

```md
---
title: "What I learned building my first API"
description: "A practical note on APIs, mistakes and lessons."
pubDate: 2026-12-20
category: "Engineering"
tags: ["backend", "learning"]
draft: false
thumbnail: "/images/api-notes.jpg"
readingTime: "5 min read"
---

Your article in Markdown...
```

Put the thumbnail in `public/images/`. Recommended image size: 1200 × 630 WebP/AVIF, compressed.
Set `draft: true` to hide a post until it is ready.

## Update your profile
Edit `src/data/site.ts` for the name, bio, social links and contact email.
The current details are transcribed from the supplied two-page profile PDF. Verify dates and metrics before publishing.

## Deploy on Vercel
1. Push this folder to a GitHub repository.
2. Import the repository in Vercel.
3. Framework preset: Astro; build command: `npm run build`; output directory: `dist`.
4. Add your real domain and update `site` in `astro.config.mjs`.
5. Every push to the production branch triggers a deployment.

## Before launch
- Replace the sample article thumbnails and posts with your own work.
- Confirm the profile details, experience dates and education dates.
- Add a real privacy policy and cookie notice if you add analytics, comments or advertising.
- Add a form provider (Formspree/Basin/etc.) if you want a working contact form; the current contact page uses email.
