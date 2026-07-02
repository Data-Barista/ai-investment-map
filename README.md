# AI Investment Map

An executive dashboard that answers three questions a board actually asks: how much have we spent on AI, is it working, and where are decisions needed?

It renders a bank's entire AI portfolio (~130 initiatives) as an interactive treemap. Tile size is cumulative spend, tile color is ROI health, and a timeline scrubber replays 37 months of portfolio history, from 20 founding initiatives through today and out to projected end of 2027. The map physically grows as the portfolio grows.

## Key features

- **Timeline scrubber (37 months).** Drag through Dec 2024 to Dec 2027, or press play. Months past "now" render as projections: dashed borders, dimmed viewport, so actuals and forecast never blur together.
- **Three-level org drill-down.** Firm (every initiative), business unit (7 tiles), and division (51 tiles nested inside BU regions). Click any tile to drill in, ESC to back out, breadcrumbs throughout.
- **Six-status ROI color system.** Three production states (performing, under-performing, non-performing) and three building states (on track, at risk, distressed, with diagonal stripes). One glance tells you what is healthy, what is burning capital, and what has stalled.
- **Capital at Risk "hot seat" mode.** One click dims everything except the problem tiles.
- **Initiative lifecycle panel.** Click any initiative for a cumulative spend-vs-benefit chart with go-live, break-even, and "now" markers, plus ROI, budget deviation, and milestone data.
- **Semantic zoom.** Tiles show more detail as you zoom: dots at low zoom, names at medium, full ROI and budget detail up close.

## The treemap is hand-rolled

No chart library. The squarified treemap layout (`tmLayout()`) is implemented from scratch: sort by value, recursively split the rectangle, minimize aspect ratios so tiles stay readable. That decision made everything else possible, including nested BU regions, drill-down transitions, semantic zoom, and a map that rescales smoothly as the timeline moves. Total: one ~2,900-line React component with no runtime dependencies beyond React itself.

## Stack

- React 19 (hooks only, single component)
- Vite 7
- Tailwind CSS 4
- No chart, state, or utility libraries

## Quickstart

```bash
npm install
npm run dev
```

Then open the printed localhost URL. `npm run build` produces a production bundle.

## Data

All data is procedurally generated, synthetic demo data for **Northwind Capital, a fictional global bank**. The org chart (7 business units, 51 divisions), every initiative, and every dollar figure are invented, produced by a seeded random generator so the portfolio is deterministic across reloads. No real company's data or org structure is represented.

## Design documentation

The product and design rationale live in two specs, written as part of the design process:

- [`UXSpec.md`](UXSpec.md): information architecture, navigation model, interaction flows, and design principles
- [`AI-Portfolio-Heatmap-Visual-Spec.md`](AI-Portfolio-Heatmap-Visual-Spec.md): the full visual encoding system, covering layout, color, typography, zoom tiers, and the boardroom question each encoding answers

## License

MIT
