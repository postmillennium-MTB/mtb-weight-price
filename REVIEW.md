# Review: Weight vs. Price MTB Scatterplot

Reviewed 2026-12-22 at commit `627507b`, which is byte-identical to the live GitHub Pages file. This review changes no code or data. Delete items here as they are fixed.

## Bottom line

The code is well built and the statistics functions are correct. The risk is in what the page tells readers: some records are wrong, the XC headline depends on one bike, "$ per lb" rests on a choice the page never states, and on a phone the chart can't be read. Fix the first three before citing the tool in an article.

## Fix first

| # | Problem | Why it matters | Size of fix | Section |
|---|---|---|---|---|
| 1 | Wrong bike records | Wrong facts under the PMR name | Small | 2 |
| 2 | XC verdict depends on one bike | The headline claim doesn't hold | Small | 1.1 |
| 3 | "$ per lb" is an inverted slope | 1.3× to 9× the other obvious estimate | Medium | 1.2 |
| 4 | Unreadable on phones | Point labels render at 3.8 px | Large | 3.1 |
| 5 | Home link opens the site inside itself | Broken navigation; fix written, never merged | Two attributes | 3.2 |
| 6 | Exported images don't disclose visitor edits | An image with the PMR credit can show a cherry-picked result | Small | 3.4 |
| 7 | Theme buttons nearly invisible | 1.7:1 contrast | A few lines | 4 |

## 1. Statistics and conclusions

What's right:

- The p-value code matches independent numerical integration to within 2 × 10⁻¹⁴ for 1–40 degrees of freedom.
- The comparison tab corrects for multiple tests, brackets weak slopes and doesn't extrapolate. Keep those habits.

### 1.1 The XC headline rests on one bike

The page says XC has a reliable slope that "survives correcting for six tests at once". Remove the Specialized Chisel FS Comp (the only alloy XC bike, $3,400, 28.4 lb) and p goes from 0.0002 to 0.079, and the figure from $1,690 to $4,472 per lb. Its Cook's distance is 5.5 against a usual flag of 4/n = 0.27. The record itself matches search results. The problem is that the other 14 bikes sit between $6,500 and $12,500, so one cheap bike sets the line.

Enduro has the mirror problem: p = 0.080, and removing any one of the Trek Slash, Propain Tyee 6.1 AL Enduro or Nukeproof Mega makes it "significant".

| Category | Page says | Carbon bikes only | Verdict survives dropping any one bike | Read |
|---|---|---|---|---|
| XC | significant † | p = 0.079 | no | not established |
| Trail | significant † | p = 0.011 (loses †) | yes | holds, weaker than shown |
| Enduro | not significant | p = 0.137 | no | borderline |
| DH | not significant | p = 0.354 | yes | no pattern |
| Full Power | not significant | p = 0.400 | yes | no pattern |
| Lite eMTB | significant † | p = 0.002 | yes | robust |

Fix: add several $3,000–$7,000 bikes to XC, and have the tool say "depends on one bike" when that is true.

### 1.2 "$ per lb" is the inverse of the slope

The tool regresses weight on price, then reports 1/slope. Regressing price on weight (the usual hedonic setup) gives that number × R².

| Category | Shown | Price on weight | lb saved per extra $1,000 (95% interval) |
|---|---|---|---|
| XC | $1,690 | $1,111 | 0.59 (0.34 to 0.85) |
| Trail | $1,719 | $1,254 | 0.58 (0.40 to 0.76) |
| Enduro | ($4,751) | $761 | 0.21 (−0.03 to 0.45) |
| DH | ($3,822) | $422 | 0.26 (−0.12 to 0.64) |
| Full Power | n/a | n/a (upward) | −0.10 (−0.42 to 0.22) |
| Lite eMTB | $860 | $675 | 1.16 (0.76 to 1.57) |

Neither direction is wrong. They answer different questions, and the page doesn't say which one it answers. The inversion is also why a flat line prints as about $300,000 per lb (Trail, alloy filter). The R² tooltip adds to the muddle: it says "price variation is explained by weight", the reverse of the fit (R² itself is the same either way).

