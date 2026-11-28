---
name: app-signing-and-release
description: >-
  Use when setting up or troubleshooting multi-OS app code signing, notarization,
  packaging, or release distribution: macOS Developer ID Application (.p12) and
  App Store Connect (.p8) notarization/stapling, Windows Authenticode signing
  (Certum Cloud OV / SimplySign vs Azure Artifact Signing), Linux AppImage and
  .deb packaging (Wails v3 / GTK4 / WebKitGTK), GoReleaser CLI releases,
  Cloudflare R2 Custom Domains with Cache Rules and CORS, Cloudflare Pages Deploy
  Hooks, GitHub Environments and Tag Rulesets, or shared latest.json release
  manifests.
---

# App Signing & Release Pipeline

End-to-end architecture and verified procedures for signing, notarizing, packaging,
and distributing private-repo CLI and desktop apps (Go / Wails v3 / Astro or static
sites) via GitHub Actions, Cloudflare R2, and Cloudflare Pages.

## Reference Architecture

```text
Private app repo (GitHub Actions)
  ├── CLI release (GoReleaser, CGO_ENABLED=0, Linux runner)
  ├── Desktop release (hybrid runners: macos-15, windows-latest, Linux x64 + ubuntu-24.04-arm)
  │     └── publish job merges releases/latest/latest.json + POSTs CF_PAGES_DEPLOY_HOOK
  ▼
Cloudflare R2 (Custom Domains, .r2.dev disabled)
  ├── dl-staging.<domain>  ← bucket <app>-releases-staging
  └── dl.<domain>          ← bucket <app>-releases-prod
  ▼
Cloudflare Pages (static site fetches latest.json at build time)
  ├── staging.<domain>     (PUBLIC_DL_ORIGIN=https://dl-staging.<domain>)
  └── <domain>             (PUBLIC_DL_ORIGIN=https://dl.<domain>)
```

Keep a **public, zero-source `<org>/<app>-feedback` repo** (Issues, Discussions,
and GitHub Private Vulnerability Reporting enabled; Wiki/Projects disabled) so
users can report bugs and security issues without exposing private source code.

## Quick Decision Tree

| Area | Standard Choice | Deep-Dive Reference |
|---|---|---|
| macOS `.app` & `.dmg` signing/notarization | `macos-15` matrix (`arm64` + `amd64`), Developer ID `.p12` + ASC `.p8`, ephemeral keychain, `notarytool --wait`, `stapler`, `spctl --assess` | [apple-signing-notarization.md](./references/apple-signing-notarization.md) |
| Windows `.exe` & NSIS signing | `windows-latest` (`amd64` + `arm64`, `CGO_ENABLED=0`), Certum Cloud Standard OV (SimplySign + TOTP, `http://time.certum.pl`), fail-closed on `production` | [windows-certum-signing.md](./references/windows-certum-signing.md) |
| Linux `.AppImage` & `.deb` | Self-hosted `x64` for `amd64`, GitHub-hosted `ubuntu-24.04-arm` for `arm64` (native GTK4/WebKitGTK 6.0), `wails3 generate appimage` + `nfpm` | [linux-wails-packaging.md](./references/linux-wails-packaging.md) |
| R2, Cache Rules, Pages, GitHub Envs & CI | Scoped R2 tokens per env, Custom Domains, 2 Cache Rules, Pages Deploy Hooks, Tag Rulesets on GitHub Team, merged `latest.json` | [r2-pages-github-ci.md](./references/r2-pages-github-ci.md) |

## Standard Environment Secrets Contract

Configure identical secret names in both `staging` and `production` GitHub Environments
(with separate bucket-scoped R2 tokens and separate Pages Deploy Hooks per environment):

| Group | Secrets |
|---|---|
| Cloudflare R2 | `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET`, `R2_ENDPOINT` |
| Cloudflare Pages | `CF_PAGES_DEPLOY_HOOK` |
| Apple Signing & Notarization | `APPLE_CERTIFICATE_P12_BASE64`, `APPLE_CERTIFICATE_PASSWORD`, `APPLE_TEAM_ID`, `APPLE_API_KEY_P8_BASE64`, `APPLE_API_KEY_ID`, `APPLE_API_ISSUER_ID` |
| Windows Signing (Certum Cloud OV) | `CERTUM_USER`, `CERTUM_OTP_URI`, `CERTUM_CERT_SHA1` |

