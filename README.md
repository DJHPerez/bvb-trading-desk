# BVB Trading Desk

An equity-research-style look at Borussia Dortmund's player-trading business model, using eleven years of audited financial statements (FY2013/14 – FY2024/25).

**Status:** in progress. Part of a broader finance portfolio project.

## The question

BVB is the only publicly traded club in the Bundesliga, which means the romantic story its fans tell — *develop talent, sell to a super-club, reinvest, repeat* — is one of the few football narratives that can actually be audited. This project asks how well the model actually works. When Dortmund sells a Dembélé, a Pulisic, a Sancho, a Bellingham, what happens to operating revenue, wage bill, squad book value, and league finish in the two seasons that follow? Is reinvestment successful, or is each sale a small step backward that takes eighteen months to recover from? And is the gap to Bayern closing, widening, or stable?

## The approach

All financial data is sourced from Borussia Dortmund GmbH & Co. KGaA's audited annual reports (English versions, with German as the legally authoritative original). Sporting data (league finish, UCL stage, transfer activity) is cross-referenced across Transfermarkt and Wikipedia.

Analysis is in Python (pandas, matplotlib). The final output is an interactive web page suitable for hosting on GitHub Pages.

## Repo structure

```
bvb-trading-desk/
├── data/           # raw data template (xlsx), any cleaned CSV exports
├── notebooks/      # exploratory Python analysis
├── site/           # final web page (HTML + interactive charts)
├── docs/           # methodology notes, field guides, the final write-up
├── README.md       # you are here
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Getting started

```bash
python -m venv venv
source venv/bin/activate        # on Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Data sources

- **Primary:** BVB GmbH & Co. KGaA annual reports
  - Recent (2017/18 onward): https://report.bvb.de/annual-report/YYYY-YYYY/
  - Archive: https://aktie.bvb.de/en/publications/annual-reports-2
- **Sporting results & transfers:** Transfermarkt, Wikipedia (cross-referenced)
- **Share price history:** Yahoo Finance (BVB.DE)

## Methodology notes

- BVB's fiscal year runs July–June, matching the football season. "FY2013/14" refers to the 2013/14 Bundesliga season.
- All € figures in the data template are in thousands, matching BVB's reporting unit.
- The English annual reports are translations; the German versions are legally authoritative. Any material ambiguities are cross-checked against the German originals and flagged in the source notes.
- Segment naming has drifted slightly over the window (e.g. "Conference/catering" is sometimes folded into "Other"). The data template preserves the canonical structure and leaves unmapped rows blank rather than zero-filling.

## Author

Diego Hernandez Perez — Finance graduate (University of Nebraska–Lincoln), CFA Level I candidate, currently a Fund Accountant I at Ultimus Fund Solutions.

## License

See [LICENSE](LICENSE). Code is MIT-licensed. Written analysis and charts are © Diego Hernandez Perez, all rights reserved.
