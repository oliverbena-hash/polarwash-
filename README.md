# Polar Wash — Website

Marketing website for **Polar Wash**, an exterior cleaning company in Sault Ste. Marie, Ontario.

## What's here

- `index.html` — the complete site (all CSS and JS inline, no build step).
- `assets/` — the company's real photos, logo, mascot, and job video, pulled from the existing polar-wash.ca site and optimized for the web.

## Sections

- Full-screen hero with the polar bear mascot, animated snowfall, and the patio-cleaning photo
- Services with real job photos (windows, siding, driveways, gutters, decks/pool areas)
- "Watch us work" video (pool deck surface cleaning) in a phone frame
- Photo gallery with lightbox
- Why Polar Wash (mascot + checklist)
- Google Reviews section — **the three review cards are placeholders**; swap the names and text with real reviews from the Google Business profile (marked with a comment in `index.html`)
- Free quote form + phone/social contact
- Footer with Facebook / Instagram links

## Running locally

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying

Any static host works (GitHub Pages, Netlify, Cloudflare Pages). For GitHub Pages: Settings → Pages → deploy from branch, root folder.

## Hooking up the quote form

The form currently shows the visitor a summary they can copy and send via phone/Facebook/Instagram (no backend needed). To have submissions emailed instead, point the form at a form service (e.g. Formspree or Netlify Forms) by adding an `action` URL to the `<form id="quoteForm">` element and removing the `onsubmit` handler.
