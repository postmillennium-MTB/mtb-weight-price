# Review: Weight vs. Price MTB Scatterplot

Reviewed 2026-12-22 at commit `627507b`, then the live file. Five records and the home link were fixed the same day. Figures below use the data as corrected on 2026-12-23. Delete items here as they are fixed. Items fixed by PR #6 (headline figure, phone layout, theme buttons and others) have been removed.

## Bottom line

The code is well built and the statistics functions are correct. The risk is in the data: the XC headline depends on one bike and most records are unchecked. Deal with both before citing the tool in an article.

## Fix first

| # | Problem | Why it matters | Size of fix | Section |
|---|---|---|---|---|
| 1 | XC verdict depends on one bike | The tool now says so, but the headline claim still doesn't hold | Small (find bikes) | 1.1 |
| 2 | Most records unchecked | The DH verdict rests on an unconfirmed Gambler price | Owner's call, then medium | 2 |

## 1. Statistics and conclusions

What's right:

- The p-value code matches independent numerical integration to within 2 × 10⁻¹⁴ for 1–40 degrees of freedom.
- The comparison tab corrects for multiple tests, brackets weak slopes and doesn't extrapolate. Keep those habits.

### 1.1 The XC headline rests on one bike

The page says XC has a reliable slope. Remove the Specialized Chisel FS Comp (the only alloy XC bike, $3,400, 28.4 lb) and it disappears: p goes from 0.015 to 0.619, and $1,000 buys 0.07 lb instead of 0.37. Its Cook's distance is 3.1 against a usual flag of 4/n = 0.27. The record matches the pages read for it. The problem is that the other 14 bikes sit between $7,499 and $14,500, so one cheap bike sets the line. Since the 2026-12-23 rebuild XC also no longer clears the six-test correction (p = 0.015 against 0.0083).

Enduro has the mirror problem: p = 0.066, and removing any one of the Trek Slash, Propain Tyee 6.1 AL Enduro or Nukeproof Mega makes it "significant".

| Category | Page says | Carbon bikes only | Verdict survives dropping any one bike | Read |
|---|---|---|---|---|
| XC | significant (p = 0.015) | p = 0.619 | no | not established |
| Trail | significant † | p = 0.003 | yes | holds |
| Enduro | not significant | p = 0.170 | no | borderline |
| DH | significant (p = 0.035) | p = 0.235 | no (four bikes) | fragile, see 2 |
| Full Power | not significant | p = 0.205 | yes | no pattern |
| Lite eMTB | significant † | p = 0.002 | yes | robust |

The tool now warns when one bike decides a verdict. Still to do: add several $3,000–$7,000 bikes to XC.

### 1.2 The uncertainty isn't shown

The tool reports what $1,000 buys, without a range around it. 95% intervals, in lb per extra $1,000:

| XC | Trail | Enduro | DH | Full Power | Lite eMTB |
|---|---|---|---|---|---|
| 0.09 to 0.66 | 0.42 to 0.86 | −0.02 to 0.44 | 0.04 to 0.86 | −0.50 to 0.36 | 0.75 to 1.44 |

An interval that crosses zero is the "not significant" verdict in a form a reader can picture.

### 1.4 The carbon-vs-alloy line compares price tiers

"Carbon adds $4,476 and sheds 3.4 lbs" (Trail) is a difference of averages between expensive and cheap bikes. At the same price, Trail alloy bikes are 1.5 lb heavier than carbon (p = 0.13, five alloy bikes, so not established), and the price effect shrinks from 0.64 to 0.44 lb per $1,000.

### 1.5 Smaller caveats

- Repeat platforms (three Pivot Phoenix builds in DH) aren't independent observations.
- Prices are nominal launch or list prices across 2022–2026, not adjusted for inflation or tariffs.

## 2. Data accuracy

Records can carry `priceSrc` and `lbsSrc` links (added 2026-12-23); the bike table shows "unverified" where there is none. Only the records checked because they influenced results or looked wrong have been looked at, so don't read an error rate into it. Each correction has a source comment beside it in `index.html`.

