# ship

[English](README.md) | [简体中文](README.zh-CN.md)

Opinionated, guardrail-first iOS & macOS release CLI built on top of [`asc`](https://github.com/rorkai/App-Store-Connect-CLI) (App Store Connect CLI).

`ship` wraps common App Store Connect, TestFlight, Xcode build, and macOS notarization steps into predictable, non-interactive subcommands designed for both humans and AI coding agents — compiled as a single static Go binary with zero Ruby runtime dependencies.

## Features

- **Safe-by-default guardrails**: `ship beta` defaults to `--upload-only` (no accidental tester blasts); `ship release` attaches a build without submitting for review unless `--submit --confirm` is explicitly passed.
- **Dry-run everything**: Pass `--dry` (or `SHIP_DRY=1`) to inspect the exact underlying `asc` commands without mutating anything.
- **Zero-secret config**: Project metadata lives in `ship.yaml`; API keys and signing credentials are read strictly from environment variables and never printed.
- **Self-documenting for agents**: `ship help all` prints the complete command manual; `ship doctor` runs a read-only environment check with actionable fixes.
- **macOS notarization built in**: `ship notarize` submits `.dmg`/`.pkg` artifacts, waits for Apple's verdict, and staples the ticket only on approval.

## Prerequisites

`ship` delegates App Store Connect and Xcode operations to [`asc`](https://asccli.sh):

```sh
brew install asc
```

## Installation

### Homebrew (Recommended)

```sh
brew install douwantech/tap/ship
ship doctor
```

### Shell Installer (macOS / Linux)

Installs to `~/.local/bin/ship`:

```sh
curl -fsSL https://raw.githubusercontent.com/douwantech/ship/main/install.sh | sh
ship doctor
```

### From Source (Go 1.24+)

```sh
go install github.com/douwantech/ship/cmd/ship@latest
```

## Quick Start

1. Add a `ship.yaml` at your app repository root (see [`templates/ios/ship.yaml`](templates/ios/ship.yaml)):

```yaml
app:
  name: "Example App"
  identifier: "com.example.app"
asc_app_id: "123456789"
```

2. Export your App Store Connect API credentials:

```sh
export ASC_KEY_ID="YOUR_KEY_ID"
export ASC_ISSUER_ID="YOUR_ISSUER_ID"
export ASC_PRIVATE_KEY_PATH="/path/to/AuthKey_YOUR_KEY_ID.p8"
```

3. Verify your environment, bump the build number against App Store Connect, build, validate, and upload:

```sh
ship doctor
ship bump --next
ship build --workspace App.xcworkspace --scheme App --configuration Release
ship check build/App.ipa
ship beta build/App.ipa
```

## Commands

| Command | Description |
|---|---|
| `ship doctor` | Read-only check for `asc`, Xcode toolchain, ASC auth, and `ship.yaml` |
| `ship bump <ver> <build>` / `--next` | Update version/build number (`--next` queries ASC for next build number) |
| `ship build --scheme <name> [-- ...]` | Run `asc xcode archive` then `asc xcode export` into `build/<scheme>.ipa` |
| `ship certs [args...]` | Manage signing certificates and provisioning profiles (`asc signing`) |
| `ship notarize <artifact>` | Submit a signed `.dmg`/`.pkg` for Apple notarization and staple on success |
| `ship shots [args...]` | Generate, frame, and upload screenshots (`asc screenshots`) |
| `ship check <ipa>` | Validate an `.ipa` with Apple before uploading |
| `ship beta <ipa> [--group ...]` | Upload to TestFlight (`--upload-only` unless `--group` is specified) |
| `ship release <ipa> <version>` | Attach a build to an App Store version (add `--submit --confirm` to submit) |
| `ship help [command\|all\|config]` | Print concise index, per-command reference, or full manual |
| `ship version` | Print CLI version |

## Environment Variables

| Variable | Purpose |
|---|---|
| `ASC_KEY_ID` | App Store Connect API Key ID |
| `ASC_ISSUER_ID` | App Store Connect Issuer ID |
| `ASC_PRIVATE_KEY` / `ASC_PRIVATE_KEY_B64` / `ASC_PRIVATE_KEY_PATH` | `.p8` private key (raw text, base64, or file path) |
| `ASC_APP_ID` | Overrides `asc_app_id` from `ship.yaml` |
| `ASC_READ_ONLY=1` | Rejects all write operations in `asc` |
| `SHIP_DRY=1` | Prints underlying `asc` commands without executing them |

## CI Templates

Reusable GitHub Actions workflow and config templates live in [`templates/ios/`](templates/ios/).

## More from DouwanTech

All tools share the same Homebrew tap (`douwantech/tap`):

- **[BoltDisplay](https://boltdisplay.com/)** — Turn an idle Mac into a 5K wired external display and studio peripheral (`brew install --cask douwantech/tap/boltdisplay`)
- **[BoltClip](https://github.com/douwantech/boltclip)** — Fast offline macOS menu bar clipboard history manager with Vision OCR (`brew install --cask douwantech/tap/boltclip`)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CONVENTIONS.md](CONVENTIONS.md) for development guidelines, security rules, and release procedures.

## License

[MIT](LICENSE) © 2026 DouwanTech
