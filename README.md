# Jade Cloud — Modern Floral Boutique

A multi-page static e-commerce demonstration built with HTML, CSS and vanilla JavaScript.

## Pages
- `index.html` — Home
- `eshop.html` — Separate e-shop, cart, personalised cards, checkout and demo invoice
- `about.html` — About Jade Cloud
- `contact.html` — Contact, social links and promotion area

## Run locally
Open the folder in VS Code and use the Live Server extension, or run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Customise
- Replace social URLs and contact email in `config.js`.
- Replace the sample product names, prices and image URLs in `shop.js`.
- The supplied Jade Cloud celestial candle-and-moon logo is in `assets/jade-cloud-logo.png`; the untouched original is also included.
- Theme and language preferences are stored in localStorage. Default language is Czech; theme follows system preference on first visit.

## Demo limitations
This is a frontend-only student project. Orders are stored locally in the browser. No real payment, shipping, inventory, email sending or backend order processing is configured. The generated bilingual PDF is marked as a demonstration document, not a valid tax invoice.

## Deploy
The project is static and can be deployed to Vercel by importing the folder/repository. No build command or output directory is required.
