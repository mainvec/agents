# Cloudflare R2, Pages, GitHub Environments & Release CI

## 1. Cloudflare R2 Bucket & Custom Domain Setup

1. Create two R2 buckets: `<app>-releases-staging` and `<app>-releases-prod`.
2. **Disable `.r2.dev`** managed public URLs on both buckets.
3. Attach Custom Domains (`dl-staging.<domain>` and `dl.<domain>`), min TLS `1.2`, wait for SSL & ownership `active`.
4. Configure **CORS** on both buckets: allow `GET`, `HEAD` from `https://<domain>` and `https://staging.<domain>`, exposing `Content-Length`, `ETag`, `maxAgeSeconds: 3600`.
5. Create **two separate bucket-scoped R2 API tokens** (`Object Read & Write`, scoped to one bucket each): `<app>-ci-staging` and `<app>-ci-prod`. Always update `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY` as a matched pair (mismatched pairs fail with `403 SignatureDoesNotMatch`; an empty secret makes AWS SDK fall back to EC2 IMDS and time out).

### Zone Cache Rules (`http_request_cache_settings`)
Create two rules scoped to `dl.<domain>` and `dl-staging.<domain>`:
1. **Short TTL (mutable pointers & install scripts):** Match `/releases/latest/*`, `*.sh`, `*.ps1`, `*.json`, `version.txt` → `edge_ttl: 300`, `browser_ttl: 60`.
2. **Immutable 1-year TTL (versioned artifacts):** Match `/releases/*` AND NOT `/releases/latest/*` → `edge_ttl: 31536000`, `browser_ttl: 31536000`.

**Verification trap:** Cloudflare never caches `HEAD` requests (`curl -I` always shows `cf-cache-status: DYNAMIC`). Test with two real `GET` requests:
```bash
curl -sS -D - -o /dev/null "https://dl-staging.<domain>/releases/latest/version.txt" | grep -iE 'cache-control|cf-cache-status'
```

## 2. Cloudflare Pages + Deploy Hooks

- Connect one Pages project to the site repo (`main` = production, `staging` = preview branch — ensure the `staging` branch exists on GitHub first or the Pages Deploy Hook dropdown won't accept it).
- Set `PUBLIC_DL_ORIGIN` per environment (`production`: `https://dl.<domain>`, `preview`: `https://dl-staging.<domain>`).
- Create two Pages Deploy Hooks (`ci-staging` targeting `staging`, `ci-production` targeting `main`) and store them as `CF_PAGES_DEPLOY_HOOK` in the matching GitHub Environment.
- Use Pages `_redirects` to preserve short URLs (`/install.sh` → `302` → `https://dl.<domain>/install.sh`), while defaulting internal download URLs inside install scripts directly to `https://dl.<domain>`.
- **Staging install script gotcha:** When uploading `install.sh` / `install.ps1` to the `staging` R2 bucket, stamp `https://dl.<domain>` → `${BASE_URL}` (`https://dl-staging.<domain>`) in staged copies before upload so `curl -fsSL https://staging.<domain>/install.sh | sh` resolves `version.txt` and archives from staging instead of production.

## 3. GitHub Environments & Tag Protection

- Create `staging` and `production` GitHub Environments on the private app repo.
- **GitHub Team plan caveat:** Organization private repos on GitHub Team do **not** support Environment `required_reviewers` (API returns HTTP 422). Protect production releases instead with a **Repository Tag Ruleset**:
  - Target `refs/tags/<module>/v*` and `refs/tags/v*` (exclude `refs/tags/*-staging*`).
  - Enable `creation`, `update`, `deletion`, `non_fast_forward` rules with Repository Admin bypass (`actor_id: 5`).

## 4. CI Workflow Gotchas

1. **AWS CLI v2.23+ + Cloudflare R2 checksum headers:**
   Always export these env vars on every `aws s3` step talking to R2, or uploads fail with checksum header errors:
   ```yaml
   AWS_DEFAULT_REGION: auto
   AWS_REQUEST_CHECKSUM_CALCULATION: when_required
   AWS_RESPONSE_CHECKSUM_VALIDATION: when_required
   ```
2. **`GITHUB_PATH` does not affect the current step:**
   If a step installs `aws` or `jq` into `${RUNNER_TEMP}/bin` and appends to `$GITHUB_PATH`, also run `export PATH="${RUNNER_TEMP}/bin:${PATH}"` in that same step before invoking `aws --version` / `jq --version`.
3. **Go monorepo private module resolution:**
   - **CLI / GoReleaser (`GOWORK=off`):** Set `GOPRIVATE=github.com/<org>/<repo>`, configure temporary `git config --global url.https://x-access-token:${GITHUB_TOKEN}@github.com/<org>/<repo>.insteadOf https://github.com/<org>/<repo>` (and clean it up in `if: always()` on persistent self-hosted runners!), and ensure the module's `go.mod` pins a real tagged version of any sibling module (not an older tag missing new APIs). Remove `go mod tidy` from `.goreleaser.yaml` `before.hooks`.
   - **Desktop (`go.work` + `replace` directives):** Leave `go.work` active and skip `go mod tidy` via `SKIP_GO_MOD_TIDY=true` in `build/Taskfile.yml` so CI builds directly from the checked-out monorepo without mutating `go.mod` or fetching private modules over HTTPS.
4. **CLI + Desktop `latest.json` merge contract:**
   - Both CLI and Desktop publish jobs fetch `s3://$R2_BUCKET/releases/latest/latest.json` before writing.
   - If the existing manifest has `.version == $VERSION`, preserve the sibling section (`.desktop` when CLI publishes; `.cli` and `publishedAt` when Desktop publishes).
   - Upload versioned files with `--cache-control "public, max-age=31536000, immutable"`, `latest.json` and `version.txt` with `"public, max-age=60, must-revalidate"`, and `install.sh`/`install.ps1` with `"public, max-age=300, must-revalidate"`.
5. **`gh` CLI local auth quirk:** If a stale `GITHUB_TOKEN` env var overrides macOS Keychain auth (HTTP 401), prefix commands with `unset GITHUB_TOKEN GH_TOKEN &&`.
6. **Offline `--version` / `version` check:** Always verify the downloaded CLI and daemon binaries support both `<bin> version` and `<bin> --version` offline without requiring a running daemon.
