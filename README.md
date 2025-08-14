# task-7
# Mobile-Friendly Website using CSS Media Queries

This project demonstrates how to create a **mobile-friendly, responsive website** using **CSS Media Queries**. It follows a **mobile-first approach**, enhancing layouts, typography, and navigation as the screen size increases.

## Features

* **Mobile-first design**: Base styles optimized for small screens, progressively enhanced for tablets and desktops.
* **Responsive navigation**: Hamburger menu for mobile, horizontal links for larger screens.
* **Fluid typography**: Uses `clamp()` for smooth scaling of text sizes.
* **Responsive grid layout**: 1-column on mobile, 2-columns on tablets, and 3-columns on desktops.
* **Dark mode support**: Adapts colors automatically based on the user’s `prefers-color-scheme` setting.
* **Reduced motion support**: Respects `prefers-reduced-motion` settings for accessibility.
* **Responsive images**: `picture` element for serving different image sizes depending on screen width.

## Breakpoints Used

```css
/* Mobile-first */
@media (min-width: 480px) { /* Large phones */ }
@media (min-width: 768px) { /* Tablets */ }
@media (min-width: 1024px) { /* Laptops */ }
```

## Folder Structure

```
project/
│── index.html  # Main HTML file with embedded CSS & JavaScript
│── README.md   # Project documentation
```

## How to Use

1. Clone or download the project.
2. Open `index.html` in your browser.
3. Resize the browser window to see responsive changes.

## How It Works

* **Base styles** define the mobile layout.
* **CSS media queries** progressively enhance styles for larger screens.
* **JavaScript** toggles the mobile navigation menu.

## Live Demo

You can host this file on any static server (GitHub Pages, Netlify, Vercel, etc.) to see it live.

---

**Author:** Responsive Demo Project
