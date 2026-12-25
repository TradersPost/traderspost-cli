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

## What you can do

- **Every operation of the API.** `tp --help` lists the commands, and `tp <command> --help` starts with examples to copy.
- **Name your accounts.** Use an account's name or its id, and set a default with `tp config set account "My account"`.
- **Follow live data.** `tp streaming all AAPL` shows orders, positions and quotes in one dashboard. `--watch` follows a list, as in
  `tp positions list --watch`.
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
