# 🏟️ GQUBE Sports Arena — Official Website

A premium, single-page **2.5D animated website** built for **GQUBE Sports Arena**, a 24×7 box cricket / football turf and indoor badminton venue in Kovilambakkam, Chennai.

**🔗 Live Site:** https://gqube-sports-arena-seven.vercel.app

![Preview](og.webp)

---

## ✨ Features

- **2.5D animated hero & scroll experience** — layered parallax depth, smooth motion, premium feel
- **Fully self-contained** — the entire site (HTML + CSS + JS + photos + fonts) ships as a single `index.html`; photos and fonts are embedded as base64, so it works offline with zero external requests
- **Real venue content** — actual pricing, timings, photos, and Google reviews (4.8★ / 383 reviews)
- **Mobile-first responsive design** — built for the way people actually book turfs: on their phones
- **One-tap actions** — call, WhatsApp, directions, and Instagram links throughout

## 🔍 SEO & Discoverability

- `WebSite` + `LocalBusiness` **JSON-LD structured data** so Google shows the correct site name and business info
- Open Graph tags + custom `og.webp` for rich link previews on WhatsApp / Instagram / LinkedIn
- `robots.txt` and `sitemap.xml` included
- **Google Search Console verified** (HTML file + meta tag)

## 🛠️ Tech Stack

| Layer | Choice |
|---|---|
| Frontend | Pure HTML5, CSS3, vanilla JavaScript — no frameworks, no build step |
| Assets | Base64-embedded images & fonts (single-file architecture) |
| Hosting | Vercel (production) |
| SEO | JSON-LD, Open Graph, sitemap, Search Console |

## 📁 Project Structure

```
├── index.html      # The entire website — markup, styles, scripts, embedded media
├── logo.png        # Official GQUBE crest logo
├── favicon.png     # Browser-tab icon
├── og.webp         # Social share preview image
├── robots.txt      # Crawler rules
├── sitemap.xml     # Sitemap for Google
└── google*.html    # Search Console ownership verification
```

## 🚀 Run Locally

No install, no build — just open it:

```bash
git clone https://github.com/sreevathson1530-beep/gqube-sports-arena.git
cd gqube-sports-arena
# open index.html in any browser
```

## ☁️ Deploy

```bash
npm i -g vercel
vercel deploy --prod
```

---

## 📍 About the Venue

**GQUBE Sports Arena** — 5/853A Ponniamman Kovil Main Rd, S.Kolathur, Kovilambakkam, Chennai 600129
Open 24×7 · ☎ 089255 28298 · Instagram [@gqubesportsarena](https://instagram.com/gqubesportsarena)

| Facility | Pricing |
|---|---|
| Turf (weekdays) | ₹500/hr day · ₹800/hr night |
| Turf (weekends) | ₹800/hr day · ₹1000/hr night |
| Badminton (2 indoor courts) | ₹300/hr per court |

---

*Designed & developed by Sreevatsan · Deployed on Vercel*
