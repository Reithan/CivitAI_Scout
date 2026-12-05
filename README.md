[![Deploy site & refresh enums](https://github.com/Reithan/CivitAI_Scout/actions/workflows/deploy.yml/badge.svg)](https://github.com/Reithan/CivitAI_Scout/actions/workflows/deploy.yml)
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/reithan)
# CivitAI Scout
Search and sort Civit.ai models by multiple metrics.

**Live:** https://civitai-scout.reithan.workers.dev/

<p>
  <img width="57%" alt="CivitAI Scout on desktop: filters above a date-range section of model cards" src="https://github.com/user-attachments/assets/149043b1-5865-4c37-b0f2-8a8a1d70bb4e" />
  <img width="41%" alt="CivitAI Scout on mobile: collapsed filters and a two-column grid of model cards" src="https://github.com/user-attachments/assets/cadd6de8-6b57-46e5-bc80-8d6ccb53bd30" />
</p>

## What it does
- Search the latest models by time period, type, and base model
- Sort only these latest models by downloads, ratings, comments, buzz (tips), or a composite score
- View model stats on each tile
- Keep scrolling to load older models, grouped into sections by publish date

## Safe search and mature content
CivitAI Scout is safe-for-work by default. It searches civitai.com with NSFW content filtered out and hides any model that CivitAI flags as NSFW.

- **Enable CivitAI.red** (off by default) includes mature models from civitai.red. The first time you turn it on, you must confirm you are 18 or older.
- **Blur NSFW** (on by default while CivitAI.red is enabled) blurs mature images and hides the names and descriptions of NSFW models. Links to NSFW model pages stay disabled until you turn blur off.

## Composite Score
The score combines three signals:
- **Downloads**: How many people grabbed it
- **Thumbs**: Engagement quality vs. expected ratio
- **Tips (Buzz)**: Community financial support

Models with high downloads AND tips rank higher. Good engagement on small samples matters less as download count goes up.

## Usage
Pick a time period, model types and base models, then click Search. Change the sort method at any time; each date section is sorted on its own, so loading more never reshuffles what you've already seen.

Searches are cached in your browser's local storage, so repeating one, switching CivitAI.red back, or changing only the time period reuses what was already loaded. Repeating a search more than 5 minutes later adds any newer models to the top. Cached searches are fetched again in full after 24 hours, and the least recently used ones are dropped when the cache passes about 3 MB.
