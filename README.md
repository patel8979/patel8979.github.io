# RajNova Labs website

Static, dependency-free website for [RajNova Labs](https://patel8979.github.io/), hosted on GitHub Pages.

## Files

- `index.html` — studio home page
- `emi-calculator/index.html` — EMI Calculator product page
- `styles.css`, `script.js` — responsive styling and small navigation/reveal interactions
- `assets/` — optimized copies of public app icon, feature banner and product screenshots
- `404.html`, `robots.txt`, `sitemap.xml`, `favicon.svg` — website support files
- `app-ads.txt` — root-level AdMob seller declaration, served at `https://patel8979.github.io/app-ads.txt`

## GitHub Pages

In the repository’s **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. GitHub Pages should publish the root of this repository at `https://patel8979.github.io/`.

The pages use root-relative asset and navigation paths for the user-site domain. No build step, analytics, cookies, advertising scripts, or external runtime dependencies are used.

## Contact and app-ads.txt

- Website: [https://patel8979.github.io/](https://patel8979.github.io/)
- Support: [rajnovalabs.support@gmail.com](mailto:rajnovalabs.support@gmail.com)
- AdMob declaration at the root-level `app-ads.txt`:

  ```text
  google.com, pub-2675645172598205, DIRECT, f08c47fec0942fa0
  ```

Keep `app-ads.txt` as plain UTF-8 without a BOM and preserve the exact declaration. `robots.txt` allows crawling with `Allow: /`.
