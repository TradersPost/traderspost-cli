# tp, the TradersPost command line

`tp` is a single binary for the [TradersPost API](https://docs.traderspost.io). Sign in with your browser, then read and change your
account, strategies, subscriptions, orders and positions, or follow live quotes, orders and positions, from a terminal or a script.

This repository holds the **releases** of `tp` and nothing else. The source is developed by the TradersPost team.

## Install

```bash
brew install traderspost/tap/tp                                                                       # macOS and Linux with Homebrew
curl -fsSL https://github.com/TradersPost/traderspost-cli/releases/latest/download/install.sh | sh    # macOS and Linux
irm https://github.com/TradersPost/traderspost-cli/releases/latest/download/install.ps1 | iex        # Windows (PowerShell)
```

Or download the archive for your system from the [releases page](https://github.com/TradersPost/traderspost-cli/releases) and put `tp`
on your path. Both scripts check the archive against `checksums.txt` first.

## Quick start

```bash
tp login                        # opens your browser; add --live to allow trading with real money
tp doctor                       # checks your login, accounts, broker connections and streaming
tp account get
tp strategies list              # a table at a terminal, JSON when piped
tp orders create "My account" --symbol AAPL --side buy --quantity 1 --order-type market --dry-run
```

`tp login` asks for read, configuration and **paper** trading by default. For scripts and CI, set `TP_TOKEN` to a personal API token.

## Examples

Replace `"Alpaca Paper"` with the name or id of one of your accounts, and the values in `<angle brackets>` with ids that the list
commands show. Orders, positions, quotes and options commands can leave the account out once you set a default. Commands that change the
account itself, such as `tp connection-accounts lock`, always need it named:

```bash
tp config set account "Alpaca Paper"
```

### Accounts and market data

```bash
tp connection-accounts list
tp connection-accounts get-broker-account "Alpaca Paper"          # cash, equity and buying power, read from the broker
tp quotes get "Alpaca Paper" --symbol AAPL
tp quotes list "Alpaca Paper" --symbols AAPL,MSFT,BTC-USD --watch
tp tickers list --query MNQ --include-contracts                   # futures roots and their contracts
tp options list-expirations "Alpaca Paper" --symbol AAPL
tp options list-strikes "Alpaca Paper" --symbol AAPL --expiration-date <yyyy-mm-dd> --option-type call
```

### Orders

```bash
tp orders create "Alpaca Paper" --symbol AAPL --side buy --quantity 1 --order-type market --dry-run
tp orders create "Alpaca Paper" --symbol AAPL --side buy --quantity 1 --order-type limit --limit-price 190.50
tp orders create "Alpaca Paper" --symbol AAPL --side sell --quantity 1 --order-type stop --stop-price 180 --time-in-force gtc
tp orders create "Alpaca Paper" --symbol BTC-USD --side buy --notional 25 --order-type market --time-in-force gtc
tp orders list "Alpaca Paper"                                     # open orders
tp orders list "Alpaca Paper" --status all --symbols AAPL,MSFT
tp orders get "Alpaca Paper" <order-id>
tp orders modify "Alpaca Paper" <order-id> --limit-price 191
tp orders cancel "Alpaca Paper" <order-id>
tp orders cancel-all "Alpaca Paper" --dry-run
```

### Positions

```bash
tp positions list "Alpaca Paper" --watch
tp positions get "Alpaca Paper" AAPL
tp positions close "Alpaca Paper" AAPL --dry-run                  # without --dry-run it asks first, then sends the exit order
tp positions close-all "Alpaca Paper" --dry-run
```

### Strategies, subscriptions and signals

```bash
tp strategies create --name "Breakout" --asset-class us_equity
tp strategies list --enabled --order-by newest_first
tp strategies get-webhook <strategy-id>                           # the address your alerts are sent to
tp subscriptions create --strategy-id <strategy-id> --connection-account-id <account-id> --mode paper
tp subscriptions list
tp subscriptions check-ticker-rollover                            # expired futures contracts
tp signals build --strategy-id <strategy-id> --source tradingview --body '{"payload": {"ticker": "AAPL", "action": "buy"}}'
tp signals submit --strategy-id <strategy-id> --body '{"payload": {"ticker": "AAPL", "action": "buy"}}' --dry-run
tp signals list --date-range today --status failed
tp trades list --date-range last_7_days --symbol AAPL
tp trades approve <trade-id>                                      # sends the orders of a manual trade to the broker
```

### Dashboard

```bash
tp dashboard                                                      # every account; enter opens one, esc goes back, q quits (not in an order form)
tp dashboard "Alpaca Paper"                                       # C cancels every open order, X closes every position
tp dashboard "Alpaca Paper" BTC-USD                               # one symbol: quote, price chart, orders and an order form
tp dashboard "Alpaca Paper" AAPL                                  # n opens the option chain, ? shows every key
```

### Streaming

```bash
tp streaming all                                                  # a dashboard of orders and positions
tp streaming all AAPL MSFT --account "Alpaca Paper"
tp streaming quotes BTC-USD -o json --min-interval-ms 1000
tp streaming orders
tp streaming positions
```

### Events

```bash
tp listen                                                         # one line of JSON for each order and position event
tp listen --on order.filled --notify                              # a desktop notification for each fill
tp listen --on 'order.*' --exec ./on-order.sh                     # your command, with the event on standard input
tp listen --forward-to https://example.com/hooks --test           # a signed sample, secret in TP_FORWARD_SECRET
```

`--forward-to` signs each request: `TradersPost-Signature` is `sha256=` and the HMAC-SHA256 of `TradersPost-Timestamp`, a `.` and
the body, keyed with your secret.

### Safety and scripting

```bash
tp connection-accounts lock "Alpaca Paper" --duration 30          # asks first: no new entries for 30 minutes, exits still go out
tp strategies disable <strategy-id>
tp positions list "Alpaca Paper" -f 'data[].symbol'
tp orders list "Alpaca Paper" -o json > open-orders.json
tp orders cancel-all "Alpaca Paper" --yes                         # --yes skips the question, for scripts
tp api GET /v1/account
```

## What you can do

- **Every operation of the API.** `tp --help` lists the commands, and `tp <command> --help` starts with examples to copy.
- **Name your accounts.** Use an account's name or its id, and set a default with `tp config set account "My account"`.
- **Watch and trade on one screen.** `tp dashboard` shows your accounts and drills into one, and a symbol of it. Every order,
  change, cancel and close, of one or of all, shows a preview and is sent only when you answer `y`. Pick an option contract
  by expiration and strike.
- **Follow live data.** `tp streaming all AAPL` shows orders, positions and quotes in one dashboard. `--watch` follows a list, as in
  `tp positions list --watch`.
- **Act on events.** `tp listen` runs your command, shows a notification or sends a signed webhook to your own server when an
  order or a position changes, and, where the server offers these events, when a signal arrives or a trade is done.
- **Preview first.** `--dry-run` shows what a write would do, on the commands that support it.
- **Keep environments apart.** A profile (`--profile`) has its own server, login and default account.
- **Reach the rest.** `tp api GET /v1/account` sends any request of the public API, `tp open` opens the web app, and `tp alias` saves
  a command under a name.
- **Complete as you type.** `tp completion bash|zsh|fish|powershell`.

## Scripts

- Output is JSON when piped. Pick part of it with `-f`, as in `-f 'data[].name'`, or choose `-o json`, `-o yaml` or `-o table`.
- A command that cannot be undone, such as a cancel, close or delete, asks first. A script has to pass `--yes`.
- The exit code is `0` for success, `2` for a mistake in the command, `3` when you are not signed in, `4` or `5` when the API refuses
  or fails, and `8` when a write was only partly done. Check the account before you send a write again.

## Updates

`tp update` installs the newest release. If you installed with Homebrew, run `brew upgrade tp`.
What changed in each version is in the [changelog](CHANGELOG.md).

## Documentation

- [API guides and reference](https://docs.traderspost.io)
- [Releases](https://github.com/TradersPost/traderspost-cli/releases)

## Verify a download

Every release is built by TradersPost's workflow and signed with Sigstore. Verify the signature of `checksums.txt`, then the archive
against it:

```bash
cosign verify-blob --bundle checksums.txt.sigstore.json \
  --certificate-identity-regexp '^https://github.com/TradersPost/traderspost/.github/workflows/traderspost-cli.yml@refs/tags/cli/v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com checksums.txt
sha256sum --check --ignore-missing checksums.txt
```

## Licence

Licensed under the [Apache License 2.0](LICENSE).
