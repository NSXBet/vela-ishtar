<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-hero-dark.svg">
  <img src=".github/assets/banner-hero-light.svg" alt="vela-ishtar: what you spent on LLMs today, in the macOS menu bar. The border of the pill fills with your daily budget. For the users of one gateway, who have a token for it. For macOS 14 or newer on Apple Silicon, in Swift 6 and AppKit, with no dependencies." width="100%">
</picture>

<p align="center">
  <a href="#is-it-for-you"><b>Is it for you?</b></a>&nbsp;·&nbsp;
  <a href="#install"><b>Install</b></a>&nbsp;·&nbsp;
  <a href="#read-the-pill"><b>Read the pill</b></a>&nbsp;·&nbsp;
  <a href="#the-popover">The popover</a>&nbsp;·&nbsp;
  <a href="#your-data">Your data</a>&nbsp;·&nbsp;
  <a href="#development">Development</a>&nbsp;·&nbsp;
  <a href="#license">License</a>
</p>

# vela-ishtar

Vela Ishtar is a macOS menu bar app that shows what you spent today on one company's LLM gateway, against your daily budget. It is useful to people who already have a token for that gateway. Other people can read, build and test it, but the released app has no data to show them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-is-it-for-you-dark.svg">
  <img src=".github/assets/section-is-it-for-you-light.svg" alt="Is it for you?: vela-ishtar / who can use it, and limits" width="100%">
</picture>

## Is it for you?

