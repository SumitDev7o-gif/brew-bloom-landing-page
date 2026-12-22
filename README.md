# Brew & Bloom Café — Responsive Landing Page

A fictional café landing page built with semantic HTML, mobile-first CSS, Flexbox, CSS Grid, media queries, and a small JavaScript mobile navigation toggle.

## Features
- Responsive layout designed mobile-first and expanded for tablet/desktop.
- Flexbox for navigation, action groups, metadata, and footer alignment.
- CSS Grid for the hero, story, menu cards, and visit panel.
- Visible `:focus-visible` styles and a skip link for keyboard users.
- Mobile navigation with `aria-expanded` state.
- Reduced-motion preference support.

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a browser.
3. For a local development server, use VS Code's Live Server extension or run `python -m http.server 8000` in this folder, then visit `http://localhost:8000`.

## Responsive breakpoints
- Base styles: mobile first.
- `min-width: 700px`: tablet and desktop navigation and multi-column layouts.
- `min-width: 1100px`: wider desktop spacing.

## Publish with GitHub Pages
1. Create a GitHub account and a new public repository, for example `brew-bloom-landing-page`.
2. Upload `index.html`, `styles.css`, `script.js`, and this README to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for the deployment. GitHub will show the live website URL in the Pages section.

## Publish with Netlify
1. Sign in to Netlify.
2. Choose **Add new site → Deploy manually**.
3. Drag the project folder (or its unzipped contents) into the deploy area.
4. Copy the generated public URL.

## Before submission
- Replace the fictional address and email if your instructor expects custom details.
- Check the page at 360px, 768px, 1024px, and 1440px.
- Test every navigation link and the mobile menu.
- Use Tab and Shift+Tab to check visible keyboard focus.
- Submit both the deployed site URL and GitHub repository URL.

## Notes
This is a student practice project. Menu prices, address, and café identity are fictional. Photos are loaded from Unsplash and Google Fonts are loaded online, so those assets require an internet connection.