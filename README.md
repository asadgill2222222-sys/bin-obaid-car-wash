# Bin Obaid Car Wash Center

This static site helps drivers in Ajman choose an exterior wash, an interior clean or care for wheels, tyres and glass. It also explains the wash process and how to contact the center.

## Pages

| Page | File |
| --- | --- |
| Home | `index.html` |
| Services | `services.html` |
| Exterior wash | `services/exterior-wash.html` |
| Interior clean | `services/interior-clean.html` |
| Wheels, tyres & glass | `services/wheels-tyres-glass.html` |
| How a wash works | `how-a-wash-works.html` |
| Car care notes | `car-care-notes.html` |
| Fresh from the wash | `fresh-from-the-wash.html` |
| About | `about.html` |
| FAQ & booking | `faq.html` |
| Contact | `contact.html` |

## Deploy on Vercel

Import the repository root as a static site with the **Other** preset. Leave the install and build commands blank. The output directory is `.`. Vercel serves the files directly, including `404.html` for missing URLs. Keep the `.html` extensions on internal links.

The current origin is `https://bin-obaid-car-wash.vercel.app`. To switch domains, run the following command from the repository root with the new origin, then redeploy.

```sh
node scripts/set-site-url.mjs https://real-domain
```

Use an HTTP or HTTPS origin without a path, query or fragment. The script updates canonical links, social previews, the sitemap, crawler instructions and this README. Running it again for the same origin leaves the files unchanged.

## Mobile loading

- Each responsive WebP image has `srcset`, `sizes`, `width`, `height` and descriptive alt text. The hero image and its matching responsive preload use `fetchpriority="high"`.
- Images below the hero use `loading="lazy"` and `decoding="async"`.
- Pages preload both self-hosted WOFF2 fonts used above the fold. The single stylesheet, `site.css`, sets `font-display: swap`. The browser defers `site.js`.

With Chrome, the shared QA dependencies and Hallmark available, run the checks from the root. The brightness check also uses Python with Pillow and NumPy.

```sh
node qa/sloplint.mjs
node qa/check.mjs
node qa/hero-contrast.mjs
node qa/hero-brightness.mjs
python3 qa/contrast.py
node qa/lh.mjs
```

The local mobile Lighthouse results for all 11 pages go to `lighthouse/` and `lighthouse-summary.md`.

## Contact and images

The owner still needs to confirm that **050 143 4886** receives WhatsApp messages. The Google rating was not read live, so the site shows no star rating. The closing section links to “Read our reviews on Google”.

The images are **Style inspiration**. They illustrate the services and do not show the client’s work.
