# S.M.Aa | Personal Portfolio

A bilingual (Persian + English) personal portfolio website for **Seyed Mahdi Alavi**, a web developer. It showcases web design projects, certificates and contact details.

🌐 **Live website:** [sm-aa.ir](https://sm-aa.ir) (Persian) · [sm-aa.ir/en](https://sm-aa.ir/en/) (English)

## About
<<<<<<< HEAD
![Portfolio screenshot](imag/screenshot.png)
=======
>>>>>>> 36a4098a89db74cd1162e6c57ed8decb2e2181ef
The site has a dark, luxury look: black background, gold accents and the Vazirmatn font. The Persian version is right-to-left (RTL) and the English version is left-to-right (LTR). It is built from scratch with plain HTML, CSS and JavaScript, with no frameworks.

## Sections

- **About me:** short introduction and skill badges
- **Projects:** sample websites (online shops, restaurant, cafe, bookstore, watch gallery and more) with a preview modal and image gallery
- **Certificates:** web design (HTML, CSS, JS), PHP and Python
- **Contact:** message form, email and social links

## Features

- Two languages with `hreflang` tags for Google (`/` for Persian, `/en/` for English)
- Responsive layout for desktop, tablet and mobile
- Preview modal with swipeable image gallery for each project
- Scroll reveal animations and a back-to-top button
- SEO basics: meta tags, canonical links, Open Graph, sitemap
- Security: Content Security Policy and spam protection on the contact form

## Tech stack

- HTML5
- CSS3 (responsive layout)
- JavaScript (preview modal, animations)
- Font Awesome icons
- PHP (on the server side of the live site, for the private admin panel and visit statistics; not included in this repository)

## Project structure

```
portfolio/
├── index.html          # main page (Persian)
├── en/                 # English version of the site
│   ├── index.html
│   └── en.css          # left-to-right adjustments
├── style.css           # styles
├── script.js           # main scripts
├── preview-modal.js    # project preview modal
└── imag/               # images and logo
```

## Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/shabah313/portfolio.git
   ```
2. Open `index.html` in your browser (or `en/index.html` for the English version).

No build step or installation is needed.

## Contact

- Website: [sm-aa.ir](https://sm-aa.ir)
- Instagram: [S.mahdi.aa](https://instagram.com/s.m.aa2210)
- Telegram: [Shabah110](https://t.me/Shabah110)
- GitHub: [shabah313](https://github.com/shabah313)
