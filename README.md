# WARDROBE — Danbooru Clothing Tag Browser

A Korean-first browser for clothing-related Danbooru tags.

## Search
- Searches Danbooru tag names, aliases, Korean tag names, Korean descriptions, translated tag names and parent/related tag names.
- Supports broad context searches, not only literal tag-name matches. For example: sea / beach searches can find swimwear, fantasy searches can find robes, capes and armor, and winter searches can find coats, scarves, gloves and boots.
- Uses token matching, typo tolerance, context expansion and Korean-to-English translation fallback.
- Results are ranked by relevance. There is no user-facing post-count or alphabetical sorting control.

## Tag browser
- Browse clothing categories: outfit, top, bottom, underwear, headwear, eyewear, legwear, footwear and accessories.
- Color-specific variants are excluded, using the attire dataset's color-related flag and a conservative tag-name filter.
- Tag details show a concise Korean description, related tags, aliases and sample posts.
- The detail panel has its own scroll area.

## Representative images
- Prefer post IDs explicitly listed in the tag's Danbooru Wiki Examples section.
- If no wiki examples are available, search the exact tag with general-rating (rating:g) posts, prioritizing full_body and higher-scoring results.
- Each image has a fallback chain: direct Danbooru CDN, wsrv.nl, Statically and corsproxy.io. This addresses environments where direct CDN requests are blocked.
- Gallery images link to the original Danbooru post. If all image routes fail or the tag has no suitable sample, the site reports that rather than showing an unrelated image.

## Data sources and attribution
- Korean tag names, descriptions, aliases, parents and attire metadata: DeepGHS tags_meta (https://huggingface.co/datasets/deepghs/tags_meta), specifically attire_detailed.csv (Apache-2.0).
- Clothing classification and category slots: Mexes Danbooru Tag Taxonomy (https://huggingface.co/datasets/Mexes/danbooru-tag-taxonomy), snapshot 2026-10-02 (CC BY 4.0).
- Example posts, wiki pages and original tag pages: Danbooru (https://danbooru.donmai.us/).

Danbooru has no official clothing-only tag category. WARDROBE combines independent attire metadata with a separate clothing taxonomy and excludes tags marked as color-specific. The result is broad, but third-party classification data cannot guarantee that every clothing tag has been captured or classified perfectly.

## Publish
GitHub Actions deploys the site to GitHub Pages after commits to main.

Public site: https://skrmssp.github.io/-wardrobe-danbooru/
