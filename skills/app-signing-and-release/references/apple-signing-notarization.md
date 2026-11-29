# macOS Developer ID Signing, DMG Packaging & Notarization

## 1. One-Time Apple Developer Setup

1. **Developer ID Application certificate** (not Apple Development or Mac App Distribution):
   - Create in Apple Developer Portal → Certificates → **Developer ID Application**.
   - Install in local macOS Keychain, verify private key is paired, and export as `.p12` with a strong password.
   - Base64-encode for CI: `base64 -i cert.p12 | pbcopy` → store as `APPLE_CERTIFICATE_P12_BASE64`, password as `APPLE_CERTIFICATE_PASSWORD`, and 10-char Team ID as `APPLE_TEAM_ID`.
2. **App Store Connect API Key** (for `notarytool` without app-specific passwords or 2FA):
   - Create in App Store Connect → Users and Access → Integrations → App Store Connect API (Developer role is sufficient for notarization).
   - Download the `.p8` key (one-time download), record Key ID and Issuer ID.
   - Base64-encode: `base64 -i AuthKey_<KEYID>.p8 | pbcopy` → store as `APPLE_API_KEY_P8_BASE64`, `APPLE_API_KEY_ID`, `APPLE_API_ISSUER_ID`.
3. **Local smoke test** (before wiring CI):
   ```bash
   xcrun notarytool store-credentials "<app>-notary" \
     --key AuthKey_<KEYID>.p8 --key-id "<KEYID>" --issuer "<ISSUER_ID>"

   wails3 tool sign \
     -input bin/<app>.app \
     -identity "Developer ID Application: <Org Name> (<TEAM_ID>)" \
     -hardened-runtime -notarize -keychain-profile "<app>-notary" -verbose

   codesign --verify --deep --strict --verbose=2 bin/<app>.app
   spctl --assess -vvv bin/<app>.app
   xcrun stapler validate bin/<app>.app
   ```

## 2. CI Pattern (`macos-15`, Matrix `arm64` + `amd64`)

`macos-15` (Apple Silicon) builds both `arm64` natively and `amd64` via `GOARCH=amd64 CGO_ENABLED=1` because Xcode's macOS SDK and `clang` are universal. Always verify the output architecture with `file` (`arm64` vs `x86_64`).

### Version Stamping
- `CFBundleShortVersionString`: full semver without leading `v` (e.g. `0.1.1-ea.1`).
- `CFBundleVersion`: strictly numeric period-separated integers (e.g. `0.1.1`).
- Use `plutil -replace` on `Info.plist` so XML formatting stays valid:
  ```bash
  plutil -replace CFBundleShortVersionString -string "$SEMVER" build/darwin/Info.plist
  plutil -replace CFBundleVersion -string "$NUMERIC_VERSION" build/darwin/Info.plist
  ```

### Ephemeral Keychain (Always Clean Up in `if: always()`)
```bash
KEYCHAIN="${RUNNER_TEMP}/signing.keychain-db"
KEYCHAIN_PASSWORD="$(uuidgen)"
echo "$APPLE_CERTIFICATE_P12_BASE64" | base64 --decode > "${RUNNER_TEMP}/certificate.p12"
security create-keychain -p "$KEYCHAIN_PASSWORD" "$KEYCHAIN"
security set-keychain-settings -lut 21600 "$KEYCHAIN"
security unlock-keychain -p "$KEYCHAIN_PASSWORD" "$KEYCHAIN"
security import "${RUNNER_TEMP}/certificate.p12" -P "$APPLE_CERTIFICATE_PASSWORD" \
  -A -t cert -f pkcs12 -k "$KEYCHAIN"
security set-key-partition-list -S apple-tool:,apple:,codesign: -s -k "$KEYCHAIN_PASSWORD" "$KEYCHAIN"
security list-keychains -d user -s "$KEYCHAIN" $(security list-keychains -d user | tr -d '"')

SIGN_IDENTITY="$(security find-identity -v -p codesigning "$KEYCHAIN" \
  | grep 'Developer ID Application' | grep "($APPLE_TEAM_ID)" | head -n 1 \
  | sed -E 's/^ *[0-9]+\) ([0-9A-F]+) .*/\1/')"
```