Corrected 2026-12-22: Trek Session 9 X01, Intense M1 Pro (frame), Norco Sight VLT CX C2, Whyte E-180 RSX, Trek Slash.
Corrected 2026-12-23: YT Jeffsy Core 4 (weight), Devinci Troy (weight), Marin Alpine Trail XR (price), Intense M1 Pro (price), Devinci Chainsaw DH (price, year), Scott Lumen (price), Devinci E-Troy Lite GX (price).
Removed 2026-12-23: Transition Relay PNW XT (owner's call; no such build found).
Set on the owner's instruction 2026-12-23: Scott Gambler 900 Tuned, $9,599 and 33.5 lb (US price not confirmed on a readable page). This record decides the DH verdict.

### XC rebuild, 2026-12-23

Rule: the maker's US price and claimed weight at launch, linked in `priceSrc` and `lbsSrc` where a page that was read shows the figure. The Santa Cruz and BMC weights come from the maker's current product page, because no launch figure was read. Eleven records changed. Result: $1,000 buys 0.37 lb (was 0.59), p = 0.015, and it still depends on the Chisel.

| Bike | Was | Now | Still unverified |
|---|---|---|---|
| Specialized S-Works Epic 8 | $12,500, 22.7 | $14,500, 22.6 | |
| Trek Supercaliber SLR 9.9 XX AXS | $11,750, 21.8 | $11,700, 20.8 | |
| Orbea Oiz M-LTD (now 2023) | $10,000, 22.1 | $10,499, 22.0 | (weight includes pedals) |
| Santa Cruz Blur XX AXS RSV | 22.4 | 23.0 | price |
| Pivot Mach 4 SL World Cup (now 2023) | $11,900, 21.9 | $10,999, 23.0 | (XX SL build; weight is "as little as", size S) |
| BMC Fourstroke 01 LTD | $11,500, 21.5 | $13,499, 23.6 | (maker's page lists $12,999 for model year 2024) |
| Mondraker F-Podium RR SL | $10,500 | $13,999 | weight 22.0 |
| Cervelo ZFS-5 XX AXS | $10,500 | $10,700 | weight 22.5 |
| Specialized Epic World Cup Pro | $9,000 | $8,900 | weight 22.0 |
| YT Izzo Uncaged 7 (now 2022) | $6,500, 24.3 | $7,499, 25.1 | |
| Cannondale Scalpel LAB71 (was Hi-Mod Ultimate) | $11,000, 22.3 | $14,000, 22.9 | (10.4 kg is not labelled claimed or weighed) |
| Specialized Chisel FS Comp | | unchanged | |
| Scott Spark RC World Cup AXS | | unchanged | price and weight |
| Canyon Lux World Cup CFR | | unchanged | price and weight |
| Giant Anthem Advanced Pro 29 0 | | unchanged | price and weight |

Open, for the owner:

- **Cannondale:** swapped on the owner's instruction 2026-12-23. No Hi-Mod Ultimate appears in the 2024 launch lineup, so the record is now the LAB71 ([Gear Patrol](https://www.gearpatrol.com/outdoors/2024-cannondale-scalpel-mountain-bike/) for price, [Brujula](https://en.brujulabike.com/cannondale-scalpel-2024-en/) for weight).
- **Mondraker weight looks too light.** Mondraker's current page showed 24.7 lb for a later model year. At 24.7 the XC slope is no longer significant (p = 0.070).
- **Epic World Cup Pro weight may be light:** 22.8 lb appeared in search results.
- **Check by hand in a browser:** Spark, Lux, Anthem, and the four unverified weights and prices above.

The other five categories have not had this pass.

### Still unconfirmed

- Price: Scott Gambler US$9,599; Devinci Troy launch US$5,549 (seen in search results only); Whyte E-180 RSX (no US price found).
- Weight: Devinci Chainsaw DH (39.5 lb; devinci.com gives 38.47 lb for the later GX 7s Air); Devinci E-Troy Lite GX (46.5 lb; devinci.com lists only the GX AXS weight).
- Whole record or frame material: Canyon Lux, Propain Tyee AL, Nukeproof Megawatt and Dissent.
- Matched in search results or on a read page: Specialized Chisel, Marin Alpine Trail weight (17.3 kg, size L, flowmountainbike.com); frame material of Devinci Spartan HP, E-Troy and Chainsaw, YT Tues, Jeffsy, Decoy and Capra Core 5, GT Fury (carbon front, alloy rear), Scott Gambler, Sunn Radical.

Sites that refused automated reading on 2026-12-23: Pinkbike, Vital MTB, 99spokes, Bikerumor, Marin, MTB Database, Orbea, Specialized, Gear Junkie, Singletracks, BikeMag, MB Action. Check those by hand in a browser.

### Related

- The footer says points are good to "±0.5 lb / ±a few hundred dollars". Corrected records have been off by up to 6.5 lb and $2,000. Soften that until records are sourced.
- The data stamp mentions the November DH additions but not the December corrections. Move it after a full recheck.
- The video and image captions say "US MSRP, claimed weights", which is not confirmed for unverified records.
- 88 of 103 records are 2022–2024 models. A refresh is due.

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

- PR #1 and `claude/pmr-homepage-link-targets-2a8s33` hold an older copy of the home-link fix, now applied. Close PR #1.
- `claude/practical-shannon-cwpnro` adds a PolyForm Noncommercial license that never reached `main`, so the repo has none. Merge it or delete it; merging now means resolving one README conflict.

## 9. Not checked

The other 78 or so records; Safari, Firefox and physical phones; a real screen reader; a live Pinkbike embed.

## 10. Engagement, ease of use and video (added 2026-12-22)

Checked in headless Chromium at 390, 760, 1280 and 1920 px. No console errors.

### New problems

| Problem | Evidence | Fix |
|---|---|---|
| No vertical export | Video mode saves 16:9 frames; Shorts need 9:16 | Add a 9:16 layout |
| The answer is off screen on a laptop | At 1280 x 720 the price axis and readout are below the fold | Put a plain-language answer above the chart |
| Chart starts low on phones | 414 px down an 844 px screen | Move units, currency and theme into a settings menu |
| Stale header copy | Title says "what a pound costs" but the readout is what $1,000 buys; subtitle says to toggle on a fit line that is already on | Reword |
| Large what-ifs are tedious | $50 per click: Chisel from $3,400 to $6,000 is 52 clicks | Typed values or draggable dots |
| Val di Sole line colors are close | Enduro and DH differ by Delta E 13.3 (floor 15); end labels mitigate | Re-pick those hues |

### Ideas, in suggested order

Video mode, the step reveal and "break the verdict" (click a dot twice) are built. Still open:

1. **"Where is my bike?"** card, shareable by link.
2. **Guess first:** the viewer guesses the figure before the line appears.
3. **Relatable units:** Trail's 0.58 lb is about 9 oz, under half a full large water bottle.
4. **Search box** to highlight a bike or brand.
5. **Lightest-for-the-money ranking.** Wait for section 2: it names brands on unverified data.
