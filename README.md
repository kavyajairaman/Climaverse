# ClimaVerse — Global Impact Atlas

This student-friendly website has three navigable views:

1. World map with clickable country outlines and country search.
2. Country dashboard with eight categories: Environment, Human health, Financial impact, Wildlife, Marine life, Quality of life, Water, Food & farming.
3. Eight-section dashboards for each country/category: Impact at a Glance, Climate Trends, What's Happening?, What's Being Done?, Climate in the News, Voices That Matter, Your Climate Lab, Sources & Data.

## Open

Open `index.html` in a browser. Both `index.html` and `country-data.js` must be in the same folder. No framework, API key, account, or build step required.

## Important data limitation

**This is a functional prototype, not yet a fully populated country impact database.** The map displays **17 verified ND-GAIN 2024 vulnerability scores** (on a 0–100 scale by multiplying the original 0–1 scores by 100). Other mapped countries are gray but clickable, and the country picker includes roughly 250 countries/territories. The Natural Earth 110m sample boundary dataset used for the map contains 176 non-Antarctica map features, so some small island nations and territories are not drawn on the map; these can still be selected in the search list.

ND-GAIN vulnerability is based on climate exposure, sensitivity, and adaptive capacity; **it does not directly measure observed damage or total impact.** The dashboards contain scientifically grounded context and suggested indicators. **Charts, statistics, quotes, local actions, and news are explicitly marked as placeholders**, not yet measured country-specific values. Ideas are stored locally in each visitor's browser. Never show invented numbers for missing indicators.

## Complete the country scores

1. Download the University of Notre Dame ND-GAIN official country index data: https://gain.nd.edu/our-work/country-index/download-data/
2. Extract the official archive and find the 2024 `vulnerability.csv` (name/location may differ by release).
3. Extract ISO 3166-1 alpha-3 country codes and the 2024 vulnerability column. Check the scale (0–1 versus 0–100) and year.
4. Update the `window.VERIFIED_SCORES` object in `country-data.js`, retaining decimal fractions between 0 and 1. For example `"NOR":0.26348`.
5. Confirm the matching year and citation. Many small territories may have no ND-GAIN score, in which case keep them gray, never invent a value.

For a fully country-specific dashboard, research and store source-linked indicators separately for each category, noting units, country, year, and methodology.

Sources:
- ND-GAIN Country Index methodology: https://gain.nd.edu/our-work/country-index/methodology/
- ND-GAIN official data: https://gain.nd.edu/our-work/country-index/download-data/
- Publicly mirrored 2024 vulnerability table (initial verified entries): https://nationsinquiry.com/datasets/climate-vulnerability/2024
- IPCC Sixth Assessment (Impacts): https://www.ipcc.ch/report/ar6/wg2/
- Natural Earth public-domain country geometry (sample supplied with pyogrio testing fixtures): https://www.naturalearthdata.com/

## Publish free with GitHub Pages

1. With a parent/guardian/teacher if needed, create a GitHub account.
2. Create a repository named `climaverse`.
3. Upload `index.html`, `country-data.js`, and `README.md` together to the repository root.
4. Under Settings → Pages, deploy from `main` branch, root folder.
5. Your published address follows `https://USERNAME.github.io/climaverse/`.

No visitor account, tracking, cookies, forms collecting personal information, or database are included.


## Global indicators on the landing page

The landing page includes 10 global Climate.us indicators with links to the original source. Eight miniature trend graphics were cropped from the user-provided Climate.us screenshot, and two icons are schematic (not measured data). These are **not** local country/category statistics and do not update automatically. The image assets live in the `assets/` folder, which must also be uploaded to GitHub.

## U.S. climate action section

For the United States (USA), all eight impact categories include a 2023 Fifth National Climate Assessment summary in **What’s Being Done?**. This is historical assessment evidence, **not** a 2026 policy status report. Relevant links: https://nca5.climate.us/, https://nca5.climate.us/chapter/31/, https://nca5.climate.us/chapter/32/.


## United States charts

