# Arun Labs

Developed by [Venkata Arun kumar Telidevulapalli](https://github.com/arunspeaks) · Arun Labs

Edit docs/index.html for the homepage and docs/privacy.html for the PaisaPlan policy.
All assets use relative URLs. Preview with `python3 -m http.server 8080 -d docs`.

## Automatic deployment

In Settings → Pages choose Deploy from a branch, main, /docs and Save.
Each push to main that changes docs publishes the site automatically.
For Vercel import this repository as Other, set Root Directory to docs and leave Build Command empty.

Keep the policy identical to the offline copy bundled with PaisaPlan. Verify both before releasing.
Only publish sample data and public artwork here.
