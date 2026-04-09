# Evening 1 Field Guide — How to fill the data template

You are going to open eleven BVB annual reports and pull roughly 25 numbers from each. This document tells you exactly where to look so you're not hunting.

## Where the reports live
- **2017/18 through 2024/25**: full HTML micro-sites at `https://report.bvb.de/annual-report/YYYY-YYYY/`. Navigate via the left sidebar — the relevant pages are under **Group Management Report** and **Consolidated Financial Statements**.
- **2013/14 through 2016/17**: legacy PDFs. Start at the archive index page, download the PDF, and use Ctrl-F.

## The canonical order of operations for a single report
Do these five lookups per year, in this order. It'll take 15–20 minutes once you get the rhythm.

### 1. Segment revenue breakdown → fills rows Matchday through Transfer deals
Look in the **Group Management Report → Position of the Company → Results of Operations** (or similar wording — exact section names drift across years). There will be a table titled something like "Revenue by segment" or "Development of revenue." In recent reports it looks roughly like:

| Segment | This year | Prior year |
|---|---|---|
| Matchday | xx,xxx | xx,xxx |
| TV marketing | xx,xxx | xx,xxx |
| Advertising | xx,xxx | xx,xxx |
| Merchandising | xx,xxx | xx,xxx |
| Conference/catering | xx,xxx | xx,xxx |
| Transfer deals | xx,xxx | xx,xxx |
| **Total** | xxx,xxx | xxx,xxx |

Copy each line into the Data sheet as a blue number. Confirm the total matches what they report — if your hand-entered segments don't sum to within ~1% of the reported total, something's off; re-check before moving on.

### 2. Consolidated income statement → fills Personnel, Materials, EBITDA, EBIT, Net result
**Consolidated Financial Statements → Consolidated Income Statement.** Single page, standard format. You want:
- Personnel expenses (one line)
- Cost of materials (one line)
- Other operating expenses (one line)
- Amortisation / depreciation — usually split into player registrations vs. other, sometimes only as a total (if only a total, leave the "D&A other" row blank and note it on the Sources sheet)
- EBITDA, EBIT, consolidated net profit for the year — check these against the "five-year comparison" table if the report has one, they should match exactly

### 3. Notes to the consolidated financial statements → Intangible assets
This is where you'll get the player registration book value. Look for **Notes → Intangible assets** or **Notes → Non-current assets.** The note discloses gross value, amortisation, net carrying amount, and usually a sub-line specifically for player registrations. Grab:
- Intangible assets total (net)
- Player registrations (net) if disclosed
- Additions during the year → goes to "CapEx: player registrations (additions)" on your Data sheet

### 4. Balance sheet top lines → Equity, cash, loans
**Consolidated Financial Statements → Consolidated Statement of Financial Position.** One row each: total equity, cash and cash equivalents, loans (may be split into current and non-current — sum them). Equity ratio is usually narrated in the management report's "Analysis of Capital Structure" section, quote it directly.

### 5. Cash flow statement → CFO, PP&E CapEx, FCF
**Consolidated Statement of Cash Flows.** Pull cash flow from operating activities. For PP&E capex, look in the investing section for "investments in property, plant and equipment." Free cash flow is usually disclosed explicitly in the management report — search the PDF for "free cash flow."

## Sporting sheet (10 minutes total for all 11 seasons)
Don't do this per-year, do it in one sitting at the end. Open Wikipedia's "Borussia Dortmund [season]" pages and fill:
- Bundesliga position, points, goals for, goals against
- UCL/UEL stage — use the numeric scale in the template (Group=1, R16=2, QF=3, SF=4, Final=5, Winner=6, None=0)
- DFB-Pokal stage
- Head coach at end of season
- Notable departures (the big sale of that summer window) and arrivals (the marquee signing)

Cross-reference the notable departures against the Transfermarkt departures page for that season — the summer window straddles two fiscal years, so "departed in summer 2023" goes on the row for BVB's FY2022/23 (fiscal year ending June 2023, if the deal closed before June 30) OR FY2023/24 (if it closed in July/August, which most big transfers do). When in doubt, match it to whichever annual report narrated the transfer — if Bellingham is discussed in the 2023/24 report (as we already saw he is), he's a 2023/24 row.

## When to stop and ask
If something's weird, flag it in the Notes column on the Sources sheet rather than fudging. Examples of weird:
- Segment naming changes (e.g. "Conference/catering" becomes "Other")
- Big restatement of a prior year's figures
- A line item you can't find anywhere
- Numbers that don't reconcile within the report itself

I'd rather you leave a cell blank with a note than guess. The data's the foundation of the whole piece.

## What happens after Evening 1
Once the Data and Sporting sheets are filled:
- I'll write the Python script that loads the spreadsheet and produces exploratory charts — we'll look at them together and see which hypotheses from the original outline actually survive the data
- We'll pick the three or four charts that tell the strongest story
- Those become the interactive charts on the web page
- Then we write the prose around the charts, not the other way around
