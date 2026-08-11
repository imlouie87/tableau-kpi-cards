# KPI Cards — a Tableau dashboard extension

A configurable KPI card strip. One card per dimension member, each with its own
threshold bands, a trend sparkline, a prior-period delta, and click-to-filter
back into the dashboard.

Built because a native equivalent takes six worksheets, four layout containers,
and a pile of table calcs — and still can't give MRI a different SLA than X-Ray.

## What it does

- **Per-member thresholds.** Global default bands, overridden per member. MRI can be
  "good under 10 days" while X-Ray is "good under 2", on the same strip.
- **Per-member direction.** Lower-is-better and higher-is-better cards can coexist.
  Delta colour follows the direction, not the sign.
- **Threshold rail.** The bar on the left of each card is scaled to *that card's* bands,
  with hairlines marking its cutoffs — so colour tells you the band and position tells
  you how far into it you are.
- **Trend + delta.** Latest period against the average of the prior N.
- **Click to filter.** A card applies a filter to every worksheet carrying the split field.
  Click again to clear.
- **Honest empty states.** Members with no rows render as "No data", not `NaN`.

## Files

```
manifest.trex     drop this into a dashboard
index.html        the extension
configure.html    the configure dialog
icon.png          128×128 source for the manifest icon
lib/              Extensions API library (not included — see below)
```

## Setup

**1. Add the API library.** Download `tableau.extensions.1.latest.min.js` from the
[tableau/extensions-api](https://github.com/tableau/extensions-api) repo (`lib/` folder)
and place it at `lib/tableau.extensions.1.latest.min.js`. It is deliberately not vendored
here so you control the version.

**2. Host the folder.** Push to a repo and enable GitHub Pages (Settings → Pages → deploy
from branch, root). Confirm `https://<user>.github.io/<repo>/index.html` loads in a browser
first — a blank page here means a blank object in Tableau.

**3. Point the manifest at it.** Edit `<source-location><url>` in `manifest.trex` to your
Pages URL, and update the `<author>` block. Both `index.html` and `configure.html` must sit
at that same path, since the dialog is opened by relative URL.

**4. Add to a dashboard.** Objects → Extension → drag onto the dashboard → *Access Local
Extensions* → choose `manifest.trex`. Allow it when prompted, then open the object menu →
Configure.

### Hosting on Tableau Server or Cloud

This is a network-enabled extension, so the domain has to be allowlisted by an admin:
Settings → Extensions → add `https://<user>.github.io` as an allowed extension. Without
that, the object shows as blocked for everyone but the author. Worth starting that
conversation early — in a regulated environment the approval usually takes longer than
the build.

## Configuring

**Data** — source worksheet, measure, aggregation, split-by dimension, optional trend date,
and how many prior periods the delta compares against.

**Thresholds** — default bands at the top, then a row per member. Unchecked rows show the
inherited values greyed out rather than hiding them, so nobody has to guess what a card is
using. Members filtered out of the current view still appear, marked *not in view*, and
their thresholds are preserved.

**Display** — number format, decimals, unit label, density, sort order, and toggles for the
sparkline, target line, rail, custom badge, and value colouring.

**Interaction** — click-to-filter on or off.

## Settings storage

Everything is stored under a single settings key, `kpiCardsConfig`, as JSON:

```json
{
  "worksheet": "Modality Wait Detail",
  "measure": "AGG(Days to Next Avail)",
  "category": "Modality",
  "dateField": "Appt Snapshot Date",
  "agg": "median",
  "comparePeriods": 4,
  "defaults": { "dir": "lower", "good": 7, "warn": 14 },
  "overrides": {
    "MRI":         { "dir": "lower", "good": 10, "warn": 21 },
    "X-Ray":       { "dir": "lower", "good": 2,  "warn": 4  },
    "Mammography": { "dir": "lower", "good": 14, "warn": 30 }
  }
}
```

One key, not a key per member — Tableau settings are a flat string map, and member names
with spaces, commas, or slashes make a mess of key-per-member schemes.

## Notes from building this

- **Use the paged reader.** `getSummaryDataReaderAsync` + `getPageAsync`, and always
  `releaseAsync()` in a `finally`. The older `getSummaryDataAsync` truncates wide marks
  tables without telling you.
- **`saveAsync()` must resolve before the parent re-reads.** Settings written in the dialog
  don't exist upstream until it does. The dialog closes only after the promise settles.
- **Closing the dialog with the X throws.** Check for
  `err.errorCode === tableau.ErrorCodes.DialogClosedByUser` and treat it as normal.
- **Fields must be in the viz.** If the measure or date isn't on Rows, Columns, or a marks
  card, it won't appear in the summary data. Put it on Detail.
- **`applyFilterAsync` throws on worksheets without the field.** Expected — apply to all
  and swallow those rejections individually.
- **Orphaned overrides.** Don't prune override keys for members missing from the current
  data. A user filters to one site, saves, and silently loses the rest of their config.

## Requirements

Extensions API 1.10+ (Tableau 2021.4 or later). Desktop, Server, and Cloud.

## License

MIT.
