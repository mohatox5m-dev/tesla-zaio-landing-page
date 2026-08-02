# Tesla Landing Page

A responsive Tesla-inspired landing page built with HTML and CSS as part of the Zaio coding bootcamp curriculum. The page recreates key elements of Tesla's homepage, including a full-viewport hero banner, navigation bar, vehicle model cards, and footer.

## Features

- **Hero section** — Full-screen banner with Tesla branding, navigation, and call-to-action buttons
- **Navigation bar** — Logo, vehicle menu links, and utility links (Shop, Account, Menu)
- **Models grid** — Showcase cards for Model S, Model 3, Model X, and Model Y with order and learn-more actions
- **Footer** — Site links and copyright notice
- **Responsive layout** — Mobile-friendly grid that stacks on smaller screens

## Tech Stack

- HTML5
- CSS3 (Flexbox, CSS Grid, media queries)
- [Roboto](https://fonts.google.com/specimen/Roboto) via Google Fonts

No build tools or JavaScript frameworks are required — this is a static site.

## Project Structure

```
tesla-zaio-landing-page-main/
├── index.html          # Main page markup
├── style.css           # Styles and responsive rules
├── assets/             # Images and icons
│   ├── banner.avif     # Hero background
│   ├── tesla-icon.png  # Favicon
│   ├── model-s.avif
│   ├── model-3.jpg
│   ├── model-x.jpg
│   └── model-y.jpg
└── .vscode/
    └── settings.json   # Live Server port configuration (5503)
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, or Edge)
- Optional: [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension for VS Code

### Run Locally

**Option 1 — Open directly**

Open `index.html` in your browser by double-clicking the file or dragging it into a browser window.

**Option 2 — Live Server (recommended)**

1. Open the project folder in VS Code
2. Install the Live Server extension if you haven't already
3. Right-click `index.html` and select **Open with Live Server**
4. The page will open at `http://127.0.0.1:5503` (port configured in `.vscode/settings.json`)

**Option 3 — Simple HTTP server**

From the project root, run any static file server:

```bash
# Python 3
python -m http.server 8000

# Node.js (npx)
npx serve .
```

Then visit `http://localhost:8000` in your browser.

## Customization

- **Hero background** — Replace `assets/banner.avif` or update the `background-image` URL in `style.css`
- **Vehicle images** — Swap files in `assets/` and update the corresponding `<img>` tags in `index.html`
- **Colors and spacing** — Edit variables and rules in `style.css`
- **Navigation links** — Modify the `.nav-item` elements in the `<nav>` section of `index.html`

## Browser Support

Works in all modern browsers that support CSS Grid, Flexbox, and AVIF image format. For older browsers, consider providing JPG fallbacks for `.avif` images.

## License

This project is for educational purposes. Tesla and related trademarks belong to Tesla, Inc.