All eight U.S. category dashboards display the provided screenshot of Figure 1.1 from the Fifth National Climate Assessment (2023), attributed to the U.S. Global Change Research Program and linked to https://nca5.climate.us/chapter/1/. This is a national multi-panel figure combining historical observations and future projections, not category-specific annual charts. Other countries retain accurately labeled empty chart placeholders.


## US NCA5 research-dashboards (November 2026 update)
All eight categories now use matched U.S. evidence and separate category-specific risk figures where figure 1.1 supports them. Each has seven sections: At a Glance, Trends, What's Happening, What's Being Done, Research & News, Voices That Matter, Sources. The personal idea lab was intentionally removed everywhere. The report is from 2023; its highlights are dated research, not live news. Figure 1.1's hazard multipliers cover North American people born in 2020 versus 1965, NOT observed U.S. annual disaster counts. Climate-related content for other countries remains unverified and is clearly labeled.


## Unhighlighted countries

Countries without a loaded ND-GAIN score (gray map countries) now show a custom designed "Good things take time" coming-soon page, including direct country URLs and search selections. This does not imply that a country has no climate impacts. All 17 scored countries continue to open category dashboards; the United States retains its researched NCA5 dashboard.


## U.S. quote card

The United States 'Voices That Matter' section now uses an editorial quote card with a portrait crop based on the user-provided George H. W. Bush image. The quote appears across all eight U.S. categories as a design feature.

The U.S. quote section is titled 'Famous Voices on Climate Change'; the previous George Bush biography link was removed.


## November 25 design update

- Selected **The Botanical Dream** visual logo, displayed in the header.
- Moved the George H. W. Bush featured quote to the United States country overview, shown once rather than repeated across all eight category pages.
- Removed the topic-level Famous Voices section, leaving six topic sections.
- Gray/unavailable countries cannot be clicked or keyboard-focused; unsupported direct country routes return to the world map.
- Search automatically filters to countries with scores from `VERIFIED_SCORES`, so newly added scored countries appear on the next page load.
- Removed the complete global “10 signs our climate is changing” section and its unused image assets.
- Shortened the hero and expanded the world map to full-width above the search panel.
- Research coverage caveat: all 17 highlighted countries have a vulnerability score, but only the U.S. has detailed, category-specific NCA5 research. The other highlighted countries still have section placeholders.


## November 2026 landing page cleanup

Removed header navigation links and large title/technical explainer copy. Landing page now uses the tagline 'Striving towards a more Resilient World.' and a compact map guide. Unavailable gray countries show 'No data loaded' on hover but cannot be clicked and remain absent from search. A short site-growth notice replaces the README instructions on the homepage. Attribution is retained in the condensed footer.


## Norway completed research pilot (November 2026)

All eight Norway dashboards include verified snapshots, category-specific visualizations or quantified indicators, documented impacts, climate actions, dated research links, and sources. Primary source: https://www.norway.no/en/central-content/en/values-priorities/climate-env/ . Additional sources include Norway’s 2025 climate assessment, Norwegian government adaptation and transparency reports, Statistics Norway, the EEA, Norway’s 2026 voluntary review, and Norway’s updated 2035 NDC. Charts do not invent yearly observations; some are snapshots and some compare observed periods. All underlying dates are shown.


## New Zealand country research (November 2026)

New Zealand (NZL) now has sourced six-section dashboards for each of the eight climate impact categories. Te Ara's Natural Environment overview is the starting source for geography, climate background, forests, coastlines, and native wildlife. Newer, differentiated statistics come from the Ministry for the Environment's 2026 climate report, Our Marine Environment 2025, DOC's 2025 species vulnerability study, Stats NZ emissions reporting, and the 2025 Annual Climate Summary. Distinguish observed totals, single indicators, historical comparisons, and future projections; no annual data series were fabricated.


## Canada climate research added (November 2026)

Canada (CAN) now has eight researched category dashboards. Primary source: https://www.canada.ca/en/environment-climate-change.html. Category data refer to official 2026 Changing Climate Report, government environmental indicators and National Adaptation Strategy 2026 Progress Report, with dated policy and research highlights. Chart designs distinguish measured comparisons from snapshots. Not every category has a category-specific annual time series; some indicators describe related climate context, and are labeled accordingly. The U.S., Norway and New Zealand remain preserved.
