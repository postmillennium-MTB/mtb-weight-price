# CLAUDE.md

Brief for AI-assisted work on this repository. `README.md` explains the tool and its data; this file explains how to change it safely.

## What this is

Weight vs. Price: a scatterplot of mountain bikes (list price against claimed weight) with a fit line per category, published by GitHub Pages and embedded on postmillenniumrenaissance.com. All code and data are in `index.html`. There is no build step, package manager or test suite. To run it, open the file in a browser.

## How to work here

- Changes are applied through GitHub's web editor. Deliver complete files, not patches or "add this to your CSS".
- Explain each change and its tradeoff in plain English.
- Ask before restructuring anything that touches most of the file.
- Keep it one file: no frameworks, no new runtime dependencies. The existing exceptions are the exchange-rate fetch (Frankfurter) and the background texture loaded from the main site.
- Mobile first: check every change at 390 px wide as well as on desktop.
- Never invent a price or a weight. If a figure cannot be sourced, leave the bike out or label it unverified.

## Map of `index.html`

Search for these terms. Line numbers drift.

| Search for | Holds |
|---|---|
| the comment at the very top | how to add bikes, materials and themes |
| `[data-theme=` in `<style>` | four color themes: fortwilliam, valdisole, rampage, leogang (their buttons use `data-theme-btn`) |
| `CONFIG` banner | exchange-rate settings and fallback rate |
| `MATERIALS`, `DATA_AS_OF`, `const DATA` | all bike data |
| `COMPARE_ID`, `COMPARE_LEDE`, `COMPARE_NOTES` | the "All six" tab and its wording |
| `SIGNIFICANCE TEST` banner | `linReg`, the p-value functions, `SIG_ALPHA`, the headline helpers (`HEADLINE_SPEND`, `weightPerSpend`) and the leave-one-out check (`verdictFlips`) |
| `DESKTOP_W`, `sizeChart` | chart size; the phone layout below 600 px |
| `RENDER`, `COMPARISON VIEW RENDER` banners | the two chart views |
| `ADJUSTMENT TABLE`, `UI WIRING` banners | table, toggles, URL state, exports |
| `POINT HOVER` banner | tooltips and highlighting |

## Data rules

- Each bike has `name`, `year`, `price` (USD), `lbs` and `mat` (`carbon` or `alloy`, meaning the main frame).
- When any row changes, update `DATA_AS_OF` and the counts and dates in the README.
- Prices are launch MSRP. Weights are manufacturer claims or single magazine tests.
- Same-frame pairs (carbon and alloy, or two build levels) answer the price-of-weight question better than more flagship builds.

## Before calling a change done

After the December 2026 fixes, checks 2, 3, 4, 6 and 7 pass, and the theme buttons in check 5 are fixed. Still to confirm in a real browser: the 390 px layout and the contrast of the other controls in each theme. A failure is a bug to fix, not behavior to preserve.

1. No console errors, no data-validation warnings, no sideways scrolling at 390 px, chart text still readable there.
2. If the statistics changed: t = 2.228 with 10 degrees of freedom gives p = 0.0500; t = 2.086 with 20 gives 0.0500; t = 3.169 with 10 gives 0.0100.
3. Do not headline a dollars-per-pound figure where the slope is not significant. 1 / (slope of weight on price) overstates the price of a pound when R² is low; "what $1,000 buys" stays meaningful.
4. After adding or removing bikes, drop each bike in turn and see whether any category's significance verdict flips. If one does, say so.
5. In all four themes every control is readable, including the theme buttons themselves.
6. Inside a cross-origin iframe: links that leave the tool use `target="_top"`, and nothing depends on clipboard, download or storage permission.
7. `localStorage` holds preferences only; the tool must work with it empty or blocked.

## Deployment

- Live at https://postmillennium-mtb.github.io/mtb-weight-price/.
- The page at postmillenniumrenaissance.com/mtb-weight-price/ embeds that URL. The wrapper, with the SEO and social tags, lives in the site's own repository.
- The URL hash keys (`cat`, `unit`, `cur`, `mat`, `fit`, `theme`) are used by shared links. Do not rename them.
