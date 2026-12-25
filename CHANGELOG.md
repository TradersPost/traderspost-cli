# Changelog

What changed in `tp` for the people who use it, newest first.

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
