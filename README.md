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

## Use

```bash
tp login                      # opens your browser; add --live to allow trading with real money
tp account get
tp strategies list -o table
tp orders create <connection-account-id> --symbol AAPL --side buy --quantity 1 --order-type market --dry-run
tp streaming quotes AAPL MSFT # one line of JSON per message, until Ctrl-C
tp update                     # installs the newest release
```

`tp login` asks for read, configuration and **paper** trading by default. For scripts and CI set `TP_TOKEN` to a personal API token.
Run `tp --help` for every command; they follow the API one for one.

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
