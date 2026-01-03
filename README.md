# Metro-Classless-CSS 🔲

A strictly classless CSS framework inspired by the **Windows 8 (Metro/Modern UI)** design language. No rounded corners, no shadows, no gradients. Just bold typography and flat tiles.

## 🚀 Quick Start

Link the stylesheet in your `<head>` and use standard semantic HTML:

```html
<link rel="stylesheet" href="https://ashik-maybe.github.io/metro-classless-css/metro-classless.css">

```

---

## 🛠 Tag Mapping (The Metro Way)

This framework maps raw HTML elements to the "Modern UI" design language.

| HTML Tag | Metro Component | Visual Style |
| --- | --- | --- |
| `<h1>`, `<h2>` | **Massive Headers** | Thin weight (`300`), large scale, lowercase. |
| `<button>` | **Live Tile Button** | Solid accent color, rectangular, flips color on hover. |
| `<fieldset>` | **Content Tile** | Hard-edged container with a solid 2px border. |
| `<legend>` | **Tile Label** | High-contrast badge sitting on the border. |
| `<blockquote>` | **Accent Callout** | Massive text on a solid accent background. |
| `<table>` | **Data Grid** | High-contrast headers and full-row accent highlights. |
| `<progress>` | **Progress Bar** | Flat, square-edged loading indicator. |
| `<img>`, `<video>` | **Digital Media** | Zero-radius with a signature offset outline. |

---

## 📐 Design Principles

* **Zero Radius:** Every `border-radius` is set to `0`. No circles allowed.
* **Typography First:** Uses **Segoe UI** (fallback to Open Sans) with light weights for a "digital" look.
* **High Contrast:** Pure black (`#000000`) backgrounds in dark mode for OLED screens.
* **Motionless Depth:** Depth is achieved through color blocks and outlines rather than shadows.

---

## 🎨 Themes & Customization

Metro is famous for its "Accent Colors." You can change the entire look by overriding these variables:

```css
:root {
  --metro-accent: #a20025; /* Crimson */
  --metro-accent: #008a00; /* Emerald */
  --metro-accent: #f0a30a; /* Mango */
}

```

---

## 📱 Mobile Responsiveness

* **Adaptive Headers:** Massive `h1` headers automatically shrink for mobile to prevent overflow.
* **Touch-Friendly:** Buttons and inputs use large hit-boxes (`10px 30px` padding) for easy tapping.
* **Scrollbars:** Includes custom "thin-strip" scrollbars to match the Windows 8 Desktop aesthetic.

---
