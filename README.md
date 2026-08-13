# Portfolio Manager

A **read-only** multi-account Zerodha portfolio viewer that runs entirely on your own machine. It
shows holdings, positions, orders and funds across several accounts in one view.

It cannot place, modify or cancel orders. That is a design guarantee, not a setting.

Your Zerodha sessions never leave your computer. The app talks to Zerodha and to nothing else,
apart from one check for a newer version — described at the bottom of this page.

This repository holds the published builds and their version manifest. The source is kept
separately.

---

## Before you start

You need **Python 3.11 or newer**. That is the only requirement.

To check what you have, open a terminal (macOS/Linux) or PowerShell (Windows) and run
`python3 --version` or `py --version`. If it is missing or older than 3.11, install it from
[python.org/downloads](https://www.python.org/downloads/).

Everything else — the interface, the sign-in, the database setup — is inside the download. There is
no configuration file to write, no API key to buy, and nothing to register with Zerodha.

---

## Install on Windows

Open **PowerShell**: press Start, type `PowerShell`, and open it.

Copy these three lines in one at a time:

```powershell
py -m venv $HOME\portfolio-app
& $HOME\portfolio-app\Scripts\pip install https://raw.githubusercontent.com/akki252/PortfolioManager-Release/main/portfolio_manager-0.2.0-py3-none-any.whl
& $HOME\portfolio-app\Scripts\portfolio-manager
```

The first line makes a private space for the app. The second downloads and installs it — this takes
a minute. The third starts it, and your browser opens automatically.

**To start it again another day, you only need the last line.**

### If something goes wrong on Windows

| What you see | What it means |
|---|---|
| `py : The term 'py' is not recognized` | Python is not installed, or was installed without the launcher. Reinstall from [python.org](https://www.python.org/downloads/) and **tick "Add python.exe to PATH"** on the installer's first screen. Then close PowerShell and open it again. |
| `Unexpected token '$HOME'` or similar | The `&` at the start of the line is missing. It is required — PowerShell needs it to run a program from a path held in a variable. |
| A window flashes and closes | You double-clicked instead of running from PowerShell. Run it from PowerShell so you can see any message. |
| `running scripts is disabled on this system` | You tried to "activate" the environment. You do not need to — the commands above call the program by its full path precisely so you can skip that step. |

Using **Command Prompt** rather than PowerShell? Drop the `&` and write `%USERPROFILE%` instead of
`$HOME`.

---

## Install on macOS or Linux

Open **Terminal** and run these three lines:

```bash
python3 -m venv ~/portfolio-app
~/portfolio-app/bin/pip install https://raw.githubusercontent.com/akki252/PortfolioManager-Release/main/portfolio_manager-0.2.0-py3-none-any.whl
~/portfolio-app/bin/portfolio-manager
```

The first line makes a private space for the app. The second downloads and installs it. The third
starts it, and your browser opens automatically.

**To start it again another day, you only need the last line.**

---

## Using it

When the app opens, sign in with Google. Then go to **Accounts → Log in with Zerodha**. Zerodha's
own login page opens in a new tab; finish it there, and your holdings appear.

To add a second account, log out of Kite in that tab first, then repeat. Each account is listed
under its real Zerodha id.

**To stop the app**, press Ctrl-C in the window it is running in. If it does not stop, close the
browser tab first — a live price feed holds it open — then try again.

Prices update live during market hours (equity 09:15–15:30 IST, commodities to 23:30). Outside
them you will see last traded prices and a note saying the market is closed. That is expected.

Zerodha logins expire around 06:00 IST each day. When that happens the account shows as expired and
you sign in again — that is normal, not a fault.

---

## Where your data is kept

| | Location |
|---|---|
| Windows | `%LOCALAPPDATA%\PortfolioManager` |
| macOS | `~/Library/Application Support/PortfolioManager` |
| Linux | `~/.local/share/PortfolioManager` |

Your encryption key and session secret are stored in your operating system's own credential store —
Credential Manager on Windows, Keychain on macOS — not in any file.

None of this lives inside the installed program, so **upgrading never touches your accounts**.

---

## Upgrading

The app tells you when a newer version is published. To upgrade, rerun the install line with
`--force-reinstall` and the newer version's URL, then start it again.

> If you installed **0.1.0**, it cannot tell you about updates — that version had a fault where the
> check never ran. Reinstall once using the 0.2.0 line above and it will work from then on.

## Reporting a problem

Press **Copy diagnostics** in the sidebar, under Sign out. It copies your version, what the app is
connected to, and recent errors, with passwords and tokens removed. Paste that into your report.

Windows in particular is supported by design rather than by testing — the app uses no
platform-specific code, but nobody has yet run it on Windows from start to finish. Reports from
there are especially useful.

## `latest.json`

The update manifest. An installed copy fetches this file to learn whether a newer build exists. The
request carries no identifiers, no query parameters and no version — one plain GET. An install that
cannot reach this file reports a problem rather than claiming to be up to date.
