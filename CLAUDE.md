# SO Contribution Dashboard

## What this is
Live dashboard for WeMAL technician SO contribution stats, pulled straight from a Google Sheet and hosted as a static site on GitHub Pages. Two sections — individual contribution (top) and group contribution (bottom) — each sorted highest to lowest, each toggleable between bar chart and ranked table.

Built July 2026, replacing a manual screenshot/export-from-Sheets workflow.

## Files
- `index.html` — the entire app. Single file, no build step, no backend, no dependency except Chart.js (loaded from cdnjs at runtime).

## Data source
- Google Sheet, published to web. Publish key is baked into `index.html` as `PUB_KEY`:
  `2PACX-1vTxTi4jJQmXHlV7tG71ROZ_eXwnSUKU5oxOQ0YMQdRcXnTYrTk--TvbW9JkeMDZR_nAQECsSsqShTtH`
- One tab per month, named like `so july`, `so august` (in practice the sheet's actual tab names have a `FOR BAR CHART` suffix, e.g. `SO AUGUST FOR BAR CHART` — auto-detection matches on month name/abbreviation being *contained* in the tab name, so the suffix doesn't break matching). Tab in use as of 2026-08-04: `so august`, gid `986560890` — stored as `DEFAULT_GID`, the fallback if tab auto-detection ever fails.
- Columns (sheet letters vs. 0-indexed `COL` constant in code):

  | Sheet col | Code index | Contains |
  |---|---|---|
  | M | 12 | Technician name |
  | N | 13 | SO count — group contribution |
  | O | 14 | SO count — individual contribution |

  **2026-11-09: N and O are no longer read.** The dashboard now computes both counts itself from the job rows: col E (index 4, technicians on the SO, comma-separated) and col F (index 5, technicians per SO), via `JOB_COL`. Group = number of SOs whose col-E cell contains the roster name (case-insensitive substring, same as the sheet's own formulas — reproduces Jun–Sep sheet totals exactly). Individual = sum of 1/n per SO, with n from col F, or the name count when F is blank. Column M is still read for the roster. Reason: the sheet's N/O formula ranges kept drifting. On November, 6 rows inserted directly under the header pushed the range start down to ~row 9, so Noel and 8 others were undercounted. On October, the individual formula range stopped around row 135 and missed the W-series jobs. Side effect: dashboard numbers can differ from the sheet's N/O when those formulas are wrong. That's intended.

  **Who's listed (2026-11-10):** roster = column M names, plus any name on a job row (col E) that no roster name covers (auto-added). Names in `HIDE_NAMES` (currently DANNY, ADAM, ALEX, ALEXSON, MARSEILLE, JAREO, MACK, PIERRE, EMMA, DAYANG, IZAH; from the staff list's red/pink "left" rows) are never shown; edit that constant to hide or unhide people. Known col-E typos are mapped to the right nickname by `NAME_FIXES` (MATYHEW→MATHEW, GARYY→GARRY, KUANG→KWANG); any new typo shows up as its own entry until added there or fixed in the sheet. Tags in parentheses (`POH(MANAGER)`, `ADAM(INTERN)`) are stripped, and duplicate column-M names are merged.

  **Total tab (2026-12-23):** `TOTAL FROM 13 JUNE - ONGOING` has no job rows, only the sheet's summary formulas. Choosing it in the dropdown sums every month tab with the same counting (`fetchEntries`), so it will differ slightly from the sheet's own totals wherever those formulas are off.

  The sheet also has an "SO value by individual contribution" column — not used here; this dashboard is counts only.

  **2026-07-09:** shifted one column right (was L/M/N = 11/12/13) after someone inserted a column ahead of the technician block on the `so july` tab. If the dashboard shows "couldn't load data" again but the sheet is confirmed still published and the CSV endpoint returns data, check for this first — fetch the raw CSV and diff actual column contents against `COL` before assuming a publish/connectivity issue.
- Visit counter: separate Google Sheet `so-dashboard-counter` (count lives in A1, owned
  by ianpuang48@gmail.com) with a bound Apps Script web app. Its `/exec` URL is baked into `index.html` as `COUNTER_URL`
  ("" disables the counter). One increment per page load; on any fetch failure the
  footer line stays hidden and the dashboard is unaffected.

## How the live part works
1. On load and every `REFRESH_SECONDS` (60s), fetches `.../pub?gid=<gid>&output=csv`.
2. Tab auto-detection: scrapes the `.../pubhtml` sheet-switcher menu for `{gid, name}` pairs, matches the current month's name/abbreviation against tab names, and switches automatically. Re-scans every 6 hours so a wall/kiosk display rolls into next month's tab on its own — no manual edit needed at month-end.
3. If scraping fails (CORS, Google changes markup), falls back to `DEFAULT_GID`. Update that constant manually as an interim fix if auto-detection ever misbehaves.

   **2026-08-04:** Google changed the `pubhtml` sheet-switcher markup from `<div id="sheet-button-N"><a>Name</a></div>` elements to a JS array (`items.push({name: "...", pageUrl: "...gid=N"})`). The old regex matched zero tabs against the new markup, so auto-detection had been silently falling back to `DEFAULT_GID` (stuck on `so july`) for an unknown period — the dashboard looked "not updating" for August but the real symptom was that the month dropdown never appeared at all. Fixed by adding a second regex for the new format (tried first, old format kept as fallback in `loadTabs()`). If tab auto-detection breaks again, fetch `.../pubhtml` raw and check what shape the tab list is in before assuming it's the same bug — Google may change the markup again.
4. A month dropdown appears whenever more than one tab is detected, for browsing past months.

## Locked-in design decisions
(from a mockup shown inline and approved before building — don't flip these without a reason)
- Individual contribution chart sits **above** group contribution, not the reverse.
- Both lists sorted descending by value, always.
- Chart ↔ table toggle is per-section, not one global toggle.
- Top 3 non-zero entries are visually emphasized (darker bar, bold table row).
- Individual table shows zero as "–" (matches the sheet's own convention); group table shows "0".

## Known constraints
- Sheet must stay **published to web** — unpublishing silently breaks the fetch (page then shows an amber "connection issue" pill and keeps displaying last-good data rather than going blank).
- ~5 minute lag between a sheet edit and it showing here — Google's republish cadence for published sheets, not adjustable from this side.
- Published sheet + public GitHub Pages repo means anyone with the URL can read it. It's staff performance data — keep the link internal.

## Deployment (GitHub Pages)
```bash
mkdir so-dashboard && cd so-dashboard
mv ~/Downloads/index.html .
git init && git add . && git commit -m "SO dashboard"
gh repo create so-dashboard --public --source=. --push
gh api repos/{owner}/so-dashboard/pages -f 'source[branch]=main' -f 'source[path]=/'
```
Live at `https://<user>.github.io/so-dashboard/` a minute or two after Pages is enabled.

## Quick edits for future sessions
- Refresh cadence → `REFRESH_SECONDS` near the top of the `<script>`.
- Sheet's column layout changes → update the `COL` constant.
- New month → add a sheet tab named `so <month>`; no code change needed as long as it's under the same publish key. If it doesn't auto-pick-up, check/update `DEFAULT_GID`.
- Counter broken or sheet deleted → set `COUNTER_URL` to `""` to hide it, or redeploy the
  Apps Script and paste the new `/exec` URL.
