# Polar Wash — Website

Marketing website for **Polar Wash**, an exterior cleaning company in Sault Ste. Marie, Ontario.

## What's here

- `index.html` — the complete site. It's a single, self-contained file (all CSS and JS inline, no build step, no dependencies).

## Sections

- Hero with call-to-action
- Services (window, siding, driveway, gutter cleaning + property maintenance)
- Why Choose Polar Wash (before/after visual)
- Customer reviews
- Free quote request form + contact info (phone, address, hours)
- Footer with Facebook / Instagram links

## Running locally

Just open `index.html` in a browser, or serve it:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying

Any static host works (GitHub Pages, Netlify, Cloudflare Pages). For GitHub Pages: Settings → Pages → deploy from branch, root folder.

## Hooking up the quote form

The form currently shows the visitor a summary they can copy and send via phone/Facebook/Instagram (no backend needed). To have submissions emailed to you instead, point the form at a form service (e.g. Formspree or Netlify Forms) by adding an `action` URL to the `<form id="quoteForm">` element and removing the `onsubmit` handler.
