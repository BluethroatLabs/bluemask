# Self-hosting BlueMask

BlueMask is a static site. Python 3.10+ builds and serves it using only the
standard library. Node.js 22+ and macOS Google Chrome are needed only for the
browser checks.

## Run locally

```sh
gh repo clone BluethroatLabs/bluemask
cd bluemask
python3 build.py
python3 serve.py --port 8791
```

Open http://127.0.0.1:8791/. The server binds to loopback and serves `dist/`
only. After editing source, rebuild and refresh the browser. There is no
`npm install` step, backend, database, or automatic rebuild. Editing `dist/`
directly loses changes on the next build.

`dist/BlueMask.html` is a self-contained offline edition: HTML, CSS,
JavaScript, fonts, artwork, About, and Tests are embedded.
Open the file directly; no localhost server, installation or service worker is
needed.

See [Development](DEVELOPMENT.md) for prerequisites, the browser harness, and
research reproduction.

## Check a local build

Build integrity and source-archive reproduction:

```sh
python3 scripts/check_format.py
python3 scripts/check_build.py
```

With a local server running and Google Chrome installed on macOS:

```sh
node scripts/verify.mjs
node scripts/interactions.mjs
```

The scripts use an isolated browser profile and the Chrome DevTools Protocol,
not the user's browsing profile. They exercise the actual built HTML, not a
separate test UI. The reports in `evidence/runtime/` bind checks to the
delivered HTML hash. `verify.mjs` accepts an optional URL argument.
`interactions.mjs` currently expects port 8791.

GitHub Actions checks formatting, lints JavaScript and Python, and runs the build
check and headless Chrome browser suites. Pushed tags deploy `dist/` with
`infra/deploy.sh`. It does not repeat the AI experiments.

## Publish a static copy

`build.py` is deterministic for a fixed source tree and recorded model evidence.
It emits lightweight hosted pages with shared fingerprinted assets, a separate
self-contained offline editor, a SHA-256 manifest, a hash list, crawler files,
and static hosting header configuration. The bundled fonts retain their complete
OFL notices.

| Output in `dist/` | Purpose |
| --- | --- |
| `index.html` | Lightweight hosted editor |
| `about`, `tests`, `offline`, `guides/...` | Permanent initial-HTML content routes |
| `privacy.html`, `terms.html`, `support.html` | Redirects to the extensionless policy routes |
| `assets/` | Fingerprinted hosted CSS, JavaScript, fonts, icons, and artwork |
| `BlueMask.html` | Self-contained standalone offline edition |
| `robots.txt`, `sitemap.xml`, `llms.txt` | Crawler and agent discovery files |
| `bluemask-source.zip` | Source, documentation, and inputs needed to rebuild |
| `bluemask-model-evidence.zip` | Recorded synthetic experiment and reproduction files |
| `manifest.json` | Build ID, engine hash, and artifact SHA-256 values |
| `SHA256SUMS` | Hash list for distribution verification |
| `_headers` | Static-hosting security-header configuration |

Serve only `dist/`, with the headers in `_headers` applied by the hosting
platform. The local `serve.py` applies the equivalent security headers. Disable
hosting-provider analytics and script injection, use HTTPS, and do not add
image-upload endpoints. Do not publish the research environment, internal
product notes, or browser profiles.

After deployment, inspect response headers and compare served HTML with the
intended build. A local test is not evidence about bytes modified by a hosting
platform.

## Azure tag deployments

The `github-bluemask` managed identity trusts only the GitHub `production`
environment through OIDC. Its Azure permissions are limited to BlueMask group
deployments and the BlueMask storage account. The workflow explicitly sets
`DEPLOY_FRONT_DOOR=false` so the existing shared edge remains unchanged.

Pushing any Git tag runs formatting, lint, and tests before the
`production` deployment. Tags created by the daily prerelease job do not start
this deployment. Configure required reviewers on the GitHub
`production` environment if deployments need manual approval.

See [Releasing](RELEASING.md) for the artifact inventory, device checks, and the
steps still required before a public production sign-off.
