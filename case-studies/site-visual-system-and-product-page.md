# NossoCR Site-Wide Visual System, Product Page Template and Homepage Refresh

**Project:** NossoCR, a multi-brand fashion retailer in Costa Rica

**Platform:** WordPress, WooCommerce and Elementor

**Project lead:** Nícolas Cartín Reyes (@NikoCartin), Lead Developer and Visual Designer

**Date:** December 15, 2026

**Status:** Deployed on the live storefront; documentation explicitly requested by the project lead. Two content items still need the owner's confirmation (see Open items).

## Overview

A single visual system now ties the storefront together: a redesigned product page for every product, a restyled header and footer, collection, cart, account and contact pages, and a refreshed homepage. The storefront was not rebuilt. Each change sits in the existing WordPress, WooCommerce and Elementor setup as a small, switchable code layer, so any part can be turned off without touching the page builder content.

**Nícolas Cartín Reyes (@NikoCartin), Lead Developer and Visual Designer**, set the direction and approved each step. Claude assisted with design, copy, code and verification; this assistance does not replace the project lead credit.

![Product page with the new gallery, size pills and trust details](../assets/nosso-pdp-top.webp)

## Product page template

- **Design first.** A desktop mockup was designed and approved before any code was written, then turned into a dynamic template rather than one custom page per product. One template serves every product and adapts to what each product has.
- **Gallery and purchase column.** Thumbnails on the left, a rounded main image, pill-shaped size options, a rounded add-to-cart button and a short list of trust details (nationwide shipping, secure payment link, in-store pickup).
- **Dynamic Melissa band.** A brown band appears only on Melissa products. Products with extra photos can show them beside custom copy; every other product shows a general, verified message about the brand and material. The first version assumed every product had worn-on-foot photos, which was wrong, so the general version was added. Per-product copy remains available through custom fields.
- **Claims discipline.** The general copy uses only statements already verified in the store's own text (original Brazilian brand, flexible material, the brand's characteristic aroma). Sustainability and similar claims were left out until they are confirmed with the supplier.
- **Defects found and fixed during review.** The product summary overlapped the tabs while scrolling, the sale badge covered the first thumbnail, and the related-products grid broke because of clearfix pseudo-elements. Each was reproduced, fixed and re-checked with screenshots.

## Image centering

Product photos arrive in three different shapes and some have the shoe off-center inside the file. All 244 photos in the Melissa catalog were measured by locating the subject's bounding box against the frame. Nine photos across six products were visibly off-center. The template now measures each photo once, stores the result and shifts it on the product page. Every slide of the six affected products was re-measured on the live page and landed within about one percent of center. The correction applies to newly uploaded photos automatically. It applies to the product-page gallery only; collection grids were not changed.

## Site-wide visual system

A shared palette (cream, chocolate brown, terracotta) and one type family now apply to:

- the header and navigation, with an active-page marker and a rounded cart button;
- the footer, with the logo recolored for a dark background;
- product grids and collection pages, including pagination, sorting and filter accents;
- cart, account and contact pages, including form fields, notices and buttons;
- the Elementor homepage hero, recolored through its own variables rather than rewritten.

During review, two mistakes of mine were caught and fixed: the footer rules also recolored a promotional section that lives inside the footer template, and a mobile rule shrank that section's heading. Both were corrected and re-checked on desktop and mobile.

![Homepage category entry points](../assets/nosso-home-categories.webp)

## Homepage refresh

The collection hero stays first, as requested. Below it, in order: a trust strip, a separate Royal Plus offer section with live pricing pulled from the store, four category tiles (Melissa, Women, Men, Kids), eight featured products with a link to the full Melissa collection, a family-story section, and a WhatsApp help band with store hours. The old promotional banner is hidden, not deleted. A stray black divider above the product grid was removed and the grid received side margins.

The family-story copy draws on context supplied by the project lead and on the distributor's public website: a family business, more than 20 years in Brazilian fashion, official Melissa distribution in Costa Rica. It connects the store to the distributor's site, Grupo Inmarca.

## Buyer journey additions

- **WhatsApp size help** on every product page, with the product name prefilled in the message.
- **Exchange and returns block** on every product page. It first reused the distributor's five-business-day terms and was later replaced with the store's own 30-day terms (unused, no visible wear, original packaging; factory defects and store errors at no cost to the customer), with a link to the full policy page.
- **Price formatting.** The store's thousands separator contained a stray space, which printed prices with a gap before the comma. It was corrected globally.

