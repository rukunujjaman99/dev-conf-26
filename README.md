# DEVCONF 2026 — Developer Conference Website

A modern, professional, fully responsive **single-page website** for a fictional developer conference, **DEVCONF 2026**. Built with **only HTML5 and CSS3** — no JavaScript, no CSS frameworks.

![DEVCONF 2026](https://images.pexels.com/photos/9275222/pexels-photo-9275222.jpeg?auto=compress&cs=tinysrgb&fit=crop&h=400&w=800)

## ✨ Features

- **Dark, modern developer-conference UI** with a blue/cyan gradient accent system
- **Sticky navbar** with smooth scrolling and animated underline hover effects
- **Full-viewport hero** with background image, dark overlay and gradient headline
- **CSS Grid** speaker layout (2×2), schedule cards, tracks and blog grids
- **Flexbox** pricing layout with a highlighted "Pro" featured plan
- **Hackathon (creative) section** with a modern radial gradient background
- Soft shadows, rounded corners, gradient buttons and rich hover/transition effects
- Fully responsive across **desktop, tablet and mobile**
- **CSS variables** for consistent theming
- **Google Fonts (Poppins)** + **Font Awesome** icons via CDN
- Semantic, well-commented HTML and accessible color contrast

## 🎨 Color Palette

| Token          | Value     |
| -------------- | --------- |
| Background     | `#0F172A` |
| Surface        | `#1E293B` |
| Primary        | `#3B82F6` |
| Accent         | `#06B6D4` |
| White          | `#FFFFFF` |
| Text Secondary | `#CBD5E1` |

## 📂 Folder Structure

```
DEVCONF-2026/
├── index.html      # Page markup (all sections)
├── style.css       # All styling (CSS variables, Grid, Flexbox, responsive)
├── README.md       # This file
├── PROMPTS.md      # The prompt used to generate this project
└── images/         # Local image assets (optional — remote URLs used by default)
    ├── hero.jpg
    ├── speaker1.jpg … speaker4.jpg
    ├── venue.jpg
    ├── blog1.jpg … blog3.jpg
    └── logo.png
```

## 🚀 Getting Started

1. Clone or download this repository.
2. Open `index.html` in any modern browser — that's it, no build step.

### Deploy to GitHub Pages

1. Push the repository to GitHub.
2. Go to **Settings → Pages**.
3. Select the `main` branch and the `/root` folder, then **Save**.
4. Your site will be live at `https://<username>.github.io/<repo>/`.

> **Note:** The site currently uses remote (Pexels) image URLs so it renders immediately. To make it fully self-contained for GitHub Pages, download the images into an `/images` folder and swap the `src` values for relative paths like `./images/hero.jpg`.

## 🧩 Sections

1. Sticky Navbar
2. Hero Banner
3. Meet the Speakers
4. Conference Schedule
5. Conference Tracks
6. Venue
7. Latest Blog
8. Secure Your Spot (Pricing)
9. Hackathon Challenge
10. Footer

