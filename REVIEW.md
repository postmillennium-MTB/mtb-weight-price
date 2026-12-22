# Review: Weight vs. Price MTB Scatterplot

Reviewed 2026-12-22 at commit `627507b`, then the live file. Five records and the home link were fixed the same day. Figures below use the corrected data. Delete items here as they are fixed. Items fixed by PR #6 (headline figure, phone layout, theme buttons and others) have been removed.

## Bottom line

The code is well built and the statistics functions are correct. The risk is in the data: the XC headline depends on one bike and most records are unchecked. Deal with both before citing the tool in an article.

## Fix first

| # | Problem | Why it matters | Size of fix | Section |
|---|---|---|---|---|
| 1 | XC verdict depends on one bike | The tool now says so, but the headline claim still doesn't hold | Small (find bikes) | 1.1 |
| 2 | Most records unverified, several doubtful | Possible wrong facts under the PMR name | Medium | 2 |

## 1. Statistics and conclusions

What's right:

- The p-value code matches independent numerical integration to within 2 × 10⁻¹⁴ for 1–40 degrees of freedom.
- The comparison tab corrects for multiple tests, brackets weak slopes and doesn't extrapolate. Keep those habits.

### 1.1 The XC headline rests on one bike

The page says XC has a reliable slope that "survives correcting for six tests at once". Remove the Specialized Chisel FS Comp (the only alloy XC bike, $3,400, 28.4 lb) and p goes from 0.0002 to 0.079, and the figure from $1,690 to $4,472 per lb. Its Cook's distance is 5.5 against a usual flag of 4/n = 0.27. The record itself matches search results. The problem is that the other 14 bikes sit between $6,500 and $12,500, so one cheap bike sets the line.

Enduro has the mirror problem: p = 0.091, and removing any one of the Trek Slash, Propain Tyee 6.1 AL Enduro or Nukeproof Mega makes it "significant".

| Category | Page says | Carbon bikes only | Verdict survives dropping any one bike | Read |
|---|---|---|---|---|
| XC | significant † | p = 0.079 | no | not established |
| Trail | significant † | p = 0.011 (loses †) | yes | holds, weaker than shown |
| Enduro | not significant | p = 0.170 | no | borderline |
| DH | not significant | p = 0.401 | yes | no pattern |
| Full Power | not significant | p = 0.205 | yes | no pattern |
| Lite eMTB | significant † | p = 0.002 | yes | robust |

The tool now warns when one bike decides a verdict. Still to do: add several $3,000–$7,000 bikes to XC.

### 1.2 The uncertainty isn't shown

The tool reports what $1,000 buys, without a range around it. 95% intervals, in lb per extra $1,000:

| XC | Trail | Enduro | DH | Full Power | Lite eMTB |
|---|---|---|---|---|---|
| 0.34 to 0.85 | 0.40 to 0.76 | −0.04 to 0.44 | −0.12 to 0.64 | −0.50 to 0.36 | 0.76 to 1.57 |

An interval that crosses zero is the "not significant" verdict in a form a reader can picture.

### 1.4 The carbon-vs-alloy line compares price tiers

"Carbon adds $4,476 and sheds 3.3 lbs" (Trail) is a difference of averages between expensive and cheap bikes. At the same price, Trail alloy bikes are 1.8 lb heavier than carbon (p = 0.018, five alloy bikes), and the price effect shrinks from 0.58 to 0.34 lb per $1,000. The same-price statement is the better one to show.

### 1.5 Smaller caveats

- Repeat platforms (three Pivot Phoenix builds in DH) aren't independent observations.
- Prices are nominal launch or list prices across 2022–2026, not adjusted for inflation or tariffs.

## 2. Data accuracy

Records have no source field or confidence tier, which the PMR build standard requires. I checked about 25 of the 104, picked for their influence on the results or because something looked off. That is not a random sample, so don't read an error rate into it. Five errors were corrected on 2026-12-22 (Trek Session 9 X01, Intense M1 Pro, Norco Sight VLT CX C2, Whyte E-180 RSX and Trek Slash); each has a source comment beside it in `index.html`.

### Probably wrong: verify before editing

These come from search summaries or sources that disagree.