Recommendation: report the last column. "Each extra $1,000 buys about 0.6 lb less weight (0.4 to 0.8)." That is the line as drawn. It never blows up, an interval crossing zero *is* the "not significant" verdict, and the parentheses, † and n/a can all go. It also matches the homepage card, "How much weight does a $1 save?"

### 1.3 The two views disagree

Enduro's own tab prints "shedding 1 lb costs roughly $4,751" in bold and then "not statistically significant". All six puts the same number in parentheses and says "no reliable slope". The code comment says the two views can't tell different stories.

### 1.4 The carbon-vs-alloy line compares price tiers

"Carbon adds $4,476 and sheds 3.3 lbs" (Trail) is a difference of averages between expensive and cheap bikes. At the same price, Trail alloy bikes are 1.8 lb heavier than carbon (p = 0.018, five alloy bikes), and the price effect shrinks from 0.58 to 0.34 lb per $1,000. The same-price statement is the better one to show.

### 1.5 Smaller caveats

- Repeat platforms (three Pivot Phoenix builds in DH) aren't independent observations.
- Prices are nominal launch or list prices across 2022–2026, not adjusted for inflation or tariffs.

## 2. Data accuracy

No record carries a source or confidence tier, which the PMR build standard requires. I checked about 25 of the 104, picked for their influence on the results or because something looked off. That is not a random sample, so don't read an error rate into it.

### Wrong against the linked source

