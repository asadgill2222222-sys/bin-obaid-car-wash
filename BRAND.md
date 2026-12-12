# Bin Obaid Car Wash Center

## Brand idea

The moment a freshly washed car rolls into the light sets the palette. Pearl-white foam and mist blue pick up the reflections in wet asphalt. A small touch of chamois yellow recalls the towel used for the final wipe. One curved squeegee stroke and three beading drops mark the start of each section.

## Palette

| Token | Hex | Use |
|---|---|---|
| pearl foam | #F7F8F6 | main page background |
| mist blue | #E5ECF1 | alternating section bands, cards |
| chamois cream | #F4EBD3 | warm panels, image mats, footer |
| wet asphalt | #1C2628 | header fade, menu, closing band and floating WhatsApp icon |
| chamois | #F2C14E | droplets on light surfaces and the current page in the dark menu |
| spray blue | #9DB9CC | section sweeps, decorative lines and edges |
| asphalt ink | #1C2628 | headings, body text, links |
| deep chamois | #8A5A00 | captions on light surfaces |
| soft ink | #46524F | secondary text, descriptions |

### Contrast (WCAG, calculated)
| Text colour | pearl foam #F7F8F6 | mist blue #E5ECF1 | chamois cream #F4EBD3 |
|---|---:|---:|---:|
| asphalt ink #1C2628 | 14.52 | 12.97 | 13.02 |
| deep chamois #8A5A00 | 5.56 | 4.97 | 4.99 |
| soft ink #46524F | 7.64 | 6.82 | 6.85 |

Pearl foam against wet asphalt measures 14.52:1. Chamois against wet asphalt measures 9.22:1. The lowest text contrast on the light surfaces is 4.97:1. Run `python3 qa/contrast.py` to check these pairs against the tokens in `site.css`.

## Typography

- Red Hat Display at weight 600 sets headings, menu links and the footer wordmark.
- Encode Sans at weight 400 sets body copy, the header name and controls. Body text is 17px on phones and 18px on larger screens. The smallest text is 16px.
- Both fonts are self-hosted in `fonts/` with their licences in `fonts/licenses/`. The site is in English.

## Layout

- At section edges, a 3px spray-blue sweep fades at both ends. Three chamois drops sit below the right end.
- Each inset photograph has a cream surround, a 22px inner radius, a pearl highlight and a single drop on the upper edge.
- The full-bleed home photograph fills the viewport. Inner photo heroes use 78svh on phones and 88svh on larger screens, with a 520px minimum. The title, line of copy and quiet link sit directly on the image. A tight lower gradient follows the text. The top fade ends at 78px and the center of the photograph stays clear. Use `qa/hero-contrast.mjs` and `qa/hero-brightness.mjs` to check the rendered result.
- The full-screen menu uses wet asphalt with thin spray-blue rules. Links slide in one at a time. Reduced motion uses a brief fade. Escape closes the menu and returns focus to the opener.
- The service links pair a framed photograph with a heading and a sentence. The entire row is tappable. On phones the photograph comes first.
- A fine line connects the numbered 52px drops in the wash process. The drops fill with wet asphalt on scroll. Each step has a 4:5 image.
- The closing section uses wet asphalt, a faint reflection, a pearl WhatsApp button and links for calls, directions and reviews. The cream footer contains the name, page links, Ajman and the phone number.

## Name and contact

Bin Obaid Car Wash Center is a car wash in Ajman. The short form “Bin Obaid” appears in the introduction link and message greetings. Ajman is the only verified address.