| Bike | Tool says | Found |
|---|---|---|
| Devinci Chainsaw DH | $6,499 | $4,699 or $4,999 at 2023 launch ([BikeRadar](https://www.bikeradar.com/news/devinci-chainsaw-steve-smith/) gives both) |
| Intense M1 Pro | $8,000 | $7,499 |
| YT Jeffsy Core 4 (2023) | $5,499 | $4,999; $5,499 is the 2024 price |
| Marin Alpine Trail XR | $5,399 | that is the XR AXS price; the XR lists near $4,700–$4,800 |
| Scott Gambler 900 Tuned | $7,700 | $9,599.99 regular price at a US retailer |
| Devinci E-Troy Lite GX | 46.5 lb | about 42–43 lb (builds may differ) |
| Whyte E-180 RSX | $9,500 | £5,499 UK list; no US price found |

### Matched, or unresolved

- Matched in search results: Specialized Chisel (price, weight); frame material of Devinci Spartan HP, E-Troy and Chainsaw, YT Tues, Jeffsy and Capra Core 5, GT Fury (carbon front, alloy rear), Scott Gambler, Sunn Radical and Marin Alpine Trail.
- Unresolved: Devinci Troy weight; Canyon Lux; Propain Tyee AL; Scott Lumen; Transition Relay; frame material of Nukeproof Megawatt and Dissent and YT Decoy.

### Related

- The footer says points are good to "±0.5 lb / ±a few hundred dollars". The Whyte record was 6.5 lb off. Soften that until records are sourced.
- The data stamp mentions the November DH additions but not the five December corrections. Move it after a full recheck.
- 89 of 104 records are 2022–2024 models. A refresh is due.

## 3. Embed and sharing

### 3.1 Shared links skip the site

"Copy link" points at github.io, so people who follow it skip the site and get no preview card. Build it from `https://www.postmillenniumrenaissance.com/mtb-weight-price/`; the wrapper already forwards the `#` part.

### 3.2 Article embeds and previews

- With the table closed the page is about 1,270 px tall on desktop and 1,440 px on a phone; All six is far taller. A compact `#embed=1` view (chart and controls) would avoid nested scrolling in Pinkbike articles.
- The tool has no meta description, social preview tags or favicon. The wrapper covers the PMR page, not direct github.io links.
- In `pmr-website`: the wrapper still carries a "TODO: point this at…" comment, and its near-black background shows before this light-themed tool paints.

## 4. Display bugs

| Bug | Detail | Fix |
|---|---|---|
| "red dashed line" | The line is blue in Rampage, orange in Val di Sole | Say "dashed line" |
| Gridline labels | Some narrow ranges step by 0.25 but print one decimal (32.8, 33.0, 33.3) | Print two decimals for those steps |
| CHF +/− | At the fallback rate, +₣50 then −₣50 leaves +₣1 and marks the bike adjusted | Step in whole CHF |
| Add-bike error | "add it anyway by adjusting slightly": there is no way to | Delete the clause |
| `#anchor` links | An unrecognized hash resets tab, units and theme | Ignore hashes with no known key |
| Fit line length | Category tabs run it past the cheapest and priciest bikes; All six doesn't | Clip to the data |
| All-six labels | Near-horizontal leader lines read as extensions of the fit lines | Grey them |

## 5. Accessibility

- Chart points can't be reached by keyboard, and `role="img"` on the chart hides their descriptions from screen readers. The bike table is the fallback.
- Pressing +, − or a checkbox by keyboard drops focus back to the top of the page.
- Tabs ignore arrow keys; "Show table" lacks `aria-expanded`.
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
| A bike the visitor adds joins the fit line | Trail plus $3,000 / 40 lb: headline goes from 0.58 to 0.78 lb per $1,000, and the tooltip says 5.2 lb heavier than typical (6.4 against the published line) | Fit on published bikes only; draw the visitor's bike against that line |
| Enter does not submit the add-bike form | Pressed in the weight field, nothing added | Make it a `<form>` |
| Adding a bike gives little visible result | The form sits below a 609 px chart that is mostly scrolled away | Scroll to the chart and highlight the new dot |
| The answer is off screen on a laptop | At 1280 x 720 the price axis and readout are below the fold | Put a plain-language answer above the chart |
| Chart starts low on phones | 414 px down an 844 px screen | Move units, currency and theme into a settings menu |
| Poor for screen recording | At 1920 px the tool is 1000 px wide with 11 px bike names; a random button flashes every 7 s | A video mode (below) |
| PNG is not video-shaped | 1920 x 1356 | Add 16:9 and 9:16 exports |
| Stale header copy | Title says "what a pound costs" but the readout is what $1,000 buys; subtitle says to toggle on a fit line that is already on | Reword |
| Large what-ifs are tedious | $50 per click: Chisel from $3,400 to $6,000 is 52 clicks | Typed values or draggable dots |
| Val di Sole line colors are close | Enduro and DH differ by Delta E 13.3 (floor 15); end labels mitigate | Re-pick those hues |

### Ideas, in suggested order

1. **Video mode** (`#video=1`): 16:9 stage, large type, one big number and verdict, no controls, shimmer or texture.
2. **Step reveal** with space bar or clicker: question, dots, line, number, verdict.
3. **"Where is my bike?"** card, shareable by link.
4. **"Break the verdict"** button: remove the deciding bike and animate the line. XC without the Chisel goes from 0.59 to 0.22 lb per $1,000 (p 0.0002 to 0.079).
5. **Guess first:** the viewer guesses the figure before the line appears.
6. **Relatable units:** Trail's 0.58 lb is about 9 oz, under half a full large water bottle.
7. **Search box** to highlight a bike or brand.
8. **Lightest-for-the-money ranking.** Wait for section 2: it names brands on unverified data.
