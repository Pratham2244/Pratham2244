# Aurelia Motors — Green & White Edition

A responsive, frontend-only luxury dealership demo built with HTML, CSS and vanilla JavaScript. It is ready to publish on GitHub Pages.

## Files
- `index.html` — app entry point
- `styles.css` — responsive green-and-white design system
- `app.js` — routing, demo data, localStorage persistence and interactions
- `assets/aurelia-hero.png` — generated Aurelia hero visual

## Run locally
Open `index.html` in a browser. For best results, use VS Code Live Server.

## Publish on GitHub Pages
1. Create a GitHub repository (for example `aurelia-motors`).
2. Upload all files and the `assets` folder, preserving the structure.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site.

## Demo access
Open **Staff Portal** and choose any demo role. Password for the seeded owner login: `aurelia123`. Demo role buttons sign in instantly.

## Notes
- All demo mutations are stored in the browser's `localStorage`; there is no backend or real authentication.
- Vehicle photos use Unsplash image URLs and require an internet connection. The generated hero visual is included locally.
- This is a polished starter/demo implementation. It includes working local inventory filters, favourites, vehicle details, EMI estimate, booking/contact forms, demo role switching, dashboard modules, status updates and CSV exports. Some enterprise workflows are intentionally represented as frontend demo data rather than production systems.
