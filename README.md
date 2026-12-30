# delhimetrolive-site

Static GitHub Pages site for https://delhimetrolive.indieroots.in/ (the Delhi Metro Live app), built like the GymKarta and RentVelo sites.

## Pages

- `/` landing page: features, how tracking works underground, FAQ (FAQPage JSON-LD), store badges
- `/privacy.html` privacy policy. The app's Settings and both store listings link here. **Keep it in step with the app**: what `src/lib/analytics.ts` sends, and every web service the app calls (OpenStreetMap address search, GitHub data check, Expo updates)
- `/terms.html` terms of use
- `404.html`, `robots.txt`, `sitemap.xml`, `llms.txt`, `CNAME`

## Local preview

```bash
cd website
python3 -m http.server 8790
```

Open http://127.0.0.1:8790/

## Editing notes

- Look: black and white, metro line colours only as accents, and a line's colour always comes with its name (as in the app). System fonts, so Hindi uses the phone's Devanagari font.
- The Organization is `https://indieroots.in/#org`, the same id the GymKarta and studio sites use. Keep it.
- Store badges say "Coming soon" and aren't links. At launch, swap them for the real App Store and Google Play links, add the app to indieroots.in `/products/`, and update `lastmod` in `sitemap.xml`.
- Screenshots in `assets/` are from the iOS simulator (`delhi_metro/marketing/screenshots/raw/ios`), resized to 640 px WebP.
- The privacy policy says Google keeps event-level analytics data for two months: keep Firebase › Google Analytics › Data retention at **2 months**.
- Never "official", the DMRC logo or a look-alike icon; keep "Not affiliated with DMRC, NMRC or Rapid Metro" in the footer.

## Deploy

Repo: https://github.com/PushkaraSharma/delhimetrolive-site (public). GitHub Pages serves `main` `/`; pushing to `main` publishes.

Custom domain `delhimetrolive.indieroots.in` needs a DNS `CNAME` record `delhimetrolive` → `pushkarasharma.github.io` (as for `gymkarta` and `rentvelo`). Turn on HTTPS in Settings › Pages once DNS works, then add the site to Search Console.
