# Weight vs. Price — MTB Scatterplot

A single-file HTML widget for [Post Millennium Renaissance](https://www.postmillenniumrenaissance.com/). It plots 168 mountain bikes by price and weight in six categories and fits a line to each, to show what a lighter bike costs.

- On the site: <https://www.postmillenniumrenaissance.com/mtb-weight-price/>
- Direct: <https://postmillennium-mtb.github.io/mtb-weight-price/>

> **Check before citing.** 14 of 168 records have no source. XC links a source for every figure, Enduro for every figure but three, Trail for all but three bikes, Full Power for all but two and Lite eMTB for every figure; DH has had a partial pass. The XC trend comes from bikes under about $8,000 and is flat above that. See [Known issues](#known-issues).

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

- "Not significant" means this sample can't tell, not that there is no relationship. With 17–31 bikes per category the test has little power.
- These are observational, cross-brand bikes. A significant slope shows that price and weight move together, not that spending more causes lightness.
- Fit lines span only the prices of the bikes plotted, on category tabs and on All six.
- R² and p don't change with units or currency. Cost figures do.
- The material filter and checkboxes apply to All six too.

## Data

Researched by web search in July 2026 across manufacturer sites, Pinkbike, Vital MTB and magazine reviews (MBR, BikeRadar and others), then assembled by hand. Three DH bikes were added in November 2026. In December 2026 several records were corrected, the XC set was rebuilt, DH was partly sourced and Enduro, Trail, Full Power and Lite eMTB were rebuilt. There is no live feed.

- **Price:** launch or list price in US dollars, mostly for the top build of each model; XC, Trail, Enduro and both eMTB categories also include some cheaper builds, and some Enduro prices are a review's price as tested. Not street price. Whether a figure is launch or current list isn't recorded.
- **Weight:** manufacturer-claimed or magazine-tested, usually a middle size without pedals.
- **Year:** approximate. Brands don't use model years consistently.
- **Frame material:** main frame only. Some "carbon" bikes have alloy rear triangles.
- **Sources:** `priceSrc` and `lbsSrc` link the page that shows a figure. The bike table and the CSV include them; a figure without one is unverified. [SOURCES.md](SOURCES.md) lists them with the judgement calls behind each.

| Category | Bikes | Carbon | Alloy |
|---|---|---|---|
| XC | 23 | 22 | 1 |
| Trail | 31 | 21 | 10 |
| Enduro | 31 | 23 | 8 |
| DH | 25 | 15 | 10 |
| Full Power | 29 | 21 | 8 |
| Lite eMTB | 29 | 18 | 11 |

The carbon-vs-alloy readout needs at least two of each, so it shows everywhere except XC. It compares averages across different models and price levels. It is not a like-for-like frame swap.

CHF is a conversion of US prices, not Swiss retail. The rate is the ECB reference rate from Frankfurter, cached for 5 days. If the fetch fails, the tool uses an older cached rate, then a built-in 0.866 (the published rate on 21 December 2026). The footer says which is in use.

## Known issues

Open as of 2026-12-24. Evidence and method are in [REVIEW.md](REVIEW.md).

### What not to claim

- **XC is not a straight line.** Below $8,000, $1,000 buys 1.10 lb (10 bikes). At $8,000 and up it buys 0.12 lb (13 bikes). The split was chosen after seeing the chart.
- **XC leans on the cheap end.** Without the three cheapest bikes the figure drops from 0.49 to 0.34 lb (p = 0.007). Among 2026 and 2027 bikes alone it is 0.25 lb, p = 0.15 (11 bikes).
- **XC has pairs from one model family,** which are not independent. With one build per family the trend holds: 0.30 to 0.76 lb (14 bikes). DH has three builds of one bike (Pivot Phoenix), one of which (29 Team) may not exist.
- **DH is not significant.** $1,000 buys 0.22 lb, p = 0.33. One bike decides it: without the Specialized S-Works Demo 11 ($11,000, 42.1 lb) it reads 0.50 lb, p = 0.023. With frame material held fixed it is flat (-0.02 lb, p = 0.95), and 11 of its 25 bikes have no source.
- **Enduro says "significant", and part of that is material mix.** It holds without any one bike, with fully linked records only (28 bikes, p = 0.001) and without the 2022 shootout bikes (p < 0.001). Among carbon bikes alone it does not (23 bikes, p = 0.13), nor with frame material held fixed (p = 0.095): all eight alloy bikes cost $6,200 or less and tend to be heavier.
- **Trail holds, but not within one material.** With frame material held fixed $1,000 buys 0.35 lb (p = 0.032); among carbon bikes alone p = 0.062. Alloy prices run $1,799 to $6,200 and carbon $5,499 to $11,300, so they barely overlap.
- **Full Power is not significant, narrowly.** $1,000 buys 0.48 lb, p = 0.077. Leaving out the Cannondale Moterra or the Propain Ekano (weight unsourced) would flip it, and on the 27 fully linked records alone it reads significant (0.57 lb, p = 0.042). With frame material held fixed the price effect vanishes (0.04 lb, p = 0.89): pricier bikes are carbon, and carbon bikes are lighter.
- **Lite eMTB holds, but the size of the figure is soft.** $1,000 buys 0.90 lb on all 29 bikes and 0.52 lb on the 13 with a weighed or tested weight.
- **Uncertainty is not shown.** The page gives "$1,000 buys X lb" with no range around X.
- **Carbon vs. alloy compares price tiers,** not frames. At equal price, Trail alloy bikes are about 1.3 lb heavier than carbon, on too few bikes to establish.
- **Prices are not comparable across years:** 2020 to 2026, unadjusted for inflation or tariffs.

### Data

| Category | Bikes with no source link |
|---|---|
| XC | 0 of 23 |
| Trail | 3 of 31 |
| Enduro | 0 of 31 (three have one link) |
| DH | 11 of 25 |
| Full Power | 0 of 29 (one lacks a weight link, one a price link) |
| Lite eMTB | 0 of 29 |

- **Prices not confirmed:** Santa Cruz Blur XX AXS RSV ($11,000), Scott Gambler 900 Tuned ($9,599, set by the owner), Devinci Troy launch price (search results only), Whyte E-180 RSX (no US price found), Canyon Strive CFR LTD ($8,000), Sunn Radical Finest ($6,800; no US price found).
- **Weights not confirmed:** Intense M1 Pro (41.2 lb reported, chart has 38.5), Giant Reign Advanced Pro 0 (34.8 lb).
- **DH records in doubt:** Nukeproof Dissent 297 (marked alloy; the 2023 RS tested by BikeRadar is carbon), Norco Aurum 2023 and Mondraker Summum RR MX 2024 (year or build may be wrong), Pivot Phoenix 29 Team.
- **Whole record or frame material not confirmed:** Nukeproof Megawatt and Dissent.
- **Weights are not on one basis.** Frame size, pedals and inner tubes differ or are not stated. The Trek Session 8 and many Enduro and Trail figures are magazine weigh-ins, not makers' claims.
- **Weaker XC sources:** the Scalpel 4 weight is from a euro-price table; the Epic World Cup Pro weight is from a database that copied Specialized; Mondraker states no model year, so 2026 is inferred from a file name.
- **Weaker Enduro sources:** the Yeti figures come from a marketplace listing that prints no weight unit; the Megatower shop page states no model year; the Tyee and Nomad years are review dates; the Sunn weight is from a test of the Australian version.
- **Weaker Full Power sources:** the Yeti weight may include a shootout's control tires; the Pivot review that gives the price calls it a 55 lb bike, not 52; the Orbea and Ibis pair two pages each. Propain's weight and Whyte's US price have no source, and Rocky Mountain's figures come from its international store.
- **Tires in the 2022 Enduro shootout:** seven Enduro weights come from it, and no page says whether stock tires were fitted. The Enduro result holds without them.
- **Weaker Lite sources:** several bikes pair two pages each; Commencal's claims are for size S without pedals; the Mondraker and Relay pages state no model year and the Levo SL Comp Alloy year is its review's date.
- **Weaker Trail sources:** the Ripmo price adds a wheel upgrade to the list price; the Evil review gives two weights; the Genius ST article names no build level; several model years are inferred from review dates.
- **Current XC prices:** the Canyon CF 9 is listed at $5,499 but on sale at $5,099; the CFR X0 AXS says "Coming soon".
- **Age:** 95 of 168 bikes are 2022 to 2024 models.
- **Not added for lack of a usable figure:** Norco, Antidote, Hope and Ancillotti (reasons in [REVIEW.md](REVIEW.md)).

### Layout, video and ease of use

- On a 1280 x 720 laptop the fit-line answer is below the bottom of the screen.
- Video and image captions do not say that many figures are unverified.
- On a phone the chart starts about 410 px down an 844 px screen.
- No vertical (9:16) export for Shorts.
- Large price what-ifs are slow: $50 per click.
- In the Val di Sole color scheme the Enduro and DH lines look similar.

### Sharing and embedding

- "Copy link" points at github.io, so followers skip the PMR site.
- The page is long inside an article embed (about 1,380 px on desktop, 1,890 px on a phone). There is no compact view.
- No description, social preview image or tab icon.
- The site wrapper has a leftover TODO comment and flashes a dark background first (separate repository, not rechecked).

### Accessibility

- Chart dots cannot be reached by keyboard, and screen readers cannot read them. The bike table is the fallback.
- Category tabs ignore the arrow keys.
- Some buttons are as small as 22 px, under the 40 px standard.

### Code and housekeeping

- No marker where the data ends, and some text and layout numbers sit inside the drawing code.
- "Six" is typed into sentences, so adding a seventh category would read wrong.
- No file map at the top of `index.html`, one comment is out of date, and desktop styles are the base rather than phone styles.
- Old branches remain on GitHub. No pull requests are open.

### Not yet checked

About half of DH; Safari, Firefox and physical phones; a real screen reader; a live Pinkbike embed. Pinkbike and several other sites refuse automated reading, so those figures need a check by hand.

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
