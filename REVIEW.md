# Review: Weight vs. Price MTB Scatterplot

Reviewed 2026-12-22 at commit `627507b`, then the live file. Five records and the home link were fixed the same day. Figures below use the data as corrected on 2026-12-23. Delete items here as they are fixed. Items fixed by PR #6 (headline figure, phone layout, theme buttons and others) have been removed.

## Bottom line

The code is well built and the statistics functions are correct. The risk is in the data and in the straight line: XC's trend is flat above $8,000, and 8 of DH's 24 bikes are unverified. Deal with both before citing the tool in an article.

## Fix first

| # | Problem | Why it matters | Size of fix | Section |
|---|---|---|---|---|
| 1 | XC trend is not a straight line | One "$1,000 buys" figure overstates what money does above $8,000 | Owner's call | 1.1 |
| 2 | A third of DH records unverified | 8 of 24 are hollow and not counted, so DH rests on 16 bikes | Medium | 2 |
| 3 | Full Power's price trend is a frame-material effect | It reads "significant" only barely (p = 0.042), any one of 9 bikes can flip it, and it is near flat within a material | Owner's call | 2 |

## 1. Statistics and conclusions

What's right:

- The p-value code matches independent numerical integration to within 2 × 10⁻¹⁴ for 1–40 degrees of freedom.
- The comparison tab corrects for multiple tests, brackets weak slopes and doesn't extrapolate. Keep those habits.

### 1.1 The XC trend lives below $8,000

The page fits one straight line: $1,000 buys 0.49 lb. Split the 23 XC bikes by price and there are two different pictures:

| Split at | Below: lb per $1,000 (p) | At or above: lb per $1,000 (p) |
|---|---|---|
| $8,000 (10 / 13 bikes) | 1.10 (0.002) | 0.12 (0.58) |
| $9,000 (12 / 11) | 0.90 (0.002) | −0.04 (0.88) |
| $10,000 (14 / 9) | 0.85 (<0.001) | −0.41 (0.26) |
| $11,000 (16 / 7) | 0.84 (<0.001) | −0.58 (0.43) |

Average weight by price: under $5,000, 28.8 lb; $5,000–8,000, 25.0; $8,000–11,000, 23.7; above that, 23.3. The split was chosen after seeing the chart and the groups are small, so treat it as a pattern to test, not a proven threshold. A curved fit, or a sentence on the XC tab, would show it.

Enduro was rebuilt on 2026-12-23 and now reads "significant". It survives the source tests but leans on frame-material mix: see the Enduro pass in section 2.

| Category | Page says | Carbon bikes only | Verdict survives dropping any one bike | Read |
|---|---|---|---|---|
| XC | significant † | p < 0.001 | yes | holds; flat above $8,000, see 1.1 |
| Trail | significant † | p = 0.16 | yes | holds overall, not with material fixed (p = 0.083) |
| Enduro | significant † | p = 0.13 | yes | holds overall, not within carbon |
| DH | not significant (p = 0.75) | p = 0.49 | yes | no detectable relationship, see DH update in 2 |
| Full Power | significant (p = 0.042) | p = 0.79 | no: any one of 9 bikes flips it | not proven, see 2 |
| Lite eMTB | significant † | p = 0.007 | yes | holds; size of the figure is soft |

The tool warns when one bike decides a verdict. XC no longer triggers it.

### 1.2 The uncertainty isn't shown

The tool reports what $1,000 buys, without a range around it. 95% intervals, in lb per extra $1,000:

| XC | Trail | Enduro | DH | Full Power | Lite eMTB |
|---|---|---|---|---|---|
| 0.29 to 0.69 | 0.26 to 0.67 | 0.20 to 0.71 | -0.68 to 0.92 | 0.02 to 1.11 | 0.54 to 1.26 |

An interval that crosses zero is the "not significant" verdict in a form a reader can picture.

