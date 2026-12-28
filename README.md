# kidlees.com

Website of **Kidlees**, served by GitHub Pages from this repository at https://kidlees.com.

Plain HTML and CSS, with no build step, no cookies, no analytics and no external requests.

```
index.html                     home: promises, apps, contact
ticktocktime/                  Tick Tock Time app page
ticktocktime/privacy/          Tick Tock Time privacy policy (linked from Google Play / App Store)
numbersonline/                 Numbers On Line app page
numbersonline/privacy/         Numbers On Line privacy policy
hindiletters/                  Hindi Letters app page
hindiletters/privacy/          Hindi Letters privacy policy (the same text as in the app)
assets/                        site.css, logo.svg, app icons
CNAME                          custom domain (kidlees.com)
```

**Adding an app:** copy `ticktocktime/` to `<app>/`, edit both pages, add a card on `index.html`,
and use `https://kidlees.com/<app>/privacy/` as that app's privacy policy URL in the stores.

Preview locally: `npx serve .` and open http://localhost:3000.
