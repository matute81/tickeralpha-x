# Week ahead — 2026-12-24

Session date (America/New_York): 2026-12-24
FMP brief: `data/2026-12-24-week-ahead.json`

---

## No earnings slots after Dec. 22 in feed

**Status:** ready
**Suggested window:** Stream 3 — Next week preview

**Short Summary:** The week-ahead payload runs through Dec. 25, and the earnings calendar lists only one US name on Dec. 22—with nothing dated Dec. 24 or Dec. 25 in the file.

### Post Body

Week-ahead window in the data: Dec. 21 through Dec. 25.

Earnings calendar rows after Dec. 22 in that feed: none.

The only report in the slice is $PAYX on 2026-12-22 (already in the calendar with actuals).

That leaves the rest of the holiday week without a named EPS date in this dataset.

Macro side: the US economic_calendar block has no entries timestamped Dec. 24 or Dec. 25—last cluster is 2026-12-23.

If you track earnings by the calendar feed, what do you use when the holiday week goes quiet?

### Supporting Data

- week_end: 2026-12-25 — [source: FMP week-ahead mode metadata]
- week_start: 2026-12-21 — [source: FMP week-ahead mode metadata]
- session_date: 2026-12-24 — [source: FMP week-ahead mode metadata]
- PAYX earnings date: 2026-12-22 — [source: FMP earnings_calendar]
- PAYX epsActual: 1.3 — [source: FMP earnings_calendar]
- PAYX epsEstimated: 1.28 — [source: FMP earnings_calendar]

**Source URL:** https://site.financialmodelingprep.com/developer/docs/stable-earnings-calendar

---

## Dow up 432.60 on Dec. 24 close

**Status:** ready
**Suggested window:** Stream 3 — Next week preview

**Short Summary:** The last index prints in the payload for the holiday week show all four US benchmarks higher on Dec. 24, with the volatility index down 5.5%.

### Post Body

Session_date in the feed: 2026-12-24.

Dec. 24 index closes in the data:

- $^DJI +0.9% to 50,539.10 (+432.60)
- $^GSPC +0.7% to 7,432.90 (+54.46)
- $^IXIC +0.6% to 25,187.15 (+158.19)
- $^RUT +0.5% to 2,701.40 (+12.62)

$^VIX -5.5% to 14.82 (-0.86).

Week-ahead metadata still runs through 2026-12-25; these are the latest benchmark levels bundled with that window.

Headlines in the same feed tie the move to a short Christmas Eve session and the Santa rally window opening.

Which benchmark print are you lining up against year-end?

### Supporting Data

- ^DJI price: 50,539.10 — [source: FMP indexes ^DJI]
- ^DJI change: 432.60 — [source: FMP indexes ^DJI]
- ^DJI changesPercentage: 0.9% — [source: FMP indexes ^DJI]
- ^GSPC price: 7,432.90 — [source: FMP indexes ^GSPC]
- ^GSPC change: 54.46 — [source: FMP indexes ^GSPC]
- ^GSPC changesPercentage: 0.7% — [source: FMP indexes ^GSPC]
- ^IXIC price: 25,187.15 — [source: FMP indexes ^IXIC]
- ^IXIC change: 158.19 — [source: FMP indexes ^IXIC]
- ^IXIC changesPercentage: 0.6% — [source: FMP indexes ^IXIC]
- ^RUT price: 2,701.40 — [source: FMP indexes ^RUT]
- ^RUT change: 12.62 — [source: FMP indexes ^RUT]
- ^RUT changesPercentage: 0.5% — [source: FMP indexes ^RUT]
- ^VIX price: 14.82 — [source: FMP indexes ^VIX]
- ^VIX change: -0.86 — [source: FMP indexes ^VIX]
- ^VIX changesPercentage: -5.5% — [source: FMP indexes ^VIX]

**Source URL:** https://www.investors.com/market-trend/the-big-picture/stock-market-dow-jones-sp500-nasdaq-santa-claus-rally/

---

## Chip export bill on the policy watch list

**Status:** ready
**Suggested window:** Stream 3 — Next week preview

**Short Summary:** Dec. 24 news items in the feed describe President Trump’s reported plan to sign chip export legislation and flag trade and rare-earth supply angles—without a firm time in the calendar data.

### Post Body

Several Dec. 24 headlines in the feed center on a sweeping AI chip export bill and whether the president signs it.

CNBC Television (2026-12-24 13:54:27): reported plan to sign despite reservations.

WSJ (2026-12-24 13:42:00): stocks higher as the Santa rally window opens, citing a six-month extension of the U.S.–China trade truce.

Barrons (2026-12-24 14:52:00): rare-earth names in focus after a pledge to sign the chip export bill.

Fox Business (2026-12-24 21:00:22): trade-war risk framing around the same bill.

There is no signing timestamp in the economic_calendar or earnings_calendar blocks—this is a policy headline to monitor outside the macro print schedule.

The same feed shows $^IXIC at 25,187.15 (+0.6% on Dec. 24) as the latest Nasdaq close bundled with the week-ahead file.

When trade headlines hit without a clock time, what do you watch first?

### Supporting Data

- ^IXIC price: 25,187.15 — [source: FMP indexes ^IXIC]
- ^IXIC changesPercentage: 0.6% — [source: FMP indexes ^IXIC]
- News publishedDate (CNBC): 2026-12-24 13:54:27 — [source: FMP news]
- News publishedDate (Barrons rare-earth): 2026-12-24 14:52:00 — [source: FMP news]

**Source URL:** https://www.barrons.com/articles/rare-earth-stocks-trump-chip-export-bill-fcd6c8ae