### 1.4 The carbon-vs-alloy line compares price tiers

"Carbon adds $4,325 and sheds 2.8 lbs" (Trail) is a difference of averages between expensive and cheap bikes. At the same price, Trail alloy bikes are 1.3 lb heavier than carbon (p = 0.15, ten alloy bikes, so not established), and the price effect shrinks from 0.52 to 0.35 lb per $1,000.

### 1.5 Smaller caveats

- Repeat platforms aren't independent observations: several model families have two builds each (nine of them in XC). With one build per family XC still holds (14 bikes, 0.30 to 0.76 lb, p under 0.05).
- Prices are nominal launch or list prices across 2020–2026, not adjusted for inflation or tariffs.

## 2. Data accuracy

Records can carry `priceSrc` and `lbsSrc` links (added 2026-12-23); the bike table shows "unverified" where there is none. Only the records checked because they influenced results or looked wrong have been looked at, so don't read an error rate into it. Each correction has a source comment beside it in `index.html`.

Corrected 2026-12-22: Trek Session 9 X01, Intense M1 Pro (frame), Norco Sight VLT CX C2, Whyte E-180 RSX, Trek Slash.
Corrected 2026-12-23: YT Jeffsy Core 4 (weight), Devinci Troy (weight), Marin Alpine Trail XR (price), Intense M1 Pro (price), Devinci Chainsaw DH (price, year), Scott Lumen (price), Devinci E-Troy Lite GX (price).
Removed 2026-12-23: Transition Relay PNW XT (owner's call; no such build found).
Removed 2026-12-25: Pivot Phoenix 29 Team (owner's call; no source and no such build found).
Set on the owner's instruction 2026-12-23: Scott Gambler 900 Tuned, $9,599 and 33.5 lb (Incycle's page, read 2026-12-25, shows $9,599.99 with no model year). This record decided the DH verdict until the S-Works Demo 11 was added on 2026-12-25. Drawn hollow and not counted since 2026-12-24 (`unverified: true`), because the weight link is a database listing.

### Lite eMTB rebuild, 2026-12-24

Sources, judgement calls and stress tests are in [SOURCES.md](SOURCES.md). Open:
- $1,000 buys 0.90 lb, but 0.52 on the 13 bikes with a weighed or tested weight, and 0.53 with frame material and battery size held fixed.
- Eleven alloy bikes, none above $8,500.
- The Mondraker and Relay pages state no model year; the Levo SL Comp Alloy year is its review's date.
- Commencal's claimed weights are for size S without pedals.

### Full Power rebuild, 2026-12-24

Sources, judgement calls and stress tests are in [SOURCES.md](SOURCES.md). Open:
- Significant only barely (p = 0.042) since the two half-sourced bikes went hollow; dropping any one of 9 bikes undoes it. With frame material held fixed it is near flat (0.13 lb per $1,000, p = 0.64).
- Propain Ekano's weight and Whyte's US price have no source.
- Yeti weight may include control tires; the Pivot review gives two weights.
- Battery size is not on the chart. With it and frame material held fixed, price adds almost nothing (0.03 lb, p = 0.89).

### Trail rebuild, 2026-12-24

Sources, judgement calls and sensitivity are in [SOURCES.md](SOURCES.md). Open: Pivot Trail 429, Orbea Occam and Propain Tyee have no source and are hollow; the set lacks cheap carbon and dear alloy bikes.

### XC rebuild, 2026-12-23

Rule: a US price and the maker's stated weight for the complete bike, linked in `priceSrc` and `lbsSrc` where a page that was read shows the figure. At most two builds per model family. The cheapest build that met the test was added first, because XC had nothing between $3,400 and $7,499.

Result: 17 bikes, $1,000 buys 0.56 lb, p < 0.001, R² 0.66, and no single bike decides it. 33 of 34 figures are linked. The exception is the price of the Santa Cruz Blur XX AXS RSV ($11,000).

- **Removed** (owner's instruction, figures not confirmed): Scott Spark RC World Cup AXS, Canyon Lux World Cup CFR 2024, Giant Anthem Advanced Pro 29 0, Cervelo ZFS-5 XX AXS.
- **Updated:** Mondraker F-Podium RR SL to the current bike ($12,999, 24.7 lb; the page states no model year, so 2026 comes from its size-guide file name). Epic World Cup Pro weight 22.0 to 22.8 (a spec database copying Specialized's page). LAB71 links moved to BikeRadar's launch article.

| Added | Price, weight | Note |
|---|---|---|
| Trek Supercaliber SL 9.6 (2024) | $4,200, 28.9 | launch article |
| Cannondale Scalpel 4 (2024) | $4,000, 29.3 | weight from a euro-price table, size M with inner tube |
| Canyon Lux World Cup CF 9 (2026) | $5,499, 25.4 | list price; on sale at $5,099 |
| Canyon Lux World Cup CFR X0 AXS (2026) | $7,499, 24.2 | page says "Coming soon" |
| Santa Cruz Blur X0 AXS RSV (2025) | $9,349, 25.3 | current list price |
| Mondraker F-Podium R (2026) | $6,999, 26.9 | current list price |

Weights are not on one basis. Canyon is size M without pedals, Scalpel 4 includes an inner tube, Orbea includes pedals, bottle and mount, and Mondraker states neither size nor pedals.

Candidates checked on 2026-12-23 and not added:

- **Norco:** norco.com put up a CAPTCHA; other sources showed only 2020–2021 Revolver figures.
- **Antidote and Hope HB:** no US price found. Makers show euros and pounds, and the dollar prices at 20Twenty (a Scottish shop) are conversions. Reviews give weights: Hope HB916 33.8 to 34.6 lb (V2: Loam Wolf 34.2 on an H3, MBR 34.4 on an H2); Antidote Woodsprite 31.3 lb (two identical figures, independence unclear); one Carbonjack build 32.3 lb. A search result puts Mountain Bike Action's Carbonjack test at $10,885 and 33.05 lb; that site refuses the reader, so check by hand.
- **Ancillotti:** frame kit only, €3,600, no weight.
- **NSMB:** readable, but its weights are as tested, not maker figures, and recent pieces are mostly trail.
- **Yeti ASR** (weights only from a retailer), **Rocky Mountain Element** (no maker weight), **Revel Ranger** (reviewer weight), **Chisel base** (no weight).

### XC update, 2026-12-25

Six 2026 and 2027 builds added, and the Blur with the unsourced price replaced by its 2027 successor. XC now reads 0.49 lb, p < 0.001, 23 bikes. The calls are in [SOURCES.md](SOURCES.md). Open: the trend is weaker among 2026 and 2027 bikes alone (0.25 lb, p = 0.15, 11 bikes).

### DH pass, 2026-12-23

Source: a Gemini research report, treated as leads. A figure counted only from a maker's page, a launch article or magazine that could be opened, or a shop page naming the build and year. Database sites did not count. Records were changed only where the source named the same build.

Result: 23 bikes, $1,000 buys 0.54 lb (95% interval 0.11 to 0.97), p = 0.015, R² 0.25. No single bike flips it. It is still weak:

| Test | lb per $1,000 | p |
|---|---|---|
| Frame material held fixed | 0.35 | 0.13 |
| Carbon only (13) | 0.37 | 0.20 |
| Alloy only (10) | 0.29 | 0.53 |
| YT Tues at 35.4 lb (maker's lower figure) | 0.46 | 0.054 |
| Gambler at $7,999 and 34.5 lb (Pinkbike, as reported) | 0.43 | 0.050 |
| Only bikes with price and weight linked (8) | 0.78 | 0.17 |

- **Changed:** Commencal Supreme DH V5 Signature to the 2025 maker page ($7,400, 39.9 lb). Devinci Chainsaw weight 39.5 to 38.3. Specialized Demo Race price $7,500 to $7,100 (shop page). YT Tues price $6,500 to $5,999 (Loam Wolf). Pivot's two 2026 builds linked.
- **Added:** Transition TR11 (2026), Canyon Sender CFR Team (2025), Mondraker Summum R (2026), Trek Session 8 (2022, weight as tested by a magazine).
- **Not added:** Commencal Öhlins (model year reads as 2023, 2024 or 2025); a second current build of Canyon Sender and Mondraker Summum (two per family); Santa Cruz V10 (site refused); Specialized Demo Expert (no readable weight).
- **Gemini claims not used:** figures from database sites, and from pages that refuse automated reading (Pinkbike, Specialized, Scott and others). Check by hand: Gambler price, Intense M1 weight.

The other four categories have not had a pass.

### DH update, 2026-12-25

The S-Works Demo 11 and Scott Gambler RC were added and the YT Tues Core 4 weight changed to BikeRadar's weigh-in. DH now reads not significant (0.22 lb, p = 0.33, 25 bikes). The tests and calls are in [SOURCES.md](SOURCES.md). The table above this heading is the earlier state.

Later the same day six records were checked against pages (V10, Session 9, Sender CFR, Glory Advanced, Demo Race, Gambler 900 Tuned). DH then read 0.27 lb, p = 0.31. With the Pivot Phoenix 29 Team also removed it is 24 bikes, 0.25 lb, p = 0.39, with 6 records unsourced. See "DH source update" in [SOURCES.md](SOURCES.md).

On 2026-12-24 unverified bikes became hollow dots that are not counted. DH now reads 0.12 lb, p = 0.75, on 16 of 24 bikes. See "Hollow dots" in [SOURCES.md](SOURCES.md).

### Enduro pass, 2026-12-23

What changed, the sources and the judgement calls are in [SOURCES.md](SOURCES.md). Still open: the trend does not hold among carbon bikes alone (23 bikes, p = 0.13) or with frame material held fixed (p = 0.095), and the Canyon Strive price, Sunn Radical Finest price and Giant Reign Pro 0 weight are unconfirmed.

### Still unconfirmed

- Price: Canyon Strive US$8,000; Sunn Radical Finest US$6,800; Devinci Troy launch US$5,549 (seen in search results only); Whyte E-180 RSX (no US price found).
- Weight: Giant Reign Advanced Pro 0 (34.8 lb); Intense M1 Pro (38.5 lb; Pinkbike reportedly measured 41.2).
- Enduro: whether the 2022 Loam Wolf shootout weighed seven bikes on stock tires.
- DH records in doubt: Nukeproof Dissent 297 (alloy or carbon), Norco Aurum HSP C1 (year), Mondraker Summum Carbon RR MX (2024 build may be 29er only), GT Fury Team (price).
- Whole record or frame material: Nukeproof Megawatt and Dissent.
- Matched in search results or on a read page: Specialized Chisel, Marin Alpine Trail weight (17.3 kg, size L, flowmountainbike.com); frame material of Devinci E-Troy and Chainsaw, YT Tues, Jeffsy, Decoy and Capra Core 5, GT Fury (carbon front, alloy rear), Scott Gambler, Sunn Radical.

Sites that refused automated reading on 2026-12-23: Pinkbike, Vital MTB, 99spokes, Bikerumor, Marin, MTB Database, Orbea, Specialized, Gear Junkie, Singletracks, BikeMag, MB Action, and on 2026-12-24 Propain. Check those by hand in a browser.

### Related

- Video and image captions don't say that many records are unverified.
- 92 of 167 records are 2022–2024 models. A refresh is due.

## 3. Embed and sharing

### 3.1 Shared links skip the site

"Copy link" points at github.io, so people who follow it skip the site and get no preview card. Build it from `https://www.postmillenniumrenaissance.com/mtb-weight-price/`; the wrapper already forwards the `#` part.

### 3.2 Article embeds and previews

- With the table closed the page is about 1,270 px tall on desktop and 1,440 px on a phone; All six is far taller. A compact `#embed=1` view (chart and controls) would avoid nested scrolling in Pinkbike articles.
- The tool has no meta description, social preview tags or favicon. The wrapper covers the PMR page, not direct github.io links.
- In `pmr-website`: the wrapper still carries a "TODO: point this at…" comment, and its near-black background shows before this light-themed tool paints.

## 5. Accessibility

- Chart points can't be reached by keyboard, and `role="img"` on the chart hides their descriptions from screen readers. The bike table is the fallback.
- Tabs ignore arrow keys.
- Touch targets are 22–33 px (apart from the tabs) against a 40 px standard.

## 6. Build-standard audit

| Dimension | Result | Notes |
|---|---|---|
| Data separation | Partial | No `END OF DATA` marker; exchange-rate code sits above the data; comparison sentences live inside render functions |
| Repetition | Mostly clean | "Six" is typed into several sentences, so a seventh category would read wrong although the math adjusts |
| Hard-coded values | Partial | Label offsets and axis padding are inline |
| Comments | Strong | The best part of the file. One is stale: `renderMatStats` says a third material is silently ignored, but the code shows a message. No file map; the header sits above `<!DOCTYPE>`, pushing the charset tag past byte 1,024 |
| Naming | Clean | |
| Extensibility | Good | A third frame material disables the carbon/alloy line, as the code documents |

Non-negotiables: one file and no libraries, yes; two network requests (exchange rate and a 166 KB background texture); mobile-first, a phone layout but desktop styles are still the base; iframe-ready, mostly.

## 7. Ideas for readers who aren't statisticians

1. One picture for "which patterns are real": six dots with whiskers (lb saved per $1,000) against a zero line. It replaces R², p, † and parentheses.
2. A shaded uncertainty band behind each fit line.
3. Dots colored and shaped by frame material.
4. "Where does my bike sit?" The reader enters price and weight and gets "1.2 lb heavier than typical for the money". The tooltip already computes this.
5. A source link and confidence tier per record, with unverified bikes as hollow dots.
6. Run the check in `CLAUDE.md` before each publish.

## 8. Repository housekeeping

- Old `claude/*` branches remain on GitHub. No pull requests are open.

## 9. Not checked

14 records with no source link, in Trail (3) and DH; Safari, Firefox and physical phones; a real screen reader; a live Pinkbike embed.

## 10. Engagement, ease of use and video (added 2026-12-22)

Checked in headless Chromium at 390, 760, 1280 and 1920 px. No console errors.

### New problems

| Problem | Evidence | Fix |
|---|---|---|
| No vertical export | Video mode saves 16:9 frames; Shorts need 9:16 | Add a 9:16 layout |
| The answer is off screen on a laptop | At 1280 x 720 the price axis and readout are below the fold | Put a plain-language answer above the chart |
| Chart starts low on phones | 414 px down an 844 px screen | Move units, currency and theme into a settings menu |
| Large what-ifs are tedious | $50 per click: Chisel from $3,400 to $6,000 is 52 clicks | Typed values or draggable dots |
| Val di Sole line colors are close | Enduro and DH differ by Delta E 13.3 (floor 15); end labels mitigate | Re-pick those hues |

### Ideas, in suggested order

Video mode, the step reveal and "break the verdict" (click a dot twice) are built. Still open:

1. **"Where is my bike?"** card, shareable by link.
2. **Guess first:** the viewer guesses the figure before the line appears.
3. **Relatable units:** Trail's 0.46 lb is about 7 oz, under half a full large water bottle.
4. **Search box** to highlight a bike or brand.
5. **Lightest-for-the-money ranking.** Wait for section 2: it names brands on unverified data.
