# Changelog

What changed in `tp` for the people who use it, newest first.

## 0.8.0

**New**

- `tp new my-app --server typescript` makes an app whose server is in TypeScript too, so that the whole app is in one language.

## 0.7.1

**Fixed**

- An app that `tp new` makes from a demo has a README of its own, with its name and how to run it, in place of the one of the demo.

## 0.7.0

**Breaking changes**

- `tp` 0.6.0 and older cannot read the stream any more, because its messages have a new shape. Update `tp` to keep `tp streaming`, `tp listen`, `tp dashboard` and `--watch` working.
- A line of JSON from `tp streaming` is the message in that shape. `context` says whose it is, in place of the `connection_account_id`, `mode` and `broker_slug` at the top and of the `source` of a quote. `channel` replaces `stream`. `event` and `occurred_at` are on every one, `null` where they do not apply. `data` holds what the message is about under its name: `data.order` and its `data.fill`, `data.position`, `data.quote`, `data.signal`, `data.trade`, and `data.orders` or `data.positions` of a snapshot. Change a `--filter` such as `data.symbol` to `data.quote.symbol` or `data.order.symbol`.
- One `status` message says that a broker connection, a market data feed or your signals and trades stopped or came back, in place of `account.status` and `source.status`. `context` says which, and `data.status` has its `state`, `reason` and `since`. What an `access.changed` message added and removed is in `data.access`.
- An event of `tp listen` (printed, or given to `--exec` and `--forward-to`) uses the same names: `{"id", "type", "ts", "context", "channel", "event", "occurred_at", "data"}`. `account.id` is `context.connection_account_id`. `time` is `occurred_at`, which is `null` when the broker gives no time, and `ts` is when the server sent it. `data` holds what the event is about under its name: `{"order", "fill"}`, where `fill` is `null` when nothing filled, `{"position"}`, `{"signal"}` or `{"trade"}`. So `data.symbol` is `data.order.symbol` or `data.position.symbol`, and `data.id` of a trade is `data.trade.id`. `id`, `type` and `--on` are unchanged.
- Events that `tp listen` still keeps on disk from an older version are not sent: they are moved to the `failed` folder and named. Let it deliver them before you update.

**New**

- `tp new` starts a trading app of your own: an empty app for iPhone, Android, the Mac and the browser, the same with a server that keeps the sign-in, a program without a screen in one of eight languages, or a copy of a demo app or of any repository on GitHub with a `traderspost.json`. It asks what you want at a terminal and takes flags in a script.
- `tp analytics` shows the results of your Analytics page: `get-summary` for every metric, `get-cumulative-pnl`, `get-calendar` by day, week or month, `get-breakdown` by symbol, strategy, connection account or asset class, and `list-trades` and `get-trade` for the trades. It needs the scope `read:analytics`: a login from before it needs `tp login` again.
- `tp market get-calendar` lists the trading days of a market with their hours. Holidays are left out and early closes are marked.
- `tp market get-clock` shows whether a market is open, and when it next opens and closes.
- `tp stocks list-dividends` lists cash dividends of stocks, by symbol and ex-dividend date.
- `tp stocks list-splits` lists stock splits, reverse splits and stock dividends, by symbol and date.

**Fixed**

- `tp listen` and `tp streaming events` say again when signal or trade events stop arriving after they came back.

## 0.6.0

**Breaking changes**

- The quantity and market value of a short position are negative in position lists. A script that negated either should take its absolute value first.
- Streamed quotes name their source as other commands do: `binance`, `bybit`, `crypto-com`, `kraken` or `ts`.
- A position's unrealized P&L, market value and average entry price are empty (`null`) when the broker does not report them, not `0`.

**Fixed**

- An empty `--account`, such as from an unset shell variable, is refused. It used to follow every account.

**New**

