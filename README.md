# OpenUsage

A native macOS menu bar app for keeping an eye on your AI subscriptions. See usage limits, reset times, token counts, and model statistics for Claude, ChatGPT/Codex, Cursor, Gemini, and OpenCode in one place.

Built with Swift 6, SwiftUI, and AppKit for macOS 14 or later.

## Install

Install with Homebrew on macOS 14 or later:

```sh
brew install --cask jabreeflor/tap/openusage
open -a OpenUsage
```

Update with `brew upgrade --cask jabreeflor/tap/openusage`. Uninstall with `brew uninstall --cask jabreeflor/tap/openusage`. Uninstalling leaves preferences and provider credentials or logs in place.

Release builds are ad-hoc signed and not notarized by Apple, so on first launch macOS shows a "cannot verify" warning and quits the app. If you trust the release, choose **Open Anyway** in **System Settings > Privacy & Security**, or clear the quarantine flag:

```sh
xattr -dr com.apple.quarantine /Applications/OpenUsage.app
open -a OpenUsage
```

You can also download the universal ZIP from [GitHub Releases](https://github.com/jabreeflor/OpenUsage/releases), or [build from source](#build-and-run).

## Features

- **Usage at a glance:** provider tiles with depletion gauges and reset times, plus a compact menu bar indicator.
- **Token statistics:** 7-day and 30-day views, with an overview across providers and per-provider model breakdowns.
- **Account controls:** connection status, reconnect actions, and switches for individual token sources.
- **Configurable thresholds:** green below 50% usage, yellow from 50%, and red from 80% by default.
- **Demo mode:** explore the interface with fixture data without connecting accounts.

## Provider support

Subscription limits and token history come from separate sources. Token totals reflect the supported logs available on your Mac; they are not a complete account-wide billing record.

| Provider | Usage limits | Token history |
| --- | --- | --- |
| Claude | Anthropic usage endpoint, using the existing Claude Code login in macOS Keychain | Claude Code logs in `~/.claude/projects` |
| ChatGPT / Codex | Rate-limit events from local Codex CLI sessions, with sign-in checked through `~/.codex/auth.json` | Codex CLI logs in `~/.codex/sessions` |
| Cursor | Cursor usage endpoint, using the signed-in Cursor app session | No local token-history parser yet |
| Gemini | Gemini Code Assist (Gemini CLI) daily request quota via Google OAuth (`cloudcode-pa.googleapis.com`), separate from `gemini.google.com` web app quota; not yet verified against a live account | Gemini CLI logs in `~/.gemini/tmp` |
| OpenCode | Local login detection only; live subscription limits are not yet supported | `~/.local/share/opencode/opencode.db` and legacy JSON message files under `storage/message` |

Claude weekly limits, Codex weekly limits, and Cursor included usage were verified during development. See the [build log](docs/BUILD_LOG.md) for verification details and remaining issues. Provider APIs and local file formats can change.

## Releasing

Package a release with `./scripts/package-release.sh <version>` or the **Package release** GitHub Actions workflow. Either produces a universal app ZIP, its checksum, and a matching cask. Publish the ZIP to GitHub Releases, then update `Casks/openusage.rb` in [jabreeflor/homebrew-tap](https://github.com/jabreeflor/homebrew-tap). See [Homebrew distribution](docs/HOMEBREW.md) for details.

## Build and run

You need macOS 14+, Xcode with Swift 6 support, and [XcodeGen](https://github.com/yonaskolb/XcodeGen). The project was developed with Xcode 26.6.0. Install XcodeGen with Homebrew if needed:

```sh
brew install xcodegen
git clone https://github.com/jabreeflor/OpenUsage.git
cd OpenUsage
```

The supplied scripts explicitly select `/Applications/Xcode-26.6.0.app/Contents/Developer`. If your Xcode is installed there:

```sh
./scripts/build.sh
open build/Products/Debug/OpenUsage.app
```

For another Xcode installation, select its developer directory and run the build directly. For example, for `/Applications/Xcode.app`:

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcodegen generate --quiet
xcodebuild \
  -project OpenUsage.xcodeproj \
  -scheme OpenUsage \
  -configuration Debug \
  -destination 'platform=macOS' \
  -derivedDataPath build/DerivedData \
  CONFIGURATION_BUILD_DIR="$PWD/build/Products/Debug" \
  build
open build/Products/Debug/OpenUsage.app
```

OpenUsage runs in the menu bar, without a Dock icon. Click its indicator to open the dropdown, select a provider for its limits, or open **Statistics** and **Accounts**.

For live data, sign in to the corresponding CLI or desktop app first, then use **Sign in** or **Reconnect** in OpenUsage's Accounts window. Existing tool credentials are reused read-only. For Gemini, **Sign in** / **Reconnect** runs a browser Google OAuth flow (PKCE + localhost loopback callback) reusing the installed Gemini CLI's public installed-app OAuth client configuration — so Google's browser consent screen identifies **Gemini CLI** rather than a separately registered OpenUsage app — and stores OpenUsage's resulting tokens in the macOS Keychain. This tracks **Gemini Code Assist / Gemini CLI** quota (`cloudcode-pa.googleapis.com`), which is separate from **Gemini website** (`gemini.google.com`) web app limits. If an authenticated account has unavailable Code Assist quota (for example, missing setup or HTTP 403 permissions), Accounts offers both **Retry** and **Sign out** without looping through browser consent. Allow macOS Keychain access when prompted for Claude Code credentials. OpenCode token counting is off by default and can be enabled in Accounts.

## Try demo mode

With the script's Xcode installation available, this builds if necessary and launches with fixture data:

```sh
./scripts/run-demo.sh --open dropdown
./scripts/run-demo.sh --open statistics --select claude --range 7d
./scripts/run-demo.sh --open accounts --demo-scenario disconnected
```

You can also launch an already-built binary directly:

```sh
build/Products/Debug/OpenUsage.app/Contents/MacOS/OpenUsage --demo --open accounts
```

Quit the running instance before switching modes. Demo scenarios are `all`, `connecting`, and `disconnected`. `OPENUSAGE_DEMO=1` also enables demo mode. Demo providers use fixtures without reading live credentials, querying provider APIs, or changing live preferences. Use demo mode for screenshots and recordings.

## Privacy and data

OpenUsage reads existing tool credentials and session files without modifying or deleting those credentials or logs. Claude credentials come from Keychain; Gemini reuses `~/.gemini/oauth_creds.json` read-only (refreshing expired CLI tokens in memory only) or stores OpenUsage's own Google OAuth tokens exclusively in the macOS Keychain (`dev.jabree.OpenUsage`), and signing out of Gemini only removes OpenUsage's Keychain item. Other integrations read the relevant tool's existing credential file or local session database. Live Claude, Cursor, and Gemini integrations make authenticated requests to their respective providers.

Token logs are processed locally. Preferences and observed limit-hit history are stored locally, and limit-hit history begins with observations made by OpenUsage. Logs evicted to iCloud may need to download before they appear in totals.

## Development

[`project.yml`](project.yml) is the XcodeGen project definition; the generated `.xcodeproj` is ignored by Git.

| Path | Contents |
| --- | --- |
| `Sources/OpenUsage` | Menu bar app, windows, and presentation |
| `Sources/OpenUsageCore` | Providers, log parsers, aggregation, settings, and fixtures |
| `Tests/OpenUsageCoreTests` | Core unit tests |
| `Tests/Fixtures` | Synthetic provider responses and token logs |
| `design/reference` | UI design reference images |
| `docs` | Specification, implementation plan, and build history |

Run the core tests on Apple Silicon with the configured Xcode installation:

```sh
./scripts/test.sh
```

For a different Xcode installation or architecture, use the `DEVELOPER_DIR` selected above, generate the project, and run:

```sh
xcodebuild \
  -project OpenUsage.xcodeproj \
  -scheme OpenUsageCoreTests \
  -destination 'platform=macOS' \
  -derivedDataPath build/DerivedData \
  test
```

### Known limitations

- Codex rollout files larger than 16 MiB are skipped, which can leave an older limit reading visible. An undated rate-limit event can also outrank a timestamped event.
- An iCloud log download completing near its timeout can cause a duplicate read during refresh. Totals remain correct, but the extra read is unnecessary work.
- Gemini live quota support is wired to Google OAuth and Gemini Code Assist (`cloudcode-pa.googleapis.com`) matching Gemini CLI, tracks Gemini Code Assist / CLI daily request quota (not `gemini.google.com` consumer web chat quota), requires an installed Gemini CLI for public OAuth client configuration (or existing `~/.gemini/oauth_creds.json`), and remains unverified against a live Google account. OpenCode live limits and Cursor token history are incomplete, as noted above.

See [AGENTS.md](AGENTS.md) for contribution conventions and [docs/SPEC.md](docs/SPEC.md) for the product specification. Keep credentials, real account data, recordings, and GIFs out of Git.
