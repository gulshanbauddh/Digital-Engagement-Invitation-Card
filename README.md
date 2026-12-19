# Digital Engagement Invitation Card — Gulshan Bauddh & Kajal Bauddh

A fully responsive, bilingual (Hindi & English) digital engagement and ring ceremony invitation card built as a single-file web application. Designed with a royal maroon-and-gold Buddhist theme, it supports mobile, tablet, and desktop screens with zero horizontal overflow, language-synced MP3 audio, interactive Google Maps embeds, a live countdown timer, and continuous petal animations.

## Event Details

- **Occasion:** Engagement & Ring Ceremony (Buddhist traditions — Trisharan & Panchsheel)
- **Couple:** Gulshan Bauddh & Kajal Bauddh
- **Date & Day:** Saturday, 26 December 2026
- **Schedule:**
  - **12:00 PM:** Buddha Vandana & Ring Ceremony
  - **01:00 PM:** Lunch / Feast
- **Venue:** Shaurya Palace, Kapilvastu Road, Birdpur, Siddharth Nagar (U.P.)

## Features

- **Startup Language Selection (`100dvh`):** Full-viewport **Hindi / English** selector on load, fitted for mobile browsers (Chrome, Brave, WhatsApp in-app browser) without vertical clipping.
- **100% Bilingual Switching:** Instant top-bar toggle (`हिंदी | EN`) switches all headings, couple details, schedule, venue details, groom-side family list, bride-side family list, and audio track.
- **Dual MP3 Audio Backing:** Separate Hindi (`audio-hi.mp3`) and English (`audio-en.mp3`) `<audio>` tracks with looping, unmuted playback on user interaction, play/mute toggle, and animated equalizer bars.
- **Persistent Fixed/Sticky Navbar:** Language switch, flower-shower trigger button, and audio control remain accessible at the top while scrolling.
- **Live IST Countdown:** Real-time countdown to `2026-12-26T12:00:00+05:30` (Days, Hours, Minutes, Seconds).
- **Interactive Maps (Tabbed View):**
  - **Venue Map:** Embedded Google Maps view of Shaurya Palace.
  - **Route from Tharauli:** Lazy-loaded Google Maps directions iframe (`GB Hardware and sanitary, Mahariya, Tharauli` to venue) plus a direct Google Maps link (`https://maps.app.goo.gl/oofE7Nsb3ZCoCzsN8`).
- **Buddhist-Themed Visuals & Animations:** Portraits of Lord Buddha and Dr. B.R. Ambedkar (with inline SVG fallbacks), spinning Dharmachakra emblem, continuous GPU-accelerated lotus/petal rain, and IntersectionObserver scroll-reveal cards.
- **Photo Gallery with Lightbox:** Responsive couple and family photo grid (`https://iili.io/oRxctb2.jpg` placeholder) with click-to-zoom modal preview.
- **Family Invitation Sections:** Complete bilingual listings for both **Groom's Side (वर पक्ष)** and **Bride's Side (कन्या पक्ष)**.

## Project Structure

```text
engagement-invitation/
├── index.html          # Main single-file app (HTML, Tailwind config, custom CSS, JS)
├── audio-hi.mp3        # Hindi background voiceover/music track (looping)
├── audio-en.mp3        # English background voiceover/music track (looping)
├── assets/             # (Optional) Local images if replacing external URLs
│   ├── couple.jpg
│   ├── groom-family.jpg
│   └── bride-family.jpg
└── README.md           # Project documentation
