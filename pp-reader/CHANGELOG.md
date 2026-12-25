# Changelog

All notable changes to PP Reader are documented in this file.

This project uses [Semantic Versioning](https://semver.org/). The format is based on [Keep a Changelog](https://keepachangelog.com/).

---

## [Unreleased]

## [0.6.0] - 2026-12-25

### Added
- The list of trades has a sortable column "Kurs seit Verkauf": for a
  closed trade, how the price has changed since the last sale.

## [0.5.0] - 2026-12-25

### Added
- If some bookings do not count into the figures, a notice on every page now says
  how many and of which kind, and that the amounts in the app can therefore
  differ from Portfolio Performance. A kind the app does not know is shown by its number. Nothing appears
  while every booking counts.
- The page of a closed trade shows the price of the last sale and how the price
  has changed since.

### Changed
- Docker Compose only: `docker/.env.example` now sets `DB_MODE=external`, so a
  new setup uses the database container of the compose file. An existing
  `docker/.env` stays as it is.

### Fixed
- Prices, market values and gains use the newest quote of the price history when
  the portfolio file has no current quote or an older one. After the update,
  market values and gains follow with the next automatic refresh, by default
  within an hour.
- "Kurs" of a booking is the price before fees and taxes, as in Portfolio
  Performance, in both transaction lists and on the chart markers.
- A closed trade shows "—" with a hint instead of a price change when the
  quotes jump as after a stock split.
- Screen readers announce the row of dots in the page header as "Ansichten"
  instead of "Navigation tabs".
- The open page header is a little less tall: an empty row below the dots is gone.
- Bookings in a foreign currency showed their amount and fees labelled "EUR".
  Both transaction lists now show the currency of the booking. The sum on the
  transaction detail page has one line per currency, and sorting by "Betrag" or
  "Kurs" compares the values in EUR.
- The dashed line at the average purchase price is visible again in the price
  charts of the security and transaction pages.
- The range buttons above the price charts read 1M, 6M, 1J, 5J and Alle.
- Transaction detail page: the date of the price is written like all other
  dates, the sum of the shares now subtracts sales and outbound deliveries, and
  bookings without shares or price show "—" instead of zero.
- Internal reference codes no longer appear in hints and tooltips, and screen
  readers announce the calendar in German.
- Chart axes no longer label values outside the plot.
- The depot name in the overview is shown like the rest of the table.

### Removed
- The exchange rate tile on the security page, which never showed a value.
- The unused news prompt and its address `/api/news-prompt`, which always
  returned an empty text.

## [0.4.1] - 2026-12-24

### Fixed
- A long name in the page header no longer pushes the right arrow off the screen
  once the header gets smaller; the name is cut off with "…" instead.
- In the overview tables, the upper line of a two-line column heading looks like
  the other headings again; only the lower line is small and grey.
- On pages only a little longer than the screen the page header no longer
  flickers while you scroll, and the last lines can be read. The content now
  stays in place when the header gets smaller.
- The arrows in the page header stay in the same place when you move between
  tabs. On the transactions tab, and on the trades tab with a filter set, the
  number of entries now appears below the title instead of above the arrows.
- In the overview tables, the percentages in the second line of a cell are
  green for gains and red for losses again. They were grey.
- Percentages of 1.000 % or more are shown in short form, for example
  `+9,321 k%` instead of `+9.321,00 %` and `+1 M%` instead of
  `+1.000.000,00 %`. Smaller percentages look as before.
- On small screens such as a phone, upright or sideways, the date range
  calendar shows one month and fits on the screen; "Anwenden" is always in
  reach. The two date fields show the whole year. Held sideways, the whole month
  shows without scrolling, and a day selected with the keyboard stays visible.
- A page header that grows, for example when a filter is set on the trades tab,
  no longer covers the top of the content below it.
- Messages no longer contradict each other. The banner about missing prices no
  longer says that metrics and trades use the stored prices when bookings are
  counted as if they were EUR, names each currency once and keeps a fixed order.
  While the portfolio file is missing, the footer no longer says that a newer
  file is being read.
- An update run now ends also when the connection to the database is lost in the
  middle of it, after about two minutes at most (six while the price history is
  being written). Until now it could wait for good, and no further run started
  until the app was restarted. The database server now ends the old connection
  about a minute after the network is lost, so the next run works as soon as the
  network is back.
- The app no longer hangs when the connection to the database is lost during an
  update run: stopping or restarting it ends, also when the loss hits the moment
  a new database connection is being set up, which used to stall the run too.
- Exchange rates that could not be fetched on their day are now fetched later.
  Until now such days kept the rate of another day for good, and
  foreign-currency bookings on them had a wrong EUR amount. The first update run
  after installing this version corrects these bookings and everything
  calculated from them (purchase value, gain, trades, IRR). The history of all
  securities and accounts in a foreign currency is corrected for such days as
  well, even if they were bought in EUR. The amounts of bookings in EUR do not
  change.
- Exchange rates are now also updated shortly after midnight. In time zones
  ahead of UTC (for example Germany, between midnight and 1 or 2 a.m.), the
  update used to do nothing and said nothing. When there are no rates to fetch,
  the log now says why.
- The performance figures no longer fail with a server error when the annual
  return (IRR) of the selected period overflows during calculation, for
  example after a very large withdrawal early in a long period. The IRR tile
  shows "—" with "nicht berechenbar", and the other figures are shown as
  usual. When the tile shows "—" because fewer than 2 days were computed, it
  now says so. The same overflow can also no longer abort the calculation run
  after a file change.
- The annual return (IRR) now starts its search as Portfolio Performance does.
  This matters where the last amount of a period or a trade is 0 and more than
  one rate solves the cash flows: the app now shows the one Portfolio
  Performance shows, as long as it fits the money result. In these cases it
  never shows a negative return where more money came back than went in, or a
  positive one where less came back: it then shows a fitting rate, or "—" if it
  finds none, also where Portfolio Performance shows a number; if the amounts
  add up to exactly 0, it shows 0 % or "—". Where the last amount is not 0 and
  all amounts add up to exactly 0, it mostly shows 0 %, which is not always the
  rate Portfolio Performance shows. Some cases that showed "—" now show a return.
- The annual return (IRR) no longer shows a made-up number when no rate fits
  the cash flows. Before, the app displayed the last intermediate value of its
  search, for example 5.0 % for a period that starts at zero and has a single
  deposit on the last day. It now shows "—" with "nicht berechenbar", for the
  selected period and for a single trade. This includes a trade that ended
  with nothing back, which used to show -99.95 %.
- A database or server outage is now named once, at the top. Cards and tables
  without data show "—" instead of repeating the message, and cards with data
  no longer add their own notice.
- A trade that a new booking has changed or closed, and a security that no
  longer exists, now show a German sentence with a link to the list instead of
  "API 404".
- Charts: large and negative amounts are no longer cut off on the value axis.
  When no day in the selected period is complete, the axis shows no amounts.
- The "Trades" tab says that the filter has no matches instead of claiming that
  there are no trades.
- Footer: the spaces around "—" are back when a date is unknown.
- Security and transaction charts no longer draw purchases and sales from before
  the selected period on top of the axis labels. On narrow screens all five
  period buttons of the security chart are visible without scrolling.
- Charts: a purchase or sale whose price lies next to the price line, for
  example because of fees, is no longer invisible. The value axis reaches a
  little further for it; a price far off is drawn as a ring on the edge, with
  the real price on hover or tap, all of them if several lie on each other. The
  marker tooltip stays inside the chart.
- Charts: a booking in another currency than the security's, for example a
  dollar security bought from a euro account, is no longer placed on the price
  axis with its euro amount. All three charts say how many bookings they leave
  out, and why.
- Detail pages show a general title instead of an internal ID when there is no
  name to show. A server error while loading security types, depots or bookings
  is now reported instead of silently leaving them out.

### Changed
- Processing a portfolio file is faster: current exchange rates are fetched in
  one request instead of one per currency, and the wealth history is saved in
  one step.

## [0.4.0] - 2026-12-20

### Changed
- Reading a changed `.portfolio` file puts much less load on the database.
  Saving the file without changing any price no longer rewrites the price
  history at all; only new or changed prices are written. Before, every save
  rewrote all prices twice, which slowed the database down for minutes
  afterwards and let pages and the status display run into their time limits
  while the file was being read. The first start after the update runs a
  database migration (`0008`) automatically; it only empties and
  re-configures a temporary staging table, so it takes about a second
  and loses no data (the staging content is rebuilt on every file read).
- The calculation of the figures after a file change or an hourly run writes
  its results in one go instead of two separate writes per trade. On a slow
  database this saves minutes, and a calculation that is interrupted no
  longer leaves half-written results behind: the pages keep showing the
  previous complete run.
- Swiping to the next or previous view now works in every view that has the
  top card with the title, arrows and dots ("Übersicht", "Zeitmaschine",
  "Transaktionen", "Trades" and the detail views), and only when the swipe
  starts in that top card. A swipe to the left does the same as the right
  arrow, a swipe to the right the same as the left arrow; where an arrow is
  disabled (for example at the end of the row), the swipe does nothing.
  Scrolling a table sideways (for example "Investments" or the liquidity
  tables) or swiping on a card no longer switches the view. The arrows and dots
  still switch views when tapped.
- The add-on log now states the modification time and size of a portfolio
  file when it notices a change.

### Fixed
- The footer no longer keeps showing the date of the previous file without
  comment while a newer file is being read. It now says "Datei vom
  <date> · neuere wird eingelesen" (seconds are left out in this state), and
  "neuere: neuer Versuch folgt" after a failed attempt. When the database does
  not answer in time, the footer keeps the date of the last file the app knows
  instead of showing "—"; "—" appears only if the date is unknown.
- The database no longer grows with every hourly run. Old calculation runs
  (with their trades, segments, figures and snapshots) and finished price
  requests are deleted permanently after each successful run, in small steps
  of at most 30 seconds per run. The five newest runs, the newest completed
  run, the run the time series is based on, open price requests and the
  latest finished request per security are kept, so every page shows the same
  as before. The old runs themselves are gone afterwards; the figures are
  calculated again from your `.portfolio` file. After the update the first
  clean-up can be spread over several runs, and the database files on disk do
  not shrink.

## [0.3.0] - 2026-12-11

### Added
- The "Trades" tab now has a "Wertpapierart" filter next to the existing
  Depot filter — choose a type (e.g. "Aktie", "Krypto", or the nested
  "Bot-Trading" under it) and the list narrows to trades of that type;
  choosing both a Depot and a Wertpapierart at the same time narrows by
  both together. Choosing a broader type like "Krypto" also includes its
  narrower sub-types (so "Bot-Trading" trades still show up under
  "Krypto"). If your file has no such classification, the tab works
  exactly as before — the filter simply doesn't appear. After the update the
  filter usually shows up only once you have saved your portfolio file again,
  because an unchanged file is not read a second time.

### Changed
- The Trade-Detailseite's "Jahresrendite (IRR)" tile now computes a real
  annualized return for a still-open trade too, based on today's price for
  the shares you still hold — it used to show "—" for every open trade no
  matter how long it had run. When it still shows "—", the explanation now
  matches the actual reason (no current price available, the return not
  computable from the bookings at all, or genuinely fewer than 2
  actually-elapsed days) instead of always blaming "< 2 gerechnete Tage" —
  for an already closed trade just as much as for an open one.

### Fixed
- Every open view now follows a change to your `.portfolio` file by itself.
  Until now only part of the overview did, and the rest needed a full reload
  of the app. The new figures replace the old ones in place: opened depots
  stay open, and your filters and date ranges are kept. A date range that ends
  today moves on with the date if you leave the app open overnight. If an
  update cannot be loaded, the last known figures stay on screen with a note
  saying so.
- The overview no longer shows empty depot and account tables while an
  update is being calculated, or after one has failed or been interrupted —
  it keeps showing the last complete state.
- After an add-on restart, or when the app comes back from the background,
  it reconnects and catches up on its own.
- When the database is briefly gone or slow, the app no longer shows
  "API 500" in place of your tables. Figures already on screen stay, a
  sentence at the top says that the database cannot be reached, and the app
  loads the data by itself once the database is back — also if you opened it
  during the outage. Pages no longer wait forever for a database that does not
  answer.
- Foreign-currency accounts with a balance of 0 are no longer listed in the
  overview. EUR accounts are still shown at 0.
- A saved `.portfolio` file is no longer missed. Until now a change could get
  lost — for example an account you had just deactivated stayed visible — if
  you saved twice within a minute, saved while prices were being updated, or
  if the update failed. A failed update is now repeated after 1, 5 and then
  every 15 minutes until it succeeds, also after an add-on restart.
- A live quote without a usable price no longer makes the whole update fail.
- One unusable price no longer stops the whole evaluation. If Yahoo delivers a
  day without a usable closing price, only that day is left out; the rest of
  the history, your trades and all key figures are still calculated. The same
  applies if exchange rates or live prices cannot be updated at all. A message
  at the top names the currencies, steps and securities that could not be
  updated, until the update works again. It also names securities for which
  Yahoo has delivered no usable price for more than 10 days; shorter gaps are
  normal on some exchanges and only appear in the log. Securities that had
  stopped receiving prices after such a failure recover by themselves.
- If no exchange rate was available for bookings in a foreign currency, their
  original amounts were counted as if they were euros, without any hint, and
  the time machine kept the wrong values even after the rates had arrived. The
  message at the top now names the currencies concerned, and the whole time
  machine is recalculated as soon as the rates are there. A time machine that
  was already wrong before this update is corrected the next time you save your
  portfolio file.
- A trade where part of a position was sold shortly after the buy at a solid
  gain while the rest kept running for years could make the whole update fail,
  so that no figures were refreshed at all. Such a trade now shows "—" for its
  annualized return, with the matching explanation, and everything else is
  calculated as usual.

## [0.2.0] - 2026-08-16

### Added
- The "Transaktionen" tab now shows EVERY booking of your file, including
  pure account bookings that were previously invisible there — deposits/
  withdrawals, interest, and account-side fee refunds. It also gains three
  combinable filter dropdowns — Konto, Depot, Wertpapier — alongside the
  existing Buchungsart filter chips; all four narrow the list together
  (e.g. "all Kauf bookings of security X in depot Y settled through
  account Z"). Rows for a pure account booking show "—" for Wertpapier and
  aren't clickable (there's no security detail page to open). A "N von M"
  counter next to the filters shows how many bookings are currently
  displayed. The table also gained a "Konto" column alongside the
  existing "Depot" one.
  `GET /api/trades` gained matching optional `account`/`portfolio`/
  `security` query parameters (AND-combined server-side) for callers that
  want the narrowing done before the response leaves the backend; the
  bundled tab itself still loads the full list once and filters
  client-side, same as the pre-existing Buchungsart filter.
- Clicking a row in the "Trades" tab now opens a real Trade-Detailseite
  instead of a placeholder: the buy/sell/inbound-delivery bookings of that
  one trade, how long you held it, the result in € and %, the annualized
  return (IRR, shown as "—" under 2 actually-computed days), fees, taxes,
  and dividends received during the trade shown separately (never counted
  into the result), and a price chart scoped to the trade's own period with
  markers for the entry/exit/depot-transfer bookings the chart can place
  on the actual curve. Traded across more than one depot? Each depot gets
  its own line with what it contributed, and the lines add up to the total
  shown at the top. Selecting a depot in the Trades list before opening a
  trade now also survives the trip back.

### Fixed
- The "Int. Zinsfuß (IRR)" tile on the "Zeitmaschine" tab now shows "—"
  instead of disappearing entirely when the actually-computed period is
  under 2 days (e.g. after trimming an incomplete edge day) — the whole
  Performance card used to disappear in that case, since the IRR tile was
  its last remaining tile.
  Below the 2-day threshold `/api/performance` already returned `irr:
  null`; from 2 days on it shows the number, however large.
- Buy/sell markers on a security's price chart are now visible on the
  Wertpapier-Detailseite reached from the "Übersicht" table — that page's
  chart used to never show any markers at all, regardless of range or
  security. The chart reached from the "Transaktionen" tab was unaffected.
- Tax bookings (Steuer/Steuererstattung) no longer show up as a chart
  marker on either page's price chart — a tax booking's stored "price" is
  a per-share tax rate, not a market price, so on the chart reached from
  the "Transaktionen" tab it used to appear as a marker labelled e.g.
  "Steuer: <n> @ <n> EUR", visually indistinct from a real trade.
- On the Trade-Detailseite, "Gebühren" and "Steuern" now show real numbers
  again for a trade with a partial sale before its final close — they used
  to show "—" as soon as such a trade existed, even though every booking's
  fee/tax was known. Two real sell bookings on the same day now each show
  up as their own row in "Buchungen" instead of silently merging into one.

---

## [0.1.17] - 2026-08-10

### Added
- The "Transaktionen" (Trades) tab now shows every booking from your file
  that has a security attached — Sollzins, Steuer, Steuererstattung,
  Gebühr and Gebührenerstattung bookings used to be missing from the list
  entirely (only Kauf, Verkauf, Ein-/Auslieferung, Depotübertrag, Dividende
  and Zins showed up). A new "Buchungsart" filter row above the list lets
  you show or hide individual booking types, so the longer list stays easy
  to scan. The "Gebühren" column now shows the sum of all fee portions on
  a booking instead of silently dropping every portion after the first.
- The "Zeitmaschine" tab now shows real numbers for "Zeitgew. Rendite (TWR)"
  and "Int. Zinsfuß (IRR)" — previously these two tiles were always blank.
  Changing the date range now updates every tile below the chart, including
  "Gewinn / Verlust": deposits and withdrawals in the selected period are no
  longer counted as gain or loss, only the actual change in value is (a
  deposit shortly before the end of the range used to inflate "Gewinn /
  Verlust" as if it were investment growth). Days with a missing price
  (the same gap days the chart already breaks the line at) are now left
  out of these calculations entirely, instead of counting a partial,
  incomplete value as if it were the day's real wealth — which used to be
  able to swing "Zeitgew. Rendite (TWR)" wildly (e.g. to -100%) right next
  to a correct "Gewinn / Verlust" on the same card.
- The "Zeitmaschine" tab's wealth chart now shows your full history since
  the first transaction you ever booked, instead of starting on the day the
  add-on happened to first run — and it survives a database rebuild instead
  of coming back empty. Days where a price is missing for one or more
  positions (beyond a short grace period for normal weekend/holiday gaps)
  now show as a visible break in the line, instead of a straight line
  papering over the gap, with a note below the chart naming how many days
  and up to how many positions are affected — hovering near such a day now
  snaps to the nearest day with a real value instead of showing that day's
  incomplete partial amount. A new "Seit Beginn" button in the date-range
  picker jumps straight to that full history in one click.
- `GET /api/status` now reports how many bookings were read from your file
  and how many were processed on the last sync, plus a per-type breakdown
  (`transactions_read`, `transactions_processed`,
  `transaction_type_breakdown`, `ignored_transaction_types`) — if a booking
  type were ever left unprocessed, it would be named there directly instead
  of only showing up as a smaller total.

### Changed
- Steuer and Steuererstattung bookings in the "Transaktionen" tab and on a
  security's detail page now always show "—" under "Anteile" and "Kurs",
  instead of sometimes showing a real-looking number there. These bookings
  don't represent buying or selling shares, so the "share count"/"price"
  the file records for them is really a tax rate — showing it next to real
  trade rows read as if it were a market price. Underlying data is
  unchanged; this is a display-only rule.
- Documented a startup risk for existing users, present since 0.1.16: if the
  add-on no longer starts after an update and stays in the "stopped" state,
  with nothing shown in the app and nothing in its own log, the likely cause
  is a `portfolio_path` value saved before 0.1.16 that no longer matches the
  pattern enforced since then (`/share/`, `/config/`, or `/media/`, ending in
  `.portfolio`). Open the add-on's Configuration tab, re-check `portfolio_path`,
  and save it again — an invalid value is then flagged directly instead of
  silently blocking the start. No code or validation behavior changed; see
  the Store page README for the full explanation.

### Fixed
- The "Zeitmaschine" tab's wealth curve no longer drops by a large amount
  for a stretch of months and jumps back up later — money you move
  into an account you have since marked as "stillgelegt" (retired) in
  PortfolioPerformance is no longer treated as if it had left your assets.
  Only the current asset list hides retired accounts and depots; the history
  behind the chart was hiding them too, so money parked in a retired
  account for months simply disappeared from the curve for that whole
  period, and reappeared out of nowhere when it was transferred back.
  Because of this, the "1 Jahr" view reported a large **loss**
  (Zeitgew. Rendite) where PortfolioPerformance shows a gain for the same
  file; it now agrees with PortfolioPerformance up to a small difference.
  The remaining difference of well under one percentage point comes from
  a few papers your price provider does not deliver quotes for (below) and
  from the two programs reading live prices at different moments; the
  purchase values ("Kaufwert") were never affected and are unchanged.
- The "Zeitmaschine" tab now really calculates the period you asked for. A
  handful of papers that the price provider does not list at all — in some
  files long-dated options — used to disqualify **every single day** they
  were held, and those days were then silently left out of the calculation:
  the "1 Jahr" view was in fact computed over a much shorter window than
  requested (about half a year too short), with nothing on screen saying so.
  Now a day is only
  discarded when nothing about it can be established at all; a paper whose
  latest quote is merely old is valued at that last real quote (never an
  invented or interpolated price), and a paper with no quote at all counts
  as 0 € for that day. Two things make the remainder visible instead of
  silent: the note below the chart now names how many days are affected and
  up to how many positions were counted as 0 €, and the "Performance" card
  now states in plain words which period was actually calculated — either
  "Gerechnet über den vollen Zeitraum …" or, if it had to be shortened,
  both the calculated and the requested period.
- "Gewinn/Verlust" for a position that was ever moved between two depots
  (Depotübertrag) is now shown correctly in the depot it landed in —
  previously it showed the full market value as the "gain" (e.g. a gain above
  +100% instead of the correct, much smaller one for a position moved between
  depots), because the purchase value carried over by the transfer was
  silently dropped from the gain calculation for that depot. This also
  inflated the affected depot's own "Gesamt +/-" row and the overview's
  "Summe" row by the same amount for every transferred position they
  contain. Holdings, purchase value ("Kaufwert") and the wealth-over-time
  chart were never affected — only the gain figure itself.
- A security's detail card now shows gains in green and losses in red
  again — on every metric that can trend (Gewinn/Verlust, Tagesveränderung,
  Marktwert), both the native-currency line and its EUR-equivalent line
  underneath. Every value on the card previously rendered in the plain
  text color regardless of sign, because the trend color rule and the
  card's own text-color rule applied to the exact same element with the
  same specificity weight, and the card's rule happened to win — a defect
  present since April 2026, invisible until closely compared against the
  mockup.
- The "Zeitmaschine" tab's date-range picker now opens as a properly
  styled calendar (two-month grid, weekday headers, preset sidebar,
  footer) instead of a giant unstyled block of native-looking controls
  with the weekday initials run together as plain text and the day
  numbers stacked one per row — almost all of the picker's CSS was
  missing, only the closed trigger button had ever been styled. Clicking
  a preset (e.g. "Seit Beginn") or a calendar day always changed the
  selection correctly under the hood; the missing styling just made it
  look like nothing happened. Also fixed: reopening the picker after
  applying a range no longer fails to highlight the previously-selected
  start/end day outside UTC — the applied range was round-tripped through
  a UTC-parsed date string, `getTimezoneOffset()` away from the local day
  the calendar actually needed.
- Cards throughout the app (e.g. the overview's depot and account cards)
  now sit close together (6px gap) instead of far apart (24px) — matching
  the design mockups, which have shown 6px since an April 2026 design
  rework that the shared card stylesheet never picked up.
- Einlieferung and Auslieferung bookings now show their "Typ" in green resp.
  red, matching every other booking type — both in the "Transaktionen" tab
  (also "Betrag" there) and in a security's own transaction list on its
  detail page, where Einlieferung bookings previously also showed the raw
  English booking-type name instead of "Einlieferung". Both places showed up
  colorless (neutral) and/or in English because of a leftover key mismatch
  in the trend-color/label lookup.
- The overview's "Gesamt +/-" and "%" figures for a depot are now consistent
  with the positions inside it: the depot's total gain/loss is now the sum
  of its positions' gains (matching what the position rows and the "Summe"
  footer already showed), instead of a separately computed market-value-
  minus-purchase-value figure that could show a different number right next
  to the same total. The "%" next to "Gesamt +/-" now matches "Gesamt +/- ÷
  Kaufwert" wherever a Kaufwert is shown — previously it used a different,
  hidden cost basis (all-time invested amount, not reduced by sales), which
  could show a misleadingly small percentage for any position that had been
  partially sold. Where no Kaufwert is shown (a zero purchase value), no
  percentage is shown either — unchanged.
- The add-on no longer aborts on startup if its database is temporarily
  unreachable (for example, an external database that is down or not
  reachable over the network). It now starts normally and reports the
  problem in a machine-readable way via `/api/status` (new `db_error` /
  `pipeline_error` fields), instead of crashing outright. It automatically
  retries the database connection every 30 seconds and recovers on its own
  once the database is reachable again — no restart needed. While the
  database is unreachable, the data endpoints (dashboard, portfolios,
  accounts, securities, trades, wealth, performance) respond with a clear
  error status instead of hanging or crashing.
- The database-unreachable and pipeline-start-failed states are now also
  shown directly in the web interface as a clear error banner (instead of
  only being reported via `/api/status` for machine consumers) — visible on
  every tab while the problem persists, and disappearing on its own again
  once the add-on self-heals.
- Depot-to-depot transfers (moving a position from one depot to another in
  Portfolio Performance) are now processed correctly. Previously the
  receiving depot did not show the transferred position at all (and so it
  was also missing from that depot's totals), while the giving depot kept
  showing it as if nothing had moved. The moved shares now keep their
  original purchase cost when they change depots (no revaluation), the
  transfer now appears as its own row in the "Transaktionen" tab, and the total
  wealth tile is unaffected by a transfer, as expected. Buying and selling
  the same security on the same day now also gives the same purchase cost
  and gain regardless of the order the bookings appear in the imported file
  — previously the file's row order could change the result. If more
  shares are ever sold or transferred than are actually held for a
  position, this is now recorded as a warning in the add-on's log instead
  of being silently ignored. Transferring more shares out of a depot than
  it actually holds is now also recorded as a warning, the same way.
- If you hold the same security in more than one depot, each depot's own
  row (purchase cost, position size, gain) now shows only what that depot
  itself holds — previously it showed the combined total of every depot
  holding that security, so the numbers looked too high (and matched
  nothing you could check by hand). Adding up the depot rows now gives
  exactly the total the security's own detail view shows, which now also
  breaks the total down per depot. Dividends, taxes and fees booked on a
  security you hold in several depots are now counted exactly once — in
  the depot whose settlement account they were paid to — instead of once
  per depot; if none of your depots' settlement accounts match, the
  booking is now shown as "not assigned" in the add-on's internal run data
  instead of silently disappearing or being spread across depots.
- "Ø Kaufpreis" (average purchase price) now always comes from the same
  calculation as "Kaufwert" (purchase value) — previously the two were
  computed independently and could drift apart, so "Ø Kaufpreis × Bestand"
  did not always add up to "Kaufwert" in the matching currency. If you hold
  a position in a foreign currency and its purchase price truly cannot be
  determined in that currency (no matching entry in the imported file at
  all — an edge case that did not occur in a full check against real
  portfolio data), "Ø Kaufpreis" is now shown as "—" instead of a number
  that was actually in EUR but labeled with the foreign currency. The
  security's own detail view now also shows the EUR-equivalent average
  purchase price alongside the foreign-currency one (matching the position
  row in the overview, which already showed both), so "Ø Kaufpreis ×
  Bestand = Kaufwert" is checkable there too, in EUR.
- The security detail card's "Tagesveränderung" (day change) tile showed
  a EUR amount labelled with the security's own foreign currency (e.g. a
  USD position showed a EUR number tagged "USD") — it now shows the
  correct native-currency day change on top, with the EUR amount on its
  own line underneath. The same native-currency-on-top / EUR-underneath
  layout now also applies to "Kurs" (quote date moved into parentheses
  after the price, EUR-equivalent added below for foreign-currency
  positions), "Kaufwert", "Marktwert" and "Gewinn/Verlust" — the last one
  shows its own percentage change on each of the two lines, since currency
  movement between the purchase date and today can legitimately make the
  native-currency and EUR percentages differ. "Kaufwert" in EUR is now
  converted using the exchange rate on each purchase lot's own date (or
  the closest earlier rate if none exists for that exact day), summed
  across lots for positions bought in several batches — instead of always
  using today's rate. For a security already priced in EUR, all of the
  above collapse back to a single line, same as before. Affects the
  security detail card only; does not change any portfolio-level totals.

### Security
- Hardened the add-on start script (`docker/run.sh`) against inherited shell
  tracing: it now disables `xtrace` (`set +x`) as its very first action, so
  the DB password and Supervisor token it processes no longer appear in
  xtrace output.
- Removed the real portfolio file `config/pp_reader_data/depot.portfolio`
  (actual financial data) from git tracking — the file stays local only.
  `.gitignore` now blocks `*.portfolio` globally so no portfolio data file
  can be committed anywhere in the repo. A tracked
  `config/pp_reader_data/README.md` documents the local-only convention
  (`depot-JJJJ-MM.portfolio`, access via path configuration only). Note:
  previously pushed versions remain in the git history on GitHub (private
  repo); a full history purge was deliberately not performed and would be a
  separate decision.

---

## [0.1.16] - 2026-07-27

This is a collective section: it bundles everything not yet documented in a
dedicated changelog section since `[0.1.0]`. Versions 0.1.1-0.1.15 were built
and released without their own changelog sections, so this section mixes two
kinds of entries: changes already shipped in 0.1.1-0.1.15 that were never
written down at the time, and changes that are genuinely new in 0.1.16 —
among the latter: the visible configuration-error message for an unset,
example, or typo'd `portfolio_path`, the Supervisor path validation and its
field description, the new Add-on Store page, the fixed homepage link, the
version now shown at `/api/status`, and automatic resume when a missing
`.portfolio` file reappears. Also new for anyone on 0.1.15: all fixes that
landed after that build without a release, most notably the currency
(FX) conversion corrections for securities, accounts, and day-change
values.

### Added
- "Letzter Kurs" column in expanded position table showing the latest price in
  native currency.
- `pp_reader/translations/en.yaml` with a field description for the Home
  Assistant Supervisor's Configuration form, marking the shipped
  `portfolio_path` default as an example path to replace, not a real file.

- Full project rebuild as a standalone HA App (Docker container)
- FastAPI backend with async PostgreSQL via asyncpg
- Lit web component frontend with Vite build
- Pipeline scheduler with file watcher and periodic enrichment
- ECB exchange rate fetcher (SDMX-JSON API)
- Yahoo Finance live price and historical price backfill
- Metrics engine aligned with Portfolio Performance Java reference:
  - TWR (Time-Weighted Return) via PerformanceIndex
  - IRR (Internal Rate of Return)
  - FIFO and moving average cost basis
  - Capital gains (realized and unrealized)
  - Dividend tracking
- REST API with 13 endpoints (dashboard, portfolios, accounts, securities, trades, wealth, performance, status)
- Server-Sent Events (SSE) for real-time push updates
- Alembic database migrations
- Protobuf `.portfolio` file parser
- Docker multi-stage build with cache-busting via `BUILD_VERSION` ARG
- Home Assistant App manifest (`pp_reader/config.yaml`) with ingress support
- HA add-on repository layout (`repository.yaml`, `pp_reader/config.yaml`)
- GitHub Actions release pipeline for multi-arch Docker builds and GHCR publishing
- Comprehensive test suites (pytest for backend, vitest for frontend)
- Full project documentation suite

### Changed
- The app now reports the Home Assistant add-on version at `/api/status` instead
  of a fixed `0.1.0`. `pp_reader/config.yaml` is the single source of truth for
  the version; local/dev runs show it suffixed with `-dev`.
- The `version:` field in `pp_reader/config.yaml` is now read by a single,
  tested reader (`scripts/read-version`) at every build path (`make
  docker-build`/`rebuild`, the release workflow), instead of three separate
  ad-hoc parsers. An empty or malformed `version:` field now loudly fails the
  build/release instead of silently producing an empty or broken image tag.
- Migrated all raw HA CSS variables in `cards.css` to canonical `--pp-*` token
  aliases (Phase 90). Replaced ~40 HA variable usages (`--primary-text-color`,
  `--card-background-color`, `--divider-color`, etc.) and 7 hardcoded `rgba()`
  values with tokens defined in `theme.css`. Stripped redundant token fallbacks
  (`--pp-flash,`, `--pp-chart-baseline,`, `--pp-bg-secondary,`). Aligned
  zebra-stripe and hover selectors to target `td` per design system §4.6.4,
  adding missing even-row rule.


- Price charts now auto-scale the y-axis to the visible data range for the selected
  period, with 5% padding. The baseline (Einstandskurs) line is hidden when it falls
  outside the visible range. This makes short-period charts (1M, 6M) as informative
  as long-period ones.
- Split `<pp-header-card>` into `<pp-app-bar>` (fixed title bar) and
  `<pp-header-card>` (sticky tab navigation header). Removes class-based
  CSS positioning hacks. Adds `--app-bar-background-color` /
  `--app-bar-text-color` CSS variables for future primary bar theming.
- Migrated from Home Assistant HACS integration to standalone Docker App
- Replaced SQLite with PostgreSQL
- Replaced sync Python with async-native architecture
- Replaced WebSocket-only API with REST + SSE
- Replaced vanilla DOM manipulation with Lit web components
- Replaced module-scoped global stores with ReactiveController pattern
- `portfolio_path` in `pp_reader/config.yaml` is now validated by the Home
  Assistant Supervisor (`match(REGEX)`) before the add-on even starts,
  rejecting an empty value and obviously malformed paths (wrong extension,
  relative path, or outside the mapped `share`/`config`/`media`
  directories). The shipped example path itself still validates as a
  well-formed path — the Supervisor schema cannot tell an edited path from
  an unedited one, only the app can (see next entry).

### Removed
- armv7 (32-bit ARM) is no longer listed as a supported architecture. No armv7
  version of this add-on was ever published, so Home Assistant will no longer
  offer installation on 32-bit ARM systems.

### Fixed
- Leaving `portfolio_path` empty (or blank) no longer leaves the add-on stuck
  reporting a pipeline error with a permanently empty dashboard. Previously
  an empty path was silently treated as the current directory, which does
  exist, so the add-on tried to parse it as a `.portfolio` file; that error
  was caught and logged, but the add-on kept reporting an error status and
  the dashboard never showed any data. Now file watching and the startup
  parse are simply disabled until a path is configured (the log says so
  once at startup). A path that doesn't exist (e.g. a typo) now also logs
  a warning instead of failing completely silently.
- An unconfigured, unedited-example, or typo'd `portfolio_path` is no longer
  a silent failure mode you can only diagnose via the log. The Overview page
  now shows a clear configuration-error message in all three cases
  after the add-on starts — no log access needed — and the message
  disappears on its own as soon as a real `.portfolio` file exists at the
  configured path (`GET /api/status`, plus a live SSE update for a
  dashboard tab already open at the moment of detection).
- The Home Assistant add-on manifest's `url:` field (`pp_reader/config.yaml`)
  now points to the public `https://github.com/Freakandi/ha-apps` instead of
  the private development repository. The Add-on Store's "Visit the …
  homepage" link previously led to a 404 for anyone without access to the
  private repo.
- The Add-on Store page now shows its own installation and configuration
  guide instead of the developer README. The previous page carried a
  `git clone` instruction for the private source repository and several
  links to files that were never published — both unusable for anyone
  installing the add-on from the store.
- Overview header meta (Gesamtvermögen / Zuletzt aktualisiert) now renders
  on two separate lines as intended (`flex-direction: column` added to
  `pp-header-card [slot="meta"]`).
- `--pp-reader-bar-height` CSS variable now correctly tracked via
  `ResizeObserver` on `<pp-app-bar>` (was: dead selector, always defaulted
  to 100px).
- Restored white background, padding and border-radius on all
  `pp-header-card` instances (regression introduced in phase 47).
- Fixed meta information and nav-dot row appearing above the tab title
  in Light DOM flex layout (CSS `order` correction).
- Tab header card now shrinks and hides meta row when stuck to the top
  of the scroll container (IntersectionObserver sentinel replaces the
  non-functional `::slotted()` selector).
- FX conversion in metrics engine: non-EUR security values (current_value)
  are now correctly divided by the ECB rate instead of using the native
  price directly as EUR. Portfolios with USD/GBP/etc. positions will now
  show accurate EUR valuations.
- Account balance FX conversion: non-EUR account balances are now correctly
  converted to EUR by dividing by the ECB rate (previously multiplied,
  overstating cash balances).
- Day-change FX conversion: `day_change_eur` for non-EUR positions is now
  computed by dividing by the ECB rate (previously multiplied).
- Transaction EUR amount enrichment: after FX rates are fetched,
  `transactions.amount_eur_cents` is now populated for non-EUR transactions,
  fixing purchase-value and gain calculations for portfolios with non-EUR
  brokerage accounts.
- Positions that were fully sold in one portfolio no longer appear as ghost entries
  in the portfolio position list.
- Portfolio-level daily change ("Heute +/-") now correctly shows the sum of position
  day-changes instead of duplicating the total gain.
- "Anz. Pos." column now counts only active positions (holdings > 0).
- Day-change enrichment now correctly scopes the UPDATE per (portfolio, security) pair,
  fixing incorrect values when the same security is held in multiple portfolios.
- Portfolio and position percentage values (Heute +/- %, Gesamt +/- %) were displayed
  100× too small due to API returning decimal fractions instead of percentage points;
  API now scales all gain_pct / day_change_pct values by ×100 before serializing to JSON.
- If the configured `.portfolio` file is missing when the add-on starts (or
  goes missing later) and is then created/restored, the dashboard now updates
  right away. Previously the add-on only noticed the file was there again and
  quietly remembered its timestamp — the actual data refresh only happened on
  the next edit to the file or after a full add-on restart.

---

## [0.1.0] - 2026-03-14

Initial rebuild release. Complete rewrite of the legacy v1 HACS integration.

See [EXECUTION_PLAN.md](EXECUTION_PLAN.md) for the full rebuild phase breakdown.

---

## Versioning Policy

PP Reader follows semantic versioning:

- **MAJOR** (1.0.0): Breaking API changes, incompatible database migrations
- **MINOR** (0.x.0): New features, new endpoints, non-breaking schema changes
- **PATCH** (0.0.x): Bug fixes, performance improvements, documentation updates

### How to Add a Changelog Entry

When preparing a release:

1. Move items from `[Unreleased]` to a new version section with the release date.
2. Group changes under the appropriate heading:
   - **Added** -- New features
   - **Changed** -- Changes to existing functionality
   - **Deprecated** -- Features that will be removed
   - **Removed** -- Features that were removed
   - **Fixed** -- Bug fixes
   - **Security** -- Vulnerability fixes
3. Keep entries concise (one line per change).
4. Reference related issues or PRs where applicable.
5. Publish the release by following [DEVELOPMENT.md](DEVELOPMENT.md) → "Releasing a Version" (version bump on a work branch → PR to `dev` → release PR `dev` → `main`, which triggers the pipeline). There is no tag-based release trigger, and the pipeline does not bump `pp_reader/config.yaml` itself — that bump is a manual prerequisite.

### Example Entry

```markdown
## [0.2.0] - 2026-04-15

### Added
- WebSocket support for bidirectional real-time filtering (#42)
- Dark mode theme toggle in settings

### Fixed
- FX rate lookup returns stale data for weekend dates (#38)
```