Call [050 143 4886](tel:+971501434886) or open the [map](https://www.google.com/maps/search/?api=1&query=Bin%20Obaid%20Car%20Wash%20Center%20Ajman&query_place_id=ChIJBZBRa8dZXz4RnJS8EgSXh2o). The owner still needs to confirm that [WhatsApp](https://wa.me/971501434886) reaches this number. The rating was not read live. The closing link reads “Read our reviews on Google”.

## Pages

Home, Services, Exterior wash, Interior clean, Wheels, tyres & glass, How a wash works, Car care notes, Fresh from the wash, About, FAQ & booking and Contact.

## Services

The three pages describe common car wash tasks. Visitors can ask which options are available for their car. The owner should confirm the service details.

| # | Page label | File | Image slot | Source |
|---|---|---|---|---|
| 1 | Exterior wash | services/exterior-wash.html | svc-exterior | car wash category |
| 2 | Interior clean | services/interior-clean.html | svc-interior | car wash category |
| 3 | Wheels, tyres & glass | services/wheels-tyres-glass.html | svc-wheels | car wash category |

## Images

The photographs in `images/` provide **Style inspiration**. They illustrate wash tasks and do not document the client’s work. The image map in [SECTIONS.md](SECTIONS.md) lists the 32 image sets and their placements.

## Awwwards references

The original design notes drew on the descriptions of these entries.

| Reference | Design cue |
|---|---|
| [Speeders Car Wash](https://www.awwwards.com/sites/speeders-car-wash) | Bright imagery and clearly separated service choices |
| [Easy Wash - Truck & Car Soaps](https://www.awwwards.com/sites/easy-wash-truck-car-soaps) | Foam and water photography and a step-by-step account of the wash |
| [CEO Car Caring](https://www.awwwards.com/sites/ceo-car-caring) | Quiet typography and generous spacing |

## 21st.dev references

The components informed the design. All code was written for this site.

| Section | Awwwards reference | 21st.dev component | URL | Status |
|---|---|---|---|---|
| Header + wash-tunnel menu | Speeders Car Wash | @unlumen motion-navigation-menu (Motion Navigation Menu, full-screen links that slide in one by one) | https://21st.dev/@unlumen/components/motion-navigation-menu | design followed, coded fresh |
| Home hero (full-bleed photo, no box) | CEO Car Caring | @sensewood8 responsive-hero-banner (Responsive Hero Banner, with text directly on the photo) | https://21st.dev/@sensewood8/components/responsive-hero-banner | design followed, coded fresh |
| Section edges (squeegee sweep) | Easy Wash - Truck & Car Soaps | @shadcnspace separator-02 (Separator 02, as one curved stroke with beading droplets, no text) | https://21st.dev/@shadcnspace/components/separator-02 | design followed, coded fresh |
| Brand story / About | CEO Car Caring | @uiable block-content-4 (Block Content 4, adapted for a short introduction) | https://21st.dev/@uiable/components/block-content-4 | design followed, coded fresh |
| Wash-bay services (home + index) | Speeders Car Wash | @ravikatiyar162 services-card (Services Card, as three wide stacked bay cards) | https://21st.dev/@ravikatiyar162/components/services-card | design followed, coded fresh |
| How a wash works / service steps (droplet trail) | Easy Wash - Truck & Car Soaps | @sean0205 stepper (Stepper, as a static vertical droplet trail) | https://21st.dev/@sean0205/components/stepper | design followed, coded fresh |
| What's included | CEO Car Caring | @mohammadshehadeh feature-08 (Feature 08, no icons) | https://21st.dev/@mohammadshehadeh/components/feature-08 | design followed, coded fresh |
| Wash details row | Easy Wash - Truck & Car Soaps | @appica-dev carousel (Carousel, adapted as a static image grid) | https://21st.dev/@appica-dev/components/carousel | design followed, coded fresh |
| Who it's for | Speeders Car Wash | @ravikatiyar162 feature-card (Feature Card, adapted for the audience section) | https://21st.dev/@ravikatiyar162/components/feature-card | design followed, coded fresh |
| Fresh from the wash gallery | CEO Car Caring | @codeweb-dev spark-masonry (Spark Masonry, static gallery) | https://21st.dev/@codeweb-dev/components/spark-masonry | design followed, coded fresh |
| FAQ & booking | Speeders Car Wash | @a11ypros a11y-accordion (A11y Accordion) | https://21st.dev/@a11ypros/components/a11y-accordion | design followed, coded fresh |
| Closing + contact | Easy Wash - Truck & Car Soaps | @shadcndesign cta-section-1 (CTA Section 1) | https://21st.dev/@shadcndesign/components/cta-section-1 | design followed, coded fresh |
| Footer | CEO Car Caring | @kedhareswer rally-wordmark-footer (Rally Wordmark Footer) | https://21st.dev/@kedhareswer/components/rally-wordmark-footer | design followed, coded fresh |
| Floating WhatsApp | Speeders Car Wash | @good-listener liquid-button (Liquid Button, adapted as a single link) | https://21st.dev/@good-listener/components/liquid-button | design followed, coded fresh |
