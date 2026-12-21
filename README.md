# WARDROBE — Danbooru Clothing Archive

A responsive clothing-tag browser powered by the Danbooru API.

## Features
- Search Danbooru General tags by name.
- Browse clothing-oriented categories. Tags can appear in multiple categories.
- View post counts, a general-audience sample post when available, and the original Danbooru tag page.
- Copy the original tag name.

## Data scope
Danbooru has no dedicated clothing tag category. WARDROBE searches General tags using clothing-related terms and groups results into practical wardrobe categories. This is a searchable curated index, not a claim that every clothing-related Danbooru tag has been exhaustively classified. Use search to find additional tags.

Tag data and sample images load live from Danbooru. Availability depends on Danbooru uptime, API limits, browser network policy, and whether a tag has a suitable general-audience post.

## Publish
In repository **Settings → Pages**, set **Build and deployment → Source** to **GitHub Actions**. The included workflow publishes the site after a push to main.

Expected URL: https://skrmssp.github.io/-wardrobe-danbooru/

## Source
https://danbooru.donmai.us/
