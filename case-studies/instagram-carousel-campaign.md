# NossoCR Instagram Carousel and Launch Caption

**Project:** NossoCR, a multi-brand fashion retailer in Costa Rica

**Platform:** Instagram (carousel and Stories/Reels format)

**Project lead:** Nícolas Cartín Reyes (@NikoCartin), Lead Developer

**Date:** December 2026

**Status:** Artwork and caption prepared; live publication and performance not confirmed

## Overview

A design and marketing contribution that announces a new Melissa collection arriving at Nosso and encourages customers to buy online. The deliverable is a five-slide vertical carousel (1080 x 1920 px, 9:16) plus a Spanish Instagram caption with a hook, a clear call to action and a five-hashtag set.

The creative direction was set by **Nícolas Cartín Reyes (@NikoCartin), Lead Developer**. Claude assisted with layout, composition and copywriting; this assistance does not replace the project lead credit.

![Five-slide Nosso Instagram carousel preview](../assets/nosso-instagram-carousel-preview.webp)

## Carousel structure

| Slide | Purpose |
| --- | --- |
| 1. Cover | Announces that the new collection has arrived, with a swipe prompt |
| 2. Colors | Shows color and finish variety with a model photo |
| 3. For every style | Four model photos of different styles, each labeled with its original Melissa model name |
| 4. Mini Melissa | Highlights the kids line |
| 5. Discover online | Lists nationwide shipping, secure payment by link and in-store pickup, then the nossocr.com call to action |

## Design decisions

- Followed the look of an earlier approved Nosso post: warm cream background, Poppins typography, a single rose accent and rounded photo frames.
- Used real model photography supplied with the collection material to show the products worn, instead of isolated product shots alone.
- Kept headlines and the main content inside the Instagram safe areas, away from the top and bottom interface zones.
- Applied a Nosso-only brand header. The Melissa Costa Rica logo was intentionally left out because Melissa Costa Rica is a separate project with its own website and social channels.
- Labels on the photos use the original Melissa model names. Two of them were matched to the store catalog by comparing photos and are pending confirmation by the project lead. The kids photo carries the line name only, because no specific model is identifiable.
- Exported the final slides as numbered JPG files, in swipe order.

## Caption approach

Two Spanish caption variants were written in the Costa Rican voseo tone of the brand:

1. **Direct and excited:** opens with the arrival of the collection, lists the three buying benefits, asks followers to choose their favorite in the comments and points to the link in the bio.
2. **Question and curiosity:** opens with "Which of these will be your next Melissa?", repeats the benefits in one line and invites followers to save and share the post.

Both close with the same five hashtags: #Nosso #Melissa #MiniMelissa #NuevaColeccion #CostaRica. The set is limited to five because Instagram now caps hashtags per post.

Example hook (variant 2): "¿Cuál de estas va a ser tu próxima Melissa?"

Example call to action: "Comprá en nossocr.com (link en la bio)" in the first caption draft.

## Alignment with the Melissa verbal identity guide

After the project lead shared the brand's verbal identity guide, the artwork was revised: headings and calls to action invite instead of selling (discover, explore) and no longer use gendered wording ("for her" and "for the little girls" became "for every style" and "for the smallest ones"). Product labels keep the original model names, while headlines and descriptive copy do not repeat them. The caption and the other campaign pieces were not yet revised against the guide.

## Scope and limits

- This is a creative and copy deliverable. No store settings, prices, stock or product pages were changed as part of it.
- The copy avoids prices, urgency claims such as limited units, and any "official distributor" wording, because those facts were not confirmed for the post.
- The post was not measured. No reach, engagement, traffic or sales result is claimed.
- Visual fit was checked on rendered 1080 x 1920 exports of every slide. It was not tested inside the Instagram app on a real device.
- Updating this public GitHub documentation does not publish the post or deploy any WordPress change.

## Royal Plus color story (Instagram Stories)

A follow-up design and copy contribution led by **Nícolas Cartín Reyes (@NikoCartin), Lead Developer**. He set the concept, supplied and approved the photography and reviewed every screen, with Claude assisting layout, Spanish copywriting and export. The result is a six-screen 9:16 Story sequence (1080 x 1920 px) that presents one Melissa model by letting people choose a color, built to be viewed as one short story instead of six separate posts.

![The six Royal Plus Story screens in viewing order](../assets/nosso-royal-plus-story-preview.webp)

### Story structure

1. **Hook:** "Un zapato. Tres estilos." with three side views of the same loafer and a vote prompt placed above the space left free for an Instagram poll sticker.
2. **Brown, beige and black:** one screen per color, each with a model photo and a close-up inset of the shoes.
3. **Details:** the four design details from the earlier carousel, with a round photo of each color.
4. **Closing:** color swatches, size options and the nossocr.com call to action, with a line that invites viewers to share the story.

### How the slides were built

- Each screen is an HTML and CSS layout at 1080 x 1920 px, in the Nosso palette (cream, brown, terracotta) with Poppins and the Nosso-only header. It is exported to PNG with Playwright. The Melissa Costa Rica logo is not used.
- For the hook, the three side views were cropped to the measured outline of each shoe, so all three colors sit at the same size and position.
### Decisions taken

- **Photography:** the project lead supplied the beige and black photos, and each was checked against the product before use. A loafer without fringe was identified as a different model and left out. A very low-resolution group photo was left out because it would blur at full screen.
- **Shoe always visible:** the first review found that the brown screen cropped the shoes out of the model photo. It was rebuilt with a full-outfit photo plus a close-up inset, and the same pattern was applied to beige and black.
- **Layout fixes:** two headlines overlapped their photos and were shortened to fit. The project lead asked for a visible vote prompt on the hook, which was added above the poll sticker area.
- **Copy:** short Spanish headlines in the brand voseo tone, following the Melissa verbal guide. Inviting verbs replace sales prompts, the product name is kept to the small eyebrow lines instead of repeating in every headline, and the artwork has no prices, promotions, unconfirmed claims or hashtags.

### Scope and limits

- Six screens were prepared and reviewed as rendered 1080 x 1920 exports. They were not posted and not tested inside the Instagram app on a real device.
- No reach, engagement, traffic or sales result is claimed.
- Model photography for the beige and black screens was supplied by the project lead, and its original source is not recorded here. Product and model photography belongs to its respective owners and is shown for portfolio purposes only.
- Updating this public GitHub documentation does not publish the Stories or deploy any WordPress change.

## Tools

Claude Design canvas (layout), HTML and CSS, Playwright (JPG export), Python and Pillow (preview), and Poppins.

## Public files and privacy

This repository contains the case-study narrative and a reduced preview of the approved artwork only. It does not include prices, stock values, SKU lists, barcodes, store exports, orders, customer data or credentials.

Brand logos, trademarks and product photography belong to their respective owners and are shown for portfolio purposes only.