### Sign `.app`, Package `.dmg`, Sign `.dmg`, Notarize, Staple, Assess
1. Rename `<binary>.app` to `<ProductName>.app` **before** signing so `codesign` seals the final bundle name (keeping `CFBundleExecutable` matching the binary inside `Contents/MacOS/`).
2. Sign nested executables first if any exist (not needed when daemon is embedded in-process), then sign the bundle:
   ```bash
   codesign --force --deep --options runtime --timestamp \
     --sign "$SIGN_IDENTITY" --keychain "$KEYCHAIN" bin/<App>.app
   codesign --verify --deep --strict --verbose=2 bin/<App>.app
   ```
3. Build a headless DMG with Wails v3 (`github.com/leaanthony/dmg` uses `hdiutil`, no AppleScript/Finder). **Gotcha:** Omit `--background` unless the PNG actually exists, or `dmg.Build` fails:
   ```bash
   wails3 tool package --format dmg --name <App> --out bin \
     --volume-icon build/darwin/icons.icns \
     --file-icon build/darwin/dmg-file-icon.icns \
     --window-width 540 --window-height 380
   ```
4. Sign the `.dmg`:
   ```bash
   codesign --force --timestamp --sign "$SIGN_IDENTITY" --keychain "$KEYCHAIN" "$DMG"
   codesign --verify --verbose=2 "$DMG"
   ```
5. Notarize with JSON output so failures automatically dump Apple's detailed log:
   ```bash
   key="${RUNNER_TEMP}/AuthKey_${APPLE_API_KEY_ID}.p8"
   echo "$APPLE_API_KEY_P8_BASE64" | base64 --decode > "$key"
   chmod 600 "$key"

   xcrun notarytool submit "$DMG" \
     --key "$key" --key-id "$APPLE_API_KEY_ID" --issuer "$APPLE_API_ISSUER_ID" \
     --wait --output-format json > "${RUNNER_TEMP}/notary.json" || true
   status="$(jq -r '.status // empty' "${RUNNER_TEMP}/notary.json")"
   id="$(jq -r '.id // empty' "${RUNNER_TEMP}/notary.json")"
   if [ "$status" != "Accepted" ]; then
     [ -n "$id" ] && xcrun notarytool log "$id" --key "$key" --key-id "$APPLE_API_KEY_ID" --issuer "$APPLE_API_ISSUER_ID" || true
     exit 1
   fi
   ```
6. Staple and verify Gatekeeper acceptance:
   ```bash
   xcrun stapler staple "$DMG"
   xcrun stapler validate "$DMG"
   spctl --assess -vvv --type open --context context:primary-signature "$DMG"
   ```
7. Cleanup step (`if: always()`): `security delete-keychain "$KEYCHAIN" || true` and `rm -f "${RUNNER_TEMP}/certificate.p12" "${RUNNER_TEMP}"/AuthKey_*.p8`.

## 3. Standalone Mach-O CLI Binaries (`.tar.gz`)

- You cannot staple a notarization ticket onto raw Mach-O binaries or `.tar.gz` archives.
- Instead: `codesign --force --options runtime --timestamp` each binary → `codesign --verify --strict` → zip the signed binaries with `ditto -c -k --keepParent` → `xcrun notarytool submit ... --wait` so Apple records their CDHashes for online Gatekeeper verification (removes Gatekeeper blocks for browser-downloaded tarballs and MDM checks).
- **Trap:** Always repackage `.tar.gz` on macOS with `COPYFILE_DISABLE=1 tar -czf ...` so macOS does not embed `._*` AppleDouble metadata files inside the archive.