- `tp bars list` shows the historical price bars (candlesticks) of a symbol from your broker, and `tp bars list-market-data` those of TradersPost's own market data.
- `tp listen` acts on order and position events, and on signal and trade events where the server offers them, as they happen: it prints each as a line of JSON, runs a command (`--exec`), shows a desktop notification (`--notify`) or sends a signed POST to your URL (`--forward-to`). `--on` picks the events and `--test` sends a sample. After a reconnect or a restart it reads how orders ended meanwhile. With `--forward-to` or `--exec`, events are kept on disk until delivered and retried for up to a day (`--retry-for`), a status file says what is delivered and waiting, and `--concurrency` sets how many run at once. It exits with an error when a stream you asked for ends for good. Signal and trade events need the scope `stream:events` and a server that offers them: run `tp login` again if your login is older. It passes on types of those events that are added later. It refuses TradersPost webhook URLs.
- `tp streaming events` prints the signals your account receives and the trades that are submitted, fail, are rejected, ignored or replaced, as they happen. It needs the scope `stream:events`: a login from before it needs `tp login` again.
- `tp dashboard` is one full screen for your accounts: balances and open profit or loss of each, then the positions, orders and pending trades of one, then a symbol of it. You can place, change and cancel orders, close a position, and cancel every order or close every position of an account there. Each shows a preview and is sent only when you answer `y`, and a live account is marked. It reads nothing on a timer: order and position events update it, equity and the P&L of each position move with the quotes, and `r` reads again.
- Today's P&L of an account in `tp dashboard` is the Day's P&L of the web app, for Tradovate too, where the broker reports it. For other brokers it stays the sum of the open positions'.
- Order forms, confirmations, results and the screen of an order in `tp dashboard` open in a box over the screen, which stays where it was.
- A new order in `tp dashboard` can be given as an amount of money instead of a quantity, where the broker takes fractional orders.
- Left and right step the quantity or amount of an order form in `tp dashboard` down and up.
- The account's equity, buying power and profit stay in sight on the screen of a symbol in `tp dashboard`.
- A `tp dashboard` window of 30 rows or more keeps its boxes and profit bars however many rows a screen has.
- `tp dashboard` neither reads nor shows balances for a broker that reports none (ProjectX and the prop firms on it).
- `tp dashboard` asks once more, a few seconds later, for a read that found the API unavailable.
- A `tp dashboard` close shows the estimated price, value and open P&L from the streamed quote where the broker's preview gives none.
- `s` on an order in a `tp dashboard` account opens its symbol.
- `tp dashboard` shows a leveraged account's exposure (what its positions are worth, and how many times its equity) instead of an allocation of its equity.
- `tp dashboard` shows live prices for an account whose broker sends none (such as Tradovate), from the feed the web app uses.
- Symbol search in `tp dashboard` lists the dated futures contracts, nearest expiration first.
- The browser page after `tp login` is new: it says the sign-in was approved, to be finished in the terminal, and offers commands to try next.
- `tp dashboard` marks a live account with a red badge and a banner, follows a light or dark terminal, and takes the answer to a question only once it has been on screen for a moment. A paste never answers one.
- What came of an order in `tp dashboard` is a card that follows the order to filled, canceled or rejected, with `c` to cancel it while it is open and `d` for every field. A cancel or close of all is a table with a row for each order or position. A suggested limit price is rounded to the smallest price move of the symbol.
- Enter on an order in `tp dashboard` opens it, with its prices, fill, status and history, and `c` and `m` to cancel or change it while it is open.
- The question before an order in `tp dashboard` says what will be sent with one figure a line, and names the open orders that stay working after a close. `d` shows every field, grouped, and the command on lines that can be copied.
- In `tp dashboard`, the estimated price, estimated value and open P&L in the question before a close or a market order follow the live quotes (a buy at the ask, a sell at the bid; a delayed quote says so), the order form shows a live bid and ask, the option chain says which contracts are live, and the boxes color sides, paper or live, P&L and statuses.
- In `tp dashboard`, `n` on a stock or index shows its option chain where the broker lists options: pick the expiration, the strike and a call or put, then order that contract.
- The dashboard of `tp streaming all` and `tp positions list --watch` shows each open position's profit or loss, moving with the last trade. Amounts counted in a coin keep the coin's decimals. This needs the scope `stream:market`.
- A wide terminal shows two panes in `tp dashboard`: the order form, an order, a symbol or the option chain with what it is about beside it. Only the left one takes keys. A narrow terminal is unchanged.
- `tp dashboard` starts an account on its first position, keeps the account's money and column names in sight as the screen scrolls, warns of a wide spread beside the form, says the day of a quote that is not today's, marks the price between the strikes of a chain, and totals the accounts it can read, saying of how many.
- Tables at a terminal round money and color profit and loss; prices, quantities, JSON, `--filter` and piped output keep every digit. A record lists its id, name and status first, and rows have no rules between them.
- Help lists the commands by what they are for and names fewer global flags under a command, and a mistyped flag or a symbol given as an account says what was likely meant.
- Positions, quotes and tickers show the values needed to work out profit and loss, such as the point value and the minimum price move.

