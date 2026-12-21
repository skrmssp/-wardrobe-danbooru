# WARDROBE — Danbooru Clothing Tag Browser

A Korean-first browser for clothing-related Danbooru tags.

## Search
- Searches Danbooru tag names, aliases, Korean tag names, Korean descriptions, translated tag names and parent/related tag names.
- Supports broad context searches rather than literal tag-name matching alone. For example, sea and beach searches can find swimwear, fantasy searches can find robes, capes and armor, and winter searches can find coats, scarves, gloves and boots.
- Uses token matching, typo tolerance, context expansion and Korean-to-English translation fallback.
- Results are ranked by relevance. There is no post-count or alphabetical sorting control.

## Tag browser
- Browse clothing categories: outfit, top, bottom, underwear, headwear, eyewear, legwear, footwear and accessories.
- Color-specific variants are excluded using attire metadata and a tag-name filter.
- Tag details show a concise Korean description, related tags, aliases, the clothing category and a copy button.
- The detail panel has its own scroll area.
- Tag cards and tag details intentionally do not load or display sample images.

## Data sources and attribution
- Korean tag names, descriptions, aliases, parents and attire metadata: DeepGHS tags_meta (https://huggingface.co/datasets/deepghs/tags_meta), specifically attire_detailed.csv.
- Clothing classification and category slots: Mexes Danbooru Tag Taxonomy (https://huggingface.co/datasets/Mexes/danbooru-tag-taxonomy), snapshot 2026-10-02 (CC BY 4.0).
- Original tag pages: Danbooru (https://danbooru.donmai.us/).

Danbooru has no official clothing-only tag category. WARDROBE combines independent attire metadata with a separate clothing taxonomy. The result is broad, but third-party classification data cannot guarantee that every clothing tag has been captured or classified perfectly.

## Publish
GitHub Actions deploys the site to GitHub Pages after commits to main.

Public site: https://skrmssp.github.io/-wardrobe-danbooru/
