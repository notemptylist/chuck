# Changelog

Until 1.0, a new middle number (0.1 to 0.2) may break callers, and **Breaking** says how. A new last number does not.

## 0.5.3 (2027-01-01)

### Added

- You can keep the login yourself instead of in a token file, for example encrypted or in a keychain. `login_in_memory` signs in, `Client.login_to_save` gives the login whenever it changed, `Client.login_saved` confirms it is stored, and `Client.resume` picks it up again. Not yet tried against Schwab.

### Changed

- `Config.token_file` can be left out for that. `login` and `Client.open` still refuse a config without one, but `Config.validate` no longer does.

## 0.5.2 (2027-01-01)

### Added

- `Client.find_instruments` looks up stocks, funds, indexes and options by symbol, by the start of the description, or by a pattern for either. `Client.instrument_by_cusip` gets one by its CUSIP. Each has been tried against Schwab.
- `Instrument` has `exchange` and `cusip`. Positions, orders and transactions have the CUSIP too, where Schwab gives one.
- `instruments` in the quotes example.

## 0.5.1 (2027-01-01)

### Added

- `Client.transactions` lists what changed an account: trades, dividends, transfers and so on, with exact amounts. `Client.transaction` gets one by its id. Listing was tried against a year of one real account, where all trades were options with one leg.
- `Transaction.fees` adds up what a trade cost in fees. It gives `None` rather than a guess when the parts do not add up to the net amount.
- `transactions` in the quotes example.

## 0.5.0 (2027-01-01)

### Breaking

- `Error` has the new case `BadSymbol`. A `match` that lists every case needs it.

### Added

- `Client.option_chain` lists the options of a stock or index with their prices, greeks, volume and open interest. `ChainFilter` narrows it by side, expiration, strike and number of strikes. `OptionChain.truncated` says when Schwab left contracts out. Every field and filter has been tried against Schwab, with `AAPL` and `$SPX`.
- `Client.option_expirations` lists the days on which options expire. Tried against Schwab with `AAPL` and `$SPX`.
- `OptionSymbol` reads and writes the 21 character symbols that orders take, with exact strikes.
- `expirations` and `chain` in the quotes example.

### Changed

- Reads accept replies of up to 64 MiB, since a full option chain can be larger than the 8 MiB allowed before.

## 0.4.2 (2027-01-01)

### Added

- `Order.fills` lists what traded, with exact prices, and `Order.average_price` averages them. It gives `None` rather than a guess when the fills do not account for the whole filled quantity. Tried against a year of real option trades with one leg each, not with stock trades or spreads.
- `Order.is_open` says whether an order, or one inside it, may still trade.
- `Client.all_orders` lists the orders of every account, and `Order.account_number` says whose each one is.
- `open` and `fills` in the quotes example.

## 0.4.1 (2026-12-31)

### Added

- `Client.orders_like` helps after `OrderUncertain`. It lists recent orders for the same symbol, side and quantity as the one you sent. It only reads, and never decides or sends anything. Tried against Schwab with single stock orders, not with groups, and not yet after a reply that was really lost.
- `find` in the quotes example lists such orders from the last seven days.

## 0.4.0 (2026-12-31)

### Breaking

- `Stream.next` now returns `StreamEvent` instead of `Update`. Write `.Some(.Update(u))` where you had `.Some(u)`, and decide what to do about `Down` and `Back`.
- `Error` has the new cases `StreamInUse`, `StreamStopped` and `SymbolLimit`, and `Error.Stream` has a `service`. A `match` that lists every case needs them. Codes 12, 30 and 19 used to be `Stream`.

### Added

- `StreamEvent.Down` and `StreamEvent.Back` say when a stream loses its connection and when it is back, with the times between which updates may be missing. Reconnecting used to be silent.

### Fixed

- A stream that another program takes over no longer reconnects, so two programs do not keep cutting each other off. It fails with `StreamInUse`.
- Schwab's notices that it is ending a stream are no longer ignored.
- A subscription Schwab refuses is no longer sent again after each reconnect.

## 0.3.0 (2026-12-31)

Nothing here breaks callers of 0.2.1.

### Added

- `Client.candles` gets past prices between two times, from one-minute to monthly candles. Every width has been tried against Schwab with a stock. Minute candles can include a few thin ones from weekends and after an early close, even with `.Normal` hours.
- `Client.market_hours` says when markets are open on a day, with holidays and early closes. `MarketDay.is_open_at` checks a moment in it. Tried against Schwab for stocks and options on a normal day, a holiday and an early close.
- `hours` in the quotes example prints them for stocks and options.
- `history` in the quotes example prints the last 30 days of candles, daily or in any other width.

## 0.2.1 (2026-12-31)

### Fixed

- A read whose access token Schwab rejects (401) now refreshes it and tries once more. Orders are still sent only once: one that is refused this way fails, and the next call refreshes first.

## 0.2.0 (2026-12-31)

### Breaking

- `NewOrder` is now one order or a group. `NewOrder { legs, pricing, ... }` becomes `.Single(chuck.Ticket { legs, pricing, ... })`. `NewOrder.single(...)` is unchanged.
- A 429 from Schwab now fails with `RateLimited`. It used to be `Api`, or `Auth` when it came from a login or token refresh.
- `Error` has the new case `RateLimited`, and `Pricing` has `TrailingStop`, `MarketOnClose` and `LimitOnClose`. A `match` that lists every case needs them.

### Added

- `Client.replace_order` replaces a working order. Like placing, it is sent once and never retried.
- Order groups: one-cancels-other, triggers, and `NewOrder.bracket`.
- Trailing stops, by dollars or percent.
- Market and limit orders on close.
- `RateLimited` carries Schwab's wait in seconds, if it gave one.
- `probe` in the quotes example previews each kind of order.
- The MIT license.

### Tried for real

Placing, replacing and cancelling have each worked with a real order for one share of stock. Options, trailing stops, closing orders and order groups have not been placed for real.

## 0.1.0 (2026-12-31, not tagged)

The first version: login and token refresh, accounts, quotes, streaming, and listing, previewing, placing and cancelling orders.
