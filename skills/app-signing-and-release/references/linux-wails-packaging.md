# Linux Packaging (Wails v3 AppImage + `.deb`)

## 1. Runner Strategy: Native `amd64` + Native `arm64`

- **`linux/amd64` & `linux/arm64`:** Build both on GitHub-hosted Ubuntu 24.04 (`ubuntu-24.04` for `amd64` and `ubuntu-24.04-arm` for `arm64` — both supported on GitHub Team/Enterprise private repos). Rootless self-hosted Linux containers without `sudo` cannot `apt-get install` extra AppImage dependencies at runtime; keep self-hosted runners for PR CI, CLI GoReleaser, and R2 publish jobs.
- **Why not cross-compile `arm64` on an `x64` host:**
  1. Wails v3 on Linux links GTK4 + WebKitGTK 6.0 via CGO (`libgtk-4-dev`, `libwebkitgtk-6.0-dev`).
  2. `wails3 generate appimage` inspects `runtime.GOARCH`, invokes `ldd` on the built binary, walks `/usr/lib` for `WebKitWebProcess` / `WebKitNetworkProcess` / `libwebkitgtkinjectedbundle.so`, and executes `linuxdeploy-<arch>.AppImage --appimage-extract-and-run`.
  3. Native `ubuntu-24.04-arm` runs the exact same steps as `amd64` in ~3–6 minutes without QEMU or Docker-in-Docker fragility.

In GitHub Actions, drive both runners from one clean matrix:
```yaml
runs-on: ${{ matrix.runner }}
strategy:
  fail-fast: false
  matrix:
    include:
      - arch: amd64
        runner: ubuntu-24.04
      - arch: arm64
        runner: ubuntu-24.04-arm
```

## 2. Required Ubuntu 24.04 Packages (GTK4 + `linuxdeploy-plugin-gtk`)

`wails3 generate appimage` embeds `linuxdeploy-plugin-gtk.sh`, which shells out to `dpkg-architecture`, `pkg-config`, `glib-compile-schemas`, `gdk-pixbuf-query-loaders`, `readelf`, and copies GIRepository typelibs and `librsvg`. Ensure all of these are installed (check with `dpkg -s` first to avoid redundant `apt-get` runs on persistent self-hosted runners):

```bash
pkgs=(
  libgtk-4-dev libwebkitgtk-6.0-dev libsoup-3.0-dev libglib2.0-dev
  libglib2.0-dev-bin libgirepository1.0-dev librsvg2-dev
  dpkg-dev patchelf desktop-file-utils file binutils pkg-config
  build-essential wget
)
if ! dpkg -s "${pkgs[@]}" >/dev/null 2>&1; then
  sudo apt-get update
  sudo apt-get install -y --no-install-recommends "${pkgs[@]}"
fi
```

Note: `wails3 generate appimage` runs `linuxdeploy` with `--appimage-extract-and-run` (so FUSE is not required inside Docker-based self-hosted runners) and automatically sets `NO_STRIP=1` on modern distros with `.relr.dyn` ELF sections.

## 3. `nfpm.yaml` (`.deb`) Pitfalls & Verification

1. **Static `maintainer` & `homepage`:** Default Wails templates use `maintainer: ${GIT_COMMITTER_NAME} <${GIT_COMMITTER_EMAIL}>` and `homepage: "https://wails.io"`. In CI those git env vars are unset, yielding an empty `<>` maintainer. Set explicit values (e.g. `"<Org> <noreply@<domain>>"` and `"https://<domain>"`).
2. **Debian prerelease versioning (`~` + `version_schema: none`):**
   - Convert semver hyphens to tildes: `DEB_VERSION="${SEMVER//-/\~}"` (e.g. `0.1.1-ea.1-rc.1` → `0.1.1~ea.1~rc.1`). In `dpkg`, `~` sorts before the empty string so prereleases upgrade cleanly to `0.1.1`.
   - Set `version_schema: none` in `nfpm.yaml` so `nfpm` accepts the tilde version verbatim instead of trying to re-parse it as strict semver.
3. **Architecture & verification (avoid `SIGPIPE` under `set -o pipefail`):**
   - Export `GOARCH="$ARCH"` before calling `wails3 tool package -format deb` because `nfpm.yaml` expands `arch: ${GOARCH}`.
   - **Trap:** Piping `dpkg-deb --contents "$deb" | grep -q ...` under `set -o pipefail` fails with `tar: stdout: write error` (`SIGPIPE`) when `grep -q` exits on first match. Capture into a variable first:
     ```bash
     dpkg-deb --info "$deb"
     contents="$(dpkg-deb --contents "$deb")"
     printf '%s\n' "$contents"
     test "$(dpkg-deb --field "$deb" Architecture)" = "$ARCH"
     grep -q 'usr/local/bin/<binary>' <<< "$contents"
     ```
