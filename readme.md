# 🎓 Gurukul Vidyapeeth Coaching Institute – Official Website

A high-performance, 120fps 3D scroll-animated website built for **Gurukul Vidyapeeth Coaching Institute (Dwarka Mor, New Delhi)**. Designed with an executive academic editorial aesthetic, zero-reflow GPU scroll choreography, and dual-mode enquiry flows (Web3Forms + Direct WhatsApp integration).

---

## ✨ Key Features

### 1. 120fps GPU-Accelerated 3D Scroll Engine

* **3D Rolodex Sticky Stacking Course Deck (`01 / 06` to `06 / 06`)**: Each programme card pins to the viewport and smoothly tilts back in 3D perspective (`perspective(1200px) translate3d(...) rotateX(...) scale(...)`) as the next stage card glides over it.
* **Interactive Stage Rail (`01`–`06`)**: A sticky stage navigator on desktop that highlights the active programme card during scroll and allows one-click smooth-jumping to any stage.
* **Zero-Reflow Cached Layout Engine**: All DOM positions are pre-calculated once on load/resize (`measureLayout()`), eliminating `getBoundingClientRect()` calls during scroll for locked 60/120fps performance.
* **On-Demand Scroll Loop with Auto-Sleep**: The `requestAnimationFrame` lerp loop wakes up only on scroll and automatically pauses the moment momentum settles, keeping idle CPU/GPU usage at `0%`.
* **Lenis Smooth Scrolling**: Integrated with Lenis (`lerp: 0.085`) for natural inertia across wheel and touch devices.
* **Interactive 3D Hover Tilt & Scroll-Drawn SVG**: Feature cards respond to cursor position in 3D space, and the editorial classroom SVG illustration draws its vector strokes on scroll entry.

### 2. High-Contrast Academic Theme & Dark Mode

* **Warm Editorial Ivory & Midnight Navy Palette**: Combines warm paper tones (`#fdfcf8` / `#f2efe6`) with deep Oxford Navy (`#060c1d` / `#0b152e`) and luminous Saffron-Amber Gold (`#f5a623` / `#ffb703`).
* **Dual-Tone Flagship Entrance Cards**: Competitive entrance cards (**`04 / 06` IIT JEE** and **`05 / 06` NEET-UG**) feature a custom Midnight Navy & Gold luxury surface so they stand out in the 3D stack.
* **One-Click Dark / Editorial Light Mode Switcher**: Persistent theme toggle (`☾ Dark` / `☀ Light`) in the sticky glassmorphic navbar backed by `localStorage`.
* **Editorial Typography Pairing**: Pairs geometric `Plus Jakarta Sans` and `Nunito Sans` with italic `Instrument Serif` focal accents.

### 3. Conversion, Compliance & Accessibility

* **Dual-Channel Lead Capture**:
  * **Quick Call-Back Card** in the Hero section.
  * **Full Admission Enquiry Form** supporting both **Web3Forms** email delivery and a **One-Tap Direct WhatsApp (`Send on WhatsApp →`)** button that pre-fills student, parent, class, and course details.
* **DPDP Act 2023 Compliant**: Includes explicit parent/guardian consent checkboxes and a built-in Digital Personal Data Protection Act (2023) Privacy Notice modal (`<dialog>`).
* **Reduced-Motion Support**: Respects `prefers-reduced-motion: reduce` by automatically disabling 3D transforms and smooth-scroll overrides for accessibility.

---

## 📁 Project Structure

```text
gurukul-vidyapeeth-site/
├── index.html               # Complete single-file frontend (HTML5, CSS3, 3D Scroll Engine)
├── build.js                 # Optional build script to inject WEB3FORMS_KEY from environment
├── package.json             # Build script configuration
├── vercel.json              # Vercel static deployment & security headers configuration
├── .env.example             # Environment variable template
├── images/
│   ├── toppers/             # Topper student photos (.webp recommended)
│   └── gallery/             # Classroom & institute gallery photos (.webp recommended)
└── README.md                # Project documentation
```

---

## 🚀 Quick Start & Local Development

Because the website is engineered with a zero-dependency vanilla HTML/CSS/JS architecture, you can run it immediately without any complex build tools:

1. **Clone the repository:**

   ```bash
   git clone https://github.com/your-username/gurukul-vidyapeeth-site.git
   cd gurukul-vidyapeeth-site
   ```

2. **Preview locally:**

   * Open `index.html` directly in any modern browser, **or**
   * Serve it with a local static server (such as VS Code Live Server or `npx serve`):

     ```bash
     npx serve .
     ```

---

## ⚙️ Configuration Guide

### 1. WhatsApp & Web3Forms Enquiry Setup

* **Direct WhatsApp Mode (Works Out of the Box)**: If you leave `YOUR_WEB3FORMS_ACCESS_KEY` unchanged in `index.html`, the forms automatically fall back to opening WhatsApp (`+91 85271 23412`) with the student's enquiry details pre-filled.
* **Email Delivery via Web3Forms (Optional)**:
  1. Get a free access key at [web3forms.com](https://web3forms.com/).
  2. Replace `YOUR_WEB3FORMS_ACCESS_KEY` in `index.html` (or set `WEB3FORMS_KEY` in your Vercel environment variables and run `node build.js`).

### 2. Adding Toppers & Gallery Photos

Open `index.html` and locate the `/* ===== EDIT HERE: add toppers and gallery photos ===== */` block inside the `<script>` tag:

```javascript
var TOPPERS = [
  {
    name: 'Aarav Sharma',
    result: '97.2%',
    detail: 'Class 12 Boards (PCM)',
    exam: 'Boards',
    year: '2026',
    photo: 'images/toppers/aarav-sharma.webp'
  }
];

var GALLERY = [
  {
    src: 'images/gallery/classroom.webp',
    alt: 'Students attending a physics lecture',
    caption: 'Smart Classroom at Dwarka Mor Centre'
  }
];
```

* When `TOPPERS` or `GALLERY` arrays are populated, the filter tabs, topper cards, and interactive photo lightbox automatically render.

---

## 🌐 Deployment (Vercel / GitHub Pages / Netlify)

### Deploy on Vercel

1. Push this repository to GitHub.
2. Import the repository in [Vercel](https://vercel.com/).
3. *(Optional)* Add `WEB3FORMS_KEY` under **Project Settings → Environment Variables**.
4. Click **Deploy**.

### Deploy on GitHub Pages

1. Go to your repository on GitHub → **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch** and choose `main` (`/root`).
3. Save—your site will be live at `https://your-username.github.io/gurukul-vidyapeeth-site/`.

---

## 📍 Institute Contact Details

* **Institute:** Gurukul Vidyapeeth Coaching Institute – Dwarka Mor
* **Address:** Building No. 22, NSUT Campus Road, behind Main Bus Stand, Dwarka Mor, Block A, Sewak Park, Dwarka, New Delhi – 110059
* **Phone / WhatsApp:** +91 85271 23412
* **Hours:** Open daily till 8:00 PM

---

## 📄 License

© 2026 Gurukul Vidyapeeth Coaching Institute – Dwarka Mor. All rights reserved.