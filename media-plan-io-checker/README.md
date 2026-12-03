# Media plan vs IO checker

A single-page tool for ad ops. It compares a media plan with an insertion order (IO) and checks placement names against a DCM / Campaign Manager 360 naming convention.

Files are read inside your browser. Nothing is uploaded.

## How to use it

1. Open `index.html` in Chrome, Edge or Safari. Double-clicking the file works; it needs an internet connection the first time so it can load its spreadsheet libraries.
2. Drop your **media plan** into the left box and your **IO** into the right box (`.xlsx`, `.xlsm`, `.xls` or `.csv`).
3. Results appear straight away:
   - **Reconciliation table.** Every placement is marked *Match*, *Differences*, *In plan only* or *In IO only*. Red cells show the plan value crossed out and the IO value in red, with the size of the difference.
   - **Naming convention table.** Every name that breaks your rule, with the reason and a suggested corrected name.
4. Click **Download Excel report** to get a colour-coded workbook with *Summary*, *Reconciliation* and *Naming* tabs.

## What it checks

| Check | Detail |
|---|---|
| Matching | By placement ID when both files have one, otherwise by placement name. Names that are almost the same (typos) are paired and flagged. |
| Fields compared | Placement ID, site/publisher, start and end date, cost model, rate, impressions/units, cost, ad size |
| Tolerances | Adjustable for rate (±), cost (±) and impressions (±%) |
| Formatting differences ignored | `$12,000.00` = `12000`, `300 x 250` = `300x250`, `3/1/2027` = `2027-03-01` = an Excel date, `NYTimes.com` = `nytimes.com` |
| Math check | In each file, rate × impressions ÷ 1,000 (CPM) or rate × units (CPC, CPV and similar) should equal cost |
| Sanity checks | End date before start date; the same placement listed twice |
| Naming | Number of parts, separator, no spaces, allowed values (for example tactic = `PROS, RTG, CTX`), date format, `WxH` size, digits, or a custom regex pattern |
| Name vs columns | A part linked to a column must agree with it. For example, the size in the name must equal the ad size column, and the date in the name must equal the start date. |

## Setting it up for your files

- **Columns** are detected from the header names (for example "Line Item", "Net Rate", "Flight Start"). Title rows above the header are skipped automatically. If a column is wrong, change it under *Columns and matching*. Your choice is remembered for files with the same headers.
- **Naming rules**: paste a real placement name into *Build the rules from an example name*, then rename each part, set allowed values and link parts to columns. Use *Test a name* to try the rule on a single name.
- **Sharing settings with your team**: under *Save or share these settings*, click *Copy settings*. On another computer, paste the text into the same box and click *Load pasted settings*.

## Samples

`samples/sample-media-plan.xlsx` and `samples/sample-io.xlsx` are fictional files with deliberate errors: a rate change, an impressions change, a shortened flight, a typo in a name, a placement missing from each side, a cost that doesn't add up, and several naming mistakes.
