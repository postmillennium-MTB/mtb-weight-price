# Weight vs. Price — MTB Scatterplot

A single-file HTML widget for [Post Millennium Renaissance](https://www.postmillenniumrenaissance.com/). It plots 105 mountain bikes by price and weight in six categories and fits a line to each, to show what a lighter bike costs.

- On the site: <https://www.postmillenniumrenaissance.com/mtb-weight-price/>
- Direct: <https://postmillennium-mtb.github.io/mtb-weight-price/>

> **Check before citing.** Most records have no source. XC now links one for every figure but one; the other five categories have not had that pass. The XC trend comes from bikes under about $8,000 and is flat above that. Details are in [REVIEW.md](REVIEW.md).

## What it does

- Six category tabs (XC, Trail, Enduro, DH, Full Power eMTB, Lite eMTB), plus **All six**, which draws every fit line on one chart and says whether each slope is significant. Opens on Trail.
- Units (lbs/kg), currency (USD/CHF), frame material (both/carbon/alloy), fit line on/off, four color schemes.
- Hover or tap a dot on a category tab for details, including how far it sits from the fit line.
- On phones (under 600 px wide) the chart is redrawn taller at its real size. Bike names are left off the dots; tap one. Exported images keep the desktop layout.
- A sortable bike table: hide bikes, nudge weight (0.1 lb steps) or price ($50 steps), or add your own. A bike you add counts toward the fit line and the averages; Enter or the button adds it and scrolls to its dot.
- **Video mode**: a full-screen 16:9 view for screen recording. See below.
- Save the chart as PNG or SVG with a credit line and data date. If the viewer has added, adjusted or hidden bikes, the image says so under its title. Download the category's bikes (every category on All six) as CSV in USD and lbs, with columns for visitor edits and what is on the chart. Copy a link to the view.

## Video mode

Open it with the **Video mode** button under the chart, or a link ending `#video=1&cat=XC&theme=valdisole`. Record from the direct link: an embed may refuse full screen. It covers one category at a time (not All six) and starts with the question only.

| Key | Does |
|---|---|
| Space, →, presentation clicker | Next step: dots, line, number, verdict |
| ← | Back one step |
| Click a dot | Name it; click again to remove it from the line; again to restore |
| 1–6 | Switch category |
| A / R | Show everything / reset names and removals |
| T / F | Next color scheme / full screen |
| S | Save the frame as a 1920 × 1080 PNG |
| H / Esc | Key list / leave |

A tap or a click on the background also advances. Bikes added, adjusted or unchecked on the main page carry in, and the subtitle says so. Bikes removed in video mode are restored when you leave. The Exit and Keys buttons appear only with the pointer in the top-right corner.

## Reading the numbers

| Readout | What it is |
|---|---|
| Fit line | Least-squares regression of **weight on price** (price is the x-axis) |
| $1,000 buys | The weight the fit line drops for each extra $1,000 of list price (the slope itself) |
| R² | Share of the variation the line explains |
| p-value | Two-tailed Student-t test of slope = 0, with n − 2 degrees of freedom |
| Significant | p < 0.05 |
| † | Also p < 0.0083 (0.05 ÷ 6, the Bonferroni correction for six tests) |
| Figure in parentheses (All six) | Slope not significant: arithmetic, not a finding |
| n/a | Slope points upward |
| Verdict is fragile | Leaving out one particular bike would change the significant / not significant verdict |

The tool used to headline a cost per pound (1 ÷ slope). That equals the price-on-weight figure divided by R², so the weaker the fit, the dearer a pound looked: Enduro read over $4,700 per lb against about $750 from regressing price on weight.

- "Not significant" means this sample can't tell, not that there is no relationship. With 13–20 bikes per category the test has little power.
- These are observational, cross-brand bikes. A significant slope shows that price and weight move together, not that spending more causes lightness.
- Fit lines span only the prices of the bikes plotted, on category tabs and on All six.
- R² and p don't change with units or currency. Cost figures do.
- The material filter and checkboxes apply to All six too.

## Data

Researched by web search in July 2026 across manufacturer sites, Pinkbike, Vital MTB and magazine reviews (MBR, BikeRadar and others), then assembled by hand. Three DH bikes were added in November 2026, and five records were corrected in December 2026. There is no live feed.

- **Price:** launch or list price in US dollars, mostly for the top build of each model; XC also includes some cheaper builds. Not street price. Whether a figure is launch or current list isn't recorded.
- **Weight:** manufacturer-claimed or magazine-tested, usually a middle size without pedals.
- **Year:** approximate. Brands don't use model years consistently.
- **Frame material:** main frame only. Some "carbon" bikes have alloy rear triangles.
- **Sources:** `priceSrc` and `lbsSrc` link the page that shows a figure. The bike table and the CSV include them; a figure without one is unverified.

| Category | Bikes | Carbon | Alloy |
|---|---|---|---|
| XC | 17 | 16 | 1 |
| Trail | 19 | 14 | 5 |
| Enduro | 20 | 16 | 4 |
| DH | 19 | 12 | 7 |
| Full Power | 18 | 13 | 5 |
| Lite eMTB | 12 | 10 | 2 |

The carbon-vs-alloy readout needs at least two of each, so it shows everywhere except XC. It compares averages across different models and price levels. It is not a like-for-like frame swap.

CHF is a conversion of US prices, not Swiss retail. The rate is the ECB reference rate from Frankfurter, cached for 5 days. If the fetch fails, the tool uses an older cached rate, then a built-in 0.866 (the published rate on 21 December 2026). The footer says which is in use.

## Editing the data

Find `const DATA = {` in `index.html`. Each bike is one line, with price in US dollars and weight in pounds:

```js
{ name: "Devinci Troy GX AXS (Gen 5)", year: 2025, price: 5549, lbs: 34.0, mat: "alloy" },
```

Then update the counts in this file. `DATA_AS_OF`, just above the data, dates the whole set, so move it when you refresh the set, not for one added bike. The page warns when it loads if a value is missing or implausible. That catches typos, not wrong facts.

## Validation

The p-value code matches published t-table values (t = 2.228, df = 10 → 0.0500; t = 2.086, df = 20 → 0.0500; t = 3.169, df = 10 → 0.0100) and independent numerical integration. That shows the math is implemented correctly. It says nothing about whether the data is right or a straight line is the right model.

## Links, saved settings and embedding

The address bar tracks the view, for example `#cat=Enduro&unit=kg&cur=CHF&mat=carbon&fit=0&theme=leogang`.

| Key | Values | Default |
|---|---|---|
| `cat` | `XC`, `Trail`, `Enduro`, `DH`, `Full Power`, `Lite eMTB`, `All six` | `Trail` |
| `unit` | `lbs`, `kg` | `lbs` |
| `cur` | `USD`, `CHF` | `USD` |
| `mat` | `all`, `carbon`, `alloy` | `all` |
| `fit` | `1`, `0` | `1` |
| `theme` | `fortwilliam`, `valdisole`, `rampage`, `leogang` | `fortwilliam` |
| `video` | `1`, `0` | `0` |

Only non-default values appear in the address bar; "Copy link" writes all of them. On load, a link overrides saved settings, which override defaults. Spaces in a value are encoded in the link.

Theme, unit and currency are saved in the visitor's browser. Added bikes, adjustments and checkboxes are not saved and don't travel with a link.

Inside an iframe, downloads fail if the host's sandbox lacks `allow-downloads`. "Copy link" works in the site's frame without extra permission; if the browser refuses, the link appears in a box to copy by hand.

## Hosting

GitHub Pages serves `index.html` from `main`, so anything merged to `main` is live. The site wrapper is `pmr-website/mtb-weight-price/index.html`. There is no build step, and the file also runs when opened from disk.

It makes two network requests, both optional: the exchange rate (`api.frankfurter.dev`, then `api.frankfurter.app`) and a background texture from postmillenniumrenaissance.com.

## What this tool does not do

- Look up current prices or stock.
- Compare the same model in carbon and alloy.
- Adjust for frame size, wheel size, build level or inflation.
- Tell you which bike to buy. Weight is one trait among many.

## Roadmap

Priorities are in [REVIEW.md](REVIEW.md). Longer-term ideas:

- Same-model carbon/alloy pairs (Ripmo vs. Ripmo AF) and a `platform` field, so the material figure compares like with like.
- A build-level toggle (top, mid, entry). The set skews to top spec.
- Test whether slopes differ between categories, not only whether each differs from zero.
- Keep a rider's added bikes and tweaks between visits.

## Files

| File | Contents |
|---|---|
| `index.html` | The tool: markup, styles, script and data |
| `README.md` | This file |
| `REVIEW.md` | Dated review: open bugs, data errors, suggestions |
| `CLAUDE.md` | Instructions for Claude sessions working on this repo |
| `LICENSE` | PolyForm Noncommercial 1.0.0, with the copyright notice |

## Working with Claude on this file

Ask in plain words, for example "Add these five XC bikes and verify each against a source" or "Fix items 1 and 2 from the review". `CLAUDE.md` carries the rules: one file, no invented data, and a check to run after data changes.

## License

Copyright (c) 2026 Post Millennium Renaissance (https://www.postmillenniumrenaissance.com).

Released under the [PolyForm Noncommercial License 1.0.0](LICENSE). In short: free to use, copy, modify and share for any noncommercial purpose, including personal use, research, education, and use by charities, environmental-protection organizations and government institutions. Commercial use needs a separate license; ask through postmillenniumrenaissance.com. Copies must keep the `Required Notice:` line in `LICENSE`. The license text controls over this summary.

Facts, figures and quotations taken from third-party studies and sources remain the property of their authors. This license covers only this project's own code, selection and arrangement of material, and original text. Third-party components keep their own licenses.
