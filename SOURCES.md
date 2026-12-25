# Sources and judgement calls

A record of where the chart's figures come from and the decisions behind them. Snapshot: 2026-12-24. The live record is `index.html` (the `priceSrc` and `lbsSrc` links, also in the bike table and CSV). Open problems are in [REVIEW.md](REVIEW.md).

## What counts as a source

- A maker's page or spec sheet, a launch article or review that could be opened, or a bike shop page naming the build.
- **Not counted:** spec databases and aggregators, used listings, sale prices and currency conversions. The exceptions are marked in the tables.
- Sites that refuse automated reading (Pinkbike, Vital MTB, Specialized, Santa Cruz, Trek and others) were not worked around. Figures seen only in search-result summaries do not count, except where a table note says so.
- AI research reports (Gemini) were treated as leads. A figure went in only after its page was read.

**Link check, 2026-12-23:** every linked page was re-opened and searched for the chart's figure, and the surrounding text read to confirm the build. Of 118 linked figures, 114 are on their page, 1 differs by $1 (Marin Alpine Trail XR) and 3 were not re-checked (santacruzbicycles.com now refuses automated reading).

**Trail added, 2026-12-24:** 53 more linked figures. 52 are on their page; the Ibis Ripmo price is a sum of two figures on its page. A link can change or die later.

**Full Power rebuilt, 2026-12-24:** all 56 linked figures were found on their saved page, a few only in its spec data (Santa Cruz Vala R, Aventon Current EXP and Rocky Mountain weights).

## Judgement calls that apply to the whole chart

| Call | What was done | What it costs |
|---|---|---|
| Which price | US launch or list price. Where a page shows a sale price too, the list price. Some 2022 Enduro figures are a review's price as tested. | "As tested" can include parts a buyer would pay extra for. |
| Which weight | XC: the maker's stated weight where readable. DH, Enduro, Trail and both eMTB categories: a maker's claim or a magazine weigh-in. Where the Sunn had both, the weigh-in; for the S-Works Epic 8, the claim. | Claims can run light (Sunn: 34.8 lb stated, 36.6 weighed), and sizes and pedals differ. Not like-for-like. |
| Units | kg × 2.20462, rounded to 0.1 lb. | None material. |
| Model year | As stated; otherwise inferred and noted. | Years are approximate. Prices are not adjusted for inflation or tariffs (2020 to 2026). |
| Choosing builds | By model and by what could be documented, not by weight. At most two builds per model family. | Where only one build of a model is documented, that build sets its dot. |
| Missing figure | The record stays, the figure shows as unverified in the bike table, and the bike is drawn hollow (since 2026-12-24). | It is visible but counts toward nothing, so a category rests on fewer bikes. |

## Hollow dots, 2026-12-24

On the owner's instruction, unverified bikes are drawn as hollow dots and left out of every computed figure. 16 bikes: those missing a price or weight link, plus the Scott Gambler 900 Tuned, whose weight link is a database listing (`unverified: true`). Sections below that quote figures with these bikes counted describe the earlier state.

| Category | Before | After |
|---|---|---|
| Trail | 31 bikes, 0.52 lb, p < 0.001 | 28 bikes, 0.46 lb, p < 0.001 |
| Enduro | 31 bikes, 0.40 lb, p = 0.002 | 28 bikes, 0.46 lb, p = 0.001 |
| DH | 24 bikes, 0.25 lb, p = 0.39 | 16 bikes, 0.12 lb, p = 0.75 |
| Full Power | 29 bikes, 0.48 lb, p = 0.077 | 27 bikes, 0.57 lb, p = 0.042 (dropping any one of 9 bikes undoes it) |

XC and Lite eMTB have no hollow bikes.

## DH source update, 2026-12-25

Six DH records were checked against pages read on 2026-12-25 (a Grok report supplied some of the leads) and one was removed. Result: 24 bikes (14 carbon, 10 alloy). Each extra $1,000 buys 0.25 lb (95% interval -0.35 to 0.86), p = 0.39: **still not significant.** It was 0.22 lb, p = 0.33, on 25 bikes. DH records with no source link fell from 11 to 6.

| Bike | Was | Now | Source and call |
|---|---|---|---|
| Santa Cruz V10 DH X01 | 2023, $10,300, 37.5 lb, no source | 2027, $8,899, 35.6 lb | evo's page for the V10 8 CC DH X01, size M weight. Same model and kit level, newer year. |
| Trek Session 9 X01 | 2023, $8,000, 37.8 lb, no source | 2022, $6,999, 36.6 lb | The Loam Wolf review, size R2; it does not say the bike was weighed. An older year, used because it is documented. Vital MTB, which refuses automated reading, reportedly gives 39 lb. |
| Canyon Sender CFR | 2024, $7,000, 36.8 lb, no source | Sender CFR CLLCTV, 2027, $7,799, 41.0 lb | Canyon US, size M. A newer, different design. MBR gives 37.2 lb for the 2024 bike but only a pound price. |
| Giant Glory Advanced 2024 | $7,200, 37.9 lb, no source | $8,400, 36.2 lb | Giant US: list price and claimed weight, size S/M. |
| Specialized Demo Race 2023 | 38.3 lb, unconfirmed | 37.3 lb | BIKE magazine: 16.9 kg without pedals, size S3, listed with the maker's data. Price unchanged. |
| Scott Gambler 900 Tuned 2022 | $9,599, no price link | Same values, price link added | Incycle shows a regular price of $9,599.99, sold out, with no model year. |
| Pivot Phoenix 29 Team 2023 | $11,000, 36.9 lb, no source | Removed | Owner's call: no such build found. The two 2026 Phoenix builds stay. |

| Test | Bikes | lb per $1,000 | p |
|---|---|---|---|
| As on the chart | 24 | 0.25 | 0.39 |
| Without the Demo 11 (then hangs on single bikes, such as the Gambler 900 Tuned) | 23 | 0.67 | 0.024 |
| Demo 11 at Specialized's claimed 19 kg | 24 | 0.27 | 0.36 |
| Records with both figures linked | 17 | 0.32 | 0.41 |
| Without the six unsourced records | 18 | 0.32 | 0.40 |
| Frame material held fixed | 24 | 0.03 | 0.93 |
| Carbon only | 14 | -0.07 | 0.89 |
| Alloy only | 10 | 0.31 | 0.60 |

- **Still no source, still on the chart (6):** Norco Aurum HSP C1, GT Fury Team, Mondraker Summum Carbon RR MX, Propain Rage CF Highend, Nukeproof Dissent 297, Knolly Delirium Saint. The Intense M1 Pro still lacks a weight link.

## XC update, 2026-12-25

Result: 23 bikes (22 carbon, 1 alloy). Each extra $1,000 buys 0.49 lb (95% interval 0.29 to 0.69), p < 0.001, R² 0.55. Removing any one bike leaves the verdict unchanged. It was 0.56 lb on 17 bikes. Every XC figure now has a source link.

| Test | Bikes | lb per $1,000 | p |
|---|---|---|---|
| Below $8,000 | 10 | 1.10 | 0.002 |
| $8,000 and up | 13 | 0.12 | 0.58 |
| 2026 and 2027 bikes only | 11 | 0.25 | 0.15 |
| One build per model family (every combination) | 14 | 0.30 to 0.76 | under 0.05 |

| Call | What was done | What it costs |
|---|---|---|
| Santa Cruz Blur XX AXS RSV (2024, $11,000, 23.0 lb) | Replaced by the 2027 Blur XX AXS FA Race RSV ($13,399, 25.2 lb). Its price had no source. | The new bike is heavier and dearer. Keeping the old record would give 0.54 lb. |
| Two builds per new model | Yeti ASR and Scott Spark RC: the cheapest and dearest builds found with both figures. | Middle builds are left out. |
| Specialized Epic 9 | Only the Expert, as the second Epic beside the S-Works Epic 8. | No Epic 9 above $7,500. |
| Model years | Yeti's from the product names in its page data; the rest from the shop page or review title. | Yeti's years are not visible on the page. |
| Shop weights | Used where a shop names the 2027 build. They repeat the maker's figures and are not weigh-ins. | Claimed weights, mostly size M. |

