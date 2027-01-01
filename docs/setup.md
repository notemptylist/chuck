# Setting up chuck

From nothing to your first quote. Most of the time goes into waiting for Schwab to approve your app.

## Before you start

You need:

- A Schwab brokerage account.
- [Blood](https://github.com/anomalyco/blood/releases) 0.0.30, and the Clang it builds with: 16 or newer, or 18 or newer on ARM (17 or newer for Apple Clang).

Two warnings:

- **chuck can trade with real money.** Nothing on this page places an order, but your login allows it. Schwab offers no practice account for this API that we know of.
- **The login is saved unencrypted.** Anyone who can read the token file can use your account until the login ends. chuck makes it readable by you only. Keep it, your app key and your app secret out of git.

## 1. Register an app with Schwab

We have not checked every step here against Schwab's current site, so names and fields may differ a little, and the form may ask for more than this.

1. Create an account at [developer.schwab.com](https://developer.schwab.com). It is separate from your brokerage login.
2. Create an app in the dashboard.
3. Add both API products: **Accounts and Trading Production** and **Market Data Production**. Quotes, price history and market hours come from the second.
4. Set the callback URL to `https://127.0.0.1`, with no `/` at the end. That is what chuck uses unless you tell it otherwise, and the two must match exactly.
5. If it asks for an order limit, that is how many order requests your app may make each minute. schwab-py recommends 120.
6. Wait until the status is **Ready For Use**. **Approved - Pending** is not ready yet. Users of other clients report waits of up to a few days.
7. Open the app and copy its **app key** and **app secret**.

## 2. Sign in

Get chuck, and give it your key and secret:

```sh
git clone https://github.com/notemptylist/chuck.git
cd chuck
export SCHWAB_APP_KEY='your app key'
export SCHWAB_APP_SECRET='your app secret'
blood run quotes_example.main -- login
```

If you registered another callback URL, also set `SCHWAB_CALLBACK_URL` to exactly that.

1. Open the address it prints.
2. Sign in and approve the app for your accounts. Use your **brokerage** login, since those are the accounts you are giving access to. We have not confirmed what happens with the developer one.
3. Your browser then fails to load a page at `127.0.0.1`. **That is expected.** What you need is in the address bar.
4. Copy the whole address and paste it into the terminal **within 30 seconds**. After that its code no longer works, and you have to run `login` again.

It says `signed in for seven days.` The login is saved in `~/.chuck/tokens.json`.

## 3. Get a quote

```sh
blood run quotes_example.main -- AAPL
```

```
AAPL  last 336.99  bid 336.85  ask 337.0
```

`history AAPL`, `hours` and `watch AAPL` are good to try next. The [README](../README.md) lists the rest.

## 4. Use chuck in your own program

Start a project:

```sh
blood new app
cd app
```

Replace `package.blood`. Blood asks you to allow what each package may do, which is what `caps` and `grants` are for:

```blood package.blood
Package {
    name: "app"
    version: "0.1.0"
    entry: "app.main"
    toolchain: "0.0.30"
    deps: [
        Dep { name: "chuck", source: .Git { url: "https://github.com/notemptylist/chuck.git", tag: "v0.5.3" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "http", source: .Git { url: "https://github.com/anomalyco/blood.git", rev: "942f98872737b49d7d35b4d5e4c5cbd0efe996b6", path: "pkg/http" }, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "tls.awslc", source: .Git { url: "https://github.com/anomalyco/blood.git", rev: "942f98872737b49d7d35b4d5e4c5cbd0efe996b6", path: "pkg/tls/awslc" }, caps: [.Fs, .Random], allow_ffi: true }
    ]
    grants: [
        Grant { via: ["http", "schedule"], source: .Git { url: "https://github.com/anomalyco/blood.git", path: "pkg/schedule" }, caps: [.Clock] }
        Grant { via: ["http", "tls"], source: .Git { url: "https://github.com/anomalyco/blood.git", path: "pkg/tls" }, caps: [.Fs] }
        Grant { via: ["http", "tls.io"], source: .Git { url: "https://github.com/anomalyco/blood.git", path: "pkg/tls/io" }, caps: [.Fs, .Net] }
    ]
}
```

Replace `main.blood`. It uses the login you saved in step 2:

```blood main.blood
namespace app

priv fn setting(name: str) -> str needs { std.sys.Env } fails { chuck.Error } {
    std.sys.Env.var(name) ?? fail .Config("set $name")
}

priv fn run()
    needs { http.Client, std.sys.Clock, std.sys.Env, std.sys.Fs, std.sys.Stdio }
    fails { chuck.Error, std.sys.IoError } {
    let client = chuck.Client.open(chuck.Config {
        app_key: setting("SCHWAB_APP_KEY")?,
        app_secret: std.Redacted.new(setting("SCHWAB_APP_SECRET")?),
        token_file: "${setting("HOME")?}/.chuck/tokens.json",
    })?
    // warn a day ahead, since only a person can sign in again.
    if client.login_expires_in() < 86_400 { std.sys.Stdio.eprintln("the login ends within a day") }
    if client.quote("AAPL")? is .Some(q) {
        std.sys.Stdio.write_out("AAPL last ${q.prices.last_price ?? 0.0}\n")?
    }
}

pub fn main() -> u8 {
    provide { tls.awslc.Sys, tls.awslc.Live, http.Client.Host } {
        try {
            run()?
            0
        } catch {
            std.sys.IoError { kind, path } => {
                std.sys.Stdio.eprintln("$path: $kind")
                1
            },
            e => {
                std.sys.Stdio.eprintln("$e")
                1
            },
        }
    }
}
```

Then fetch the packages and run it:

```sh
blood pkg lock
blood run
```

To sign in from your own program, show the user `chuck.authorize_url(config)` and pass the address they paste to `chuck.login`.

## Every seven days

Schwab ends each login after seven days, and using it does not extend it. Calls then fail with `LoginRequired`, and someone has to do step 2 again. `client.login_expires_in()` gives the seconds left, so that a program can ask in time. Signing in on a Sunday keeps it from ending during the trading week.

Programs on one computer can share a token file. They take turns renewing the login.

## When it does not work

| What you see | Likely cause | What to do |
|---|---|---|
| `set SCHWAB_APP_KEY` | The variable is not set in this terminal | Run the `export` lines again |
| `bad config: callback_url must start with https://` | `SCHWAB_CALLBACK_URL` starts with `http://` | Use `https://`, here and at Schwab |
| `that url holds no authorization code.` | Only part of the address was pasted, or you did not approve the app | Run `login` again and copy the whole address, which contains `code=` |
| `schwab refused the login (...)` | The code was older than 30 seconds or already used, or the secret or callback URL is wrong | Run `login` again and paste faster. If it keeps failing, compare all three with the dashboard |
| `not signed in, or the login ended.` | No login yet, or seven days have passed | Run `login` |
| `token file: ...` | `~/.chuck/tokens.json` cannot be read or is damaged | Delete that file and run `login` |
| `schwab says to slow down.` | Too many requests | Wait, then try again |

We have not seen these ourselves. They are what [schwab-py](https://github.com/alexgolec/schwab-py) and [Schwabdev](https://github.com/tylerebowers/Schwabdev) tell their users about Schwab's own pages and answers:

| What you see | Likely cause | What to do |
|---|---|---|
| "Access Denied" after signing in | The callback URL differs from the registered one, often by a `/` at the end | Make them the same |
| "We are unable to complete your request", or "Whitelabel Error Page" | The app is still **Approved - Pending**, or your kind of account is not supported | Wait for **Ready For Use** |
| `schwab answered 401` with "Client not authorized" | The app lacks one of the two API products | Add both |
| "App Registration Error" in the dashboard | A problem at Schwab | Write to traderapi@schwab.com |
