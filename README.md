# NossoCR WordPress and WooCommerce

Public portfolio repository for the NossoCR storefront project in Costa Rica.

## Project overview

As Lead Developer, Nícolas Cartín Reyes developed the storefront from scratch using Elementor for page building, WordPress theme selection and customization, and custom PHP, HTML, and CSS. The experience brings product catalogs, promotions, WhatsApp commerce, search visibility, and visual merchandising together for a Costa Rican multi-brand fashion retailer.

## Storefront preview

![NossoCR storefront homepage](assets/nosso-storefront.png)

## Featured case study: Site-Wide Visual System, Product Page Template and Homepage Refresh

A deployed redesign led by **Nícolas Cartín Reyes (@NikoCartin), Lead Developer and Visual Designer**, with Claude-assisted design, copy, code and verification. One dynamic product-page template now serves every product, a shared palette and type system covers the header, footer, collections, cart, account and contact pages, and the homepage gained a trust strip, category entry points, a family-story section and WhatsApp help. Product photos were measured and re-centered where needed.

- [Read the sanitized case study](case-studies/site-visual-system-and-product-page.md).
- ![Product page preview](assets/nosso-pdp-top.webp)
- Checked with screenshots at 1440 px and 390 px; product-photo centering was measured on the live page. Checkout was not exercised and no orders or payments were created.
- No conversion or revenue impact was measured. The exchange policy and family-story copy are pending owner confirmation. Implementation code stays in the private maintenance repository, and this update does not deploy WordPress changes.

## Featured case study: Melissa Collection-First Homepage

A new collection-first homepage hero implemented on December 9, 2026, led by **Nícolas Cartín Reyes (@NikoCartin), Lead Developer and Visual Designer**, with Manus-assisted implementation and QA. The user’s desktop and mobile HTML mockups became a scoped, responsive Elementor hero within the existing WordPress/WooCommerce storefront, without a rebuild or runtime JavaScript in the hero.

The pink composition combines plum and fuchsia Poppins typography, three staggered pastel circles and the supplied product photography. A semantic `h1` and real CTA lead to the Melissa collection. The Royal Plus 40% promotion now sits in a separate section below “Lo nuevo en NOSSO,” preserving the newest products and the new hero.