- **Not added:** Orbea Oiz M-LTD 2027 ([$12,127](https://www.airparkbikeco.com/products/2027-orbea-oiz-m-ltd), no weight from a source that counts). Santa Cruz Blur CC Deore 2027 ($4,899, 29.1 lb; two-build limit).
- **About the Grok report:** it gave no links or per-build figures, so it was used only as a list of models.

## Lite eMTB update, 2026-12-25

Result: 29 bikes (18 carbon, 11 alloy). Each extra $1,000 buys 0.90 lb (95% interval 0.54 to 1.26), p < 0.001, R² 0.50. Removing any one bike leaves the verdict unchanged. It was 0.95 lb on 27 bikes. With frame material and battery size held fixed it is 0.53 lb, p = 0.006.

| Call | What was done | What it costs |
|---|---|---|
| Which two Yeti MTe builds | The two 2027 builds (90 Factory, X0 AXS), newest model year first. Both have the 580 Wh battery. | The lightest build is left out. |
| The two 2026 builds | Not added: 90 Performance ($8,865, 44.3 lb) and XX AXS ($13,800, 38.67 lb, 290 Wh). Using them instead gives 0.96 lb, p < 0.001. | They are still on sale at Yeti. |
| Model year | From the product names in Yeti's page data. The visible page states none. | Harder to check by eye. |
| Price | Today's list price, not flagged as a sale. The MTe launched in 2025 at [$9,850 to $14,300](https://www.bikeradar.com/news/yeti-mte-tq-hpr60) with older builds. | These two builds have no launch price to compare. |

- **Canyon Spectral:ONfly CF 8:** unchanged. Canyon shows the same $5,999 list price (on sale at $3,599) and claims 41.67 lb; the chart keeps the weighed 41.2 lb.
- **About the Grok report:** used as a lead only. Its four Yeti prices and weights matched Yeti's page, but it dated all four builds 2026.

## Lite eMTB rebuild, 2026-12-24

Result: 27 bikes (16 carbon, 11 alloy). Each extra $1,000 buys 0.95 lb (95% interval 0.58 to 1.32), p < 0.001, R² 0.53. Removing any one bike leaves the verdict unchanged. All 27 link a source for price and weight, and each figure was found on its page (after unit conversion and rounding).

### How much to trust it

| Test | Bikes | lb per $1,000 | p |
|---|---|---|---|
| As on the chart | 27 | 0.95 | < 0.001 |
| Before this update | 12 | 1.10 | < 0.001 |
| Without the last four added (two Spectrals, Devinci NX, Rocky Mountain Alloy 30) | 23 | 1.04 | < 0.001 |
| Only weights a source says were weighed or tested | 13 | 0.52 | 0.019 |
| 2024 and newer | 22 | 0.63 | 0.011 |
| Carbon only | 16 | 0.71 | 0.007 |
| Frame material held fixed | 27 | 0.65 | 0.004 |
| Frame material and battery size held fixed | 27 | 0.49 | 0.019 |

- **That price buys weight holds in every test. How much does not:** 0.49 to 0.95 lb per $1,000.
- **Some narrower sets rest on single bikes.** In the weighed-only set, dropping the S-Works Levo SL ends significance; in 2024-and-newer, dropping the Mondraker does.
- **Battery sizes** are as given in these records' sources. With material held fixed, carbon is 3.7 lb lighter and each extra 100 Wh adds 2.6 lb.
- **Makers' claims steepen the line.** Fourteen bikes have a claimed or unstated weight. The dearest of them are very light.
- **Alloy spans $5,400 to $8,500** and none dearer, so its slope on its own means little.

### Calls made

| Call | What was done | What it costs |
|---|---|---|
| What counts as lite | Full suspension, motor under 80 Nm. | Heavy 'light' bikes count: the alloy Relay is 49.9 lb. |
| Cannondale Moterra SL 1 (85 Nm, 601 Wh) | Moved from Lite to Full Power on the owner's instruction, 2026-12-24. | Full Power went from 0.51 lb (p = 0.042) to 0.49 lb (p = 0.072), not significant. |
| Canyon Spectral:ONfly CF CLLCTV weight | Canyon's 19.5 kg (size M). road.cc weighed 20.02 kg but had fitted a heavier front tire. | A claim beside its weighed sibling, the CF 8 (18.7 kg, size L). |
| Makers' claims | Used where no weigh-in was found. Commencal's are for size S without pedals. | They read light beside weighed size L bikes. |
| Build could not be documented | Replaced by the build that could be (Canyon CFR LTD to CF 7; Devinci GX to GX AXS). | Some dots are cheaper or older than before. |
| Loam Wolf eMTB shootouts | Prices used, weights not: control tires were fitted before weighing. | Several bikes rest on one other weigh-in or a claim. |
| Launch price or today's | The price from the same year as the record. | Not what a buyer pays today. |
| Same name, different motor | Commencal Meta Power SX 400 here has the Bosch SX (60 Nm). The two Meta Power SX on Full Power have the Bosch CX (85 Nm). | Easy to confuse. |

### Changed figures (was, now)

| Bike | Was | Now |
|---|---|---|
| Specialized S-Works Turbo Levo SL | $14,000, 38.4 | $14,000, 39.0 |
| Trek Fuel EXe 9.9 | XX AXS, $13,700, 39.5 | XX1 AXS, $13,999, 41.7 |
| Santa Cruz Heckler SL X0 AXS RSV | $11,500, 41.5 | $11,699, 42.3 |
| Orbea Rise M-LTD | 2024, $11,000, 38.8 | 2023, $11,499, 35.1 |
| Pivot Shuttle SL | Team World Cup, $13,000, 36.5 | World Cup XTR, $11,999, 36.25 |
| Scott Lumen eRide 900 SL | $15,999, 34.4 | $15,999, 34.2 |
| Mondraker Neat RR SL | $12,500, 39.7 | $14,399, 40.3 |
| Canyon Neuron:ONfly | CFR LTD, $9,000, 41.0 | CF 7, $5,499, 44.1 |
| Norco Fluid VLT C1 | $9,500, 42.5 | C1 130, $11,499, 39.9 |
| Cannondale Moterra SL 1 | $9,500, 44.0 | moved to Full Power: $8,750, 43.4 |
| Devinci E-Troy Lite | GX, $6,399, 46.5 | GX AXS, $7,999, 44.2 |
| Trek Fuel EXe 8 GX AXS | $7,399, 44.3 | $7,399, 45.2 |

The old Scott weight (34.4) was not on the page it linked, which says 15.5 kg, about 34.2 lb.

### Added, and left out

- **Added (15, against the old set):** Devinci E-Troy Lite NX 12S, Canyon Spectral:ONfly CF 8 and CF CLLCTV, Specialized Turbo Levo SL Comp Alloy, Marin Rift Zone EL XR, YT Decoy SN 29 Core 4 and SN MX Core 4, Rocky Mountain Instinct Powerplay SL Carbon 70, Commencal T.E.M.P.O. Power Essential and Signature AXS, Commencal Meta Power SX 400 Essential and Signature AXS, Transition Relay PNW Alloy Eagle 90 and Carbon Eagle 90, and a second Heckler (the SL S).
- **Two-build cap:** Specialized Turbo Levo SL Comp carbon ($8,000, 40.1 lb), YT Decoy SN Core 2 ($6,499) and Core 3 ($7,499), Santa Cruz Heckler SL R, Transition Relay PNW Carbon Eagle 90.
- **Only a control-tire weight:** Pivot Shuttle SL Team XTR, Orbea Rise M-Team.
- **No build with both a US price and a usable weight:** Canyon Neuron:ONfly CF LTD (not sold in the US at launch), Devinci E-Troy Lite GX and NX, Marin Rift Zone EL 1 and 2, Trek Fuel EXe 5, Orbea Rise LT M-Team and 2025 SL M-LTD, Ari Nebo Peak, Rocky Mountain's alloy builds other than the Alloy 30.
- **Weight includes pedals:** Rocky Mountain Carbon 90 (the Carbon 70 is used).
- **About the AI reports:** all were used as leads only. A second report (2026-12-24) led to the Commencal, Relay and weighed Marin figures. insideevs.com, its source for the Heckler X0 price, refused reading, so a shop page is used. Perplexity verified one bike (Canyon CF 7), matching the chart. Copilot pointed to the two Spectral:ONfly builds (price only). It could not date the Neuron:ONfly CF 7; [BikeRadar's launch article](https://www.bikeradar.com/news/canyon-neurononfly), April 25, 2024, does. A fourth, from ChatGPT, led to the Rocky Mountain Instinct Powerplay SL Alloy 30. A third report led to the Devinci E-Troy Lite NX 12S and to BikeRadar as the source for the Scott (same figures). Its other leads changed nothing: a third Heckler build (cap), a Norco C1 140 and an Orbea M-Team with no usable weight. Figures it took from sites that refuse automated reading were not used.

## Full Power rebuild, 2026-12-24

Result: 29 bikes (18 before, 11 added). Each extra $1,000 buys 0.48 lb (95% interval -0.06 to 1.02), p = 0.077, R² 0.11: **not significant.** It is close to the bar. Dropping the Moterra or the Propain Ekano (weight unsourced) makes it read significant, and so does keeping only fully linked records. None of those is a reason to drop a bike.

### How much to trust it

| Test | Bikes | lb per $1,000 | p |
|---|---|---|---|
| As on the chart | 29 | 0.48 | 0.077 |
| Before this update | 18 | -0.07 | 0.73 |
| The same 18 re-sourced, nothing added | 18 | 0.34 | 0.30 |
| Fully linked records only | 27 | 0.57 | 0.042 |
| Without Outdoor Gear Lab's weights | 22 | 0.43 | 0.20 |
| 2023 and newer | 26 | 0.56 | 0.062 |
| Without the Giant (400 Wh battery) | 28 | 0.35 | 0.18 |
| Frame material held fixed | 29 | 0.04 | 0.89 |
| Carbon only | 21 | 0.08 | 0.79 |
| Alloy only | 8 | -0.20 | 0.79 |

**Battery size** (the 28 bikes where a page states it; not shown on the chart):

| Model | lb per $1,000 | Extra 100 Wh adds | Carbon saves | R² |
|---|---|---|---|---|
| Price alone | 0.57 (p = 0.043) | | | 0.15 |
| Price and battery | 0.54 (p = 0.044) | 1.4 lb (p = 0.047) | | 0.27 |
| Price, battery and frame material | 0.03 (p = 0.89) | 1.6 lb (p = 0.005) | 6.4 lb (p < 0.001) | 0.59 |

- **The fair reading:** carbon bikes are lighter and dearer. Within one frame material, this set cannot show that price buys weight.
- **The old flat line was partly bad data.** Re-sourcing the same 18 moved it from a slight rise to a slight fall.

### Calls made

| Call | What was done | What it costs |
|---|---|---|
| What counts as full power | Full suspension, motor of 80 Nm or more. No light eMTBs, hardtails or touring bikes. The Cannondale Moterra SL 1 (85 Nm) was moved here from Lite on the owner's instruction. BikeRadar calls it mid-weight, with full-power torque. | The Giant (85 Nm, 400 Wh) passes the rule and sits near the line. It carries much of the slope. |
| Records missing one source | Propain Ekano has none for its weight and Whyte none for its US price. Both are kept. | Drawn hollow and not counted since 2026-12-24. |
| Nukeproof | The alloy Megawatt Elite could not be documented. The 2024 Megawatt Carbon RS replaces it. | A $7,500 alloy bike became a $10,899 carbon one. |
| Rocky Mountain | Price and weight from the maker's international store, in US dollars. A 2023 US review gives the same $11,399 for the previous year's build. | Not a US-only page. |
| Propain weight | 48.7 lb stays, unsourced. Gemini relayed 22.1 kg from a third site quoting Propain; not used, because Propain's own site refuses automated reading. | One weight is unchecked. |
| Whyte price | Whyte's page shows £5,499 only. $9,500 stays, unsourced; no currency conversion. | The chart says US list prices and this may not be one. Without the bike: 0.48 lb, p = 0.073. |
| Newer or older builds | Where the old figure had no source, the documented build replaced it, even when its year differs (Pivot 2023 to 2026; Devinci 2025 to 2023; Trek 2024 to 2022). | Some dots are not the newest model. |
| Loam Wolf eMTB shootouts | Weights not used: control tires were fitted before weighing. | Fewer high-end comparisons. |
| Frame material | Carbon or alloy by the main frame. | Aventon EXP has a carbon front and counts as carbon. |

### Changed figures (was, now)

| Bike | Was | Now |
|---|---|---|
| Specialized S-Works Turbo Levo 4 | $14,000, 52.0 | $13,499, 52.1 |
| Trek Rail 9.9 | XX AXS, 2024, $13,500, 52.5 | XX1 AXS, 2022, $13,550, 52.6 |
| Santa Cruz Vala X0 AXS RSV | $11,999, 51.5 | $11,499, 47.4 |
| Yeti 160E T1 | 2023, $13,000, 52.3 | 2022, $12,700, 52.4 |
| Orbea Wild M-LTD | 2024, $12,000, 49.6 | 2025, $11,999, 47.8 |
| Canyon Spectral:ON CFR | 2024, $8,500, 49.2 | 2022, $10,150, 48.2 |
| Giant Trance X Adv E+ Elite 0 | $12,000, 48.5 | $13,500, 42.4 |
| Pivot Shuttle LT Team | 2023, $12,500, 51.7 | 2026 XX, $14,999, 52.0 |
| Commencal Meta Power SX | 2023, $7,500, 53.5 | Signature, 2024, $8,000, 54.6 |
| YT Decoy Core 5 | $8,500, 50.7 | $8,499, 53.8 |
| Mondraker Crafty Carbon RR | 2024, $10,500, 51.0 | 2025, $9,499, 53.8 |
| Devinci E-Troy | GX AXS, 2025, $8,499, 51.5 | GX LTD, 2023, $7,999, 54.3 |
| Ibis Oso GX AXS | $5,999, 52.0 | $5,999, 53.6 |
| Rocky Mountain Altitude Powerplay C90 Rally | $12,700, 52.9 | $11,399, 52.6 |
| Nukeproof Megawatt | Elite, $7,500, 53.5 | Carbon RS, $10,899, 52.9 |
| Propain Ekano AL Trail | $5,799, 48.7 | $5,599, 48.7 |

Unchanged: Norco Sight VLT CX C2, Whyte E-180 RSX.

### Added, and left out

- **Added (11):** Cannondale Moterra SL 1 (from Lite), Yeti LTe T4, Amflow PL and PX Carbon Pro, Specialized Turbo Levo 4 Comp, Santa Cruz Vala R, Marin Alpine Trail E2 and E XR, Commencal Meta Power SX Ride, Aventon Current EXP and ADV.
- **How they were chosen:** by model and by what could be documented, at most two builds per model family.
- **Reviews from before 2023:** YT Decoy 29 Core 4, Giant Full-E+ 2, Specialized Turbo Levo Comp Alloy.
- **No US price found:** Atherton S.170E.2, Merida Lithos, Santa Cruz Bullit, Canyon Neuron:ON AL 9, Whyte Kado RSX.
- **Price not confirmed as US:** Husqvarna Mountain Cross 5 (a UK review's $7,787 beside £5,199).
- **Wrong kind of bike:** Amflow TL Carbon (touring, rack and fenders), light eMTBs, hardtails.
- **About the Gemini report:** used for leads only. Its pasted copy lost the weight lines, and several of its weights came from shootouts with control tires. A second report led to the Rocky Mountain, Nukeproof and Propain figures.

## Open question: tires in the 2022 Enduro shootout

Seven Enduro weights are from Loam Wolf's 2022 enduro shootout. Loam Wolf's eMTB shootouts say they fitted control tires before weighing. No page read says that for the 2022 enduro one.

- **For stock tires:** each bike's review lists different Maxxis models and casings.
- **For swapped tires:** Maxxis sponsored the series and the finale says Maxxis "gave each of our bikes predictable traction". The Specialized Enduro in that test is listed on Maxxis, although Specialized normally fits its own tires (general knowledge, not checked).
- **What was done:** the weights stay. Without the shootout bikes the Enduro result holds (0.44 lb, p < 0.001).

## Trail rebuild, 2026-12-24

Result: 31 bikes (19 before, 12 added). Each extra $1,000 buys 0.52 lb (95% interval 0.32 to 0.72), p < 0.001, R² 0.48. No single bike flips the verdict.

### How much to trust it

| Test | Bikes | lb per $1,000 | p |
|---|---|---|---|
| As on the chart | 31 | 0.52 | < 0.001 |
| Before this update | 19 | 0.64 | < 0.001 |
| The same 19 re-sourced, nothing added | 19 | 0.45 | 0.003 |
| Fully linked records only | 28 | 0.46 | < 0.001 |
| Without Outdoor Gear Lab's weights | 24 | 0.51 | < 0.001 |
| 2023 and newer | 28 | 0.49 | < 0.001 |
| Frame material held fixed | 31 | 0.35 | 0.032 |
| Carbon only | 21 | 0.35 | 0.062 |
| Alloy only | 10 | 0.35 | 0.33 |

- **The old slope was too steep.** Re-sourcing alone took it from 0.64 to 0.45 lb: several expensive bikes are heavier in print than the unsourced figures said.
- **It survives holding frame material fixed,** which Enduro does not.
- **Within carbon alone it is borderline,** and dropping any one of five bikes tips it to significant.
- **Alloy and carbon barely overlap in price:** alloy $1,799 to $6,200, carbon $5,499 to $11,300. Cheap carbon and dear alloy bikes are still what the set lacks.

### Replaced by a documented build (no source for the old figure)

| Was | Now |
|---|---|
| Scott Genius 900 Ultimate, $11,999, 28.4 | Genius ST, $11,000, 30.1 |
| S-Works Stumpjumper EVO, $10,500, 29.5 | S-Works Stumpjumper 15 EVO, $11,300, 30.7 |
| Trek Fuel EX 9.9 XX AXS, $10,499, 30.2 | 9.9 XX1 AXS, $10,750, 31.9 |
| Santa Cruz Hightower CC X01, $8,499, 30.8 | C GX AXS Reserve, $9,799, 32.4 |
| Revel Rascal X0 Transmission, $8,499, 30.5 | Rascal X0, $7,199, 30.0 |
| Evil Offering LS X01, $8,299, 31.5 | LS X0 AXS, $8,999, 31.3 |
| Ibis Ripmo V2S XT, $6,899, 31.0 | Ripmo V3 GX AXS with carbon wheels, $9,199, 31.8 |

### Same bike, checked against a page

- **Figures changed:** Yeti SB140 TLR T3 ($9,600, 30.1 to $10,200, 31.1), Transition Smuggler ($8,299, 30.6 to $8,499, 30.4), Canyon Spectral ($6,499, 29.8 to $6,799, 30.3), Commencal Meta TR ($5,800, 33.1 to $5,600, 33.5), Trek Top Fuel 8 ($3,999, 32.8, 2023 to $4,000, 32.6, 2022), Marin Rift Zone 2 ($2,400, 33.8 to $2,299, 34.2).
- **Year only:** Giant Trance X, 2022 to 2021.
- **Link added:** Devinci Troy price.
- **Still unsourced:** Pivot Trail 429, Orbea Occam M-LTD, Propain Tyee 6.1 AL Trail.

### Added, and left out

- **Rule for additions:** bikes in the roundups and reviews read for this pass (Outside 2023 and 2026, Outdoor Gear Lab 2023 to 2025) with a US list price and a stated weight for the same bike, full suspension with 120 to 150 mm of rear travel, at most two builds per model family.
- **Older reviews:** Gear Lab's current roundups still list bikes it reviewed in 2019 to 2021 (Canyon Neuron CF 8.0, Fezzari Delano Peak, two Marin Rift Zones, Polygon Siskiu T8, Salsa Horsethief). Left out because prices that old are not comparable. Three of them are cheap carbon bikes, the gap the chart most needs filled.
- **Figures that don't pair up:** Propain Hugene (price is a configurator "from"), Intense Spider (frame price, custom-build weight), Stumpjumper 15 Comp (reviewer changed tires, unclear if before weighing), Polygon Siskiu D7 (cross-country).
- **What the Gemini report got wrong:** it paired Gear Lab's headline prices with weights from bikes carrying a carbon wheel upgrade (Revel, Ibis), and treated 2019 to 2021 reviews as current.

## Enduro rebuild, 2026-12-23

Result: 31 bikes. Each extra $1,000 buys 0.40 lb (95% interval 0.17 to 0.63), p = 0.002, R² 0.30. No single bike flips the verdict.

### How much to trust it

| Test | Bikes | lb per $1,000 | p |
|---|---|---|---|
| All records | 31 | 0.40 | 0.002 |
| Only price and weight both linked | 28 | 0.46 | 0.001 |
| 2023 and newer only | 21 | 0.41 | 0.001 |
| Without the 2022 shootout bikes | 23 | 0.44 | <0.001 |
| Frame material held fixed | 31 | 0.26 | 0.095 |
| Carbon only | 23 | 0.25 | 0.125 |

The trend survives the source tests. It does **not** survive controlling for frame material: all eight alloy bikes cost $6,200 or less and tend to be heavier.

### The nine records that had no source

| Bike | Was | Now | Call |
|---|---|---|---|
| Santa Cruz Megatower X0 AXS RSV | $11,299, 34.4 | $9,749, 34.9 | Same build, new figures |
| Yeti SB160 XX | $11,300, 33.9 | $10,500, 33.6 | Same build (alloy wheels), new figures |
| Orbea Rallon M-LTD | 2023, $10,000, 32.6 | 2022, $10,999, 31.3 | Same build, earlier year |
| Specialized S-Works Enduro | 2023, $12,000, 34.0 | 2020, $9,750, 32.3 | Replaced by a documented year |
| Ibis HD6 | XX AXS, $11,000, 33.8 | XT with carbon wheels, $8,899, 32.8 | Replaced by a documented build |
| Pivot Firebird | Team XTR, $11,100, 33.6 | Pro XT/XTR Air, $8,199, 34.3 | Replaced by a documented build |
| Devinci Spartan HP | 2023, $7,299, 35.5 | 2022 GX, $6,149, 36.0 | Replaced by a documented build |
| Propain Tyee | CF Ultimate (carbon), $7,500, 33.9 | 6 AL Shred2 (alloy), $4,484, 35.8 | No "CF Ultimate" build was found |
| Sunn Radical Finest | $6,800, 36.6 | unchanged | Weight confirmed; price still unconfirmed |

### Other changes

- **Removed:** "Propain Tyee 6.1 AL Enduro" ($3,999, 34.2 lb). Both figures were from a review of the carbon Tyee 6.1 CF: a custom build's weight and the range's starting price.
- **Corrected (9):** Trek Slash XX (weight), Norco Sight C1, Commencal Meta SX (price), Nukeproof Mega 297 Pro, YT Capra (price), Scott Ransom, Rocky Mountain Altitude, Giant Reign Pro 0 (price, $8,800 to $12,500), Canyon Strive (weight).
- **Added (12):** seven from Loam Wolf's 2022 enduro shootout, Trek Slash X0, two Transitions, Devinci Spartan GX AXS, Santa Cruz Nomad.
- **Left out:** Loam Wolf's 2026 group test fitted its own tires, so its weights are not as sold. A Pivot Firebird Pro XO review bike had a wheel upgrade that may not be in the quoted price. Stumpjumper EVO, Offering, Spectral and Troy are filed as Trail here.

## DH update, 2026-12-25

Result: 25 bikes (15 carbon, 10 alloy). Each extra $1,000 buys 0.22 lb (95% interval -0.24 to 0.69), p = 0.33, R² 0.04: **not significant.** It was 0.54 lb, p = 0.015, on 23 bikes. Adding the S-Works Demo 11 alone turns it.

| Test | Bikes | lb per $1,000 | p |
|---|---|---|---|
| As on the chart | 25 | 0.22 | 0.33 |
| Without the Demo 11 | 24 | 0.50 | 0.023 |
| Demo 11 at Specialized's claimed 19 kg | 25 | 0.23 | 0.31 |
| Fully linked records only | 11 | 0.02 | 0.95 |
| Frame material held fixed | 25 | -0.02 | 0.95 |
| Carbon only | 15 | -0.10 | 0.76 |
| Alloy only | 10 | 0.29 | 0.53 |
| Gambler 900 Tuned at $7,999 and 34.5 lb (Pinkbike, as reported) | 25 | 0.12 | 0.60 |

| Call | What was done | What it costs |
|---|---|---|
| Demo 11 | Added beside the Demo Race. It passes the same rules as every other bike. | One flagship bike decides the verdict. |
| Gambler RC | Added. The 900 Tuned stays, as set by the owner. | Two Gambler builds, the two-per-family limit used elsewhere. |
| YT Tues Core 4 | Weight 38.1 to 36.7 lb, the magazine's weigh-in. | A weighed figure beside many claimed ones. |

- **Not changed:** Canyon Sender CFR Team (BikeRadar matches the chart). Giant Glory Advanced, Propain Rage, Nukeproof Dissent, Saracen Myst, Marin Quake and Giant Reign SX: no US price or no weight. Knolly Delirium Saint: Knolly lists $7,649 sold out with no weight.
- **Check by hand, then add:** Knolly Delirium Saint ($8,099, 38 lb) and Orbea Rallon DH ($8,299, 36.07 lb), both reported from Pinkbike.
- **About the Gemini report:** used for leads only. Its pasted copy lost the list of what it could not find.

## XC and DH

The XC rebuild and DH pass, with what was removed, added and left out, are written up in [REVIEW.md](REVIEW.md) section 2.

## Enduro: every record

| Bike | Year | Frame | Price (USD) | Price source | Weight (lb) | Weight source | Notes |
|---|---|---|---|---|---|---|---|
| Santa Cruz Megatower X0 AXS RSV | 2024 | carbon | $9,749 | [cycleworldbike.com](https://www.cycleworldbike.com/shop/santa-cruz-megatower-x0-axs-rsv-bike) | 34.9 | [cycleworldbike.com](https://www.cycleworldbike.com/shop/santa-cruz-megatower-x0-axs-rsv-bike) | Shop page states no model year. It lists SRAM Maven brakes, so it may be a later spec than 2024. Another shop ([redraven.bike](https://www.redraven.bike/product/santa-cruz-megatower-cc-x0-axs-rsv-457205-1.htm)) lists $9,399 with no weight. |
| Trek Slash 9.9 XX AXS T-Type | 2024 | carbon | $11,499 | [bikeradar.com](https://www.bikeradar.com/news/2024-trek-slash) | 34.2 | [teamcycles.com](https://www.teamcycles.com/bikes/mountain-bikes/trek-slash-99-xx-axs-t-type-gen-6-full-suspension-mountain-bike-in-daintree__31905) | Weight is a shop's claim: 15.50 kg, size M, with sealant, no tubes. |
| Specialized S-Works Enduro | 2020 | carbon | $9,750 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/specialized-s-works-enduro-first-ride-review) | 32.3 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/specialized-s-works-enduro-first-ride-review) | 14.67 kg. [MBR](https://www.mbr.co.uk/reviews/full-suspension-bikes/specialized-enduro-s-works-29-review) lists 14.59 kg but no US price. |
| Yeti SB160 XX T-Type | 2024 | carbon | $10,500 | [bikeexchange.com](https://www.bikeexchange.com/en-US/products/yeti_sb160_t_series_xx_t_type_2024) | 33.6 | [bikeexchange.com](https://www.bikeexchange.com/en-US/products/yeti_sb160_t_series_xx_t_type_2024) | XX build on alloy wheels; a dealer lists the carbon-wheel version at $12,400 ([worldwidecyclery.com](https://worldwidecyclery.com/products/yeti-sb160-turq-series-complete-bike-w-t4-sram-xx-t-type-axs-build-black)). Marketplace listing, shown out of stock. Weight printed as "33.58" with no unit; read as pounds. |
| Orbea Rallon M-LTD | 2022 | carbon | $10,999 | [theloamwolf.com](https://theloamwolf.com/reviews/bikes/2022-enduro-shootout-orbea-rallon/) | 31.3 | [enduro-mtb.com](https://enduro-mtb.com/en/new-2022-orbea-rallon-review/) | Two pages: US list price from one, 14.22 kg (size L) from a German magazine. |
| Canyon Strive CFR LTD | 2023 | carbon | $8,000 | none | 35.5 | [enduro-mtb.com](https://enduro-mtb.com/en/best-enduro-bike-canyon-strive-cfr-ltd/) | Weighed 16.1 kg, size M. US price unconfirmed (that page gives €6,999). |
| Ibis HD6 XT carbon wheels | 2024 | carbon | $8,899 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/ibis-hd6-xt-review) | 32.8 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/ibis-hd6-xt-review) | XT build with the $1,400 carbon wheel upgrade ($7,499 without, per [nsmb.com](https://nsmb.com/articles/introducing-the-ibis-hd6/)). 14.89 kg, size 2, no pedals. |
| Pivot Firebird Pro XT/XTR Air | 2025 | carbon | $8,199 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/pivot-firebird-pro-xt-xtr-air-review) | 34.3 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/pivot-firebird-pro-xt-xtr-air-review) | 15.58 kg, size L, no pedals. Other Firebird builds and years read ran 31.3 to 35.6 lb; this one was used because one page gives US price and weight for a named build with XTR parts. |
| Rocky Mountain Altitude C90 Rally | 2024 | carbon | $9,999 | [freehub.com](https://freehub.com/features/2024-rocky-mountain-altitude) | 33.9 | [jonnysprockets.au](https://www.jonnysprockets.au/products/2024-rocky-mountain-altitude-c90-29-green) | Two pages. Weight is an Australian shop's spec for the same XTR build. |
| Giant Reign Advanced Pro 0 | 2023 | carbon | $12,500 | [static.giant-bicycles.com](https://static.giant-bicycles.com/pdf/giant-reign-advanced-pro-0-en-us-3096.pdf) | 34.8 | none | Price from Giant's US spec sheet. Weight unconfirmed. |
| Norco Sight C1 | 2024 | carbon | $7,499 | [theloamwolf.com](https://theloamwolf.com/reviews/bikes/review-2024-norco-sight-c1/) | 36.0 | [theloamwolf.com](https://theloamwolf.com/reviews/bikes/review-2024-norco-sight-c1/) | Weighed, size S4. |
| Propain Tyee 6 AL Shred2 | 2024 | alloy | $4,484 | [theloamwolf.com](https://theloamwolf.com/reviews/bikes/review-propain-tyee-6-al-shred2-29/) | 35.8 | [theloamwolf.com](https://theloamwolf.com/reviews/bikes/review-propain-tyee-6-al-shred2-29/) | **Alloy.** Weighed. Year is the review's date. |
| YT Capra Core 5 | 2024 | carbon | $6,499 | [bikeperfect.com](https://www.bikeperfect.com/news/yt-industries-latest-capra-core-5-is-equipped-with-a-great-value-high-end-spec-for-fast-enduro-riding) | 34.6 | [bikeperfect.com](https://www.bikeperfect.com/news/yt-industries-latest-capra-core-5-is-equipped-with-a-great-value-high-end-spec-for-fast-enduro-riding) | 15.7 kg for the 29er; the mullet is 15.6 kg. |
| Commencal Meta SX V5 Signature | 2024 | alloy | $6,200 | [theloamwolf.com](https://theloamwolf.com/reviews/bikes/review-commencal-meta-sx-v5-signature/) | 36.4 | [theloamwolf.com](https://theloamwolf.com/reviews/bikes/review-commencal-meta-sx-v5-signature/) | Weighed. Review states no model year. |
| Scott Ransom 900 RC | 2024 | carbon | $9,999 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/scott-ransom-900-rc-first-ride-review) | 33.5 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/scott-ransom-900-rc-first-ride-review) | Weight is Scott's approximate claim (15.2 kg, size M), as quoted in a first ride. |
| Devinci Spartan HP GX | 2022 | carbon | $6,149 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/devinci-spartan-hp-gx-12s-review) | 36.0 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/devinci-spartan-hp-gx-12s-review) | 16.32 kg, size L, no pedals. |
| Sunn Radical Finest | 2025 | carbon | $6,800 | none | 36.6 | [flowmountainbike.com](https://flowmountainbike.com/tests/2025-sunn-radical-review/) | Weighed 16.6 kg (size M, Australian version). Sunn states 15.8 kg ([sunn.fr](https://www.sunn.fr/fr/radical-finest/), 34.8 lb); the weighed figure is used. No US price found; sunn.fr shows €5,632. |
| Nukeproof Mega 297 Pro | 2023 | alloy | $4,499 | [theloamwolf.com](https://theloamwolf.com/news/nukeproofs-2023-full-suspension-lineup/) | 35.3 | [bike-magazin.de](https://www.bike-magazin.de/en/enduro-bikes/enduro-test-2023-nukeproof-mega-297-pro/) | Weighed 16.01 kg, no pedals. |
| Marin Alpine Trail XR | 2025 | alloy | $4,699 | [alldaybike.com](https://alldaybike.com/2025-marin-alpine-trail-xr-mountain-bike) | 38.1 | [flowmountainbike.com](https://flowmountainbike.com/?p=207605) | Linked shop shows $4,700 before discount; $4,699 was seen on Marin's listing in search results only. |
| Canyon Torque 29 CF7 | 2022 | carbon | $4,399 | [theloamwolf.com](https://theloamwolf.com/2022/11/04/2022-enduro-shootout-canyon-torque-29/) | 34.3 | [theloamwolf.com](https://theloamwolf.com/2022/11/04/2022-enduro-shootout-canyon-torque-29/) | The review says $4,399 in its text and $4,499 in its summary box; $4,399 is used. |
| Cannondale Jekyll 1 | 2022 | carbon | $6,150 | [theloamwolf.com](https://theloamwolf.com/2022/11/03/2022-enduro-shootout-cannondale-jekyll/) | 35.6 | [theloamwolf.com](https://theloamwolf.com/2022/11/03/2022-enduro-shootout-cannondale-jekyll/) | 2022 shootout: price as tested, weighed. |
| Canfield Lithium | 2022 | alloy | $6,099 | [theloamwolf.com](https://theloamwolf.com/2022/11/02/2022-enduro-shootout-canfield-lithium-review/) | 33.7 | [theloamwolf.com](https://theloamwolf.com/2022/11/02/2022-enduro-shootout-canfield-lithium-review/) | Test build: "starting at $5,799 ($6,099 as tested)". |
| Fezzari La Sal Peak | 2022 | carbon | $8,084 | [theloamwolf.com](https://theloamwolf.com/2022/11/07/2022-enduro-shootout-fezzari-la-sal-peak/) | 33.4 | [theloamwolf.com](https://theloamwolf.com/2022/11/07/2022-enduro-shootout-fezzari-la-sal-peak/) | Test build, price as tested. |
| Fuji Auric LT 1.5 | 2022 | alloy | $3,499 | [theloamwolf.com](https://theloamwolf.com/2022/11/08/2022-enduro-shootout-fuji-auric-lt/) | 37.6 | [theloamwolf.com](https://theloamwolf.com/2022/11/08/2022-enduro-shootout-fuji-auric-lt/) | 2022 shootout: price as tested, weighed. |
| Norco Range C1 | 2022 | carbon | $9,699 | [theloamwolf.com](https://theloamwolf.com/2022/11/09/2022-enduro-shootout-norco-range/) | 37.8 | [theloamwolf.com](https://theloamwolf.com/2022/11/09/2022-enduro-shootout-norco-range/) | 2022 shootout: price as tested, weighed. |
| Orbea Rallon (test build) | 2022 | carbon | $7,999 | [theloamwolf.com](https://theloamwolf.com/2022/11/10/2022-enduro-shootout-orbea-rallon/) | 32.5 | [theloamwolf.com](https://theloamwolf.com/2022/11/10/2022-enduro-shootout-orbea-rallon/) | Test build; trim not named. |
| Trek Slash 9.9 X0 AXS T-Type | 2024 | carbon | $9,399 | [bikeradar.com](https://www.bikeradar.com/news/2024-trek-slash) | 34.6 | [enduro-mtb.com](https://enduro-mtb.com/en/trek-slash-9-9-2024-xo-axs-review/) | Two pages: launch price, and a magazine's 15.7 kg (size L). |
| Transition Spire Carbon Eagle 90 | 2026 | carbon | $7,699 | [transitionbikes.com](https://www.transitionbikes.com/Bikes/Spire) | 34.9 | [transitionbikes.com](https://www.transitionbikes.com/Bikes/Spire) | List price; the page showed it marked down. Maker's weight, size M. No model year stated. |
| Transition Patrol Alloy Eagle 90 | 2026 | alloy | $5,299 | [transitionbikes.com](https://www.transitionbikes.com/Bikes/Patrol) | 36.6 | [transitionbikes.com](https://www.transitionbikes.com/Bikes/Patrol) | Maker's weight, size M. No model year stated. |
| Devinci Spartan GX AXS | 2026 | alloy | $5,999 | [devinci.com](https://www.devinci.com/en/bikes/mountain/spartan-gx-axs-12s-deep-olive/) | 38.1 | [freehub.com](https://freehub.com/reviews/devinci-spartan) | Maker's price; weight measured by Freehub. |
| Santa Cruz Nomad GX AXS | 2026 | carbon | $7,300 | [freehub.com](https://freehub.com/reviews/santa-cruz-nomad) | 34.8 | [freehub.com](https://freehub.com/reviews/santa-cruz-nomad) | Weight measured. Year is the review's date (April 2026). |

## XC: every record

| Bike | Year | Frame | Price (USD) | Price source | Weight (lb) | Weight source | Notes |
|---|---|---|---|---|---|---|---|
| Specialized S-Works Epic 8 | 2024 | carbon | $14,500 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/specialized-s-works-epic-8-review) | 22.6 | [flowmountainbike.com](https://flowmountainbike.com/tests/2024-specialized-epic-8-review-s-works/) | 22.6 lb is the claimed 10.24 kg; the test bike weighed 10.32 kg (22.8 lb). |
| Trek Supercaliber SLR 9.9 XX AXS | 2024 | carbon | $11,700 | [bikeradar.com](https://www.bikeradar.com/news/2023-trek-supercaliber) | 20.8 | [bikeradar.com](https://www.bikeradar.com/news/2023-trek-supercaliber) |  |
| Cannondale Scalpel LAB71 | 2024 | carbon | $14,000 | [bikeradar.com](https://www.bikeradar.com/news/2024-cannondale-scalpel) | 22.9 | [bikeradar.com](https://www.bikeradar.com/news/2024-cannondale-scalpel) |  |
| Orbea Oiz M-LTD | 2023 | carbon | $10,499 | [road.cc](https://road.cc/offroad/content/news/orbea-launches-updated-oiz-a-cross-country-mountain-bike-built-to-fly-11131) | 22.0 | [flowmountainbike.com](https://flowmountainbike.com/post-all/orbea-oiz-2023/) | Claimed 9.98 kg including pedals. |
| Santa Cruz Blur XX AXS FA Race RSV | 2027 | carbon | $13,399 | [bikeradar.com](https://www.bikeradar.com/news/2026-santa-cruz-blur) | 25.2 | [bikeradar.com](https://www.bikeradar.com/news/2026-santa-cruz-blur) | BikeRadar's US price and 11.44 kg, which matches Santa Cruz's claim as reported by Bikepacking. Year from Flow's review of the 2027 Blur 5. |
| Pivot Mach 4 SL World Cup | 2023 | carbon | $10,999 | [bikepacking.com](https://bikepacking.com/news/2023-pivot-mach-4sl/) | 23.0 | [bikepacking.com](https://bikepacking.com/news/2023-pivot-mach-4sl/) | Claim of "as little as 23 pounds", size S. |
| BMC Fourstroke 01 LTD | 2024 | carbon | $13,499 | [bikeradar.com](https://www.bikeradar.com/news/2023-bmc-fourstroke) | 23.6 | [us.bmc-switzerland.com](https://us.bmc-switzerland.com/products/fourstroke-01-ltd-bikes-bmc-24-10503-003) |  |
| Mondraker F-Podium RR SL | 2026 | carbon | $12,999 | [mondraker.com](https://mondraker.com/us/en/f-podium-rr-sl1755174301) | 24.7 | [mondraker.com](https://mondraker.com/us/en/f-podium-rr-sl1755174301) | No model year stated; inferred from a size-guide file name. Size and pedals not stated. |
| Specialized Epic World Cup Pro | 2023 | carbon | $8,900 | [escapecollective.com](https://escapecollective.com/quick-look-specializeds-new-epic-world-cup/) | 22.8 | [bikearchive.org](https://bikearchive.org/bikes/specialized/epic-world-cup/2023/epic-world-cup-pro-2023-6921) | **Exception to the no-database rule:** weight from a spec database that copied Specialized's page. |
| YT Izzo Uncaged 7 | 2022 | carbon | $7,499 | [bikeperfect.com](https://www.bikeperfect.com/news/yt-goes-uncaged-with-latest-izzo-7) | 25.1 | [bikeperfect.com](https://www.bikeperfect.com/news/yt-goes-uncaged-with-latest-izzo-7) |  |
| Trek Supercaliber SL 9.6 | 2024 | carbon | $4,200 | [bikeradar.com](https://www.bikeradar.com/news/2023-trek-supercaliber) | 28.9 | [bikeradar.com](https://www.bikeradar.com/news/2023-trek-supercaliber) |  |
| Cannondale Scalpel 4 | 2024 | carbon | $4,000 | [bikeradar.com](https://www.bikeradar.com/news/2024-cannondale-scalpel) | 29.3 | [bikelive.com](https://www.bikelive.com/cannondale-scalpel-2024/) | Weight from a euro-price table, size M with inner tube. |
| Canyon Lux World Cup CF 9 | 2026 | carbon | $5,499 | [canyon.com](https://www.canyon.com/en-us/mountain-bikes/cross-country-bikes/lux/cfr/lux-world-cup-cf-9/4406.html) | 25.4 | [canyon.com](https://www.canyon.com/en-us/mountain-bikes/cross-country-bikes/lux/cfr/lux-world-cup-cf-9/4406.html) | List price; on sale at $5,099. Size M, no pedals. |
| Canyon Lux World Cup CFR X0 AXS | 2026 | carbon | $7,499 | [canyon.com](https://www.canyon.com/en-us/mountain-bikes/cross-country-bikes/lux/cfr/lux-world-cup-cfr-x0-axs/4408.html) | 24.2 | [canyon.com](https://www.canyon.com/en-us/mountain-bikes/cross-country-bikes/lux/cfr/lux-world-cup-cfr-x0-axs/4408.html) | Page says "Coming soon". Size M, no pedals. |
| Santa Cruz Blur X0 AXS RSV | 2025 | carbon | $9,349 | [santacruzbicycles.com](https://www.santacruzbicycles.com/products/blur-x-0-axs-rsv-2025) | 25.3 | [santacruzbicycles.com](https://www.santacruzbicycles.com/products/blur-x-0-axs-rsv-2025) | Current list price. Links not re-checked (site refuses automated reading). |
| Mondraker F-Podium R | 2026 | carbon | $6,999 | [mondraker.com](https://mondraker.com/us/en/f-podium-r1755174243) | 26.9 | [mondraker.com](https://mondraker.com/us/en/f-podium-r1755174243) | No model year stated. Size and pedals not stated. |
| Specialized Chisel FS Comp | 2025 | alloy | $3,400 | [bikepacking.com](https://bikepacking.com/news/2025-specialized-chisel-launch/) | 28.4 | [mbr.co.uk](https://mbr.co.uk/news/specialized-chisel-is-a-13kg-down-country-trail-bike-you-could-race-too-for-just-2000-439064) | Comp Shimano build, 12.87 kg. |
| Yeti ASR C2 90 | 2027 | carbon | $6,000 | [yeticycles.com](https://yeticycles.com/en-us/bikes/asr/kits) | 24.6 | [yeticycles.com](https://yeticycles.com/en-us/bikes/asr/kits) | Maker's list price and claimed weight. C-series frame. |
| Yeti ASR XTR Di2 | 2027 | carbon | $9,200 | [yeticycles.com](https://yeticycles.com/en-us/bikes/asr/kits) | 22.7 | [yeticycles.com](https://yeticycles.com/en-us/bikes/asr/kits) | Maker's list price and claimed weight. |
| Scott Spark RC Comp | 2027 | carbon | $4,500 | [dialedcyclinglab.com](https://dialedcyclinglab.com/products/scott-spark-rc-comp-bike-2027) | 28.4 | [dialedcyclinglab.com](https://dialedcyclinglab.com/products/scott-spark-rc-comp-bike-2027) | Shop page: list price and approximate weight, tubeless. |
| Scott Spark RC World Cup Evo | 2027 | carbon | $13,000 | [winterparkcycles.com](https://www.winterparkcycles.com/products/2027-scott-spark-rc-world-cup-evo-bike) | 23.2 | [winterparkcycles.com](https://www.winterparkcycles.com/products/2027-scott-spark-rc-world-cup-evo-bike) | Shop page: list price and approximate weight, tubeless, without the Save the Day kit. |
| Specialized Epic 9 Expert | 2027 | carbon | $7,500 | [incycle.com](https://www.incycle.com/products/epic-9-expert-4274033) | 24.1 | [incycle.com](https://www.incycle.com/products/epic-9-expert-4274033) | Shop page: list price (on sale at $6,749.99) and 24 lb 2.2 oz, the maker's size M figure. |
| Pivot Mach 4 SL Pro X0 | 2026 | carbon | $8,799 | [pivotcycles.com](https://www.pivotcycles.com/en-us/collections/mach-4-sl) | 26.5 | [nminus1bikes.substack.com](https://nminus1bikes.substack.com/p/pivot-mach-4-sl-mountain-bike-review) | Maker's list price. Weighed 12.00 kg, medium, no pedals, in James Huang's review. |

## Trail: every record

| Bike | Year | Frame | Price (USD) | Price source | Weight (lb) | Weight source | Notes |
|---|---|---|---|---|---|---|---|
| Specialized S-Works Stumpjumper 15 EVO | 2026 | carbon | $11,300 | [bicyclewarehouse.com](https://bicyclewarehouse.com/products/tumpjumper-15-s-works-di2-2026) | 30.7 | [bicyclewarehouse.com](https://bicyclewarehouse.com/products/tumpjumper-15-s-works-di2-2026) | Di2 build. List price; on sale at $9,499.99. 30 lb 11.6 oz. |
| Scott Genius ST | 2023 | carbon | $11,000 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/5-new-trail-mountain-bikes-2023-best/) | 30.1 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/5-new-trail-mountain-bikes-2023-best/) | Magazine test bike; the article names no build level. |
| Trek Fuel EX 9.9 XX1 AXS | 2023 | carbon | $10,750 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/5-new-trail-mountain-bikes-2023-best/) | 31.9 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/5-new-trail-mountain-bikes-2023-best/) | Magazine test bike, size large. |
| Yeti SB140 TLR T3 | 2023 | carbon | $10,200 | [enduro-mtb.com](https://enduro-mtb.com/en/yeti-sb140-tlr-t3-2023-review/) | 31.1 | [enduro-mtb.com](https://enduro-mtb.com/en/yeti-sb140-tlr-t3-2023-review/) | 14.1 kg is Yeti's figure, size XL. |
| Pivot Trail 429 Team XTR | 2022 | carbon | $9,799 | none | 28.5 | none | No readable page gives US price and weight for this build. |
| Santa Cruz Hightower C GX AXS Reserve | 2023 | carbon | $9,799 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/5-new-trail-mountain-bikes-2023-best/) | 32.4 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/5-new-trail-mountain-bikes-2023-best/) | Magazine test bike, size large. Same $9,799 at [theloamwolf.com](https://theloamwolf.com/2022/06/21/first-ride-the-new-santa-cruz-hightower/). |
| Orbea Occam M-LTD | 2023 | carbon | $9,599 | none | 28.2 | none | Found only euro prices, other builds or database figures. |
| Ibis Ripmo V3 GX AXS (carbon wheels) | 2025 | carbon | $9,199 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/trail-mountain-bike/ibis-ripmo-v3-gx-axs) | 31.8 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/trail-mountain-bike/ibis-ripmo-v3-gx-axs) | $9,199 is $7,799 plus the $1,400 carbon wheel upgrade, both stated in the review. Weighed 31 lb 12 oz, size XM, no pedals. |
| Evil The Offering LS X0 AXS | 2025 | carbon | $8,999 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/evil-offering-ls-x0-axs-t-type-review) | 31.3 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/evil-offering-ls-x0-axs-t-type-review) | Spec box says 14.2 kg, text says 14.6 kg. Year is the review's date. |
| Giant Trance X Adv Pro 29 0 | 2021 | carbon | $8,500 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/giant-trance-x-advanced-pro-29-0-review) | 29.9 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/giant-trance-x-advanced-pro-29-0-review) | 2021 launch bike, 13.54 kg. |
| Transition Smuggler Carbon XO AXS | 2023 | carbon | $8,499 | [evo.com](https://www.evo.com/mountain/transition-smuggler-carbon-xo-axs-complete-bike) | 30.4 | [evo.com](https://www.evo.com/mountain/transition-smuggler-carbon-xo-axs-complete-bike) | List price; on sale at $5,999. Size M. |
| Yeti SB140 LR T2 | 2023 | carbon | $7,700 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/trail-mountain-bike/yeti-sb140-lr-t2-turq) | 31.6 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/trail-mountain-bike/yeti-sb140-lr-t2-turq) | Weighed 31 lb 10 oz, large, no pedals. Gear Lab's roundup says 31 lb 14 oz. |
| Revel Rascal X0 | 2026 | carbon | $7,199 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/best-trail-bikes/) | 30.0 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/best-trail-bikes/) | Size L, carbon wheels. Year is the guide's test season. |
| Forbidden Druid 2 | 2025 | carbon | $7,099 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/best-trail-bikes/) | 32.4 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/best-trail-bikes/) | List price; on sale at $4,899. Size S2. Year inferred. |
| Trek Top Fuel 9.8 GX AXS | 2025 | carbon | $6,999 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/trail-mountain-bike/trek-top-fuel-9-8-gx-axs) | 29.6 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/trail-mountain-bike/trek-top-fuel-9-8-gx-axs) | Weighed 29 lb 9 oz, large, no pedals, alloy wheels. |
| Norco Optic C2 | 2024 | carbon | $6,999 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/trail-mountain-bike/norco-optic-c2) | 33.1 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/trail-mountain-bike/norco-optic-c2) | Weighed 33 lb 1 oz, size 3, no pedals. |
| Canyon Spectral 29 CFR | 2023 | carbon | $6,799 | [canyon.com](https://www.canyon.com/en-us/mountain-bikes/trail-bikes/spectral/29/spectral-29-cfr/3358.html) | 30.3 | [canyon.com](https://www.canyon.com/en-us/mountain-bikes/trail-bikes/spectral/29/spectral-29-cfr/3358.html) | Original price on Canyon's archive page; 30.34 lb. No model year stated. |
| Trek Fuel EX XT Di2 | 2026 | carbon | $6,500 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/best-trail-bikes/) | 32.1 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/best-trail-bikes/) | Size L. Year is the guide's. |
| Commencal Tempo LTD | 2026 | alloy | $6,200 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/best-trail-bikes/) | 31.1 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/best-trail-bikes/) | List price; on sale at $5,500. Size L. Year is the guide's. |
| Santa Cruz Hightower 90 | 2025 | carbon | $6,099 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/trail-mountain-bike/santa-cruz-hightower-90) | 34.1 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/trail-mountain-bike/santa-cruz-hightower-90) | Weighed 34 lb 2 oz, large, tubeless, no pedals. |
| Commencal Meta TR V4 Signature | 2023 | alloy | $5,600 | [commencal.com](https://www.commencal.com/us/en/bikes/bikes/trail/meta%20tr%20v4/BT2MTRSG4.html?lang=en_US) | 33.5 | [commencal.com](https://www.commencal.com/us/en/bikes/bikes/trail/meta%20tr%20v4/BT2MTRSG4.html?lang=en_US) | List price; on sale at $4,000. 15.2 kg, size S, no pedals. No model year stated. |
| Cannondale Habit Carbon LT 1 | 2025 | carbon | $5,550 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/best-trail-bikes/) | 31.4 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/best-trail-bikes/) | List price; on sale at $3,399. Size L. Year inferred. |
| Devinci Troy GX AXS (Gen 5) | 2025 | alloy | $5,549 | [freehub.com](https://freehub.com/reviews/devinci-troy) | 35.4 | [devinci.com](https://www.devinci.com/en/stories/product-launch/troy-2025/) | Launch price. Weight is Devinci's claim. |
| YT Jeffsy Core 4 | 2023 | carbon | $5,499 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/yt-jeffsy-core-4-first-ride-review) | 33.3 | [theloamwolf.com](https://theloamwolf.com/reviews/bikes/review-yt-industries-jeffsy-core-4/) | Claimed weight, size S. Mk III list price. |
| Specialized Stumpjumper 15 Comp Alloy | 2025 | alloy | $4,500 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/best-trail-bikes/) | 36.0 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/best-trail-bikes/) | List price; on sale at $4,000. Size S4. Year inferred. |
| Trek Top Fuel 8 | 2022 | alloy | $4,000 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/trek-top-fuel-8) | 32.6 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/trek-top-fuel-8) | 2022 test bike. 14.8 kg, size L, no pedals. |
| Norco Fluid FS A1 | 2023 | alloy | $3,999 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/5-new-trail-mountain-bikes-2023-best/) | 33.8 | [outsideonline.com](https://www.outsideonline.com/outdoor-gear/bikes-and-biking/5-new-trail-mountain-bikes-2023-best/) | Magazine test bike, size large. Alloy per [theloamwolf.com](https://theloamwolf.com/reviews/bikes/review-norco-fluid-fs-a1/). |
| Propain Tyee 6.1 AL Trail | 2026 | alloy | $3,799 | none | 32.9 | none | Maker's site refuses automated reading. [bikebiz.com](https://bikebiz.com/propain-launches-trail-version-of-the-tyee/) lists $3,299 for the cheapest alloy build; its 14.4 kg is the carbon bike, per [bike-magazin.de](https://www.bike-magazin.de/en/bicycles/mountain-bike/enduro-bikes/propain-tyee-trail-the-middle-way-is-the-best-way/). |
| Marin Rift Zone 2 | 2024 | alloy | $2,299 | [theloamwolf.com](https://theloamwolf.com/reviews/bikes/review-marin-rift-zone-2/) | 34.2 | [bike-magazin.de](https://www.bike-magazin.de/en/trail-bikes/marin-rift-zone-2-29-budget-fun-shootout-test-winner-cheap-all-mountain-for-2529-euros/) | Two pages: US price from a 2024 budget test, weight (15.5 kg, size L, no pedals) from a German test of the same 29er. |
| Norco Fluid FS 4 | 2023 | alloy | $1,899 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/budget-mountain-bike/norco-fluid-fs-4) | 36.1 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/budget-mountain-bike/norco-fluid-fs-4) | Weighed 36 lb 2 oz, XL, tubeless, no pedals. |
| Canyon Neuron 5 | 2023 | alloy | $1,799 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/budget-mountain-bike/canyon-neuron-5) | 33.6 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/budget-mountain-bike/canyon-neuron-5) | Weighed 33 lb 10 oz, large, tubeless, no pedals. |

## DH: every record

| Bike | Year | Frame | Price (USD) | Price source | Weight (lb) | Weight source | Notes |
|---|---|---|---|---|---|---|---|
| Santa Cruz V10 DH X01 | 2027 | carbon | $8,899 | [evo.com](https://www.evo.com/mountain-completes/santa-cruz-v10-8-cc-dh-x01-complete-bike) | 35.6 | [evo.com](https://www.evo.com/mountain-completes/santa-cruz-v10-8-cc-dh-x01-complete-bike) | Shop page: list price and size M weight, mixed wheels, for the 2027 V10 8 CC DH X01. |
| Trek Session 9 X01 | 2022 | alloy | $6,999 | [theloamwolf.com](https://theloamwolf.com/reviews/bikes/review-trek-session-9-x01-2022/) | 36.6 | [theloamwolf.com](https://theloamwolf.com/reviews/bikes/review-trek-session-9-x01-2022/) | Price and size R2 weight from The Loam Wolf's review of the 2022 bike. |
| Specialized Demo Race | 2023 | alloy | $7,100 | [incycle.com](https://www.incycle.com/products/2023-specialized-demo-race) | 37.3 | [bike-magazin.de](https://www.bike-magazin.de/fahrraeder/mountainbike/downhill-bikes-freeride-bikes/specialized-demo-race-im-test-loic-brunis-weltmeister-bike/) | Shop price $7,099.99. 16.9 kg without pedals, size S3, from BIKE's test; it sits in the maker-data block, so it may be a claim. |
| Specialized S-Works Demo 11 | 2026 | carbon | $11,000 | [theloamwolf.com](https://theloamwolf.com/news/specialized-launches-s-works-demo-11/) | 42.1 | [enduro-mtb.com](https://enduro-mtb.com/en/specialized-s-works-demo-11-review/) | Launch price from The Loam Wolf. 19.1 kg, size S5, from E-MOUNTAINBIKE's review, which does not say outright that it weighed it; Specialized claims about 19 kg in size S4. **This bike decides the DH verdict.** |
| Commencal Supreme DH V5 Signature | 2025 | alloy | $7,400 | [commencal.com](https://www.commencal.com/us/en/bikes/bikes/downhill/supreme%20dh%20v5/BT3SUPV5SG1M.html) | 39.9 | [commencal.com](https://www.commencal.com/us/en/bikes/bikes/downhill/supreme%20dh%20v5/BT3SUPV5SG1M.html) | Size S, no pedals. Year from the page's file name. |
| Canyon Sender CFR CLLCTV | 2027 | carbon | $7,799 | [canyon.com](https://www.canyon.com/en-us/mountain-bikes/downhill-bikes/sender/sender-cfr-cllctv/4447.html) | 41.0 | [canyon.com](https://www.canyon.com/en-us/mountain-bikes/downhill-bikes/sender/sender-cfr-cllctv/4447.html) | Maker's price and size M weight. Model year from the page's product data. |
| YT Tues Core 4 | 2024 | carbon | $5,999 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/yt-tues-core-4-review) | 36.7 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/yt-tues-core-4-review) | Price and weight from BikeRadar's review: weighed 16.63 kg, size L, no pedals. YT claims 16.1 kg for its smallest size. |
| Giant Glory Advanced | 2024 | carbon | $8,400 | [giant-bicycles.com](https://www.giant-bicycles.com/us/glory-advanced-2024) | 36.2 | [giant-bicycles.com](https://www.giant-bicycles.com/us/glory-advanced-2024) | Maker's list price and claimed weight, size S/M. |
| Intense M1 Pro | 2024 | alloy | $7,499 | [gohuckyourself.com](https://www.gohuckyourself.com/product/intense-cycles-m1-pro-alloy-15750.htm) | 38.5 | none | Weight unconfirmed (41.2 lb reported by Pinkbike, not readable here). |
| Norco Aurum HSP C1 | 2023 | carbon | $9,000 | none | 38.8 | none |  |
| GT Fury Team | 2022 | carbon | $6,800 | none | 38.6 | none |  |
| Scott Gambler 900 Tuned | 2022 | carbon | $9,599 | [incycle.com](https://www.incycle.com/products/scott-bike-gambler-900-tuned) | 33.5 | [eurekabike.com](https://eurekabike.com/listing/downhill-mtb-scott-gambler-900-tuned-2022) | **Set on the site owner's instruction.** $9,599 matches Incycle's regular price of $9,599.99 (sold out, no model year stated). The weight link is a database-type listing. |
| Scott Gambler RC | 2026 | carbon | $9,300 | [pedalpusherscyclery.com](https://www.pedalpusherscyclery.com/product/scott-gambler-rc-1249550-1.htm) | 37.1 | [tradeinn.com](https://www.tradeinn.com/bikeinn/en/scott-gambler-rc-29-27.5-xo1-dh-short-cage-7s-2026-mtb-bike/142585025/p) | Two shop pages: Pedal Pushers' list price of $9,299.99 (on closeout at $6,999) and Tradeinn's 16.84 kg for the 2026 build, method and size not stated. |
| Mondraker Summum Carbon RR MX | 2024 | carbon | $9,500 | none | 37.0 | none |  |
| Devinci Chainsaw DH | 2023 | alloy | $4,999 | [bikeradar.com](https://www.bikeradar.com/news/devinci-chainsaw-steve-smith/) | 38.3 | [devinci.com](https://www.devinci.com/en/bikes/mountain/chainsaw-dh-black-fuzzy/) | April 2023 launch price (the article's spec list also says $4,699; devinci.com later listed $4,499). Weight size M. |
| Propain Rage CF Highend | 2024 | carbon | $6,299 | none | 37.3 | none |  |
| Nukeproof Dissent 297 | 2023 | alloy | $6,499 | none | 37.3 | none |  |
| Pivot Phoenix Ride GX | 2026 | carbon | $7,899 | [pivotcycles.com](https://www.pivotcycles.com/en-us/bikes/phoenix) | 35.98 | [pivotcycles.com](https://www.pivotcycles.com/en-us/bikes/phoenix) | Pivot's price and complete weight, size S3. |
| Pivot Phoenix Pro Saint | 2026 | carbon | $9,499 | [pivotcycles.com](https://www.pivotcycles.com/en-us/bikes/phoenix) | 35.36 | [pivotcycles.com](https://www.pivotcycles.com/en-us/bikes/phoenix) | Pivot's price and complete weight, size S3. |
| Knolly Delirium Saint | 2025 | alloy | $8,099 | none | 38.0 | none |  |
| Transition TR11 | 2026 | alloy | $6,599 | [transitionbikes.com](https://www.transitionbikes.com/Bikes_TR11.cfm) | 39.4 | [transitionbikes.com](https://www.transitionbikes.com/Bikes_TR11.cfm) | Maker's weight, size M. Year from a file name. |
| Canyon Sender CFR Team | 2025 | carbon | $7,799 | [canyon.com](https://www.canyon.com/en-us/mountain-bikes/downhill-bikes/sender/sender-cfr-team/3655.html) | 39.5 | [canyon.com](https://www.canyon.com/en-us/mountain-bikes/downhill-bikes/sender/sender-cfr-team/3655.html) | List price; on sale at $6,999. |
| Mondraker Summum R | 2026 | alloy | $6,499 | [mondraker.com](https://mondraker.com/us/en/summum-r-quasar-blue) | 42.1 | [mondraker.com](https://mondraker.com/us/en/summum-r-quasar-blue) | Year from a file name. |
| Trek Session 8 | 2022 | alloy | $4,999 | [nsmb.com](https://nsmb.com/articles/new-2022-trek-session/) | 39.6 | [ambmag.com.au](https://www.ambmag.com.au/gallery/tested-2022-trek-session-8-567277/) | Launch price; weighed by a magazine, size R2, no pedals. |

## Full Power: every record

| Bike | Year | Frame | Price (USD) | Price source | Weight (lb) | Weight source | Notes |
|---|---|---|---|---|---|---|---|
| Specialized S-Works Turbo Levo 4 | 2025 | carbon | $13,499 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/specialized-s-works-turbo-levo-4-review) | 52.1 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/specialized-s-works-turbo-levo-4-review) | Price and weight from one review: 23.62 kg, size S3, no pedals. 840 Wh. |
| Trek Rail 9.9 XX1 AXS | 2022 | carbon | $13,550 | [electricbikereview.com](https://electricbikereview.com/trek/rail-9-9-xx1-axs/) | 52.6 | [electricbikereview.com](https://electricbikereview.com/trek/rail-9-9-xx1-axs/) | Weighed, size M, 750 Wh. Another magazine gives 22.2 kg (XL) and $13,799.99; not used, as this page pairs US price and weight for a named size. |
| Santa Cruz Vala X0 AXS RSV | 2025 | carbon | $11,499 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/santa-cruz-vala-cc-x0-axs-rsv-review) | 47.4 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/santa-cruz-vala-cc-x0-axs-rsv-review) | 21.51 kg, size L; a BikePerfect test agrees (21.6 kg). 600 Wh. |
| Yeti 160E T1 | 2022 | carbon | $12,700 | [theloamwolf.com](https://theloamwolf.com/emtb/review-yeti-160e-t1/) | 52.4 | [theloamwolf.com](https://theloamwolf.com/emtb/review-yeti-160e-t1/) | 630 Wh. **Weight may include control tires:** the same 52.4 lb appears on the site's shootout page, which fitted Schwalbes. That page lists $13,000. Dropping this bike does not change the verdict. |
| Orbea Wild M-LTD | 2025 | carbon | $11,999 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/orbea-wild-m-ltd-first-ride-review) | 47.8 | [bike-magazin.de](https://www.bike-magazin.de/en/enduro-bikes/orbea-wild-with-new-bosch-cx-motor-lighter-quieter-more-powerful-better-the-new-wild-in-review/) | Two pages: US price from a first ride, 21.7 kg (size L) from a German lab weigh-in. 600 Wh. |
| Canyon Spectral:ON CFR | 2022 | carbon | $10,150 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/canyon-spectralon-cfr-review) | 48.2 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/canyon-spectralon-cfr-review) | 21.87 kg, size L, no pedals. 900 Wh. |
| Cannondale Moterra SL 1 | 2024 | carbon | $8,750 | [bikeradar.com](https://www.bikeradar.com/news/cannondale-moterra-2024) | 43.4 | [bikeradar.com](https://www.bikeradar.com/news/cannondale-moterra-2024) | Moved from Lite: 85 Nm. Claimed 19.7 kg. 601 Wh. BikeRadar calls it mid-weight. |
| Giant Trance X Advanced E+ Elite 0 | 2024 | carbon | $13,500 | [giant-bicycles.com](https://www.giant-bicycles.com/us/trance-x-advanced-eplus-elite-0) | 42.4 | [giant-bicycles.com](https://www.giant-bicycles.com/us/trance-x-advanced-eplus-elite-0) | Giant's figure, 19.24 kg in size S. 400 Wh battery, 85 Nm. Lightest bike in the set. |
| Pivot Shuttle LT Team XX | 2026 | carbon | $14,999 | [freehub.com](https://freehub.com/reviews/2026-pivot-shuttle-lt) | 52.0 | [freehub.com](https://freehub.com/reviews/2026-pivot-shuttle-lt) | Weight stated by Freehub. 800 Wh. BikeRadar's review calls it a 25 kg bike (55 lb). |
| Rocky Mountain Altitude Powerplay C90 Rally | 2024 | carbon | $11,399 | [bikes.com](https://bikes.com/en-intl/products/altitude-pp-c90-24) | 52.6 | [bikes.com](https://bikes.com/en-intl/products/altitude-pp-c90-24) | Maker's page, international store in US dollars: list price and claimed weight. 108 Nm. 720 Wh. |
| Commencal Meta Power SX Signature | 2024 | alloy | $8,000 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/commencal-meta-power-sx-bosch-signature-review) | 54.6 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/commencal-meta-power-sx-bosch-signature-review) | 24.76 kg, size L. 625 Wh. |
| YT Decoy MX Core 5 | 2024 | carbon | $8,499 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/yt-decoy-mx-core-5) | 53.8 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/yt-decoy-mx-core-5) | 24.39 kg, size XL, so on the heavy side for the model. 720 Wh. |
| Mondraker Crafty Carbon RR | 2025 | carbon | $9,499 | [mondraker.com](https://mondraker.com/us/en/crafty-carbon-rr-1748416661) | 53.8 | [mondraker.com](https://mondraker.com/us/en/crafty-carbon-rr-1748416661) | Maker's page, 800 Wh. BikeRadar (2024) listed $7,999 and 24.4 kg. |
| Devinci E-Troy GX LTD | 2023 | alloy | $7,999 | [theloamwolf.com](https://theloamwolf.com/emtb/review-devinci-e-troy-gx-ltd-emtb/) | 54.3 | [theloamwolf.com](https://theloamwolf.com/emtb/review-devinci-e-troy-gx-ltd-emtb/) | Claimed, size M. 625 Wh. Devinci's launch page gives the same figure as the range's "from" weight. |
| Norco Sight VLT CX C2 | 2025 | carbon | $7,999 | [evo.com](https://www.evo.com/mountain/norco-sight-vlt-cx-c2-e-bike) | 49.0 | [evo.com](https://www.evo.com/mountain/norco-sight-vlt-cx-c2-e-bike) | Shop page: 49 lb (22.2 kg), size S3. 800 Wh. |
| Ibis Oso GX AXS | 2025 | carbon | $5,999 | [theloamwolf.com](https://theloamwolf.com/news/the-new-ibis-oso-1-1/) | 53.6 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/electric-mountain-bike/ibis-oso-1-1) | Two pages: launch price, and a 53.57 lb weigh-in from Outdoor Gear Lab, which lists $6,449. 750 Wh. |
| Nukeproof Megawatt Carbon RS | 2024 | carbon | $10,899 | [theloamwolf.com](https://theloamwolf.com/news/first-ride-release-nukeproof-megawatt-carbon/) | 52.9 | [ebike-mtb.com](https://ebike-mtb.com/en/nukeproof-megawatt-carbon-rs-2024-review/) | Stands in for the alloy Megawatt Elite. Price from the launch release; 24 kg, size L, from E-MOUNTAINBIKE, which does not say how it was taken. 90 Nm. 720 Wh. |
| Whyte E-180 RSX | 2024 | alloy | $9,500 | none | 57.5 | [whytebikes.com](https://whytebikes.com/products/e-180-rsx) | Maker's 26.1 kg, size M. Maker's page shows £5,499 only, so the US price here has no source. 85 Nm. 750 Wh. |
| Propain Ekano AL Trail | 2026 | alloy | $5,599 | [theloamwolf.com](https://theloamwolf.com/news/propain-launches-the-ekano-3-al/) | 48.7 | none | **Alloy.** Price is the Trail's starting price from the launch article (the old $5,799 is the Enduro's). No source read for the weight. Avinox motor, 110 to 150 Nm. |
| Commencal Meta Power SX Ride | 2023 | alloy | $5,500 | [commencal.com](https://www.commencal.com/us/en/commencal-meta-power-sx-bosch-ride-light-orange/23METAPWRIBS.html) | 55.1 | [commencal.com](https://www.commencal.com/us/en/commencal-meta-power-sx-bosch-ride-light-orange/23METAPWRIBS.html) | List price; on sale at $4,900. 25 kg, size S, no pedals. 625 Wh. Year from the product code. |
| Santa Cruz Vala R | 2025 | carbon | $7,299 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/electric-mountain-bike/santa-cruz-vala-r) | 50.1 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/electric-mountain-bike/santa-cruz-vala-r) | Weighed, size L. 600 Wh. The reviewer later rode it on carbon wheels; the weight is taken as stock. |
| Specialized Turbo Levo 4 Comp | 2025 | carbon | $9,199 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/electric-mountain-bike/specialized-turbo-levo-4-comp) | 53.3 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/electric-mountain-bike/specialized-turbo-levo-4-comp) | Size S4. 840 Wh. The page also prints 53.35 lb. |
| Amflow PL Carbon Pro | 2025 | carbon | $10,199 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/electric-mountain-bike/amflow-pl-carbon-pro) | 44.5 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/electric-mountain-bike/amflow-pl-carbon-pro) | Weighed 44.53 lb, no pedals. 800 Wh. Gear Lab's roundup says 44 lb 6 oz. |
| Amflow PX Carbon Pro | 2026 | carbon | $10,199 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/electric-mountain-bike/amflow-px-carbon-pro) | 46.3 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/electric-mountain-bike/amflow-px-carbon-pro) | No pedals. 700 Wh. |
| Marin Alpine Trail E2 | 2024 | alloy | $6,599 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/marin-alpine-trail-e2-bosch-review) | 60.7 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/marin-alpine-trail-e2-bosch-review) | 27.55 kg, size L. 750 Wh. Heaviest bike in the set. |
| Marin Alpine Trail E XR | 2026 | alloy | $8,999 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/marin-alpine-trail-e-xr) | 55.5 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/marin-alpine-trail-e-xr) | 25.18 kg, size M. 800 Wh. |
| Yeti LTe T4 | 2026 | carbon | $14,900 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/yeti-lte-t4-review) | 52.4 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/yeti-lte-t4-review) | 23.76 kg, size M. 800 Wh. |
| Aventon Current EXP | 2026 | carbon | $5,999 | [outdoorgearlab.com](https://www.outdoorgearlab.com/topics/biking/best-electric-mountain-bike) | 52.4 | [outdoorgearlab.com](https://www.outdoorgearlab.com/topics/biking/best-electric-mountain-bike) | Carbon front triangle. 52 lb 6 oz, size L; a chart on the same page says 52.47. 800 Wh. |
| Aventon Current ADV | 2026 | alloy | $3,999 | [outdoorgearlab.com](https://www.outdoorgearlab.com/topics/biking/best-electric-mountain-bike) | 57.4 | [outdoorgearlab.com](https://www.outdoorgearlab.com/topics/biking/best-electric-mountain-bike) | Alloy. 57 lb 7 oz, size L. 800 Wh. |

## Lite eMTB: every record

| Bike | Year | Frame | Price (USD) | Price source | Weight (lb) | Weight source | Notes |
|---|---|---|---|---|---|---|---|
| Specialized S-Works Turbo Levo SL | 2023 | carbon | $14,000 | [bikeradar.com](https://www.bikeradar.com/news/2023-specialized-turbo-levo-sl-ii) | 39.0 | [bikeradar.com](https://www.bikeradar.com/news/2023-specialized-turbo-levo-sl-ii) | Weighed, size S4, no pedals. 320 Wh. |
| Trek Fuel EXe 9.9 XX1 AXS | 2023 | carbon | $13,999 | [theloamwolf.com](https://theloamwolf.com/emtb/2023-ebike-light-roundup-testing-the-best-sl-emtbs/) | 41.7 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/mountain-bikes/full-suspension-mountain-bikes/trek-fuel-exe-9-9-xx1-axs-first-ride-review) | Two pages: price from a 2023 roundup, 18.9 kg weighed by BikeRadar, no pedals. 360 Wh. |
| Santa Cruz Heckler SL S | 2024 | carbon | $8,699 | [bikeperfect.com](https://www.bikeperfect.com/reviews/santa-cruz-heckler-sl-review) | 42.8 | [bikeperfect.com](https://www.bikeperfect.com/reviews/santa-cruz-heckler-sl-review) | 19.4 kg, size L. |
| Orbea Rise M-LTD | 2023 | carbon | $11,499 | [bikeradar.com](https://www.bikeradar.com/news/2023-orbea-rise) | 35.1 | [bikeradar.com](https://www.bikeradar.com/news/2023-orbea-rise) | Claimed 15.9 kg, size L, 360 Wh. |
| Pivot Shuttle SL World Cup XTR | 2023 | carbon | $11,999 | [theloamwolf.com](https://theloamwolf.com/news/first-ride-report-pivot-shuttle-sl/) | 36.25 | [theloamwolf.com](https://theloamwolf.com/news/first-ride-report-pivot-shuttle-sl/) | Pivot's figure, size M. |
| Scott Lumen eRide 900 SL | 2023 | carbon | $15,999 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/scott-lumen-eride-900-sl-first-ride-review) | 34.2 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/scott-lumen-eride-900-sl-first-ride-review) | Claimed 15.5 kg, size L, on BikeRadar's page. 360 Wh. |
| Mondraker Neat RR SL | 2024 | carbon | $14,399 | [mondraker.com](https://mondraker.com/us/en/neat-rr-sl1718266804) | 40.3 | [mondraker.com](https://mondraker.com/us/en/neat-rr-sl1718266804) | Maker's current page; it states no model year. BikeRadar (2023) listed $15,699 and 17.9 kg claimed. |
| Canyon Neuron:ONfly CF 7 | 2024 | carbon | $5,499 | [theloamwolf.com](https://theloamwolf.com/emtb/review-canyon-neurononfly/) | 44.1 | [theloamwolf.com](https://theloamwolf.com/emtb/review-canyon-neurononfly/) | Weighed "as stock", size L. The only build sold in the US at launch. 400 Wh. |
| Canyon Spectral:ONfly CF 8 | 2024 | carbon | $5,999 | [theloamwolf.com](https://theloamwolf.com/news/canyon-launches-new-lightweight-e-mtb-the-spectralonfly/) | 41.2 | [emtb-test.com](https://emtb-test.com/en/e-bike-review/canyon-spectral-onfly-review/) | Two pages: US launch price, 18.7 kg weighed by emtb-test.com (size L, no pedals, tubeless). 360 Wh. |
| Canyon Spectral:ONfly CF CLLCTV | 2024 | carbon | $7,499 | [theloamwolf.com](https://theloamwolf.com/news/canyon-launches-new-lightweight-e-mtb-the-spectralonfly/) | 43.0 | [canyon.com](https://www.canyon.com/en-nl/electric-bikes/electric-mountain-bikes/spectral-on/spectral-on-fly/spectral-onfly-cf-cllctv/3535.html) | Two pages: US launch price, Canyon's 19.5 kg (size M), from its Netherlands page. 360 Wh. |
| Norco Fluid VLT C1 130 | 2024 | carbon | $11,499 | [theloamwolf.com](https://theloamwolf.com/emtb/review-2024-norco-fluid-carbon-vlt/) | 39.9 | [electricbikereport.com](https://electricbikereport.com/norco-fluid-vlt-review/) | Two pages: price from Loam Wolf, 39.9 lb tested by Electric Bike Report; ebike-mtb.com gives 18.1 kg (size S4). Loam Wolf's 40 lb is not used (tires were swapped). 400 Wh. |
| Santa Cruz Heckler SL X0 AXS RSV | 2024 | carbon | $11,699 | [cripplecreekbc.com](https://cripplecreekbc.com/products/sc-24-heckler-sl-1-cc-mx-x0-axs-rsv-bike) | 42.3 | [bike-x.de](https://www.bike-x.de/mtb/tests/santa-cruz-heckler-im-test/) | Two pages: a shop's list price (shown marked down), 19.2 kg from a German test that does not say how it was taken. 430 Wh. |
| Devinci E-Troy Lite GX AXS | 2024 | alloy | $7,999 | [devinci.com](https://www.devinci.com/en/bikes-2024/e-mountain-2024/e-troylite-gx-axs-12s-al13/) | 44.2 | [nsmb.com](https://nsmb.com/articles/devinci-e-troy-lite-gx-axs/) | **Alloy.** Two pages: Devinci's 2024 price, NSMB's 44.2 lb weigh-in. Devinci claims 19.5 kg (43.0 lb), size M; Loam Wolf gave $7,399 at launch. 400 Wh. |
| Devinci E-Troy Lite NX 12S | 2024 | alloy | $5,499 | [evo.com](https://www.evo.com/products/217084-devinci-e-troy-lite-nx-12s-e-mountain-bike-2024) | 45.2 | [evo.com](https://www.evo.com/products/217084-devinci-e-troy-lite-nx-12s-e-mountain-bike-2024) | **Alloy.** A shop page: list price (shown on sale at $4,399.20) and 20.5 kg, size M, from its size table, which does not say if it was weighed. 400 Wh. |
| Trek Fuel EXe 8 Alloy GX AXS | 2024 | alloy | $7,399 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/electric-mountain-bike/trek-fuel-exe-8-gx-axs-transmission) | 45.2 | [outdoorgearlab.com](https://www.outdoorgearlab.com/reviews/biking/electric-mountain-bike/trek-fuel-exe-8-gx-axs-transmission) | Weighed 45.19 lb, size L. The reviewers also tried a 160 mm fork and do not say which was fitted when weighed. 360 Wh. |
| Specialized Turbo Levo SL Comp Alloy | 2025 | alloy | $7,000 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/specialized-turbo-levo-sl-ii-comp-alloy-review) | 44.3 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/specialized-turbo-levo-sl-ii-comp-alloy-review) | **Alloy.** Weighed, size S4, no pedals. 320 Wh. Model year not stated; year is the review's. |
| Marin Rift Zone EL XR | 2025 | alloy | $6,999 | [bikeradar.com](https://www.bikeradar.com/news/marin-rift-zone-el) | 46.3 | [bike-magazin.de](https://www.bike-magazin.de/en/all-mountain-bikes/marin-rift-zone-el-2025-on-test-first-review-of-the-californian-light-e-bike-made-from-aluminium/) | **Alloy.** Two pages: price from BikeRadar, 20.98 kg (size L) measured by BIKE magazine. BikeRadar prints 21.39 kg. 400 Wh. |
| YT Decoy SN 29 Core 4 | 2025 | carbon | $8,999 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/yt-decoy-sn-29-review) | 42.8 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/yt-decoy-sn-29-review) | 19.4 kg. 480 Wh. |
| YT Decoy SN MX Core 4 | 2024 | carbon | $8,499 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/maxs-yt-decoy-sn-mx-core-4-long-term-review) | 45.4 | [bikeradar.com](https://www.bikeradar.com/reviews/bikes/electric-bikes/maxs-yt-decoy-sn-mx-core-4-long-term-review) | 20.6 kg. 430 Wh. |
| Rocky Mountain Instinct Powerplay SL Carbon 70 | 2025 | carbon | $9,700 | [nsmb.com](https://nsmb.com/articles/2025-rocky-mountain-instinct-powerplay-sl/) | 44.8 | [ebike-mtb.com](https://ebike-mtb.com/en/rocky-mountain-instinct-powerplay-sl-2025-test/) | Two pages: US price from NSMB, 20.3 kg (size L) from ebike-mtb.com's test. 65 Nm, 480 Wh. |
| Rocky Mountain Instinct Powerplay SL Alloy 30 | 2025 | alloy | $5,499 | [bikes.com](https://bikes.com/products/instinct-pp-sl-a30-25) | 49.2 | [ebike-mtb.com](https://ebike-mtb.com/en/rocky-mountain-instinct-powerplay-sl-2025-test/) | Maker's regular price (on sale at $4,129). 22.3 kg, size L, from the model list in ebike-mtb.com's test; method not stated. 75 Nm (the review says 65). 480 Wh. |
| Commencal T.E.M.P.O. Power Essential | 2025 | alloy | $5,400 | [commencal.com](https://www.commencal.com/us/en/bikes/e-bikes/trail/t.e.m.p.o.%20power/BT4TEMPWEUS1L.html?lang=en_US) | 45.0 | [commencal.com](https://www.commencal.com/us/en/bikes/e-bikes/trail/t.e.m.p.o.%20power/BT4TEMPWEUS1L.html?lang=en_US) | **Alloy.** Maker's figure, size S, no pedals. 400 Wh. |
| Commencal T.E.M.P.O. Power Signature AXS | 2025 | alloy | $8,000 | [commencal.com](https://www.commencal.com/us/en/commencal-t-e-m-p-o-power-signature-high-performance-e-bike/BT4TEMPWSGUS1M.html?lang=en_US) | 44.75 | [commencal.com](https://www.commencal.com/us/en/commencal-t-e-m-p-o-power-signature-high-performance-e-bike/BT4TEMPWSGUS1M.html?lang=en_US) | **Alloy.** Maker's figure, size S, no pedals. 400 Wh. |
| Commencal Meta Power SX 400 Essential | 2025 | alloy | $6,500 | [commencal.com](https://www.commencal.com/us/en/commencal-meta-power-sx-400-essential-glittery-black-usa/BT4MSXPWV5EUS1L.html?lang=en_US) | 48.5 | [commencal.com](https://www.commencal.com/us/en/commencal-meta-power-sx-400-essential-glittery-black-usa/BT4MSXPWV5EUS1L.html?lang=en_US) | **Alloy.** List price; on sale at $5,300. Maker's minimum weight, size S, no pedals. Bosch SX. |
| Commencal Meta Power SX 400 Signature AXS | 2025 | alloy | $8,500 | [commencal.com](https://www.commencal.com/us/en/ebike-enduro-commencal-meta-power-sx-400-signature-glittery-white-us/BT4MSXPWV5SGUS1M.html?lang=en_US) | 48.3 | [commencal.com](https://www.commencal.com/us/en/ebike-enduro-commencal-meta-power-sx-400-signature-glittery-white-us/BT4MSXPWV5SGUS1M.html?lang=en_US) | **Alloy.** List price; on sale at $7,400. Maker's minimum weight, size S, no pedals. Bosch SX. |
| Transition Relay PNW Alloy Eagle 90 | 2025 | alloy | $7,899 | [transitionbikes.com](https://www.transitionbikes.com/Bikes/Relay) | 49.9 | [transitionbikes.com](https://www.transitionbikes.com/Bikes/Relay) | **Alloy.** List price; on sale at $4,999. Maker's weight, size MD, with battery. No model year stated. 430 Wh. |
| Transition Relay Carbon Eagle 90 | 2025 | carbon | $9,199 | [transitionbikes.com](https://www.transitionbikes.com/Bikes/Relay) | 43.1 | [transitionbikes.com](https://www.transitionbikes.com/Bikes/Relay) | List price; on sale at $5,999. Maker's weight, size MD, with battery. No model year stated. 430 Wh. |
| Yeti MTe 90 Factory | 2027 | carbon | $10,400 | [yeticycles.com](https://yeticycles.com/en-us/bikes/mte/kits) | 44.31 | [yeticycles.com](https://yeticycles.com/en-us/bikes/mte/kits) | Maker's list price and claimed weight; size and pedals not stated. 580 Wh. The Loam Wolf got 46 lb on its test tires. |
| Yeti MTe X0 AXS | 2027 | carbon | $12,600 | [yeticycles.com](https://yeticycles.com/en-us/bikes/mte/kits) | 43.17 | [yeticycles.com](https://yeticycles.com/en-us/bikes/mte/kits) | Maker's list price and claimed weight; size and pedals not stated. 580 Wh. |
