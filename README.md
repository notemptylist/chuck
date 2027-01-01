# chuck

An unofficial Blood client for the Charles Schwab Trader API. Not affiliated with Schwab.

**Status:** early. It covers login, token refresh, accounts, quotes, price history, market hours, instrument search, option chains, transactions, streaming and basic orders. **Placing, replacing and cancelling have each worked with a real order for one share of stock. Options, trailing stops, closing orders and order groups have not been placed for real.** Blood's `http` package is pre-alpha and unaudited.

## Try it

Register an app at [developer.schwab.com](https://developer.schwab.com) and wait for "Ready For Use". The [setup guide](docs/setup.md) goes through it step by step, and through using chuck in your own program. Then:

```sh
export SCHWAB_APP_KEY=... SCHWAB_APP_SECRET=...
blood run quotes_example.main -- login
blood run quotes_example.main -- AAPL MSFT
blood run quotes_example.main -- watch AAPL MSFT
blood run quotes_example.main -- history AAPL
blood run quotes_example.main -- hours
blood run quotes_example.main -- instruments AAPL,MSFT
blood run quotes_example.main -- expirations AAPL
blood run quotes_example.main -- chain AAPL 2027-01-15
blood run quotes_example.main -- orders
blood run quotes_example.main -- open
blood run quotes_example.main -- fills 365
blood run quotes_example.main -- transactions 365
blood run quotes_example.main -- find buy 1 AAPL
blood run quotes_example.main -- preview buy 1 AAPL 10.00
```

## Use it

```blood
let client = chuck.Client.open(move config)?
if client.quote("AAPL")? is .Some(q) { ... }
let candles = client.candles("AAPL", .FiveMinutes, from, to)?    // or .Day, .Week, ...
let days = client.market_hours([.Equity], .None)?    // today. each has is_open_at(time, .Regular)
let accounts = client.accounts(.Positions)?
let found = client.find_instruments("AAPL,MSFT")?    // unknown symbols are left out
let named = client.find_instruments(".*APPLE.*", .DescriptionPattern)?
let apple = client.instrument_by_cusip("037833100")?    // None if schwab does not know it
let body = client.get_raw("/marketdata/v1/markets?markets=equity")?
```

Live data comes from a loop you own. There is no background thread:

```blood
let stream = chuck.Stream.connect(mut client)?
defer stream.close()
stream.subscribe(.Equities, ["AAPL"], chuck.EQUITY_FIELDS)
loop {
    match stream.next(mut client, std.time.seconds(60))? {
        .Some(.Update(u)) => { let tick = u.equity() ... },
        .Some(.Down { .. }) => { ... },          // connection lost: the prices you hold may be old
        .Some(.Back { since, .. }) => { ... },   // connected again: fetch what you missed
        .None => { ... },                        // nothing came in time
    }
}
```

## Options

```blood
let days = client.option_expirations("AAPL")?
let chain = client.option_chain("AAPL", chuck.ChainFilter {
    right: .Some(.Put), from: .Some(days[0].date), to: .Some(days[0].date), strike_count: .Some(10),
})?
for o in chain.contracts { ... }    // symbol, strike, expires, bid, ask, delta, open interest, ...
let order = chuck.NewOrder.single(.BuyToOpen, 1, chain.contracts[0].symbol, .Limit(price))
let parts = chuck.OptionSymbol.parse("AAPL  240517P00190000")?    // and parts.symbol() to go back
```

- Tried against Schwab with `AAPL` and `$SPX`.
- Strikes are exact decimals. Prices and greeks are `f64`, and `None` if Schwab gives none.
- Each contract's `json` holds everything Schwab said about it.
- A busy symbol has thousands of contracts, so use a filter. `chain.truncated` is true if Schwab left some out.

## Orders

```blood
let order = chuck.NewOrder.single(.Buy, 1, "AAPL", .Limit(decimal.Decimal.parse_exact("10.00")?))
let check = client.preview_order(hash, order)?    // places nothing
let id = client.place_order(hash, order)?         // real money
if id is .Some(n) {
    let new_id = client.replace_order(hash, n, better)?   // real money too
    if new_id is .Some(m) { client.cancel_order(hash, m)? }
}
```

`hash` comes from `client.account_ids()`.

Afterwards, see what traded and what is still open:

```blood
let o = client.order(hash, id)?
for f in o.fills() { ... }        // symbol, side, quantity, exact price and time
let paid = o.average_price()      // None if the fills do not account for everything
let all = client.all_orders(from, to)?            // every account, up to 60 days back
let open = all.filter { o => o.is_open() }        // a status chuck does not know counts as open
```

Prices are before fees, which Schwab does not list with orders. Transactions have them:

```blood
for t in client.transactions(hash, from, to, [.Trade])? {    // leave out the kinds for all of them
    ...    // t.order_id, t.net_amount after fees, t.fees(), and t.items for what moved and each fee
}
```

`fees()` is `None` if a trade's parts do not add up to its net amount. Schwab gives at most a year at once. One order can have several transactions. chuck does not work out profit and loss.

A `NewOrder` is one order or a group. Previewing and placing work the same for both:

```blood
let bracket = chuck.NewOrder.bracket(
    chuck.Ticket.single(.Buy, 5, "XYZ", .Limit(entry)),
    chuck.Ticket.single(.Sell, 5, "XYZ", .Limit(target)),
    chuck.Ticket.single(.Sell, 5, "XYZ", .TrailingStop { by: .Percent(two) }),
)
let one_or_other: chuck.NewOrder = .OneCancelsOther([order_a, order_b])
let until_canceled: chuck.NewOrder = .Single(chuck.Ticket { legs, pricing, lasts: .UntilCanceled })
```

- Placing, replacing and cancelling send one request and never retry. A group is one request.
- Replacing takes the whole new order and gives it a new id.
- **`OrderUncertain` means the order may have gone through.** Look at `client.orders_like(hash, order, before)` before sending anything again, where `before` is the time just before you sent it. It lists recent orders for the same symbol, side and quantity, and leaves the decision to you.
- **An empty list does not prove that nothing was placed.** The order may take a while to show up, so wait and ask again.
- `place_order` returns no id when schwab gives none, as for some orders that fill at once.
- Stocks, options, multi-leg spreads, trailing stops, closing orders, one-cancels-other, triggers and brackets are written. Trailing stop-limits are not.
- Schwab accepted previews of trailing stops, closing orders, one-cancels-other and brackets. None has been placed for real. `probe AAPL LOW HIGH` in the example previews each kind.
- The preview of a one-cancels-other has no `order_value` or `commission`.

**Coming from 0.1.0:** some types changed. See the [changelog](CHANGELOG.md).

## Setup

`main` provides the network: `provide { tls.awslc.Sys, tls.awslc.Live, http.Client.Host }`. See `examples/quotes`.

## Keep the login yourself

The token file is not encrypted. To store the login another way, leave out `token_file`:

```blood
let client = chuck.login_in_memory(config, callback)?      // or, after a restart:
let client = chuck.Client.resume(config, decrypt(stored))?

// after calls, since the login is renewed about every 30 minutes of use:
if client.login_to_save() is .Some(login) {
    store(encrypt(login.expose()))?
    client.login_saved()
}
```

Anyone with that text can trade in the account until the login ends. Programs that share a login this way do not take turns renewing it, so use one program at a time, or a token file.

## Good to know

- Schwab ends every login after seven days. Calls then fail with `LoginRequired`; `login_expires_in` lets you warn ahead of time.
- Access tokens renew by themselves. Processes sharing a token file take turns, so only one refreshes.
- If Schwab rejects an access token early, a read refreshes it and tries once more. An order is never sent again: it fails with `Api` and status 401, and the next call refreshes first.
- The token file is **not encrypted**. It is created with mode 0600. You can [keep the login yourself](#keep-the-login-yourself) instead.
- Failed reads are retried up to three times on 429, 5xx and dropped connections. If Schwab names a wait, each retry waits that long, up to a minute.
- Asking too often fails with `RateLimited`, which carries Schwab's wait in seconds if it gave one. A rate-limited order was not placed, and is not retried.
- A stream update holds only the fields that changed. `None` means "as before".
- `Stream.next` reconnects and subscribes again by itself. It reports each outage once, with `Down` and then `Back`. Updates sent in between may be lost, and chuck does not fetch them: use `candles` or `quotes` for prices and `orders` for fills.
- A dead connection can take 35 seconds to notice. `since` is when Schwab was last heard from.
- Schwab allows one stream per user at a time, and a new one ends the one before. When that happens, `Stream.next` fails with `StreamInUse` from then on and does not reconnect. Calling `Stream.connect` again cuts the other program off.
- A subscription Schwab refuses is dropped, and `Stream.next` fails once to say so. You can go on calling it.
- Searching instruments by `.Description` finds only descriptions that start with your text, and nothing if it has a space. Use `.DescriptionPattern` for the rest, in capitals. A broad search can return thousands.
- Cash accounts have no `buying_power` or `equity`; use `cash_available_for_trading`.
- Quotes and balances are `f64`. Order prices are exact decimals.