| You have | What works |
| --- | --- |
| A token for the gateway | Everything: install the app and paste the token |
| Your own gateway | A build of your own, after you [change the address](docs/gateway.md) and answer one request in the format of the app. Read the [license note](#license) first |
| Neither | The code, the build and the tests. The released app opens, asks for a token, and stays empty |

Know these limits first:

- **The gateway address is in the code.** No setting changes it. Do not paste a token of another service: the app would send it to this gateway.
- **Apple Silicon only**, with macOS 14 or newer.
- **Apple did not notarize the app.** The Homebrew cask removes the quarantine flag, so macOS does not check the app when it opens.
- **A day ends at midnight UTC**, not at your midnight. The gateway counts the budget that way.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-install-dark.svg">
  <img src=".github/assets/section-install-light.svg" alt="Install: vela-ishtar / install, update, remove" width="100%">
</picture>

## Install

```sh
brew install --cask nsxbet/tap/vela-ishtar
open -a "Vela Ishtar"
```

The tap and the releases are public. The app has no window and no Dock icon: look for the pill near the clock. On the first launch it asks for your gateway token and saves it in the macOS Keychain. It needs no other permission.

Without Homebrew:

```sh
curl -LO https://github.com/NSXBet/vela-ishtar/releases/download/v1.0.5/VelaIshtar-1.0.5.zip
unzip VelaIshtar-1.0.5.zip -d /Applications/
```

If you downloaded the file with a browser, run `xattr -cr "/Applications/Vela Ishtar.app"` before you open it.

**Update.** The bell in the popover turns yellow when a new release exists, and gives you the command. The app never updates itself:

```sh
brew update && brew upgrade --cask vela-ishtar
```

After an update, macOS can ask for your login password, because it sees the new version as another app. Choose **Always Allow** to let it read the token again.

**Remove.** Turn off **Start at login** in the popover, then right-click the pill and quit. The app writes its history when it quits, so quit first:

```sh
brew uninstall --cask vela-ishtar
rm -r ~/Library/Application\ Support/VelaIshtar
security delete-generic-password -s com.nsxbet.velaishtar -a gateway-token
defaults delete com.nsxbet.velaishtar
```

The last three lines delete the history, the token and the preferences.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-read-the-pill-dark.svg">
  <img src=".github/assets/section-read-the-pill-light.svg" alt="Read the pill: vela-ishtar / border, amount, dot" width="100%">
</picture>

## Read the pill

The line is your spend in the last hour, and the number is your spend today. The border is the budget: it starts at the top and fills clockwise.

| Pill | State | When |
| --- | --- | --- |
| <img src="docs/assets/pill-dark.png" width="150" alt="Calm pill: $140.00, with a gray border drawn about a third of the way around"> | Calm | Below 50% of the daily budget |
| <img src="docs/assets/pill-notice-dark.png" width="150" alt="Notice pill: $240.00, with a yellow border drawn more than half of the way around"> | Notice | From 50% |
| <img src="docs/assets/pill-amber-dark.png" width="150" alt="Warning pill: $330.00, with an orange border drawn most of the way around"> | Warning | From 75% |
| <img src="docs/assets/pill-exhausted-dark.png" width="150" alt="Alarm pill: $380.00, with a closed red border"> | Alarm | From 90%. At 100% the budget is exhausted, and the number dims too |
| <img src="docs/assets/pill-stale-dark.png" width="150" alt="Stale pill: $180.40, with the border, the line and the number all dimmed"> | Stale | The last two requests or more failed. The numbers are the last good ones |
| <img src="docs/assets/pill-model-alarm-at-calm-global-dark.png" width="150" alt="Pill with a model limit alert: $140.00, with a calm gray border and a red dot at the left end"> | One model | A red dot: one model reached 90% of its own daily limit, or is blocked. The border still shows the whole budget |

The code of the app drew these pictures, with example numbers. The app asks the gateway for new numbers every 60 seconds.

- **No daily limit on your account:** the border stays faint.
- **A limit that is lifted for some time:** the red dot goes away until the limit returns.
- **A rejected token:** the popover opens and asks for a new one.
- **A small menu bar:** right-click the pill, then **Pill size**. *Compact* has no line and rounds the number. *Minimal* is the border alone. *Automatic* changes to it when the notch hides the pill.

The same menu copies today's spend, opens the history folder, and quits the app.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-the-popover-dark.svg">
  <img src=".github/assets/section-the-popover-light.svg" alt="The popover: vela-ishtar / one click for the details" width="100%">
</picture>

## The popover

Click the pill to open it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/diagram-popover-dark.svg">
  <img src=".github/assets/diagram-popover-light.svg" alt="The popover, drawn with example numbers, and the question that each part answers. How much today: $330.00 of $400 today. At what pace: Budget reached around 9:49 pm, and On track for about $4316 this month. Is one model near its own limit: Model C, $12 of $20. What was the day like: the spend by hour under the line of the budget, with your typical day in gray. Which models: model-a has 62% and costs $204.60, model-b has 30% and costs $99.00, and Other costs $26.40, with requests and the price per million tokens. How is the week: one cell for each day from Monday to Sunday, and a ring on today. The last row has the links Dashboard, API key and Start at login, and a dot that is green while the gateway answers." width="100%">
</picture>

- **Typical day** is the median of your last 14 recorded days. It appears when at least five of them have a reading for that hour.
- **API key** replaces the token. It never shows or copies the one you saved.
- **Without an answer from the gateway**, the popover dims and says how old the data is. It hides the week, the typical day and the split by model.

The [popover guide](docs/popover.md) has the rule behind each line, the bell and the version dot.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-your-data-dark.svg">
  <img src=".github/assets/section-your-data-light.svg" alt="Your data: vela-ishtar / what it keeps and sends" width="100%">
</picture>

## Your data

The app keeps these on your Mac. The two files are plain JSON:

| What | Where |
| --- | --- |
| The gateway token | macOS Keychain, service `com.nsxbet.velaishtar`, account `gateway-token` |
| Your spend by hour and your daily limit, for the last 90 days with data | `~/Library/Application Support/VelaIshtar/history.json` |
| Your cost and tokens of the month by model, for the last 7 days with data | `~/Library/Application Support/VelaIshtar/snapshots.json` |
| Pill size, last update check, skipped version | Preferences of `com.nsxbet.velaishtar` |

It sends two requests, and has no analytics:

| To | When | What it sends |
| --- | --- | --- |
| The gateway | Every 60 seconds, when you open the popover, and when the Mac wakes | `GET /v1/me/usage` with your token |
| `api.github.com` | At launch or when you open the popover, at most once in six hours | A request for the latest release of this repository. No token and no usage data |

**Dashboard** opens a page in your browser, and the app sends it nothing.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-development-dark.svg">
  <img src=".github/assets/section-development-light.svg" alt="Development: vela-ishtar / build and test" width="100%">
</picture>

## Development

You need macOS on Apple Silicon and the Xcode Command Line Tools. Xcode itself is optional.

```sh
git clone https://github.com/NSXBet/vela-ishtar.git
cd vela-ishtar
make test     # 275 unit tests
./build.sh    # builds and signs build/Vela Ishtar.app
```

`make run` builds the app and opens it. The local signature changes with each build, so macOS can ask for access to the Keychain again. A [signing certificate](docs/keychain-signing.md) stops that.

| Path | What |
| --- | --- |
| [`Sources/VelaCore/`](Sources/VelaCore) | The rules: thresholds, pace, history, week, releases. Foundation only, with unit tests |
| [`Sources/App/`](Sources/App) | The AppKit interface, the network and the Keychain. It has no unit tests |
| [`Tests/VelaCoreTests/`](Tests/VelaCoreTests) | The tests |
| [`Tools/snapshot_main.swift`](Tools/snapshot_main.swift) | Draws the pictures of the pill |
| [`docs/gateway.md`](docs/gateway.md) | The request, the answer, and how to use another gateway |
| [`docs/releasing.md`](docs/releasing.md) | How to publish a version |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed. The version dot shows its last three entries |

Two rules guide a change:

- **Never show a number that the data does not support.** A missing hour stays empty, and a split that does not add up stays hidden.
- **Move few pixels.** The height is the same for Today and Month, and each animation is off under Reduce Motion.

A rule goes in `VelaCore`, with a test. A bug fix there gets a test that fails without the fix.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-license-dark.svg">
  <img src=".github/assets/section-license-light.svg" alt="License: vela-ishtar / what the files say" width="100%">
</picture>

## License

This repository has no license file, so the default copyright rules apply to the code.
