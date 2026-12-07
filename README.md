# Ad Astra website

A two-page static website (a landing page and a contact page) for Ad Astra, a Uruguayan startup. It was built to learn HTML, CSS and JavaScript. The page text is in Spanish.

Live version (GitHub Pages, served from `main`): https://matiiibl.github.io/AdAstraWebsite/

## What's in it

- `index.html`: the landing page, with a hero, services, an "about" accordion, features, a stats banner, project cards, a call to action and a footer.
- `contact.html`: contact details and a message form.
- `assets/css/style.css`: the stylesheet, including the orange and purple colour scheme and the contact page layout.
- `assets/js/script.js`: the mobile menu toggle, the header that changes style on scroll, and the accordion. It also has slider code, but no element on the pages uses it.
- Scroll animations come from [AOS](https://github.com/michalsnik/aos), icons from [Ionicons](https://ionic.io/ionicons), and the font (Manrope) from Google Fonts. All three load from CDNs.

The site is built on the free [Adex](https://github.com/codewithsadee/adex) template by codewithsadee (MIT licence). The section layout, `script.js` and several images come from the template unchanged. What this repo changes or adds: the Spanish content, the Ad Astra logo and the other images that are not in the template, the colour scheme, the AOS animations, a single hero image in place of the template's slider, and the contact page.

## Running it locally

There is nothing to install or build. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Without an internet connection the pages still load, but the icons, animations and font are missing, because they come from CDNs.

The contact form sends its data to a [Formspree](https://formspree.io) endpoint, so submitting it sends a real request. The newsletter box in the footer isn't connected to anything.

## Rough edges

- Many links are `#` placeholders: social icons, "Aprende más", project titles, and the terms and privacy links.
- The `mailto:` and `tel:` links point to placeholder values (`info@email.com`, `001234567890`) instead of the address and number shown. The two pages also show different contact details.
- Nothing in this repo backs up the figures in the stats banner (+50 projects, +70 clients, +15 professionals, +5 awards) or the project cards.
- Some template leftovers remain in the HTML: the logo images have the alt text "Adex home", the project images have lorem ipsum alt text, and the project cards' `datetime` attributes keep the template's 2022 dates rather than the dates shown.
- Some unused images remain in `assets/images/` (`blog-*.jpg`, `hero-bg.jpg`, `stats-bg.jpg`, `erp-banner.jpg`, `banner-achievements.avif`).

## Licence

MIT, see `LICENSE`. The Adex template is also MIT-licensed: Copyright (c) 2022 Sadee.
