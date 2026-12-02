# Contributing to ship

## Public Repository Security Rules

This repository is **public**. Before opening a pull request or pushing commits:

- **Never commit credentials or secrets**: API keys, tokens, passwords, private keys, `.p12`, `.p8`, `.env`, or webhook URLs must never enter git history. CI enforces secret scanning with `gitleaks`.
- **Never commit private company or customer data**: Use placeholders (`example`, `com.example.app`, `123456789`) in examples and templates.
- **Keep tooling generic**: App-specific config (`ship.yaml`) and signing secrets belong in each application's own private repository / CI secrets.

## Development & Tests

```sh
go test -v ./...
```

Follow the CLI design contract in [CONVENTIONS.md](CONVENTIONS.md).

## Maintainer Release Process

Pushing a semantic version tag (`vX.Y.Z`) triggers [`.github/workflows/release.yml`](.github/workflows/release.yml):

```sh
git tag v0.3.0
git push origin v0.3.0
```

The release workflow runs in the protected `release` GitHub Environment and:

1. Runs `go test ./...`.
2. Builds static binaries for macOS and Linux (`amd64` and `arm64`) via GoReleaser, signs and notarizes the macOS binaries with the Developer ID certificate, and publishes the GitHub Release with `checksums.txt`.
3. Updates `Formula/ship.rb` in [`douwantech/homebrew-tap`](https://github.com/douwantech/homebrew-tap) using a scoped deploy key.

Required `release` environment secrets:

| Secret | Description |
|---|---|
| `MACOS_SIGN_P12` | Base64-encoded Developer ID Application `.p12` certificate |
| `MACOS_SIGN_PASSWORD` | Password for the `.p12` file |
| `MACOS_NOTARY_ISSUER_ID` | App Store Connect Issuer ID |
| `MACOS_NOTARY_KEY_ID` | App Store Connect API Key ID |
| `MACOS_NOTARY_KEY` | Base64-encoded `.p8` private key |
| `HOMEBREW_TAP_DEPLOY_KEY` | Write-scoped SSH deploy key private key for `douwantech/homebrew-tap` |
