# TripMint — Confirmed Train, Tatkal & Flight Bookings (`tripmint.in`)

Human-assisted travel booking concierge for confirmed train tickets, Tatkal reservations, and domestic/international flights directly via WhatsApp.

**Live Website:** [tripmint.in](https://tripmint.in)

---

## Overview

**TripMint** is a single-page editorial web application designed to help travelers avoid booking portal timeouts, waitlist uncertainty, and hidden checkout surcharges. Travelers can browse popular rail and air corridors, build a custom ticket request using an interactive boarding pass preview, and connect directly with the TripMint booking desk on WhatsApp.

---

## Key Features

- **4-Angle Interactive Hero Stage:** Smooth scroll-driven camera transitions across high-resolution rail and flight visuals, paired with a quick-dispatch **Select route** drawer.
- **Booking Contrast & Corridor Showcase:** Highlights TripMint's WhatsApp concierge workflow alongside popular routes (*Chennai ↔ Madurai*, *Bengaluru ↔ Chennai*, *Coimbatore ↔ Chennai*, and *Domestic & International Flights*).
- **Interactive Boarding Pass Builder:** Lets travelers choose *Train / Tatkal* or *Flight*, enter origin, destination, travel date, and passenger count, preview a live digital dispatch pass, and send a pre-filled inquiry to WhatsApp.
- **Verified Confirmations & Guidelines:** Displays confirmed booking examples, Tatkal cut-off guidelines (`1 hour prior` to window opening), and desk operating hours.

---

## Tech Stack

- **Frontend:** HTML5, Tailwind CSS
- **Typography:** Plus Jakarta Sans & Inter (Google Fonts)
- **Animations & Smooth Scroll:** GSAP 3.12 (`ScrollTrigger`) & Lenis 1.1
- **Icons:** Phosphor Icons
- **Assets:** Optimized 4K (`3840×2160`) and portrait (`1200×1600`) WebP images

---

## Project Structure

```text
tripmint/
├── index.html
├── README.md
├── tripmint/
│   └── tripmint-logo.png
└── web-images/
    ├── hero-vande-bharat-4k.webp
    ├── hero-flight-runway-4k.webp
    ├── hero-flight-sunset-4k.webp
    ├── hero-flight-coast-4k.webp
    ├── rec-station-4k.webp
    ├── rec-ghats-4k.webp
    ├── rec-mist-4k.webp
    └── rec-flight-4k.webp
```

---

## Getting Started & Deployment

### Run Locally
1. Clone or extract this repository.
2. Open `index.html` directly in any modern browser, or serve the root directory with a local static server (e.g., `npx serve .`).

### Deploy on Vercel
1. Push `index.html`, `README.md`, `tripmint/`, and `web-images/` to the root of your GitHub repository.
2. Import the repository into [Vercel](https://vercel.com) with **Framework Preset** set to `Other` and **Output Directory** left as default (`.`).

### Deploy on GitHub Pages
1. Open your repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.

---

## Contact & Support

- **WhatsApp Booking Desk:** [+91 9087996351](https://wa.me/919087996351) (`8:00 AM – 10:00 PM IST`, Monday – Sunday)
- **Tatkal Intake Rule:** Share passenger details at least **1 hour prior** to Tatkal window opening.
- **Email:** `tripmint.bookings@gmail.com`
- **Instagram:** [@tripmint.in](https://instagram.com/tripmint.in)

---

© 2026 TripMint (`tripmint.in`). All rights reserved.
