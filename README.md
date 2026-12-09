# 🪪 Digital business card

A bilingual (Spanish / English) business card hosted on GitHub Pages.
It flips over to show a QR code, saves your contact to the phone in one tap,
and updates itself whenever you edit one data file. The link and the QR code never change.

## 📁 Folder structure

```
business-card/
├── _config.yml        Jekyll settings
├── _data/
│   └── contact.yml    Your details — the only file you edit
├── assets/
│   ├── fonts/
│   │   ├── mulish-latin-700-normal.woff   Mulish, for the name under the downloaded QR
│   │   └── OFL.txt                        Font license (SIL Open Font License)
│   ├── logo.svg       Company logo (placeholder until you replace it)
│   └── picture.png    Your photo (square)
├── index.html         The card page
├── contact-es.vcf     Spanish contact ("Guardar contacto")
├── contact-en.vcf     English contact ("Save contact")
├── qrcode.js          QR code generator (MIT, Kazuhiko Arase)
└── README.md          This file
```

`index.html`, `contact-es.vcf` and `contact-en.vcf` are templates: GitHub Pages fills them in
from `_data/contact.yml` every time you push, so you never edit them by hand.

## 🛠️ Setup

1. **Your details** — open `_data/contact.yml` and fill in your name, title, phone, email and links.
   Leave a field empty (`""`) to hide it. Optional fields such as `instagram`, `whatsapp` and `github`
   only appear on the card when filled in (`instagram` takes `@user`, `user` or the profile link).
2. **Languages** — base fields are Spanish; `title_en`, `bio_en` and `country_en` are English.
   Empty `_en` fields fall back to Spanish. The card opens in English; the ES/EN switch changes it
   (remembered in that browser), and `?lang=es` in the link opens it in Spanish.
3. **Photo** — put a square image inside `assets/` and set `photo: "picture.png"` (its file name).
   Use `photo: ""` to show your initials instead.
4. **Logo** — put the company logo inside `assets/` and set `logo` to its file name
   (`logo.svg` is a placeholder). It sits in the bottom-right corner of the card; `logo: ""` hides it.
5. **Map** — in Google Maps open your office → **Share → Copy link**, and paste it in `map_url`.
   The card still shows only city and country, but "View on map" opens that exact spot.
6. **Color** — change `color` to any dark-enough hex color (white text sits on top of it).

## 🚀 Deploy

1. **Push** your changes to `main` (or edit files directly on github.com and commit).
2. **First time only:** in the repository go to **Settings → Pages → Build and deployment**,
   choose *Deploy from a branch*, branch `main`, folder `/ (root)`, and save.
3. **Wait 1–2 minutes** — progress shows in the **Actions** tab ("pages build and deployment").
4. **Open** `https://YOUR-USER.github.io/business-card/`.
5. **Get the QR code** — tap the card or **Show QR**, then under **Download QR** pick **SVG** (for print) or **PNG**.
   Both include your name centered below the code, in Mulish.

> **Keep the link stable:** don't rename the repository or your GitHub user, and keep the repository
> public (on free accounts, Pages only works with public repositories). Every later edit to
> `_data/contact.yml` goes live on the same link, so printed QR codes keep working.