- [Read the Melissa homepage case study](case-studies/melissa-collection-homepage.md).
- Historical implementation QA covered 10 viewport sizes per engine in Chromium and WebKit for the hero, including mobile collection navigation and existing filter opening. The secondary promotion received separate checks at nine sizes per engine and product-CTA validation.
- These tests were not rerun for this documentation update and are not physical Safari-device certification. No conversion, revenue or performance uplift was measured.
- [Visit the live storefront](https://nossocr.com/) or [view the portfolio project](https://nikocartin.github.io/#nosso-melissa-homepage).

## Featured case study: NossoCR Melissa Catalog, SEO, and Campaign Update

The initial project covered three workstreams: preparing WooCommerce bulk-import files for 21 new products and updates to 22 existing products; writing and validating 21 unique SEO titles and short descriptions; and designing Spanish and English Melissa Reels artwork. The final full catalog and SEO import was not confirmed. Later presentation-only updates added a scoped `Sold out` label and refined selected product-page accents to the approved brand palette. The label and styling were checked on the live site; stock, sale amounts, and prices were not changed, and no conversion impact is claimed.

- [Read the complete case study](case-studies/woocommerce-bulk-catalog-upload.md)
- [View the sanitized SEO-copy sample](examples/seo_titles_descriptions_sample_en.csv)
- [View the original vertical campaign artwork](assets/nosso-melissa-reels-en.png)
- [View the optimized WebP artwork](assets/nosso-melissa-reels-en.webp)

The published artifacts are limited to aggregate results, the reviewed SEO-copy sample, and the approved portfolio graphic. No store exports, SKU lists, prices, inventory values, barcodes, orders, customer data, or credentials are included.

## Featured case study: Collection Filtering and Responsive UX

A deployed product-discovery improvement led by **Nícolas Cartín Reyes, Lead Developer**. The shop now offers independent Categories and Brands filters, while the established Color and Size filters on leaf-category and brand archives remain unchanged. Parent categories remain navigation-focused.

- [Read the complete sanitized case study](case-studies/collection-filter-sidebar.md)
- Shop filters use a desktop sidebar above 1024 px and a mobile/tablet bottom sheet at 1024 px or below.
- 19/19 new shop and regression checks passed at 390 px and 1280 px. Separate canonical-page checks also verified a Categories plus Brands combination and reset behavior.
- The automated evidence records an initial HTTP 403 separately from successful DOM assertions; final direct Chrome and iPhone canonical-page checks returned HTTP 200 from the cached current page.
- Production implementation and detailed operational materials remain in the private maintenance repository. This public case study contains narrative only.
- Conversion/CRO outcomes were not measured, and filter terms do not guarantee inventory for every exact product variation.

## Featured case study: Cart, Checkout and Shipping UX

Improvements led by **Nícolas Cartín Reyes, Lead Developer**: mobile product images in the cart, a simpler totals presentation, Costa Rica-specific address fields, required customer contact, shared billing/delivery address choice, conditional shipping controls and an initial Correos delivery selection that respects later customer choices.

- [Read the sanitized cart and checkout case study](case-studies/cart-checkout-workflow.md).
- Manual-assisted and automated checks covered desktop and mobile Chromium, without creating orders or payments.
- Focused validation of the latest initial shipping choice passed, but the broader audit retains address-transfer, shipping-choice and empty-filter findings pending their own regression. The full purchase workflow is not represented as approved.
- Implementation and detailed evidence remain private. No conversion or revenue impact has been measured.

## Earlier case study: Royal Plus Responsive Homepage Hero

The [Royal Plus hero case study](case-studies/royal-plus-responsive-hero.md) preserves the earlier snapshot approved on December 2, 2026. It credits **Nícolas Cartín Reyes (@NikoCartin), Lead Developer**, with Manus-assisted implementation and QA. On December 9, the [Melissa collection-first homepage](case-studies/melissa-collection-homepage.md) replaced that hero, and the promotion moved below “Lo nuevo en NOSSO.”

The earlier simplified release was checked at 11 viewport sizes in Chromium and WebKit. Its final mobile framing was separately checked at the same 11 sizes in WebKit. Those historical checks apply only to the earlier hero, not the new Melissa hero or relocated promotion. They were not real-device certification or checkout validation, and no CRO or revenue impact was measured.

## Featured case study: Instagram Carousel and Launch Caption

A design and marketing contribution led by **Nícolas Cartín Reyes (@NikoCartin), Lead Developer**, with Claude-assisted layout and copywriting. It consists of a five-slide 9:16 Instagram carousel announcing a new Melissa collection at Nosso, using model photography, a Nosso-only brand header and an online-buying message, plus a Spanish caption with a hook, a clear call to action and five hashtags.

- [Read the sanitized case study](case-studies/instagram-carousel-campaign.md).
- [View the carousel preview](assets/nosso-instagram-carousel-preview.webp).
- Each slide was exported and reviewed at 1080 x 1920 px. It was not tested in the Instagram app on a real device.
- Artwork and caption are prepared; live publication and performance are not confirmed, and no reach, engagement or sales impact is claimed.

## Case-study index

| Case study | Technical focus | Delivery status |
| --- | --- | --- |
| [Site-Wide Visual System and Product Page Template](case-studies/site-visual-system-and-product-page.md) | Dynamic product template, shared palette and type, centered product photography, homepage buyer-journey sections, policy pages with footer help column, custom category and brand heroes and a Melissa naming audit | Deployed December 15, 2026, with later homepage updates (Royal Plus color selector, clickable collection hero, flat WhatsApp button); screenshot and click checks at desktop, tablet and phone widths; checkout not exercised; policy pages are drafts pending owner and legal review |
| [Melissa Collection-First Homepage](case-studies/melissa-collection-homepage.md) | Scoped CSS Grid hero, responsive product photography and separate promotional section | Implemented December 9, 2026; historical hero QA at 10 sizes per engine and secondary-section QA at nine per engine in Chromium and WebKit |
| [Melissa Catalog, SEO, and Campaign Update](case-studies/woocommerce-bulk-catalog-upload.md) | Catalog validation, SEO copy, bilingual campaign design, brand-color refinement and scoped availability messaging | Files and artwork prepared; December inventory and missing-photo template built; final catalog/SEO import not confirmed; live badge and styling checks recorded; no conversion result claimed |
| [Collection Filtering and Responsive UX](case-studies/collection-filter-sidebar.md) | Contextual Categories, Brands, Color, and Size filtering with responsive UX and release QA | Deployed; 19 new shop and regression checks passed |
| [Cart, Checkout and Shipping UX](case-studies/cart-checkout-workflow.md) | Mobile cart clarity, address/contact handling, shipping conditions and workflow QA | Improvements deployed; full workflow approval remains pending |
| [Platform Maintenance and Smoke QA](case-studies/platform-maintenance-qa.md) | WordPress and WooCommerce maintenance with limited storefront and checkout verification | Updates completed; smoke test passed, full purchase workflow not certified |
| [Royal Plus Responsive Homepage Hero](case-studies/royal-plus-responsive-hero.md) | Earlier edge-to-edge product photography, orientation-aware layout and mobile framing | December 2, 2026 snapshot; promotion now below newest products; original QA remains specific to the earlier hero |
| [Instagram Carousel and Launch Caption](case-studies/instagram-carousel-campaign.md) | Five-slide 9:16 carousel with model photography, Nosso-only branding and a hook, call-to-action and five-hashtag caption; follow-up six-screen Royal Plus color Story sequence | Artwork and caption prepared; publication and performance not confirmed; Stories not posted or tested in the Instagram app |

## Project focus

- WordPress and WooCommerce storefront management
- Product catalog and merchandising
- Promotions and customer-facing content
- WhatsApp commerce and customer contact paths
- Search engine optimization

## Project lead

Nícolas Cartín Reyes (@NikoCartin), Lead Developer and Visual Designer

## Public portfolio

- Portfolio: https://nikocartin.github.io/
- GitHub profile: https://github.com/NikoCartin

## Curated source

The initial reviewed export contained a small set of site-specific customizations saved in WordPress. Sanitized excerpts from that review are in [`custom-code/`](custom-code/): one active PHP snippet, two Customizer CSS entries, and two Elementor HTML widgets with the live WhatsApp number replaced by `WHATSAPP_NUMBER`. Later feature updates are documented in the case studies. No custom JavaScript or standalone custom theme/plugin source was identified in the reviewed files.

## Security and data handling

The full hosting archive and database are not included. Production configuration, customer or order data, logs, private media, WordPress core, third-party themes or plugins, and raw catalog exports are excluded. Review and sanitize any future contribution before public release.

Brand logos and trademarks belong to their respective owners and are shown for portfolio purposes only.

## Continuous documentation

[Contribution guidance](AGENTS.md) requires documenting each completed NossoCR contribution in GitHub after explicit user approval. Downloadable backups are produced only on request. Preserve attribution and validation limits, and keep public material sanitized.
