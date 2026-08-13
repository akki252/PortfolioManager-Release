# Portfolio Manager — releases

Release artifacts and the update manifest for Portfolio Manager, a **read-only** multi-account
Zerodha portfolio viewer that runs entirely on your own machine. It shows holdings, positions,
orders and funds across several accounts in one view. It cannot place, modify or cancel orders.

This repository holds only the published build and its version manifest. The source is kept
separately.

## Install

```bash
python3 -m venv ~/portfolio-app
~/portfolio-app/bin/pip install https://raw.githubusercontent.com/akki252/PortfolioManager-Release/main/portfolio_manager-0.2.0-py3-none-any.whl
~/portfolio-app/bin/portfolio-manager
```

Requires Python 3.11 or newer. The app binds to loopback only and opens a browser at the port it
claims. Your data — the database, encryption key and trading calendar — lives outside the package,
in your user data directory and OS keychain, so reinstalling to update does not touch it.

## `latest.json`

The update manifest. An installed copy fetches this file to learn whether a newer build exists.
The request carries no identifiers, no query parameters and no version — one plain GET. An install
that cannot reach this file reports a problem rather than claiming to be up to date.
