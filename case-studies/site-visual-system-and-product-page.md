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
- **Exchange and warranty block** on every product page, taken from the distributor's public site: size or factory-defect exchanges within five business days, items returned tagged and unused, and no returns for misuse or improper washing.
- **Price formatting.** The store's thousands separator contained a stray space, which printed prices with a gap before the comma. It was corrected globally.

## Instagram and motion work

- A 9:16 Royal Plus reel of about 20 seconds, built as an animation with a modern 120 BPM score and iterated on review feedback (overlapping text, edge artifacts, copy wording, audio level and tempo).
- A five-hashtag Instagram description for the reel.
- A standing design rule for all Instagram work: Melissa products are always named with their original model names, never with generic descriptions.

## Testing and limits

- Checked with screenshots at 1440 px and 390 px on the homepage, a collection page, cart, account, contact and product pages. Product-page centering was measured numerically on the live page.
- Checkout was not exercised because an empty cart redirects, and no orders or payments were created.
- Not tested on physical devices or across browsers beyond Chromium. Some secondary pages were reviewed after the first pass only where they were changed.
- No conversion, revenue or performance uplift was measured, and none is claimed.
- This documentation update does not deploy WordPress changes. Implementation code and operational detail remain in the private maintenance repository.

## Open items

- The exchange policy comes from the distributor's site and has not been confirmed as the store's own policy.
- The family-story copy and the store photographs it uses are pending the owner's confirmation. No photographs are reproduced in this public document.
- The store has no dedicated policies page yet.

## Public links

- [Live Nosso storefront](https://nossocr.com/)
- [Portfolio project](https://nikocartin.github.io/#nosso-site-visual-system)
- [Earlier collection-first homepage case](melissa-collection-homepage.md)
