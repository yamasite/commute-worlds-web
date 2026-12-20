# TRANSFER RUSH — Web hosting

**Play:** <https://yamasite.github.io/commute-worlds-web/>

Public GitHub Pages hosting repository for the **换乘 TRANSFER RUSH** Web build.
The source code stays in the private `yamasite/commute-worlds-godot` repository.

The playable Web build is uploaded as a GitHub Release asset
(`TransferRUSH-1.0.0-web-lite.zip`, 51.2 MiB; `index.pck` is 46.29 MiB, down from 524 MiB). The workflow in
`.github/workflows/pages.yml` downloads that asset, unpacks it, adds
`.nojekyll`, and deploys it with GitHub Pages (Actions deployment). The site
uses a non-threaded Godot Web export, so it does not need COOP/COEP headers.

## Current workflow release

`web-v1.0.0-lite` (`TransferRUSH-1.0.0-web-lite.zip`). The previous full-size
`web-v1.0.0` release is kept for rollback. Pages serves gzip, so the core
first-load transfer is about 51.4 MiB instead of 560 MiB uncompressed.

## Manual redeploy

1. Publish (or re-use) a release whose asset contains `index.html` at its root.
2. Update `TAG`, the `gh release download --pattern`, and the `unzip` filename in `.github/workflows/pages.yml`.
3. Push main (or Actions → **Deploy web to Pages** → Run workflow).