## Instagram and motion work

- A 9:16 Royal Plus reel of about 20 seconds, built as an animation with a modern 120 BPM score and iterated on review feedback (overlapping text, edge artifacts, copy wording, audio level and tempo).
- A five-hashtag Instagram description for the reel.
- A standing design rule for all Instagram work: Melissa products are always named with their original model names, never with generic descriptions.

## Policy pages and footer help column

- Four editable WordPress pages were added: Exchanges and Returns, Terms and Conditions, Frequently Asked Questions and Privacy Policy. They are created once and never overwritten, so the owner can edit them in the normal page editor.
- Return terms agreed with the project lead: 30 days, product unused with no visible wear, original packaging. The rest is a basic template: proof of purchase, steps through WhatsApp, exchange or refund to the original payment method, no cost to the customer for factory defects or store errors, and customer-paid return shipping for size or change-of-mind returns (or a free drop-off at the store).
- The template was checked against Costa Rican consumer rules (the 8-day right of withdrawal for distance sales, prior information duties for electronic sales, and personal-data protection). It states that these statutory rights are not limited. This is a working draft, not legal advice.
- Competitor check: large international chains selling in the country publish 30-day returns in original condition with tags, which supports the chosen window. No Costa Rican local competitor policies could be found or verified, so none are claimed.
- A new footer "Ayuda" column links the four pages on desktop, tablet and mobile, and checkout shows a short plain-text note pointing to the terms. The note was added in code only and has not been viewed live.

## Category and brand hero

Every product category and brand archive previously opened with the same generic "Tienda NOSSO" heading. A new full-width hero replaces it:

- a name and a short line of copy per category or brand (Women, Men, Kids, Girls, Shoes, Melissa and its sub-collections, Lunender, Hangar 33, Infanti, Brands), with an automatic fallback to the term name and description for any term without custom copy;
- a full-width horizontal editorial photo as the background, with the text over a dark brown gradient. Two earlier versions were rejected on review: small photo cards beside the text, and a strip of the newest product photos (not representative and repetitive);
- the photos are the editorial and campaign images already in the store's media library, assigned per category or brand (Women, Men, Kids, Melissa, Lunender, Hangar 33, Brands and the main sub-categories), each with its own focal point and with the text placed on the side that keeps faces and products clear;
- categories or brands without an assigned photo fall back to a strip of five products picked evenly across the term;
- a real horizontal photo can replace any assignment by uploading it to the media library with the slug `hero-` plus the category or brand slug, with no code change;
- the layout stacks on mobile, and a constant turns the hero off.

The first layout also rendered inside the filter column on brand pages. It was fixed by placing the hero before the archive template instead of inside it. Checked at 1440 px and 390 px on Melissa, Women, Men, Kids, Lunender, Hangar 33 and several sub-category pages. Some assignments are provisional: the Kids photo is also used for Infanti and Mini Melissa, and brand attribution of a few editorial photos was not verified.

## Melissa naming audit

Against the standing rule that Melissa products carry their original model names: all Melissa product titles in the catalog were scanned and contain the model name; no unverified claims were found beyond the ones the project lead later approved for the Melissa hero; the Melissa Costa Rica logo is not used on any Nosso artwork. Findings left for the owner: a few product titles that are generic or inconsistent, product-grid image alt text that is still a file name, and the "Melissa Costa Rica" logo still used as the thumbnail of two Melissa sub-categories. Campaign artwork was also corrected: product labels use the original model names, while headlines and descriptive copy deliberately do not repeat them.

## Melissa copy aligned with the brand's verbal identity guide

After the owner shared the brand's verbal identity guide, the Melissa copy on the site (category heroes and the homepage promotion) was reworked to match it: the original jelly positioning without describing jellies as a trend, an aspirational and inviting tone, verbs such as discover and explore instead of purely commercial prompts, and gender-neutral wording where the audience is collective. The guide's sustainability claims were not added to the site because they have not been confirmed by the owner for this store. The remaining Melissa artwork and the Instagram caption were not yet revised against the guide.

## Sold out badge

