# VidLimit website

Static site for vidlimit.com. Plain HTML and CSS: no frameworks, no build step. This website uses no cookies and no advertising. It uses Cloudflare Web Analytics, a small script that measures page views, referring sites, countries, browsers, and page speed; Cloudflare adds it when serving the pages, so it is not in these files. We don't use it to identify you. The other JavaScript is a few small inline scripts (reduced-motion handling for the hero video, Mac App Store links, the footer year) and the calculator on `/will-my-video-fit/`.

## Structure

```
index.html            /          landing page
support/index.html    /support/  contact email and FAQ
privacy/index.html    /privacy/  privacy policy
compress-video-to-25mb/index.html  /compress-video-to-25mb/  how-to landing page
style.css             shared styles
favicon.ico           root favicon (also linked from every page)
assets/               favicons, lockup, hands logo, social image (og-image.png)
robots.txt, sitemap.xml
```

Brand assets are copied from `vidlimit/brand/` in the app repo (`web/`, `logo/`). Colours: navy `#0B1B3A`, amber `#FFB020`, white.

Preview locally: `python3 -m http.server` in this folder, then open http://localhost:8000/.
Deploy by uploading the folder contents as-is to any static host.

## Keep in sync with the app

The pages make factual claims about the app (free tier of 5, $9.99 one-time unlock, 0.5 to 2000 MB custom range, presets, macOS 15 minimum, no network entitlement, privacy manifest contents, Help-menu URLs `/support` and `/privacy`). When the app changes, update the site in the same sitting, and the other way round. Source of truth: the app repo's `README.md`, `PROJECT.md` and `PrivacyInfo.xcprivacy`.

Open items are marked with `TODO` comments in the HTML (`grep -rn TODO --include=*.html .`). VidLimit is on the App Store (one listing for iPhone, iPad, and Mac): https://apps.apple.com/app/vidlimit/id6838068542. The landing page links to it with Apple's official "Download on the App Store" badge (`assets/download-on-the-app-store-white.svg`, used unmodified under Apple's marketing guidelines) and carries the Smart App Banner meta tag.
