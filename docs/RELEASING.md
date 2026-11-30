# Building and releasing

The repository contains a locally tested release candidate. Creating this GitHub
repository does not deploy the website or establish production sign-off.

## Build artifacts

```sh
python3 scripts/check_build.py
```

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

The source archive rebuild check uses the current Python/compression environment.
Record that environment with a release; cross-environment compression equivalence
has not been established. Model measurements and their archived provenance are
historical records. Updating docs or packaging does not constitute a new AI run.

## Before publishing a release

1. Run the browser suites against the final build and retain the reports' HTML
   hashes. Verify direct drawing, movement, resizing, consent, and PNG export.
2. Check real Safari/iOS and Android devices, including an offline-file import and
   export. Emulated phone checks do not complete this step.
3. Review the final source and third-party notices. Select project licensing before
   making an open-source licensing claim. Keep internal product notes out of the
   hosted distribution.
4. If the renderer changed, regenerate and evaluate synthetic fixtures before
   attaching old model claims to it. Publish controls and limitations together.
5. Establish release signing and independently distributed verification material
   before claiming signed or independently verified releases.

## Hosting

Deploy only `dist/` to a static HTTPS host. Apply `_headers` or the platform's
equivalent configuration. Disable injected analytics and other host-added scripts.
Do not deploy the development server, repository root, research environment, model
weights, or session notes. No API, database, or image-upload service is required.

After deployment, inspect response headers and compare served HTML with the
intended build. Check image processing for network requests and test the downloaded
offline edition while disconnected. Confirm immutable caching for fingerprinted
assets, HTML revalidation, edge compression, and the offline attachment/noindex
headers. A local test is not evidence about bytes modified by a hosting platform.

Tag the reviewed commit and attach the built files to a release when publication
is approved. The current manifest is unsigned; do not label it a signature.

## Automation

Dependabot opens dependency pull requests daily. The CI workflow merges one after
its format, lint, and test jobs pass for that commit. Branch protection still
applies: when `main` requires a review, the pull request is queued with GitHub
auto-merge and merges once the review is given.

A scheduled CI run checks `main` once a day. If `main` has commits since the
highest `vMAJOR.MINOR.PATCH` tag and the checks pass, it increments the patch
number and publishes a GitHub prerelease with the offline edition, both archives,
`manifest.json`, and `SHA256SUMS` attached. A day with no new commits publishes
nothing. These tags are created by the workflow, are unsigned, and do not start a
production deployment. They are not evidence of the device checks or review
above; production still deploys only from a tag pushed by a maintainer.
