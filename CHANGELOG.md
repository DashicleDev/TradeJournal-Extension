# Changelog

## 1.4.45 — 2026-12-19

- **New forex setup: Weekly - Daily,** for trades entered on the daily (journal 1.4.1). Pick it on the Trade step; the daily step asks the daily pattern, and the 4H step has no entry type, only market structure, pros and the snapshot.

## 1.4.44 — 2026-12-17

- **Forex result follows the journal's form.** Risk (×, times your normal 1%), the exit "Closed at BE level", and "Ran on to (R)" for trades closed before their target. Result is the trade's own R and is saved times the risk; it fills itself for a loss (-1), BE (0) and closed at BE level (+1).
- **Editing a trade with another risk than 1×** shows its own R instead of the stored, multiplied one.
- **Invest steps follow the journal's form** (journal 1.3.88): Pattern (BM, IHS, PinP) on the Monthly, BM on the 12M and 3M, Bullish CC on the Monthly only. FC, SD zone and IC are gone, and the 6M has no pros.
- **"Load in extension" switches the chart to the trade's pair** first, so the 4H snapshot is of the right pair.

## 1.4.43 — 2026-11-29

- **Weekly range counts in the live grade** when your grade rules use it, as a requirement, an extra or a limit (journal 1.3.85).

## 1.4.42 — 2026-11-18

- **"Load in extension" from the journal.** The journal's new button hands a trade to a TradingView chart you already have open (the most recently used one, on your current layout), no new window and no replay. The trade opens on the 4H step, so you can remove the 4H snapshot and take a new one (journal 1.3.68).

## 1.4.41 — 2026-11-18

- **A live forex trade can sit on several accounts.** The Account field is a list you pick from, with a chip per account (journal 1.3.67). Invest keeps one account.
- **A saved chart no longer shows as a big picture** while you edit. One line says "Weekly chart saved" with **Open** (the snapshot full screen, click or Esc to close) and **Remove** (to take the chart again).

## 1.4.40 — 2026-11-18

- **Editing a trade: pick a Long/Short position on the 4H and Result steps.** "Find positions on the chart" lists the drawings (nothing is read or filled when the edit opens); choosing one fills direction, dates, entry, stop and target from it.
- **"⟳ refresh from position"** reads the chart's Long/Short position again and overwrites the planned entry, stop and target (forex, 4H step) or entry and stop (invest, Execution step).

## 1.4.39 — 2026-11-17

- **Lists stay open while you pick.** Pros/cons, daily criteria, invest pros and exit strategies no longer close after each pick or when you remove a chip with ×, and keep their scroll position (journal 1.3.63).
- **Scrolling past the end of a list no longer scrolls the chart page behind it.**

## 1.4.38 — 2026-11-17

- **Invest: Monthly bullish CC is a required yes / no in Phase B** (journal 1.3.62).

## 1.4.37 — 2026-11-17

- **Invest steps follow the journal's new form:** Pros on 12M, 6M, 3M and Monthly (FC, SD zone, Bullish CC, IC, BM; no BM on the 6M), "BM type" / "Returned to" on the 6M, and no 12M pattern or "back to previous structure" (journal 1.3.61).

## 1.4.36 — 2026-11-15

- **Invest weekly pattern: PinP** next to BM and IHS (journal 1.3.59).

## 1.4.35 — 2026-11-14

- **A trade in the journal's bin is not opened by Replay** (journal 1.3.57).

## 1.4.34 — 2026-11-14

- **Expired trades stay Expired** when you edit them in the panel (the new Expired status in journal 1.3.55; like Pending it is set in the journal).

## 1.4.33 — 2026-11-14

- **Pending trades stay Pending** when you edit them in the panel (the new Status in journal 1.3.53; it is set in the journal).

## 1.4.32 — 2026-11-14

- **Room is gone from the panel's 4H pros** (journal 1.3.46). A trade opened for editing keeps the Room it already has.
- **Invest: Room is gone from the 3M and Monthly steps, and both have a Pros dropdown with BM and Bullish CC** instead of the checkboxes (journal 1.3.46).

## 1.4.31 — 2026-11-14

- **The 4H pros can be picked with any entry**, like the journal 1.3.45. Only Engulfing candle on an Engulfing entry is locked (it has it by itself).

## 1.4.30 — 2026-11-14

- **An Engulfing candle entry shows the Engulfing candle pro ticked and locked** in the 4H pros (nothing extra is saved). Same in the journal 1.3.44. Test fix: `tests/grade-parity.js` stubs `addEventListener` for the journal's core.js.

## 1.4.29 — 2026-11-13

