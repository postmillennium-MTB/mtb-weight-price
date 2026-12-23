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

The page says XC has a reliable slope that "survives correcting for six tests at once". Remove the Specialized Chisel FS Comp (the only alloy XC bike, $3,400, 28.4 lb) and p goes from 0.0002 to 0.079, and the figure from $1,690 to $4,472 per lb. Its Cook's distance is 5.5 against a usual flag of 4/n = 0.27. The record itself matches search results. The problem is that the other 14 bikes sit between $6,500 and $12,500, so one cheap bike sets the line.

Enduro has the mirror problem: p = 0.066, and removing any one of the Trek Slash, Propain Tyee 6.1 AL Enduro or Nukeproof Mega makes it "significant".

| Category | Page says | Carbon bikes only | Verdict survives dropping any one bike | Read |
|---|---|---|---|---|
| XC | significant † | p = 0.079 | no | not established |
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
| 0.34 to 0.85 | 0.42 to 0.86 | −0.02 to 0.44 | 0.04 to 0.86 | −0.50 to 0.36 | 0.75 to 1.44 |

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

### XC source check, 2026-12-23

Pages were read for all 15 XC bikes where the site allowed it. Only the Chisel matches on both price and weight. Sale and present-day prices are not launch prices, so treat differences as leads, not corrections.

| Bike | Tool says | On the page |
|---|---|---|
| Specialized S-Works Epic 8 | $12,500, 22.7 lb | No US price read. 22.6 lb claimed, 22.8 weighed ([Flow](https://flowmountainbike.com/tests/2024-specialized-epic-8-review-s-works/)) |
| Trek Supercaliber SLR 9.9 XX AXS | $11,750, 21.8 lb | $11,700, 21.2 lb size M ([BikeRadar](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/trek-supercaliber-slr-9-9-xx-axs-gen-2-review)) |
| Scott Spark RC World Cup AXS | $10,000, 22.3 lb | $9,999.99, 24.0 lb, but an X0 "EVO" build with no year ([Contender](https://contenderbicycles.com/products/scott-spark-rc-world-cup)) |
| Cannondale Scalpel Hi-Mod Ultimate | $11,000, 22.3 lb | $11,000 only as a crossed-out price; no bike weight ([Opticycles](https://opticycles.com/en-us/bike/mtb/Cannondale/2024/scalpel-hi-mod-ultimate)) |
| Canyon Lux World Cup CFR | $8,000, 21.4 lb | No US price. Stock CFR Team 22.5 lb ([Flow](https://flowmountainbike.com/tests/canyon-lux-review-2024-rockshox-sid-sram-xx-sl/)) |
| Orbea Oiz M-LTD | $10,000, 22.1 lb | Nothing for 2024; search results showed $10,999 |
| Santa Cruz Blur XX AXS RSV | $11,000, 22.4 lb | 23.02 lb; sale page price $9,049 ([Santa Cruz](https://www.santacruzbicycles.com/products/blur-xx-axs-rsv-2024)) |
| Pivot Mach 4 SL World Cup | $11,900, 21.9 lb | Pages refused or empty |
| BMC Fourstroke 01 LTD | $11,500, 21.5 lb | $13,000 before discount, no weight ([All Day Bike](https://alldaybike.com/2024-bmc-fourstroke-01-ltd-mountain-bike)) |
| Giant Anthem Advanced Pro 29 0 | $9,000, 23.4 lb | $11,500, no year or weight ([Montgomery Cyclery](https://www.montgomerycyclery.com/product/giant-anthem-advanced-pro-29-0-343014-1.htm)) |
| Mondraker F-Podium RR SL | $10,500, 22.0 lb | $12,999, 24.7 lb, apparently a later season ([Mondraker](https://mondraker.com/us/en/f-podium-rr-sl1755174301)) |
| Cervelo ZFS-5 XX AXS | $10,500, 22.5 lb | $10,700, 22.4 lb size M ([Escape Collective](https://escapecollective.com/cervelo-zfs-5-review/)) |
| Specialized Epic World Cup Pro | $9,000, 22.0 lb | No US price read. 22.8 lb ([Flow](https://flowmountainbike.com/tests/specialized-epic-world-cup-review-2023/)) |
| YT Izzo Uncaged 7 | $6,500, 24.3 lb | $7,499 for the range, 26.7 lb size L with bottle ([BikeRadar](https://www.bikeradar.com/features/bike-of-the-week/yt-izzo-uncaged-7)) |

Swapping in the figures above where a page gave them: XC stays significant, $1,000 buys 0.54 lb instead of 0.59 (p = 0.006), and it still depends on the Chisel.

The other five categories have not had this pass.

### Still unconfirmed

- Price: Scott Gambler US$9,599; Devinci Troy launch US$5,549 (seen in search results only); Whyte E-180 RSX (no US price found).
- Weight: Devinci Chainsaw DH (39.5 lb; devinci.com gives 38.47 lb for the later GX 7s Air); Devinci E-Troy Lite GX (46.5 lb; devinci.com lists only the GX AXS weight).
- Whole record or frame material: Canyon Lux, Propain Tyee AL, Nukeproof Megawatt and Dissent.
- Matched in search results or on a read page: Specialized Chisel, Marin Alpine Trail weight (17.3 kg, size L, flowmountainbike.com); frame material of Devinci Spartan HP, E-Troy and Chainsaw, YT Tues, Jeffsy, Decoy and Capra Core 5, GT Fury (carbon front, alloy rear), Scott Gambler, Sunn Radical.

Sites that refused automated reading on 2026-12-23: Pinkbike, Vital MTB, 99spokes, Bikerumor, Marin, MTB Database. Check those by hand in a browser.

### Related

- The footer says points are good to "±0.5 lb / ±a few hundred dollars". Corrected records have been off by up to 6.5 lb and $2,000. Soften that until records are sourced.
- The data stamp mentions the November DH additions but not the December corrections. Move it after a full recheck.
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
