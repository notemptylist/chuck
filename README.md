# chuck

An unofficial Blood client for the Charles Schwab Trader API. Not affiliated with Schwab.

**Status:** early and read-only. It covers login, token refresh, accounts, quotes and streaming. Orders are not written yet. Blood's `http` package is pre-alpha and unaudited.

## Try it

Register an app at [developer.schwab.com](https://developer.schwab.com) and wait for "Ready For Use". Then:

```sh
export SCHWAB_APP_KEY=... SCHWAB_APP_SECRET=...
blood run quotes_example.main -- login
blood run quotes_example.main -- AAPL MSFT
blood run quotes_example.main -- watch AAPL MSFT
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
- Prices and balances are `f64`.