- **Fix: the Replay window opened the chart but not the trade in the panel.** TradingView rewrites the address while the page loads, so the trade id in it was already gone when the panel started. hook.js (which runs first) now keeps it for the panel.

## 1.4.28 — 2026-11-13

- **Fix: the journal tells when the Replay window closes** (it can't see that itself: TradingView cuts the link to a window the journal opens), so the journal stays locked until then. The window is marked as a Replay window by the panel instead of by its name, which TradingView's page also drops. Needs journal 1.3.41.

## 1.4.27 — 2026-11-13

- **Replay from the journal opens in its own chart window.** The journal opens the window itself, so nothing has to find your TradingView tab or be reloaded after the extension updates. The panel there reads the trade id from the address (`#tj-trade=`), opens it for editing, and the window closes after Save changes. The journal-side script (`replay-link.js`) and the tab search in the background script are gone. The trade opens on the Weekly step (before: Result). Needs journal 1.3.40.

## 1.4.22 — 2026-11-13

- **Replay opens the trade in the panel for editing.** A Replay ↗ click in the journal (trade sheet or re-evaluate game) loads that trade into the panel on the Result step, in its own live or backtest mode, with "Editing EURUSD long · 6 Aug 2026" and Cancel edit at the top. Save changes updates the same trade; screenshots, reviews and other journal-only data stay. While editing, the panel doesn't read the chart's positions on its own (⟳ from chart still works), and Continue on a timeframe that already has its chart keeps it. If you were logging an unsaved new trade, the panel asks first: save it, discard it, or cancel.
- New test: `node tests/edit-roundtrip.js` (a trade opened and saved unchanged must stay identical).

## 1.4.21 — 2026-11-13

- **Calmer panel (unslop polish)**: section headers and titles in sentence case instead of spaced capitals, lighter headings, spacing on a 4px grid and one corner radius for controls. No coloured glow under the TJ button or around the candle-close alert. Continue on a timeframe step shows a camera line icon instead of the 📷 emoji (hover: takes a snapshot, then continues). Polish done with unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.

## 1.4.20 — 2026-11-13

- Fix: the journal's Replay ↗ link started bar replay at TradingView's first available date ("Data point unavailable") instead of the trade's date. The date was sent in seconds; TradingView expects milliseconds.
- **Replay opens in your TradingView tab.** A Replay ↗ click in the journal now loads the trade's chart in the TradingView chart tab you already have open (the active one, else the one you used last), keeping its layout, and switches to it. No TradingView tab open: a new one opens. Ctrl/middle-click still opens a new tab. (New: a small script on the journal site.)

## 1.4.19 — 2026-11-13

- Opening a chart from the journal's **Replay ↗** button starts bar replay at the trade's date (00:00 UTC). Needs a TradingView account with bar replay.

## 1.4.18 — 2026-11-13

- **The opening date follows the position too.** From the 4H step on (Execution for invest), moving the Long/Short position's left edge updates the date, and moving the right edge updates the close date, after a mouse drag or an arrow-key nudge. A date you type yourself stays until its edge moves.

## 1.4.17 — 2026-11-13

- Fix: re-dragging the position's right edge on the Result step still didn't update the close date. The check skipped itself whenever a trade was being logged, which is always the case on the Result step.

## 1.4.16 — 2026-11-13

- Fix: re-dragging the position's right edge on the Result step didn't update the close date. It's now checked as soon as you let go of the drag (and still when the mouse comes back to the panel).

## 1.4.15 — 2026-11-13

- **Close date follows the position.** Going to the Result step takes the close date from the Long/Short position's right edge (it used to only fill an empty date), and while you're on the Result step, re-dragging that edge updates the close date as soon as your mouse is back on the panel (no background timer). A date you type yourself stays until you move the edge again.

## 1.4.14 — 2026-11-13

- Market trend is Bullish / Bearish / Ranging, as in the journal (1.3.17). Ranging replaces the separate Ranging button.

## 1.4.13 — 2026-11-12

- Weekly cons offer only the criteria the journal allows as a con (Fib active and Last CC), read from the journal's `plan.json`; the live grade uses the same list.

## 1.4.12 — 2026-11-12

- New test, `node tests/grade-parity.js`: checks that the live grade gives the same result as the journal's grade, and that the journal's `plan.json` is up to date. Run it after changing the grade rules in either repo.

## 1.4.11 — 2026-11-12

- You stay signed in when the panel opens without a connection (for example right after the laptop wakes up). You're only signed out when your login has really expired.

## 1.4.7 — 2026-11-11

- **Live setup grade** while logging a forex trade: A / B / C with the reason, at the bottom of the panel, updating as you fill in the analysis. Uses your own grade rules from the journal and only shows when your role has grades on.

## 1.4.6 — 2026-11-10

- Pattern in Pattern is no longer a 4H entry (it's a Reversal now).

## 1.4.5 — 2026-11-10

- 4H step: **Channel** as an extra confirmation on a Reversal entry.

## 1.4.4 — 2026-11-10

- **Setup** is now on the Trade step (under pair and direction), so the weekly step stays as it was. Weekly - 4H stays picked when you choose a phase on the weekly step.

## 1.4.3 — 2026-11-10

- **Setup** moved to the weekly step, under phase and inner/outer. The daily step only asks the daily pattern (with Weekly - Daily - 4H).

## 1.4.2 — 2026-11-10

- Daily step: first pick the **Setup**, Weekly - Daily - 4H or Weekly - 4H. With Weekly - Daily - 4H you then pick the **Daily pattern** and its variant. Saved the same way as before, so the journal reads it unchanged.

## 1.4.1 — 2026-11-09

- Removed the Analysed marks and the Stocks to revisit list from 1.3.0: with this many stocks a list of the ones you marked didn't help. Marks already saved stay in your account, unused.

## 1.4.0 — 2026-11-09

- **Forex or Invest from the chart:** the panel switches by itself to Invest on stocks and ETFs, and to Forex on forex pairs, gold, indices and the rest (from TradingView's symbol type). It doesn't switch while a trade is in progress, and if you switch by hand that stays until you open another symbol. Turn it off in Settings → Chart.

## 1.3.0 — 2026-11-09

- **Analysed marks (Invest):** on the start screen, **✓ Mark analysed** for the stock on your chart, with when you last did it. The line follows the chart when you switch stocks; click **✓ Today** to undo.
- **Stocks to revisit:** the stocks you haven't marked in the last 30 days, this quarter, this half year or this year, oldest first. Click one to open it on the chart, or copy the list to import into a TradingView watchlist.
- Saved in your journal account (one document per stock), so it works on every browser you sign in on.

## 1.2.0 — 2026-11-09

Options for the close notices in Settings → Replay:

- **Stays:** 3, 5 or 10 seconds, or until clicked.
- **Position:** top, middle or bottom of the chart.
- **Size:** large (coloured banner) or compact (a card in the panel's style).
- **Timeframe buttons:** Open Daily / Open Weekly on the notice switch the chart.
- **Pause autoplay at the close** when replay is playing by itself.
- **Show an example** to try your settings.

## 1.1.2 — 2026-11-09

- Close notices are hard to miss: a large banner in your accent colour (orange for the weekly close) in the middle of the chart that pulses, stays until you click it (or 15 seconds), and plays a short chime. The chime can be turned off in Settings → Replay.

## 1.1.1 — 2026-11-09

- **Close notices are for bar replay now**, not the real-time clock: while you step or skip in replay, a notice shows when a candle closes the day (on 4H and lower) or the week (also on the Daily chart). Turn them on or off in Settings → Replay. The Alerts tab and the extra browser permissions are gone again.

## 1.1.0 — 2026-11-09

- **Alerts:** new Settings → Alerts tab with a notification when the daily and/or weekly forex candle closes (17:00 New York). It comes from the browser, so TradingView doesn't have to be open. Needs the new "alarms" and "notifications" permissions.
- **Fix:** ⏩ Daily CC / Weekly CC sometimes ran past the first close, a whole day (or week) too far. That happened when only one 4H candle was left before the close and the chart showed it right away.
- The candle count in the skip messages no longer counts one candle too many.

## 1.0.0 — 2026-11-09

First numbered release. The code is split into readable files (`panel/` for the panel, with `hook.js` and `bg.js` documented) and comes with an architecture overview. No changes to how it works.

What the extension does at this point:

- **Log trades from the chart** step by step: forex Weekly → Daily → 4H (→ 1H/2H), invest 12M → 6M → 3M → Monthly → Weekly → execution. The chart switches timeframe for you and a snapshot is taken per step.
- **Backtest or live:** backtests go into a project, live trades into an account; missed trades too.
- **Long/Short Position tool:** direction, entry and close dates, entry, stop and target are read from it; pick or highlight which position is used.
- **Invest:** multiple exits with exit strategy; in backtests exits are % of the position.
- **Skip to drawing** in bar replay: Daily CC / Weekly CC skip candle by candle until price touches one of your drawings (styles you choose, matched on tool, colours and text).
- **Settings:** fit chart after switching timeframe, the journal's look, trigger styles; synced to your journal account.
- Same login and database as the journal; fields come from the journal's `plan.json`.

Earlier versions (0.x) were development builds without a changelog.
