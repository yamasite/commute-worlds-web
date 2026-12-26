# TRANSFER RUSH — Web hosting

**Play (Quality, 132.2 MiB pck):** <https://yamasite.github.io/commute-worlds-web/>
**Lite (46.3 MiB pck, softer textures):** <https://yamasite.github.io/commute-worlds-web/lite/>

Public GitHub Pages hosting repository for the **换乘 TRANSFER RUSH** Web build.
The source code stays in the private `yamasite/commute-worlds-godot` repository.

The UI is available in Simplified Chinese and English (press U; the choice is saved)
and the voice language stays separate on L (Chinese / Japanese / Korean).
The default Quality build keeps the original 2560x1440 postcards, 1920x1080 backdrops,
shop signs and portraits; landmark/runner textures are 2048px VRAM-compressed and the
remaining textures are 512px. Its `index.pck` is 132.2 MiB. The earlier 46.3 MiB Lite
build is kept under `/lite/` for slow connections.

| Release | Asset | Pages path |
|---|---|---|
| `web-v1.2.0` (Quality, default; bilingual UI) | `TransferRUSH-1.0.0-web-quality.zip` (129.8 MiB) | `/` |
| `web-v1.2.0-lite` (Lite; bilingual UI) | `TransferRUSH-1.0.0-web-lite.zip` (53.9 MiB) | `/lite/` |
| `web-v1.0.0` (original full-size, rollback) | `TransferRUSH-1.0.0-web.zip` | not deployed |

Both releases include the Web night-lighting fix: landmark emission is scaled by 0.2 only
under Godot GL Compatibility, restoring Dotonbori night contrast while desktop Forward+
stays unchanged. The workflow downloads both deployed release assets, unpacks Quality into `site/` and
Lite into `site/lite/`, checks both index/pck pairs, adds `.nojekyll`, and deploys with
GitHub Pages (Actions deployment). Both are non-threaded Godot Web exports, so they
need no COOP/COEP headers. Pages serves gzip.

## Manual redeploy

1. Publish (or re-use) a release whose asset contains `index.html` at its root.
2. Update `QUALITY_TAG`, `LITE_TAG`, their `gh release download --pattern` values, and the
   two `unzip` filenames in `.github/workflows/pages.yml`.
3. Push main, or Actions → **Deploy web to Pages** → Run workflow.