Every GitHub Actions job that reads environment secrets (`macos`, `windows`, `publish`)
**must** declare:
```yaml
environment: ${{ github.event_name == 'workflow_dispatch' && inputs.environment || 'production' }}
```

## Critical Gotchas Checklist (Read Before Building)

1. **Azure Artifact Signing requires 3+ years of business history** (a DUNS number does not waive it). For younger companies, use **Certum Cloud Standard OV (SimplySign)** (~$100/yr, 1–3 business days vetting) and save the `otpauth://` QR URI during activation.
2. **Version formats differ per OS packager** for prereleases like `v0.1.1-ea.1-rc.1`:
   - Full tag (`v0.1.1-ea.1-rc.1`) → artifact filenames and R2 path `releases/<version>/`.
   - Semver (`0.1.1-ea.1-rc.1`) → `config.yml`, `CFBundleShortVersionString`, Windows `info.0000.ProductVersion`.
   - Numeric triplet (`0.1.1`) → **required** for `CFBundleVersion`, Windows `info.json` `fixed.file_version`, and NSIS `VIProductVersion` (non-numeric prerelease strings fail `makensis`).
   - Debian tilde (`0.1.1~ea.1~rc.1` + `version_schema: none` in `nfpm.yaml`) → ensures prereleases sort below `0.1.1` in `dpkg`.
3. **Sign Windows `.exe` before NSIS, and invoke `makensis` directly**: Wails' `windows:create:nsis:installer` depends on `windows:build`, which overwrites the signed `.exe`. Run `windows:build` → sign `.exe` → `wails3 generate webview2bootstrapper` + `makensis` → sign `*_setup.exe`.
4. **Linux `arm64` AppImage cannot cross-package on `x64`**: `wails3 generate appimage` uses `runtime.GOARCH`, `ldd`, and host `/usr/lib` WebKit helpers. Use GitHub's standard `ubuntu-24.04-arm` runner (available on Team private repos).
5. **AWS CLI v2.23+ breaks Cloudflare R2 uploads by default**: Always set `AWS_REQUEST_CHECKSUM_CALCULATION=when_required` and `AWS_RESPONSE_CHECKSUM_VALIDATION=when_required` (plus `AWS_DEFAULT_REGION=auto`).
6. **Cloudflare never caches `HEAD` (`curl -I`)**: Always verify R2 Cache Rules (`cf-cache-status: HIT`) using real `GET` requests (`curl -sS -D - -o /dev/null`).
7. **GitHub Team private repos lack Environment required reviewers** (API returns HTTP 422). Substitute a **Repository Tag Ruleset** protecting `refs/tags/<module>/v*` (excluding `*-staging*`) with Repository Admin bypass.
8. **New `workflow_dispatch` workflows return 404 until merged to the default branch**: Merge the PR first, then run a `staging` dispatch smoke test.
9. **Local workspace UI deps & `go mod tidy`**: If a desktop frontend imports a sibling `file:../<ui>` package, install the sibling's `node_modules` first or Vite fails on missing `@vue/tsconfig`. In CI, guard `go:mod:tidy` behind `SKIP_GO_MOD_TIDY=true` so monorepo `go.work` / `replace` builds never mutate `go.mod`.

## Verification Checklist for Any New App Release

- [ ] `staging` CLI `workflow_dispatch` uploads archives + `checksums.txt`, `install.sh`, `install.ps1`, `version.txt`, `latest.json`, and triggers Pages rebuild.
- [ ] Downloaded CLI binary passes SHA-256 verification and offline `--version` / `version`.
- [ ] `staging` desktop `workflow_dispatch` produces all 8 installers + `desktop/checksums.txt` and merges `desktop` into `latest.json` while preserving `cli`.
- [ ] macOS `.dmg` passes `codesign --verify --deep --strict`, `xcrun stapler validate`, and `spctl --assess -vvv --type open --context context:primary-signature`.
- [ ] Windows `.exe` and `*_setup.exe` pass `signtool verify /pa /v` (and `production` fails closed if `CERTUM_*` secrets are missing).
- [ ] Real `GET` requests against R2 custom domain return `cf-cache-status: HIT` with expected `Cache-Control` (`max-age=31536000, immutable` on versioned files; `max-age=60` / `300` on pointers and scripts).
