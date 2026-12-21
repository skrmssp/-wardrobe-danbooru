# WARDROBE — Danbooru Clothing Index

A responsive browser for Danbooru clothing-related tags.

## What it does
- Loads the public Danbooru Tag Taxonomy CSV (over 112,000 labelled Danbooru tags).
- Shows rows labelled as Danbooru **General** + **clothing**, grouped by nine slots: outfit, top, bottom, underwear, headwear, eyewear, legwear, footwear and accents.
- Searches canonical tag names and known aliases.
- Filters approved / needs-review classifications and sorts by post count, name or confidence.
- Opens a tag inspector with post count, classification confidence, aliases, a general-audience sample image when available, and links to the original Danbooru tag and posts.

## Data source and limits
The taxonomy is an independently maintained classification dataset, not an official Danbooru clothing category. Danbooru's official tag categories are General, Artist, Copyright, Character and Meta. The taxonomy snapshot used here is dated **2026-10-02** and is licensed **CC BY 4.0**.

WARDROBE filters the taxonomy to rows with `danbooru_category=general` and `category=clothing`. It includes both approved and needs-review rows and displays the confidence/status so uncertain classifications are not silently hidden. No third-party taxonomy can guarantee that every clothing-related Danbooru tag is perfectly classified. The UI displays the exact number of rows loaded rather than claiming a verified exhaustive count.

The CSV is loaded from Hugging Face at runtime. Sample posts are requested from Danbooru's public API with `rating:g`; image availability depends on the tag and Danbooru's current API response.

## Attribution
Taxonomy: Mexes, [Danbooru Tag Taxonomy](https://huggingface.co/datasets/Mexes/danbooru-tag-taxonomy), CC BY 4.0, snapshot 2026-10-02.

Danbooru: https://danbooru.donmai.us/

## Publish with GitHub Pages
In repository **Settings → Pages**, choose **GitHub Actions** under **Build and deployment → Source**. The included Actions workflow deploys the static site on pushes to `main`.

## Korean explanations and sample images
- Tag cards show a real Danbooru sample post when one is available. Samples are requested with `rating:g` and loaded lazily as cards enter view.
- Common clothing tags have hand-written Korean explanations. Compound tags use their clothing noun and modifier components to produce a Korean guide.
- If the exact tag has a Danbooru wiki page, the page text is shown in Korean using an on-demand machine translation; the English source can be expanded for comparison.
- Some rare tags may have no wiki page or sample post. In that case the site shows the best available tag-name/category explanation and clearly labels missing samples instead of presenting an unrelated image.
- Machine-translated wiki text and component-based explanations are aids to identification, not official Danbooru translations.

## Improved sample-image selection
For each tag, WARDROBE queries Danbooru posts using the exact tag plus `rating:g order:score`, then ranks returned posts by score, favorites, image size and visible full-body / standing composition hints. It presents up to eight linked examples in the tag inspector; cards use the highest-ranked sample. This makes the examples more representative than a random first result, though a tag's sample set can still contain ambiguous or incorrectly tagged artwork.

## Korean and theme search
Korean theme queries expand into related clothing-tag sets (for example, fantasy → cloaks, robes, hats and armor; school → school uniforms, sailor uniforms, blazers and pleated skirts; armor → armor pieces and protective garments). English tag names and parsed aliases remain searchable. This is a curated semantic search dictionary, not unrestricted natural-language understanding.
