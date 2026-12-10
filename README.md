# Yaadgar website

The official website for **Yaadgar**, a free Android app that helps you remember birthdays, anniversaries, meetings and festivals. It has reminders, alarms, a Hindu (Panchang) calendar and ready-to-send wishes, in English, Gujarati and Hindi.

This site gives the app a public **Privacy Policy** URL for Google Play and other listings.

**Live site:** https://smeet-hsv99.github.io/yaadgar-site/

| Page | Link |
|---|---|
| Home | https://smeet-hsv99.github.io/yaadgar-site/ |
| Privacy Policy | https://smeet-hsv99.github.io/yaadgar-site/privacy-policy/ |
| Terms of Use | https://smeet-hsv99.github.io/yaadgar-site/terms/ |
| Support | https://smeet-hsv99.github.io/yaadgar-site/support/ |

## Folder structure

```
yaadgar-site/
├── index.html                  Home page
├── 404.html                    Not-found page (uses absolute /yaadgar-site/ paths)
├── privacy-policy/index.html   Privacy Policy
├── terms/index.html            Terms of Use
├── support/index.html          Support, FAQ and contact
├── assets/
│   ├── css/style.css           All styles (light and dark mode)
│   ├── js/main.js              Small extras: menu, theme button, year
│   ├── images/                 Logo, design previews, og-image.png (1200x630)
│   └── icons/                  favicon.ico, favicon-32.png, apple-touch-icon.png, app icons
├── sitemap.xml
├── robots.txt
├── site.webmanifest
├── .nojekyll                   Tells GitHub Pages to serve files as they are
└── README.md
```

## How to edit

- Plain HTML, CSS and JavaScript. No build step, no frameworks. Edit a file, commit, push, and GitHub Pages updates in 1 to 3 minutes.
- The header and footer are written into **every** page. If you change a menu link, change it in all five HTML files.
- Normal pages use **relative** links (`../privacy-policy/`). `404.html` uses **absolute** links (`/yaadgar-site/...`).
- When you change the Privacy Policy or Terms, update the "Last updated" date on that page and the `<lastmod>` date in `sitemap.xml`. Keep the text the same as the policy inside the app.
- When the app is live on Google Play, remove the "Coming soon" badge on the home page.
- The site uses no cookies, no analytics and no trackers.

## Made by

Viberaksha · viberakshainfo@gmail.com
