# Fandou Dalu update feed

Feed URL (baked into the app): `https://bigshuai32-lab.github.io/fandou-dalu-updates/fandou-dalu`

The app validator requires the feed path to end with `/fandou-dalu` and the
manifest entry URL to be a plain filename, so the installer must be served
from the same directory as `fandou-dalu-windows.yml`. GitHub Pages cannot
serve the 154 MB exe from git (LFS pointer files only), therefore a GitHub
Actions workflow assembles the site: on every push to `main` it downloads
the exe from the latest Release into `fandou-dalu/` and deploys Pages.

## Publishing a new version

1. Build + sign the installer (produces the exe, `.exe.sig`, `.blockmap`
   and `fandou-dalu-windows.yml`).
2. Create a Release `v<version>` and upload the exe, sig and blockmap:
   `gh release create v<version> <exe> <sig> <blockmap>`
3. Copy the new sig, blockmap and yml into `fandou-dalu/` (yml entry url
   stays the plain exe filename), commit and push to `main`.
4. Wait for the "Publish update feed" workflow to finish, then verify:
   `curl https://bigshuai32-lab.github.io/fandou-dalu-updates/fandou-dalu/fandou-dalu-windows.yml`

Order matters: the manifest must go live last (same push is fine — Pages
only updates when the workflow deploys, after the Release already exists).
