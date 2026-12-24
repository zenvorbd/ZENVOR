# ZENVOR Clothing Store — Starter Website

## Included
- Responsive English storefront with Cream + Red + Black theme
- Shop, categories, search, sorting, product details and cart
- Checkout form with Inside/Outside Dhaka delivery fees
- Demo admin panel: add/edit/delete products, image URLs, prices, sizes, colors, stock, orders, delivery fees and store links
- Browser localStorage demo data

## Preview locally
Open `index.html` in a modern browser. For best results, use a local static server or deploy the folder.

## Free static publishing
You can publish this folder using GitHub Pages, Netlify, or Cloudflare Pages free tiers. Upload the files in this folder (or the ZIP contents) to a new static site project.

## IMPORTANT — before taking real customer orders
This is a front-end starter/demo, not a production-secure e-commerce backend:
- Admin demo password is `zenvor-demo`. It is visible in the JavaScript and MUST NOT be used to protect a real store.
- Products, carts and orders are stored in the current browser only. They do not sync between devices or customers.
- Image URL fields require publicly accessible image URLs.
- bKash/Nagad are shown as manual payment options only; no payment gateway is connected.
- Customer login/registration, secure admin authentication, shared database, image storage, automated notifications and real order processing are not implemented.

For a real multi-device store, connect a backend such as Supabase or Firebase:
1. Create database tables for products, orders, settings and customers.
2. Add secure admin authentication and database access rules (never expose service-role keys in frontend code).
3. Configure image storage and upload permissions.
4. Connect checkout to create orders in the database.
5. Integrate a payment provider only through its official merchant process.
6. Add privacy, terms, shipping and return policy pages before launch.

The current project is intentionally usable as a visual prototype and a starting codebase. Do not collect real customer personal or payment information until the secure backend is configured.
