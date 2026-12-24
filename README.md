# app.kt3k.com

Home page for kt3k's apps: https://app.kt3k.com/

The site is static HTML in `site/`: `index.html` lists the apps, and each app has
its own page, such as `shatranj/index.html`. The top page and the bar above each app
page share one neutral look; an app's colors and type live under its own class in
`style.css` (`.shatranj`), used by its panel on the top page and by its own page.
 Pushing to `main` deploys it to GitHub Pages
(`.github/workflows/deploy.yml`).

In the repository settings, **Pages → Source** must be **GitHub Actions** and
**Custom domain** must be `app.kt3k.com`.

The fonts (Marcellus, Inter, Schibsted Grotesk) are under the SIL Open Font License.
