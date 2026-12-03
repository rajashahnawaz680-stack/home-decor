# home-decor-site

Static website built from scratch in this folder, matching **TheStylingHub** exactly as described in the owner's prompt (28 November 2026).

- Brand: TheStylingHub (for now — name and email will change later, only on the owner's order)
- Tagline: "Beautiful Homes • Inspired Living • Fresh Ideas for Every Season"
- Hero headline: "Beautiful Spaces for a Happier Home"
- Design system: ivory #FAF6EC, card #FFFDF7, deep pine #164C34, dark pine #0C2E20, footer #0B251B, antique gold #B98A2F, eyebrow #A87F27, text #20241E, muted #6A7261, sage #E2EDDA, border #E3D7BE, Pinterest red #E60023 (Pinterest buttons only)
- Fonts: Cormorant (headings), DM Sans (body), Playfair Display 700 (article-page titles)
- Header: green announcement strip, centred wordmark with gold star, search icon left, red "Follow on Pinterest" pill right, centred menu
- Homepage sections in order: hero, Popular Categories, The Latest, Room Ideas, Featured Home Decor Ideas, Styles, DIY, Seasonal, Organization, Budget, About (with Pinterest banner inside), Footer
- Pinterest only — no Instagram, no Facebook, no store/shop, no cookie banner, no green Pinterest band, no seasonal tiles section

## Articles

**No articles at all.** The Latest and every other content section are placeholders stating "Articles are not added yet." No article posts or article content were created, per the owner's order.

## Professional polish upgrade (29 Nov 2026)

- `styles.css` rebuilt: typography scale (clamp-based headings), section headers with gold rules, sticky header, refined shadows/radii, hover lift + image zoom on cards/tiles/pills, elegant "Coming soon" preview cards, responsive breakpoints (1200/1024/820/768/560/480), focus-visible states, reduced-motion support. Same palette and fonts — no new colours added.
- `index.html` rebuilt with the same section order and links: hero eyebrow + gold rule, section headers, 21 "Coming soon" preview cards across The Latest / Featured / Styles / DIY / Seasonal / Organization / Budget (photo-led, category label only — no invented article titles or dates), elegant empty-state in The Latest, gold "Styling" in the wordmark.
- Fixed: the Budget browse link no longer points to the Organization page (there is no Budget category — the site has only the 7 categories, so the link was removed instead of inventing one).
- Other pages: room-page hero images now use the shared `.page-hero-img` class (inline styles removed); inner pages get a card-style `.page-content` and a gold rule under the page title via CSS — all 26 files still link the updated `styles.css`, AdSense and GTM.

## Pages

- `index.html` — homepage
- `styles.css` — the full design system
- `about/`, `author/`, `contact/` (luxestudio44@gmail.com), `privacy/`, `terms/`, `disclaimer/`, `editorial-policy/`
- `category/home/`, `category/rooms/`, `category/styles/`, `category/seasonal/`, `category/diy/`, `category/organization/`, `category/outdoor/`
- `rooms/living-room/`, `rooms/bedroom/`, `rooms/kitchen/`, `rooms/dining-room/`, `rooms/bathroom/`, `rooms/entryway/`
- `seasonal/christmas/`, `seasonal/new-year/`
- `ads.txt` — Google AdSense line from the owner's prompt

## Photos

Hero and Room Ideas photos are the owner's approved Pexels photos, loaded from images.pexels.com by photo ID:
Living Room 5900823, Bedroom 15743375, Kitchen 10855266, Dining Room 6908357, Bathroom 9695827, Entryway 30358305.

## Notes / gaps

- The live TheStylingHub homepage was checked on 29 Nov 2026 and matched this design in structure and order, with minor live-site wording differences (fuller section headings; a mislabelled Budget link on the live site, which was NOT copied here — the Budget link here reads "Browse Budget-Friendly Decor"; the About Pinterest panel on the live site still said "@TheStylingHubCo", corrected here to "@TheHomeStylingHub" per the prompt).
- Contact email on the site is luxestudio44@gmail.com, per the prompt.
- No local build folder, cloned repo, or existing site files were used — these files were written from scratch.
- The site is static HTML/CSS with relative links. It has not been deployed; deployment is a separate step, on the owner's order.
