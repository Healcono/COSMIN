
#  COSMIN Framework – Interactive Roadmap Dashboard

> A comprehensive, interactive web dashboard for the **Development & Psychometric Evaluation of a Measurement Tool** based on COSMIN standards.

![Version](https://img.shields.io/badge/version-1.0.0-2A9D8F)
![License](https://img.shields.io/badge/license-MIT-7B1E3A)
![Powered by](https://img.shields.io/badge/Powered%20by-Healcono.com-2A9D8F)

---

## 📖 Overview

This project transforms a static 12-step methodological infographic into a **fully interactive web dashboard**. Users can click through each development step, explore key activities, methods, and outputs, and navigate sequentially or jump to any phase — all within a beautifully designed, responsive web experience.

Built with **pure HTML, CSS, and JavaScript** — no frameworks, no dependencies, no build tools required.

---

## ✨ Features

### 🗺️ Interactive Roadmap
- **Zigzag timeline** layout with alternating left/right step cards
- **Click-to-expand** cards revealing detailed activities, methods, and outputs
- **Sequential navigation** with Previous/Next buttons inside each step
- **Keyboard shortcuts** (Arrow keys to navigate, Escape to close)

### 🎨 Design System
- **3-color palette**: Maroon (`#7B1E3A`), Teal (`#2A9D8F`), Gray scale
- **Academic typography**: Playfair Display (headings) + Inter (body)
- **Minimal, professional** aesthetic with subtle shadows and smooth transitions
- **Color-coded nodes** and icons for visual hierarchy

### 📱 Fully Responsive
- Desktop: Alternating zigzag timeline
- Tablet: Collapsed single-column layout
- Mobile: Optimized touch-friendly cards

###  Progress Tracking
- **Sticky progress bar** at the top tracks exploration progress
- **Sidebar navigation dots** for quick jumping between steps
- **Completion indicators** on visited steps

### 📥 Download Functionality
- Dedicated **download section** with PDF and PNG options
- **Floating download button** always visible (bottom-right)
- **Header download button** for immediate access

### 🏷️ Branding
- **"Powered by Healcono.com"** footer with link
- Professional tagline and copyright section
- Customizable branding throughout

---

## 📁 Project Structure

> **Note:** The entire dashboard is contained in a **single HTML file** (`index.html`) with embedded CSS and JavaScript. No external dependencies required.

---

## 🚀 Getting Started

### Quick Start (No Installation Needed)

1. **Download or clone** this repository
2. **Add your infographic files** to the project folder:
   - Save your PDF as `infographic.pdf`
   - Save your image as `infographic.png`
3. **Open `index.html`** in any modern web browser
4. Done! 🎉

### Hosting Online

You can host this dashboard on any static hosting service:

| Platform | How |
|----------|-----|
| **GitHub Pages** | Push to repo → Settings → Pages → Deploy |
| **Netlify** | Drag & drop the folder to Netlify |
| **Vercel** | Import repo → Auto-deploy |
| **Cloudflare Pages** | Connect repo → Deploy |
| **Any Web Server** | Upload files via FTP/cPanel |

---

## 🛠️ Customization

### 🎨 Change Colors

Edit the CSS variables in the `:root` section of `index.html`:

```css
:root {
  --maroon: #7B1E3A;        /* Primary accent */
  --maroon-light: #9B2E4A;
  --maroon-dark: #5C1529;
  --teal: #2A9D8F;          /* Secondary accent */
  --teal-light: #3DBFAF;
  --teal-dark: #1E7A6E;
  --gray-900: #1a1a2e;      /* Darkest gray */
  --gray-100: #F9FAFB;      /* Lightest gray */
}
{
  id: 1,
  title: "Step Title",
  objective: "Brief description of the step's goal.",
  icon: "🧠",              // Emoji or icon
  color: "maroon",         // "maroon" | "teal" | "gray"
  activities: ["Activity 1", "Activity 2"],
  methods: ["Method 1", "Method 2"],
  output: ["Output 1", "Output 2"]
}
<a href="YOUR_PDF_URL" download class="download-option pdf">Download PDF</a>
<a href="YOUR_IMAGE_URL" download class="download-option image">Download PNG</a>
<!-- Footer -->
Powered by <a href="https://YOUR-SITE.com">YOUR-SITE.com</a>

<!-- Copyright -->
© 2026 YOUR-SITE.com · All Rights Reserved
   <span class="stat-number">12</span>  <!-- Change to your count -->
