# Microsoft Landing Page Clone

A pixel-perfect clone of the [Microsoft Homepage](https://www.microsoft.com) built using pure **HTML** and **CSS** — no frameworks, no JavaScript.

🔗 **Live Demo:** [https://kshitij127a.github.io/Microsoft-Landing-Page/](https://kshitij127a.github.io/Microsoft-Landing-Page/)

---

## Preview

![Microsoft Landing Page Clone](./assests/Preview.png)

---

## Features

- **Responsive Navigation Bar** — Microsoft logo, nav links, search, cart, and profile icon
- **Hero Section** — Full-width banner image with overlay text and CTA button
- **Slideshow Controls** — Play, previous, next, and pagination indicators
- **Quick Shop Links** — Icons and links for Microsoft 365, Xbox, Windows, and Surface
- **Product Cards** — Grid of products (Surface Pro, Xbox Game Pass, Xbox Series X/S)
- **Promotional Banners** — Windows 11 and Sustainability campaign banners
- **Business Section** — Dedicated cards for Surface, Microsoft 365 Copilot, Azure AI, and Windows 11 for Business
- **Social Media Links** — Facebook, Twitter/X, and YouTube icons
- **Footer** — Multi-column link grid with regional settings and legal links

---

## Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Page structure and semantics |
| CSS3 | Styling, layout (Flexbox), positioning |
| [Remix Icon](https://remixicon.com/) (CDN) | Icons (search, cart, arrows, social) |
| Microsoft CDN | Product images |

---

## Project Structure

```
Microsoft-Landing-Page/
│
├── index.html       # Main HTML file
└── style.css        # All styles
```

---

## Getting Started

### Clone the repository

```bash
git clone https://github.com/kshitij127a/Microsoft-Landing-Page.git
cd Microsoft-Landing-Page
```

### Run locally

No build tools needed. Just open `index.html` in your browser:

```bash
# Option 1: Double-click index.html in your file explorer

# Option 2: Use VS Code Live Server extension
# Right-click index.html → Open with Live Server

# Option 3: Use Python's built-in server
python -m http.server 8000
# Then visit http://localhost:8000
```

---

## CSS Highlights

- **Flexbox** used throughout for nav, product grids, shop links, footer columns
- **`position: absolute`** for hero section overlay text
- **`background-image` with `cover`** sizing for full-bleed banner sections
- **`box-shadow`** for subtle product card depth
- **Hover states** on nav links, buttons, and footer links
- Microsoft's brand blue (`#0067b8`) used consistently for buttons and links

---

## Sections Overview

| Section | Description |
|---|---|
| `<nav>` | Top navigation with logo, links, and icons |
| `<section>` | Hero banner with Surface Laptop image |
| `.slides` | Carousel navigation controls |
| `.shop` | Quick-access category links |
| `.allproducts` | Consumer product cards grid |
| `.banner2` | Windows 11 promotional banner |
| `.bussiness` | Business-focused product cards |
| `.banner3` | Sustainability/environmental banner |
| `.socials` | Follow Microsoft social links |
| `<footer>` | Site-wide footer with columns and legal info |

---

## Known Limitations

- The slideshow/carousel is **UI-only** — no JavaScript means slides don't actually cycle
- The page is **not fully responsive** for mobile/tablet viewports
- Navigation links and buttons are **not functional** (no routing)

---

## Author

**Kshitij** — [@kshitij127a](https://github.com/kshitij127a)

---

## License

This project is for **educational purposes only**. All Microsoft branding, logos, and images are property of [Microsoft Corporation](https://www.microsoft.com). This clone is not affiliated with or endorsed by Microsoft.
