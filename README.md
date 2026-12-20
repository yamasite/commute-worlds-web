# TRANSFER RUSH — Web hosting

**Play:** <https://yamasite.github.io/commute-worlds-web/>

Public GitHub Pages hosting repository for the **换乘 TRANSFER RUSH** Web build.
The source code stays in the private `yamasite/commute-worlds-godot` repository.

The playable Web build is uploaded as a GitHub Release asset
(`TransferRUSH-1.0.0-web.zip`, ~523 MiB). The workflow in
`.github/workflows/pages.yml` downloads that asset, unpacks it, adds
`.nojekyll`, and deploys it with GitHub Pages (Actions deployment). The site
uses a non-threaded Godot Web export, so it does not need COOP/COEP headers.

## Manual redeploy

1. Publish (or re-use) a release whose asset contains `index.html` at its root.
2. Actions → **Deploy web to Pages** → Run workflow.