| Bike | Tool says | Source says |
|---|---|---|
| Trek Session 9 X01 (DH) | carbon | aluminum ([Trek](https://trekbikes.com/ca/en_CA/bikes/mountain-bikes/downhill-mountain-bikes/session/session-9-x01/p/37057)) |
| Intense M1 Pro (DH) | carbon | aluminium ([MBR](https://www.mbr.co.uk/news/i-definitely-dont-need-the-new-3199-intense-m1-downhill-frame-but-that-doesnt-stop-me-really-really-wanting-one-437602)) |
| Norco Sight VLT CX C2 (Full Power) | alloy, $8,299 | full carbon, $7,999 ([BikeRadar](https://www.bikeradar.com/news/norco-sight-vlt-cx)) |
| Whyte E-180 RSX (Full Power) | 51.0 lb | 26.1 kg = 57.5 lb, size M ([Whyte](https://whytebikes.com/products/e-180-rsx)) |
| Trek Slash 9.9 XX AXS T-Type (Enduro) | $11,000 | $11,499.99 at launch ([BikeRadar](https://www.bikeradar.com/news/2024-trek-slash/)) |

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

### What the five confirmed corrections change

No verdict changes. What readers see does: Full Power's "carbon … sheds 0.0 lbs" becomes 1.9 lbs, and DH goes from 14 carbon / 5 alloy to 12 / 7.

### Related

- The footer says points are good to "±0.5 lb / ±a few hundred dollars". The Whyte error is 6.5 lb. Soften that until records are sourced.
- The data stamp says July 2026, but three DH bikes were added in November.
- 89 of 104 records are 2022–2024 models. A refresh is due.

## 3. Phone, embed and sharing

### 3.1 Unreadable on phones

At 390 px wide, the 960-unit chart scales to 0.35: point labels are 3.8 px and axis numbers 4.2 px. On All six, only category, count and cost fit; the verdict is off-screen and rows stretch tall. The page has no width-based layout rules, though the build standard asks for mobile-first. Fix: a taller phone chart without fixed labels (tap to name a bike), larger ticks, and the summary table stacked as cards.

### 3.2 Home link nests the site

On the live wrapper, "← Post Millennium Renaissance" loads the homepage inside the frame. The fix (`target="_top"` on two links) already exists in [PR #1](https://github.com/postmillennium-MTB/mtb-weight-price/pull/1), open since October. It no longer merges cleanly (a footer conflict), so re-apply it. A July branch, `claude/pmr-homepage-link-targets-2a8s33`, holds the same change.

### 3.3 Copy link doesn't copy on the PMR page

The wrapper's iframe has no clipboard permission, so Chromium shows a prompt box. Adding `allow="clipboard-write"` to the iframe in `pmr-website/mtb-weight-price/index.html` fixes it (tested locally). Separately, the link points at github.io, so people who follow it skip the site and get no preview card. Build it from `https://www.postmillenniumrenaissance.com/mtb-weight-price/`; the wrapper already forwards the `#` part.

### 3.4 Exported images don't disclose visitor edits

A saved PNG or SVG keeps the PMR credit line and data date whatever the visitor changed.

- Hide the Chisel and XC goes from $1,690 per lb (significant) to $4,472 (not). The image draws the new line with no sign a bike is missing.
- One made-up $1,500, 22 lb bike moves Trail from $1,719 to $8,440 per lb. Only its red ink marks it.
- Nudged bikes get an asterisk that the image doesn't explain.
- An All-six export with the Alloy filter on never says "alloy". Category exports do name the filter.

Fix: add "Includes visitor edits" to the image credit line, and name the filter on All six. The CSV already flags edits.

### 3.5 Article embeds and previews

- With the table closed the page is about 1,270 px tall on desktop and 1,440 px on a phone; All six is far taller. A compact `#embed=1` view (chart and controls) would avoid nested scrolling in Pinkbike articles.
- The tool has no meta description, social preview tags or favicon. The wrapper covers the PMR page, not direct github.io links.
- In `pmr-website`: the wrapper still carries a "TODO: point this at…" comment, and its near-black background shows before this light-themed tool paints.

## 4. Display bugs

| Bug | Detail | Fix |
|---|---|---|
| Theme buttons unreadable | Buttons carry `data-theme`, so each takes its own theme's colors. "Val di Sole" is 1.9:1 on the default theme and 1.7:1 on Rampage. | Prefix the theme CSS selectors with `html` (tested) |
| Clipped labels | In the default XC view three labels run off the right edge and two pairs overlap; one runs off in Enduro | Keep the fallback label position inside the chart |
| Wrong currency symbol | ₣ is the French franc | Write "CHF" |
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
- Rampage's grey and accent text fall to 4.1:1 on the page background (4.5 needed).

## 6. Build-standard audit

| Dimension | Result | Notes |
|---|---|---|
| Data separation | Partial | No `END OF DATA` marker; exchange-rate code sits above the data; comparison sentences live inside render functions |
| Repetition | Mostly clean | "Six" is typed into several sentences, so a seventh category would read wrong although the math adjusts |
| Hard-coded values | Partial | Label offsets, axis padding, the 0.56 character-width factor and the 0.3 weak-fit cutoff are inline |
| Comments | Strong | The best part of the file. One is stale: `renderMatStats` says a third material is silently ignored, but the code shows a message. No file map; the header sits above `<!DOCTYPE>`, pushing the charset tag past byte 1,024 |
| Naming | Clean | |
| Extensibility | Good | A third frame material disables the carbon/alloy line, as the code documents |

Non-negotiables: one file and no libraries, yes; two network requests (exchange rate and a 166 KB background texture); mobile-first, no; iframe-ready, partly.

## 7. Ideas for readers who aren't statisticians

1. One picture for "which patterns are real": six dots with whiskers (lb saved per $1,000) against a zero line. It replaces R², p, † and parentheses.
2. A shaded uncertainty band behind each fit line.
3. Dots colored and shaped by frame material.
4. "Where does my bike sit?" The reader enters price and weight and gets "1.2 lb heavier than typical for the money". The tooltip already computes this.
5. A source link and confidence tier per record, with unverified bikes as hollow dots.
6. Run the check in `CLAUDE.md` before each publish.

## 8. Repository housekeeping

- PR #1: re-apply the change and close it (3.2).
- `claude/practical-shannon-cwpnro` adds a PolyForm Noncommercial license that never reached `main`, so the repo has none. Merge it or delete it; merging now means resolving one README conflict.

## 9. Not checked

The other 78 or so records; Safari, Firefox and physical phones; a real screen reader; a live Pinkbike embed.
