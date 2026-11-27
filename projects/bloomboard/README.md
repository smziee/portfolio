# Bloomboard 🌷

A responsive job application tracker built with vanilla HTML, CSS, and JavaScript.

## Features
- Add, edit, and delete applications
- Track Applied, Interview, Assessment, Offer, and Rejected statuses
- Search, filter, and sort applications
- Dashboard statistics
- Export application data to CSV
- Automatically save data in browser Local Storage
- Responsive desktop and mobile layout

## Run locally
Open `index.html` in a browser, or use the VS Code Live Server extension.

## Publish with GitHub Pages
1. Create a GitHub repository named `bloomboard`.
2. Upload `index.html`, `style.css`, `script.js`, and `README.md` to the repository root.
3. Open Settings → Pages.
4. Select Deploy from a branch, choose `main` and `/ (root)`, then Save.
5. Your app will be available at `https://YOUR-USERNAME.github.io/bloomboard/`.

## Technical notes
- No backend or build step required.
- Records are stored in the visitor's browser Local Storage and do not sync across devices.
- CSV export is generated in the browser.
- Google Fonts load online; fallback fonts are included.

## Portfolio description
Bloomboard is a front-end CRUD application demonstrating DOM manipulation, form validation, filtering, sorting, browser storage, CSV generation, and responsive UI design.
