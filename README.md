# chuck

An unofficial Blood client for the Charles Schwab Trader API. Not affiliated with Schwab.

**Status:** early. It covers login, token refresh, accounts, quotes, streaming and basic orders. **Placing and cancelling have only been tested against a stub, never with a real order.** Blood's `http` package is pre-alpha and unaudited.

## Try it

Register an app at [developer.schwab.com](https://developer.schwab.com) and wait for "Ready For Use". Then:

```sh
export SCHWAB_APP_KEY=... SCHWAB_APP_SECRET=...
blood run quotes_example.main -- login
blood run quotes_example.main -- AAPL MSFT
blood run quotes_example.main -- watch AAPL MSFT
blood run quotes_example.main -- orders
blood run quotes_example.main -- preview buy 1 AAPL 10.00
```

With the app credentials in Kubernetes, put `scripts/with-kube-creds` in front instead of exporting them.

## Use it

```blood
let client = chuck.Client.open(move config)?
if client.quote("AAPL")? is .Some(q) { ... }
let accounts = client.accounts(.Positions)?
let body = client.get_raw("/marketdata/v1/markets?markets=equity")?
```

Live data comes from a loop you own. There is no background thread:

```blood
let stream = chuck.Stream.connect(mut client)?
defer stream.close()
stream.subscribe(.Equities, ["AAPL"], chuck.EQUITY_FIELDS)
loop {
    let .Some(u) = stream.next(mut client, std.time.seconds(60))? else { continue }
    let tick = u.equity()
}
```

## Orders

```blood
let order = chuck.NewOrder.single(.Buy, 1, "AAPL", .Limit(decimal.Decimal.parse_exact("10.00")?))
let check = client.preview_order(hash, order)?    // places nothing
let id = client.place_order(hash, order)?         // real money
if id is .Some(n) { client.cancel_order(hash, n)? }
```

`hash` comes from `client.account_ids()`.

- Placing and cancelling send one request and never retry.
- **`OrderUncertain` means the order may have gone through.** Look at `client.orders(...)` before sending anything again.
- `place_order` returns no id when schwab gives none, as for some orders that fill at once.
- Stocks, options and multi-leg spreads work. Replacing orders, trailing stops and conditional orders (OCO, trigger) are not written yet.

## Setup

`main` provides the network: `provide { tls.awslc.Sys, tls.awslc.Live, http.Client.Host }`. See `examples/quotes`.

## Good to know

- Schwab ends every login after seven days. Calls then fail with `LoginRequired`; `login_expires_in` lets you warn ahead of time.
- Access tokens renew by themselves. Processes sharing a token file take turns, so only one refreshes.
- The token file is **not encrypted**. It is created with mode 0600.
- Failed reads are retried up to three times on 429, 5xx and dropped connections.
- A stream update holds only the fields that changed. `None` means "as before".
- `Stream.next` reconnects and subscribes again by itself. Updates sent while the link was down are lost.
- Schwab allows one stream per user at a time.
- Cash accounts have no `buying_power` or `equity`; use `cash_available_for_trading`.
- Quotes and balances are `f64`. Order prices are exact decimals.
