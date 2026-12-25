# CLAUDE.md

A single-file MTB weight-vs-price scatterplot for Post Millennium Renaissance. `index.html` holds the markup, CSS, JavaScript and data. GitHub Pages serves it from `main`, and `pmr-website/mtb-weight-price/index.html` iframes it.

## Rules

- One file. No build step, `package.json`, libraries or CDN links. It must run when opened from disk; network requests are optional and fail quietly.
- Never invent or estimate bike data. Add or change a record only from a source you read, name the source, and say what you couldn't confirm.
- `main` is production: pushing or merging there publishes. Don't do either unless asked.
- Explain changes for a non-programmer and name the tradeoff. Edits are often made in GitHub's web editor, so when handing over code give the whole file, not a fragment.
- Ask before restructuring.
- Don't delete a comment you don't understand. Several record traps.
- Follow the PMR build standard (skill `pmr-build-standard`, if available). Known gaps are listed in `REVIEW.md` §6; don't fix them as a side effect of another task.

## Before starting

Read `REVIEW.md`: it lists open bugs and doubtful records as of 2026-12-22. Delete entries as you fix them. Check open pull requests and unmerged branches for work already done.

## Map of index.html

Search for these labels. Line numbers drift.

| Label | Holds |
|---|---|
| `THEMES (4)` | CSS theme tokens |
| `   CONFIG` | exchange-rate fetch and fallback |
| `   MATERIALS` | frame materials and `DATA_AS_OF` |
| `   DATA —` | the `DATA` object |
| `   COMPARISON VIEW ("All six")` | tab id, line colors, explanatory text |
| `SESSION-ONLY BIKE STATE` | visitor edits |
| `   DATA VALIDATION` | load-time sanity checks |
| `SIGNIFICANCE TEST` | p-value math, `linReg`, headline helpers (`weightPerSpend`), leave-one-out check (`verdictFlips`) |
| `DESKTOP_W`, `sizeChart` | chart size; the phone layout below 600 px |
| `COMPARISON VIEW RENDER` | All-six chart, table and sentences |
| `ADJUSTMENT TABLE` | bike table and sorting |
| `UI WIRING` | tabs, toggles, shimmer, add-bike form |
| `POINT HOVER` | tooltips |
| `SHAREABLE VIEW` | URL hash and saved settings |
| `EXPORTS:` | PNG, SVG, CSV, copy link |
| `VIDEO MODE` | the 16:9 recording stage: its own SVG, steps and keys |

## Adding things

- **Bike:** one line in `DATA`: `name`, `year`, `price` (USD), `lbs`, `mat` (`"carbon"` or `"alloy"`, main frame only). Optional `priceSrc` and `lbsSrc`: the full https link of a page you read that shows that exact figure; leave it out otherwise. A bike missing either link is drawn hollow and not counted; add `unverified: true` to do the same for a bike whose link isn't good enough. Then update the counts in `README.md`, the bike's row in `SOURCES.md` (with any judgement call) and run the check below. `DATA_AS_OF` dates the whole set: move it on a refresh, and ask before moving it for a few additions.
- **Category:** a `DATA` key; a `CATEGORY_COLORS` entry; a `--cat-*` color in both the Fort William and Val di Sole CSS blocks; reword the sentences that say "six".
- **Theme:** a CSS block with the full token set (see the header comment) and a `data-theme-btn` button in `#themeToggle`. Check text contrast on both `--panel` and `--bg`.
- **Frame material:** a `MATERIALS` key. `renderMatStats()` handles exactly two.
- **Category, also:** a `VIDEO_NAMES` entry.
- **Sortable column or shimmer group:** `SORT_COLUMNS` or `SHIMMER_GROUPS`.

## Invariants and traps

- `DATA` is never mutated. Visitor state lives in `bikeSession` (a WeakMap) and `userBikes`.
- Unverified bikes (`isUnverified`, search "HOLLOW DOTS") are drawn hollow and left out of every computed figure, in the category tabs, All six, video mode and the CSV's `counted_in_fit` column (owner, 2026-12-24). Any new figure must leave them out too.
- A bike the visitor adds joins the fit line and the averages. That is intended (owner, 2026-12-22); don't "fix" it.
- `"All six"` is `COMPARE_ID`, deliberately not a `DATA` key.
- After touching `logGamma`, `betaContinuedFraction` or `incompleteBeta`, run the check. A wrong p-value looks plausible on screen.
- Visitor text goes through `textContent`, never `innerHTML`. `fitStats` uses `innerHTML`, so escape any literal `<` there.
- The default theme's CSS block comes first and owns `:root`, because `:root` and `[data-theme]` have equal specificity.
- Theme buttons use `data-theme-btn`, not `data-theme`: a `[data-theme="…"]` selector would paint each button in its own theme.
- Lead with what $1,000 buys, not a cost per pound. 1 / (slope of weight on price) inflates the price of a pound when R² is low.
- A change to chart layout has two sizes to check: phone (`compactChart`) and desktop. Exports always use desktop. Video mode draws its own SVG, so a change to what the chart says may need making there too.
- Exports must disclose visitor edits. A new way for visitors to change the data needs counting in `viewerEditsNote()`.
- An exported SVG has no stylesheet. Give chart elements their colors as attributes, not CSS classes.
- The page runs cross-origin in an iframe. Keep the `try/catch` around `localStorage` and `history`; clipboard and downloads can be blocked. Links that leave the tool need `target="_top"`, or they open inside the frame.
- `DEFAULT_URL_STATE.cat` must equal the initial `state.category`.
- Renaming the storage keys `pmr_wvp_prefs` or `pmr_fx_chf` drops visitors' saved settings.
- `SHIMMER_DURATION_MS` must not be shorter than the 1.6 s CSS animation.

## Checks

After any data or statistics change, run this from the repo root:

```bash
node - <<'EOF'
const src = require('fs').readFileSync('index.html', 'utf8');
const DATA = eval('(' + src.split('const DATA = ')[1].split('\n};')[0] + '\n})');
eval(src.slice(src.indexOf('/** Natural log of the gamma function'), src.indexOf('/* ---------- significance thresholds')));
console.log('p-check:', [[2.228,10],[2.086,20],[3.169,10],[0,10]].map(([t,df]) => tTestPValue(t,df).toFixed(4)).join(' '));
const fit = a => linReg(a.map(b => ({ x: b.price / 1000, y: b.lbs })));
for (const [cat, all] of Object.entries(DATA)) {
  const a = all.filter(b => b.priceSrc && b.lbsSrc && !b.unverified);   // what the page counts
  const r = fit(a), count = m => a.filter(b => b.mat === m).length;
  const flips = a.filter((_, i) => (fit(a.filter((_, j) => j !== i)).p < 0.05) !== (r.p < 0.05)).map(b => b.name);
  console.log(`${cat}: n=${a.length} of ${all.length} (${count('carbon')}C/${count('alloy')}Al) lb saved per $1k=${(-r.slope).toFixed(2)} p=${r.p.toFixed(3)}` +
    (flips.length ? ` | verdict flips without: ${flips.join('; ')}` : ''));
}
EOF
```

The first line must read `p-check: 0.0500 0.0500 0.0100 1.0000`. Tell the user about any category whose verdict flips without one bike.

For visual changes, also open the page and check: no console errors, a 390 px-wide window, all four themes, the All-six tab, Save PNG, and `#video=1` (step through it, remove a bike, press S).
