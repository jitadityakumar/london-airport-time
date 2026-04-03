# London Airport Time — Project Context

## Project Goal
Visualize personal arrival records at London airports as a self-contained single page app that can be hosted on GitHub Pages.

## Key Decisions
- **Page title:** "London Airport Time" — covers full time from landing to exit (immigration + bags), not just immigration
- **Frontend:** Single `index.html` file (no server, no build tools)
- **Charting library:** Plotly.js (loaded via CDN)
- **Data:** Embedded directly as a JavaScript variable inside the HTML file
- **Hosting:** GitHub Pages (static, accessible from anywhere)

## System Info
- OS: Ubuntu 24.04.4 LTS
- Machine: Intel i5-7500T, 7.6 GB RAM, 233 GB disk

## Files
- `data.txt` — original raw data file (space-separated, inconsistent formatting)
- `data.csv` — normalised CSV with columns: id, date, airport, terminal, flight, airline, landed, exited, wait_minutes
- `index.html` — the complete single-page app (self-contained, ready for GitHub Pages)

## Data
- 44 arrivals across LHR (T2, T3, T4), LGW, LCY, and STN
- Date range: 2017–2026, with a notable gap during COVID (2019–2021)
- Key metric: **time to exit airport** = exited − landed (covers immigration + baggage)

## Data Format (original data.txt)
- Flat text file, space-separated
- Fields (in order):
  1. Row number
  2. Date (DD/MM/YY or DD/MM/YYYY)
  3. Terminal (T2, T3, T4) OR airport code (LCY, LGW, STN) — if terminal only, airport is LHR
  4. Flight number (2-letter airline code + number, sometimes with a space)
  5. Landing time (HH:MM)
  6. Exit time (HH:MM)

## Current State of index.html
The page includes:
- **Filter bar** — dropdowns for Airport, Terminal (auto-disables for non-LHR), and Airline, plus a Reset button
- **4 stat cards** — total arrivals, average wait, longest wait, shortest wait (all update with filters)
- **Timeline scatter chart** — all arrivals over time, colour-coded by airport/terminal
- **Average wait by year** bar chart
- **Average wait by airport/terminal** bar chart
- **Full data table** — colour-coded wait pills (green ≤35 min, yellow ≤65 min, red >65 min)
- All charts and stats react live to filter changes
- **Mobile responsive** — works well on phone browsers (≤600px breakpoint)
  - Filter bar stacks vertically with full-width selects
  - Table scrolls horizontally
  - Chart heights shrink on mobile (240px/190px vs 380px/280px on desktop)
  - Charts re-render on device rotation/resize

## Next Steps
- [ ] Test locally in browser
- [ ] Push to GitHub and enable GitHub Pages

## Notes
- Data is a single dataset — no dynamic fetching needed
- Must work as a fully offline/self-contained file
- Terminal filter is disabled when a non-LHR airport is selected
