<p align="center">
  <a href="https://github.com/mmmishrikoti/VOYAGO">
    <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=8F2D56,2A1F2D&text=VOYAGO&fontSize=90&animation=fadeIn&height=300&section=header" alt="VOYAGO Header" width="100%"/>
  </a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=24&duration=3000&pause=800&color=8F2D56&center=true&vCenter=true&width=700&lines=AI-Powered+Smart+Travel+Assistant;Personalized+India+Itineraries;Live+Trip+Execution+with+Maps;Secure+Emergency+SOS+Ready" alt="VOYAGO Typing Animation" />
</p>

<p align="center">
  <a href="https://github.com/mmmishrikoti/VOYAGO/releases/latest">
    <img src="https://img.shields.io/badge/Download%20APK-VOYAGO--shareable.apk-8F2D56?style=for-the-badge&logo=android" alt="Download APK"/>
  </a>
  <a href="https://getvoyago.in">
    <img src="https://img.shields.io/badge/Visit-getvoyago.in-2A1F2D?style=for-the-badge&logo=globe" alt="Visit Website"/>
  </a>
  <a href="https://github.com/mmmishrikoti/VOYAGO/releases/tag/v2.0.0">
    <img src="https://img.shields.io/badge/Release-v2.0.0-FCEEF1?style=for-the-badge&color=8F2D56" alt="Release v2.0.0"/>
  </a>
  <br/>
  <a href="https://github.com/mmmishrikoti/VOYAGO/stargazers">
    <img src="https://img.shields.io/github/stars/mmmishrikoti/VOYAGO?style=social" alt="GitHub Stars"/>
  </a>
  <a href="https://github.com/mmmishrikoti/VOYAGO/releases">
    <img src="https://img.shields.io/github/downloads/mmmishrikoti/VOYAGO/total?style=social&logo=github" alt="Downloads"/>
  </a>
  <a href="https://github.com/mmmishrikoti/VOYAGO/commits/main">
    <img src="https://img.shields.io/github/last-commit/mmmishrikoti/VOYAGO/main?style=social&logo=github" alt="Last Commit"/>
  </a>
</p>

---

<p align="center">
  <b>Quick Navigation</b><br/>
  <a href="#overview">Overview</a> · 
  <a href="#screenshots">Screenshots</a> · 
  <a href="#features">Features</a> · 
  <a href="#tech-stack">Tech Stack</a> · 
  <a href="#install">Install</a> · 
  <a href="#support">Support</a>
</p>

---

## Overview

**VOYAGO** is an AI-powered smart travel assistant built for exploring India. It generates personalized multi-day itineraries with budgets and route estimates, showcases curated Indian destinations with real Google Maps Platform photos, and guides travelers through live trip execution with notes, moments, expenses, and branded system notifications.

### System Architecture (Optional Mermaid)

```mermaid
graph TD
    A[React Native Mobile App] --> B[Node.js Backend on Render]
    B --> C[MongoDB + Mongoose]
    B --> D[OpenRouter AI]
    A --> E[Google Maps Platform APIs]
    A --> F[Firebase + Notifee Notifications]
    G[React + Vite Website on Vercel] --> B
```

---

## Screenshots

<p align="center">
  <img src="./screenshots/splash.jpg" width="220" alt="Splash / Auth - LogoMark squircle UI"/>
  <img src="./screenshots/home.jpg" width="220" alt="Home: AI planner hero, Active Trip card, Popular Destinations"/>
  <img src="./screenshots/explore.jpg" width="220" alt="Explore: category chips and curated India places"/>
</p>

<p align="center">
  <img src="./screenshots/place-details.jpg" width="220" alt="Place Details: Google Places photo, quick info, Navigate & Plan trip"/>
  <img src="./screenshots/trips.jpg" width="220" alt="My Trips: destination photos and status filters"/>
  <img src="./screenshots/profile.jpg" width="220" alt="Profile & Settings"/>
</p>

---

## Key Features & Security Highlights

- **AI Trip Planner** — Personalized itineraries based on destination, duration, budget, and travel style powered by OpenRouter.
- **24+ Curated Indian Landmarks** — Six categories: Heritage, Spiritual, Beaches, Hills & Nature, Wildlife, Adventure using Google Places API (New).
- **Live Trip Execution** — Completed stops, ETAs/distances, notes, memories, and Google Maps turn-by-turn navigation.
- **Branded Notifications** — Trips, Emergency & Safety, Account & Security, News & Updates channels via Notifee + FCM.
- **Emergency SOS Dashboard** — Quick access to emergency contacts and regional helplines.
- **Security** — Keychain-encrypted JWT storage, biometric app lock, API rate limiting, CORS allowlist, Helmet CSP/HSTS hardening.

---

## Tech Stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=react,typescript,nodejs,express,mongodb,firebase,android,google&perline=8" alt="VOYAGO Tech Stack"/>
  </a>
</p>

**Mobile:** React Native 0.85 · TypeScript · React Navigation · Reanimated · React Native Paper · Vector Icons · react-native-keychain · Notifee · Firebase Messaging & Analytics

**Backend:** Node.js 20.x · Express · MongoDB + Mongoose · Socket.IO · Resend Email · OpenRouter AI

**APIs:** Google Maps Platform (Places New, Routes, Directions, Distance Matrix, Geocoding)

**Web & Admin:** React · Vite · Tailwind CSS

**Hosting:** Render (backend) · Vercel (website)

---

## Install (Android)

Get the latest release in under 30 seconds:

1. Download **VOYAGO-shareable.apk** from the [latest release](https://github.com/mmmishrikoti/VOYAGO/releases/latest)
2. Enable "Install from unknown sources" on your device
3. Open the APK and install
4. Sign in or create an account to start planning your first trip

> The source code for the mobile app and backend remains private. Only the shareable APK is distributed via Releases.

---

## Support

- 🌐 Official Website: [getvoyago.in](https://getvoyago.in)
- 📧 Email: support@getvoyago.in
- 🐙 GitHub: [github.com/mmmishrikoti/VOYAGO](https://github.com/mmmishrikoti/VOYAGO)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2A1F2D,8F2D56&text=Happy+Travels+with+VOYAGO&fontSize=60&animation=fadeIn&height=200&section=footer" alt="Footer Wave" width="100%"/>
</p>

<p align="center">
  Made with ❤️ in India • © 2026 VOYAGO
</p>
