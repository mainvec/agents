# Windows Code Signing (Certum Cloud OV) & NSIS Packaging

## 1. Choosing a Windows Code-Signing Provider

- **Azure Artifact Signing (formerly Trusted Signing):** Public Trust organization validation requires **3+ years of verifiable business history**. Having a DUNS number does **not** waive the 3-year requirement. Only usable once the legal entity is 3+ years old.
- **Certum Cloud Standard OV (SimplySign):** Works for companies under 3 years old, costs ~$99–116/yr via resellers, requires no physical USB hardware token (cloud HSM), and completes OV vetting in ~1–3 business days.
  - **Crucial activation step:** During SimplySign QR code activation, capture and securely store the raw `otpauth://totp/...?secret=...` URI before scanning it into a phone app. That URI is needed for headless CI TOTP generation (`CERTUM_OTP_URI`).
  - Timestamp server: `http://time.certum.pl` (RFC 3161).
  - Secrets: `CERTUM_USER`, `CERTUM_OTP_URI`, `CERTUM_CERT_SHA1`.

## 2. Environment Gating Policy (Staging vs Production)

- **Production:** Always **fail closed** if any of `CERTUM_USER`, `CERTUM_OTP_URI`, or `CERTUM_CERT_SHA1` is missing. Never ship an unsigned production installer.
- **Staging:** When vetting is still in progress or testing packaging on staging, emit a `::warning::` and allow unsigned builds so packaging, NSIS, R2 upload, and `latest.json` can still be verified end-to-end.

## 3. Wails v3 Windows Build & NSIS Traps

1. **Pure Go cross-compile (`amd64` + `arm64`) on `windows-latest`:**
   - Wails v3 on Windows defaults to `CGO_ENABLED=0` (uses `purego`/Windows syscalls), so a single `windows-latest` (`x64`) runner natively builds both `amd64` and `arm64` executables in seconds.
2. **Numeric-only version fields (`X.Y.Z`):**
   - `build/windows/info.json`:
     - `fixed.file_version` **must** be numeric (`0.1.1`) for `VS_FIXEDFILEINFO` (`wails3 generate syso`).
     - `info."0000".ProductVersion` can hold the full semver string (`0.1.1-ea.1-rc.1`).
   - `build/windows/nsis/project.nsi`:
     - Uses `VIProductVersion "${INFO_PRODUCTVERSION}.0"` and `VIFileVersion "${INFO_PRODUCTVERSION}.0"`.
     - **Trap:** Passing a prerelease suffix like `0.1.1-ea.1` crashes `makensis` because Windows `VIProductVersion` strictly requires 4 numeric integers (`X.Y.Z.W`). Always pass `-DINFO_PRODUCTVERSION=<NUMERIC_VERSION>` (e.g. `0.1.1`).
3. **Never call `wails3 task windows:create:nsis:installer` after signing the `.exe`:**
   - That Taskfile target depends on `windows:build`, which rebuilds and **overwrites** your signed `bin/<app>.exe` with an unsigned one.
   - Instead, run the exact sequence:
     1. `wails3 task windows:build ARCH=<arch>`
     2. Sign and verify `bin/<app>.exe`
     3. `wails3 generate webview2bootstrapper -dir build/windows/nsis`
     4. Run `makensis` directly inside `build/windows/nsis`:
        ```powershell
        $flag = if ($env:ARCH -eq 'amd64') { 'ARG_WAILS_AMD64_BINARY' } else { 'ARG_WAILS_ARM64_BINARY' }
        makensis "-DINFO_PRODUCTVERSION=$env:NUMERIC_VERSION" "-D$flag=$binaryPath" project.nsi
        ```
     5. Move `bin/<app>-<arch>-installer.exe` to `dist/<App>_<version>_windows_<arch>_setup.exe`
     6. Sign and verify `dist/<App>_<version>_windows_<arch>_setup.exe`

## 4. Headless CI Signing (`super-simply-sign` + `signtool verify /pa /v`) & NSIS

- **Avoid Chocolatey for NSIS on `windows-latest`:** Chocolatey's V2 feed frequently throws `504 Gateway Timeout`. Download portable `nsis-3.11.zip` directly via `curl.exe -fsSL --retry 5` from SourceForge into `${RUNNER_TEMP}\nsis`, add it to `$GITHUB_PATH`, and assert `& "$nsisDir\makensis.exe" /VERSION` in the same step.
- **Headless Certum signing without SimplySign Desktop GUI:** Use a commit-SHA-pinned pure-HTTPS Certum client (`IvanHanloth/super-simply-sign`, Node 24, talks directly to `https://cloudsign.webnotarius.pl` and `http://time.certum.pl/`, supports full `otpauth://` URIs, and automatically retries on the next 30-second TOTP window when two signing steps occur within 30s).
- **Serialize multi-arch Windows matrix (`max-parallel: 1`):** Certum burns each 30-second TOTP code on first use; running `amd64` and `arm64` jobs in parallel causes TOTP replay collisions.
- **Always verify independently with official `signtool.exe`:** Locate `signtool.exe` under `C:\Program Files (x86)\Windows Kits\10\bin\*\x64\signtool.exe`, run `signtool verify /pa /v $file`, and assert via `Get-AuthenticodeSignature` that `Status == 'Valid'`, `TimeStamperCertificate` is present, and `SignerCertificate.Thumbprint -ieq $env:CERTUM_CERT_SHA1`.
- **Remember `uses:` paths are repo-relative:** Even when `defaults.run.working-directory` is set to a subdirectory, `uses:` actions resolve `files:` relative to the repository root.
