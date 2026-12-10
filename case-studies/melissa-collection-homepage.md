# NossoCR Melissa Collection-First Homepage

**Project:** NossoCR, a multi-brand fashion retailer in Costa Rica

**Platform:** WordPress, WooCommerce and Elementor

**Project lead:** Nícolas Cartín Reyes (@NikoCartin), Lead Developer and Visual Designer

**Date:** December 9, 2026

**Status:** Implemented; portfolio documentation explicitly requested after completion

## Collection-first direction

The Melissa collection became the homepage’s primary entry point, replacing the earlier Royal Plus promotional hero. The user’s desktop and mobile HTML mockups were implemented in the existing Elementor HTML widget. The storefront was not rebuilt.

**Nícolas Cartín Reyes (@NikoCartin), Lead Developer and Visual Designer**, led the work. Manus assisted with implementation and responsive QA.

The hero pairs a pink field with plum and fuchsia Poppins typography. Three staggered pastel circles in lilac, mint and pink frame the original supplied product photographs. A semantic `h1` introduces the collection, and a real [collection CTA](https://nossocr.com/marca/melissa-brand/) takes visitors to the Melissa brand archive.

## Responsive implementation

Scoped HTML and CSS keep the hero’s styling separate from the surrounding storefront. CSS Grid supports the desktop composition, compact portrait-tablet layouts and short-landscape arrangements. The hero uses no runtime JavaScript.

A tablet photo-crop issue was corrected before the secondary section was published. A corrected native save preserved the existing collection hero.

## Separate Royal Plus promotion

The Royal Plus 40% promotion moved into its own section below “Lo nuevo en NOSSO.” It neither replaces nor reorders the newest products or the new hero.

This secondary section has its own scoped HTML/CSS, an `h2` and no runtime JavaScript. Copy and photography use a split layout at 768 px and above, then stack at 767 px and below. Both the CTA and photograph link to the promoted product. Product data remained unchanged.

## Historical implementation QA

The main hero was checked at 10 viewport sizes in Chromium and 10 in WebKit during implementation. Checks included actual mobile CTA navigation to the collection and opening the existing filter interface. This records compatibility checks, not a new filter delivery or approval.

The secondary promotion was checked separately at nine viewport sizes in each engine, including its product CTA. These are historical implementation tests, not tests rerun for this documentation update. WebKit checks do not constitute physical Safari-device certification.

No conversion, revenue or performance uplift was measured. This narrative-only update adds no screenshot copies and does not deploy WordPress changes.

## Public links

- [Live Nosso storefront](https://nossocr.com/)
- [Portfolio project](https://nikocartin.github.io/#nosso-melissa-homepage)
- [Earlier December 2 Royal Plus hero snapshot](royal-plus-responsive-hero.md)
