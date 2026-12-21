# Umar Abdulaziz Bashir — Portfolio

A personal portfolio website for **Umar Abdulaziz Bashir** — an interdisciplinary engineer working across agricultural engineering, artificial intelligence & machine learning, and software development. Built with plain HTML, CSS, and vanilla JavaScript — no build step required.

## Features

- **Responsive design** — looks great on mobile, tablet, and desktop.
- **Light, minimal UI** with a single-accent design system and smooth scroll-reveal animations.
- **CAD gallery** with embedded Autodesk Fusion 360 viewers for interactive 3D models.
- **Accessible** — semantic landmarks, skip link, ARIA on the mobile menu, visible focus styles, and `prefers-reduced-motion` support.
- **SEO & social sharing** — Open Graph and Twitter Card meta tags, favicon, and a `theme-color`.
- **Zero dependencies to run** — just static files served by GitHub Pages.

## Project Structure

```
.
├── index.html          # Page markup, meta tags, and content
├── style.css           # All styling, theming, and responsive rules
├── script.js           # Mobile menu, scroll reveal, and active-nav logic
├── favicon.svg         # Site icon
└── profilepicture.jpg  # Hero avatar
```

## Local Development

No tooling is required. Open `index.html` directly, or serve it for a more accurate preview:

```bash
# Python (built-in)
python3 -m http.server 8000

# Then visit http://localhost:8000
```

## Deployment

This repository is configured for **GitHub Pages**. Push to the `main` branch (or whichever branch Pages is set to publish) and the site goes live at `https://umarabdul270.github.io/`.

## Customization

- **Colors & spacing** — edit the CSS custom properties in the `:root` block at the top of `style.css`.
- **Content** — edit the text directly in `index.html`.
- **Profile photo** — replace `profilepicture.jpg` (square images work best; it is cropped to a circle).
- **Links** — update the email, phone, LinkedIn, and GitHub URLs in `index.html`.

## Accessibility Notes

- The hamburger menu is a real `<button>` with `aria-expanded` / `aria-controls`.
- External links use `rel="noopener noreferrer"`.
- Decorative icons are marked `aria-hidden`; interactive elements have text/ARIA labels.