Out-of-stock products now carry an "Agotado" pill in the brand brown. It is a small CSS-only mu-plugin that targets the standard WooCommerce out-of-stock class, so it applies to product cards in listings, related products and the product page without changing templates. On the product page it sits on the main image. Out-of-stock cards also get a slightly dimmed image and hide the sale badge. Checked live on the all-products listing and one product page; collection and home grids showed no sold-out cards at the time, so the badge was not seen there.

## Home trust strip icons

The four-point strip under the home header (official distributor, nationwide shipping, secure payment, store pickup) now has an inline SVG line icon beside each item, in the accent terracotta on the dark brown band. The icons are inline so they add no requests. Checked at desktop and phone widths.

## Royal Plus color selector on the homepage

The Royal Plus offer section on the homepage now shows all three colors of the shoe instead of one. A "Choose your color" row of three pill buttons (Café, Beige, Negro) sits under the offer copy. Choosing a color swaps the large photo and the smaller side photo, using the catalog photography of each color. The selector is plain markup and CSS plus a few lines of inline script that change a data attribute on the photo group, so it adds no libraries and no extra requests until a color is chosen (photos of the other two colors load lazily). The buttons are real `button` elements with `aria-pressed` state and a visible keyboard focus ring. On phones the label takes its own line and the three buttons share one row below it. The offer copy was updated to mention the three colors. The discount copy and promotional price shown for the offer apply to the whole product, so the colors share them; whether the promotion covers every color was not confirmed by the owner at the time of writing.

The three colors themselves were added to the existing product as new variations through the store's import tool, with photography prepared for the store (resized and compressed) and the same size run as the original color.

## Clickable collection hero

The three products in the "new collection" homepage hero (circle photo and name) now link to their own product pages. That hero lives in the page builder's saved content, so the links are added server-side when the page is rendered: each product block is wrapped in a link whose wrapper does not change the existing layout, with an accessible label, a subtle hover scale and a visible focus ring. A scoped override keeps the hero's existing "links look like buttons" rule from painting the wrapper. Verified by clicking the circles and the names at desktop, tablet and phone widths. One consequence: if those three products are ever swapped inside the page builder, the three destination addresses in the server file must be updated as well.

## Flat WhatsApp button

The floating WhatsApp button used a remote logo file that includes its own green gradient and a lighter ring, which read as a second shade of green and a texture on top of the button's own background. It was replaced with a flat single green circle and the white glyph drawn as an inline vector, with no remote image and only a soft shadow. The change is site-wide because the button comes from a shared footer element. The measured colors across the circle are identical.

## Cache verification

Two of these updates looked correct when tested with a cache-busting address but were still stale on the normal address that customers load, because the server and CDN page caches kept serving an older copy for several minutes after a purge. From these changes on, homepage changes are verified on the plain address (no query string), including a mobile user agent, and the page headers are checked before the work is reported as live.

## Testing and limits

- Checked with screenshots at 1440 px and 390 px on the homepage, a collection page, cart, account, contact, product, policy and category and brand pages (Melissa, Women, Men and one brand at both widths). Product-page centering was measured numerically on the live page.
- The color selector, the clickable hero products and the flat WhatsApp button were checked on the live page at desktop, tablet and phone widths with automated browser runs (click targets resolved to the right product pages, selector swaps confirmed, no console errors), and the layouts were viewed in screenshots at desktop and phone widths. A physical-device check was not done.
- Checkout was not exercised because an empty cart redirects, and no orders or payments were created.
- Not tested on physical devices or across browsers beyond Chromium. Some secondary pages were reviewed after the first pass only where they were changed.
- No conversion, revenue or performance uplift was measured, and none is claimed.
- This documentation update does not deploy WordPress changes. Implementation code and operational detail remain in the private maintenance repository.

## Open items

- The exchange policy comes from the distributor's site and has not been confirmed as the store's own policy.
- The family-story copy and the store photographs it uses are pending the owner's confirmation. No photographs are reproduced in this public document.
- The policy pages are drafts built on a basic template. They need the owner's confirmation and a legal review before they are treated as final (see the section below).

## Public links

- [Live Nosso storefront](https://nossocr.com/)
- [Portfolio project](https://nikocartin.github.io/#nosso-site-visual-system)
- [Earlier collection-first homepage case](melissa-collection-homepage.md)
