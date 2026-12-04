# Orbit & Bloom ✦

A tiny, personalized universe made from a couple's names, meaningful date, and favorite memory. This is a polished, no-dependency browser demo for a digital keepsake product idea.

## Try it

Open `index.html` in a modern browser. Edit the names, date, memory, or night-sky mood and watch the artwork update. Download a 1600 × 2000 PNG or copy a shareable link that restores the creation.

## Why it could be a product

Instead of another generic code-flower page, **Orbit & Bloom** turns a personal story into a print-ready night-sky garden: the couple's names orbit together, a date anchors the memory, and flowers grow beneath their constellation. It can be positioned as a personalized digital gift for anniversaries, Valentine's Day, proposals, or long-distance couples.

Possible paid offer: customized high-resolution keepsake plus optional printable card/poster layout. This repository is currently a frontend prototype: it has no checkout, payment processing, hosted storage, or order fulfillment. Before selling, add a real product/checkout flow, clearly explain exactly what the buyer receives, and test image exports across browsers and devices.

## Current features

- Responsive, mobile-friendly single-page maker.
- Three color moods and a live, generated SVG artwork preview.
- Personalized names, date, and short memory.
- PNG download rendered locally at 1600 × 2000 pixels.
- Shareable URL with the creation details encoded in its query string.
- User details stay in the browser; there is no backend or analytics.

## Customize

Everything is in `index.html`. The `palettes` object defines the three moods; `render()` builds the SVG. No external images, libraries, or build step are needed.