**Security**

- `tp logout` ends the login at the server too, so a copy of its tokens stops working. Before, it only deleted them from your machine. If the server cannot be reached, you are still signed out on your machine and a warning says that the login may still be live.
- `tp login` over an existing login ends the earlier one. A running `tp streaming` goes on with the new login.

## 0.5.0

**Streaming**

- When you name accounts with `--account`, `tp` says which of them it does not follow, and why, instead of leaving them out silently.
- `--mode` works when you watch orders or positions live.
- An account that is both live and paper under one id is shown as two accounts.
- An account you may no longer see leaves the live dashboard.

**Fixed**

- Two `tp update` runs at once can no longer interfere with each other.
- An `--idempotency-key` of only spaces is refused, as an empty one already was.

**Security**

- Text from the server can no longer send control codes to your terminal through an error or a stream message.
- A streaming connection follows no redirect, so its ticket is never sent to another address.

## 0.3.0

**Breaking changes**

- Commands that cancel, close, delete or cannot be undone ask first. A script, which has no terminal to ask at, needs `--yes`.
- An order that was rejected or whose outcome is unknown, ids that were not found and a blocked preview no longer exit 0.
- Plain `http` is only accepted for your own machine, and a damaged settings file stops the command instead of meaning production.

**New**

- `tp streaming all` follows orders, positions and quotes together, in a dashboard that updates in place.
- `--watch` follows a list: positions, orders and quotes live, other lists by asking again.
- `--next` shows the page after the last one a list showed.
- Name a connection account instead of giving its id, and set a default one.
- Profiles keep their own server, login and default account.
- `tp doctor` checks the server, your login, your accounts and streaming.
- `tp api` sends any request of the public API, `tp open` opens the web app, and `tp alias` saves a command under a name.
- `--debug` reports each request, without its headers or body.
- Tables, cards and colored help at a terminal. Piped output has no colors, and `NO_COLOR` turns them off.
- Tab completion for accounts, ids and symbols.
- A daily line says when a newer version exists. `TP_NO_UPDATE_NOTIFIER` turns it off.

**Fixed**

- A sign-in or a request to the API no longer follows a redirect, so a login or an order is never sent to another address.
- Ctrl-C during a write names the idempotency key, so the call can be repeated safely.
- `tp update` leaves an install made with Homebrew to `brew`.

## 0.2.0

**Breaking changes**

- The API address, stream gateway and certificate authority are flags and saved settings (`tp config set`). `TP_API_URL` is no longer read.
- Lists no longer have `--all`, which could send many requests.

**New**

- `gateway-url` and `ca-cert` settings, for another environment or a private certificate authority.
- Downloads are about a quarter smaller, and `tp` starts in about half the time.

## 0.1.0

The first release.

- Sign in with your browser, or set `TP_TOKEN` to a personal API token.
- A command for every operation of the TradersPost API: accounts, strategies, subscriptions, orders, positions, trades and more.
- `--dry-run` shows what an order would do and sends nothing to the broker.
- `tp streaming` follows quotes, orders and positions live.
- Install with Homebrew, the install scripts or a signed archive, and update with `tp update`.
