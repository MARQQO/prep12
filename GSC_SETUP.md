# Prep12 — Google Search Console & SEO Reference

## Live URLs (All ready on GitHub Pages)
- **Site URL:** `https://marqqo.github.io/prep12/`
- **GSC Verification File:** `https://marqqo.github.io/prep12/google099ef531cadadbf9.html`
- **Sitemap:** `https://marqqo.github.io/prep12/sitemap.xml`
- **Robots.txt:** `https://marqqo.github.io/prep12/robots.txt`
- **PWA Manifest:** `https://marqqo.github.io/prep12/manifest.webmanifest`
- **Service Worker:** `https://marqqo.github.io/prep12/sw.js`

## Verification File Contents (`google099ef531cadadbf9.html`)
```text
google-site-verification: google099ef531cadadbf9.html
```

## Automated Workflow (`.github/workflows/gsc-seo-automation.yml`)
Runs automatically on every push to `main` (and weekly on Mondays at 03:00 UTC):
1. Validates `google099ef531cadadbf9.html`, `robots.txt`, `sitemap.xml`, `manifest.webmanifest`, icons, `sw.js`, and `index.html` SEO/JSON-LD tags.
2. Auto-updates `<lastmod>` in `sitemap.xml` when `index.html` changes.
3. Checks live HTTP status for all SEO/PWA endpoints.
4. Automatically submits `sitemap.xml` to the official Google Search Console API when `GSC_SERVICE_ACCOUNT_JSON` secret is configured.

## Optional: Enable 100% Automatic Sitemap Submission to Google Search Console
1. In Google Cloud Console, enable **Google Search Console API**, create a Service Account, and download its JSON key.
2. In **Google Search Console** (`https://search.google.com/search-console`), open property `https://marqqo.github.io/prep12/` → **Settings → Users and permissions → Add user** → paste the Service Account email with **Full** permission.
3. In GitHub repo **Settings → Secrets and variables → Actions → New repository secret**:
   - Name: `GSC_SERVICE_ACCOUNT_JSON`
   - Value: paste the JSON key contents.

(Without this secret, you can submit `sitemap.xml` once manually under **Search Console → Sitemaps** using `sitemap.xml`.)
