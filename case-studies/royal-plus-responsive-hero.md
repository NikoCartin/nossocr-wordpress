# NossoCR Royal Plus Responsive Homepage Hero

**Project:** NossoCR, a multi-brand fashion retailer in Costa Rica

**Platform:** WordPress, WooCommerce and Elementor

**Project lead:** Nícolas Cartín Reyes (@NikoCartin), Lead Developer

**Date:** December 2026

**Status:** Earlier snapshot explicitly approved on December 2, 2026, Costa Rica time. The [Melissa collection-first homepage](melissa-collection-homepage.md) replaced this hero on December 9, and the Royal Plus promotion now sits below “Lo nuevo en NOSSO.” The original implementation and QA below describe only the earlier hero; they do not validate the new hero or relocated promotion.

## Overview

The existing homepage Elementor hero was simplified back to an edge-to-edge presentation of the original Royal Plus product photo. The final direction removes the card, frame, shadows, decorative circles and gradients so the product image and promotional message remain the focus.

The work was led by **Nícolas Cartín Reyes (@NikoCartin), Lead Developer**. Manus assisted with implementation and responsive QA; this assistance does not replace the Lead Developer credit.

## Responsive experience

Desktop and landscape layouts use a split composition with copy on the left and the photo on the right. Portrait phone layouts place the image above centered copy and the call to action. Poppins typography, an SVG arrow and a direct Royal Plus product CTA support the promotional message: **40% OFF**, “Un clásico. Otra actitud.” and a December 30 deadline.

The final mobile-only refinement makes the photo framing slightly taller to show more of the ankles and black tights while keeping both shoes complete. At the tested mobile sizes, the CTA remains visible within the first screen. These last mobile-framing edits did not change the desktop presentation.

## Scope and approval

Only the homepage hero changed. WhatsApp functionality, prices and inventory were left untouched. The work did not include checkout changes or a portfolio-site update.

The user explicitly approved the latest hero with “Perfecto” on December 2, 2026, Costa Rica time. This case study records that approved delivery. Updating this public GitHub documentation is not a WordPress deployment.

## Release and verification

The original simplified release was checked at 11 viewport sizes in both Chromium and WebKit. The final mobile-framing release was then tested separately in WebKit at the same 11 sizes: 390 × 844, 375 × 667, 844 × 390, 768 × 1024, 820 × 1180, 1024 × 768, 1180 × 820, 1311 × 603, 1024 × 600, 1366 × 768 and 1536 × 864 pixels.

For the final WebKit pass, the image loaded, the photo and copy did not overlap, and the CTA stayed inside the hero and visible within the first screen at every tested size. The earlier Chromium checks and the final WebKit checks are separate validation stages; this case study does not claim a final-release Chromium retest.

## Results and limits

The approved hero restores the original edge-to-edge product photography, adapts the copy and image order to orientation, and preserves first-screen CTA visibility in the tested viewports. The final mobile crop exposes more of the styling without cutting off either shoe or changing desktop framing.

These are browser-based responsive checks, not real-device certification or checkout validation. Conversion rate, revenue and CRO impact were not measured. Passing hero checks do not certify the rest of the storefront or purchase workflow.

This public case study contains narrative only. Production code, raw QA records, screenshots, product identifiers, actual prices, stock data and internal Elementor identifiers are not included.

**Project lead: Nícolas Cartín Reyes (@NikoCartin), Lead Developer.**
