<a id="top"></a>

<p align="center">
  <img src="https://github.com/user-attachments/assets/9f6bd99d-0be9-464f-b2fa-d65878ffb81d" width="100%" alt="VOYAGO — AI-Powered Trip Assistant APP" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Arial&weight=600&size=24&duration=2800&pause=1000&color=0099CC&center=true&vCenter=true&width=700&height=48&lines=Plans+personalized+multi-day+India+itineraries;24%2B+Indian+landmarks+with+real+Google+Maps+photos;Live+trips%3A+notes%2C+moments%2C+expenses%2C+navigation;Branded+alerts%2C+SOS+dashboard%2C+biometric+lock" alt="VOYAGO highlights: plans personalized multi-day India itineraries, 24+ Indian landmarks with real Google Maps photos, live trips with notes, moments, expenses and navigation, branded alerts, SOS dashboard and biometric lock" />
</p>

<p align="center">
  <a href="https://github.com/mmmishrikoti/VOYAGO/releases/latest"><img alt="Download APK" src="https://img.shields.io/badge/Download-APK-0099CC?style=for-the-badge&logo=android&logoColor=white" /></a>
  <a href="https://getvoyago.in"><img alt="Visit getvoyago.in" src="https://img.shields.io/badge/Visit-getvoyago.in-1A1A1F?style=for-the-badge&logo=googlechrome&logoColor=48CAE4" /></a>
  <a href="https://github.com/mmmishrikoti/VOYAGO/releases/latest"><img alt="Release v2.0.0" src="https://img.shields.io/badge/Release-v2.0.0-0099CC?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

<p align="center">
  <img alt="GitHub Stars" src="https://img.shields.io/github/stars/mmmishrikoti/VOYAGO?style=for-the-badge&color=1A1A1F&logo=github&logoColor=48CAE4&label=Stars" />
  <img alt="GitHub Downloads" src="https://img.shields.io/github/downloads/mmmishrikoti/VOYAGO/total?style=for-the-badge&color=1A1A1F&logo=github&logoColor=48CAE4&label=Downloads" />
  <img alt="GitHub Last Commit" src="https://img.shields.io/github/last-commit/mmmishrikoti/VOYAGO?style=for-the-badge&color=1A1A1F&logo=github&logoColor=48CAE4&label=Last%20Commit" />
</p>

<p align="center">
  <a href="#overview"><b>Overview</b></a> · <a href="#screenshots"><b>Screenshots</b></a> · <a href="#features"><b>Features</b></a> · <a href="#tech-stack"><b>Tech Stack</b></a> · <a href="#install"><b>Install</b></a> · <a href="#support"><b>Support</b></a>
</p>

<a id="overview"></a>

## 🧭 Overview

**VOYAGO** is an AI-powered smart travel assistant for exploring India. Tell it a destination, a duration, a budget and a travel style, and it returns a personalized multi-day itinerary with budgets and route estimates. VOYAGO then stays with you on the road: curated Indian destinations presented with real Google Maps Platform photos, live trip execution with notes, moments and expenses, and branded system notifications that keep every journey on track.

### 🏗️ System architecture

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#1A1A1F', 'primaryColor': '#0E3A4D', 'primaryTextColor': '#E8F7FC', 'primaryBorderColor': '#48CAE4', 'lineColor': '#0099CC', 'secondaryColor': '#0077B6', 'tertiaryColor': '#1A1A1F', 'clusterBkg': '#121820', 'clusterBorder': '#0099CC', 'edgeLabelBackground': '#0E3A4D'}}}%%
flowchart TB
    subgraph APP["Android App · React Native 0.85 + TypeScript"]
        PLANNER["AI Trip Planner<br/>destination · duration<br/>budget · travel style"]
        LIVE["Live Trip Execution<br/>stops · ETAs · notes<br/>moments · expenses"]
        SECURE["Keychain JWT storage<br/>Biometric app lock"]
    end

    WEB["Website & Admin<br/>React · Vite · Tailwind CSS<br/>hosted on Vercel"]

    subgraph SERVER["Backend · Node.js 20.x + Express on Render"]
        REST["REST API<br/>rate limiting · CORS allowlist<br/>Helmet CSP / HSTS"]
        AUTH["JWT authentication"]
        SOCKET["Socket.IO real-time"]
    end

    subgraph SERVICES["External services"]
        GMP["Google Maps Platform<br/>Places API (New) · Routes<br/>Directions · Distance Matrix<br/>Geocoding"]
        AI["OpenRouter AI"]
        FCM["Firebase Cloud Messaging"]
        MAIL["Resend Email"]
        DB[("MongoDB + Mongoose")]
    end

    NOTIF["On-device Notifee channels<br/>Trips · Emergency & Safety<br/>Account & Security · News & Updates"]

    PLANNER -->|"itinerary request / response"| REST
    LIVE -->|"trip state"| REST
    LIVE -->|"real-time sync"| SOCKET
    SECURE -.->|"JWT bearer token"| REST
    WEB --> REST
    REST --> AUTH
    AUTH --> DB
    REST --> AI
    REST --> GMP
    REST --> MAIL
    REST --> FCM
    FCM -->|"push"| NOTIF
```

<a id="screenshots"></a>

## 📸 Screenshots

<table>
  <tr>
    <td align="center" width="33%"><img src="<img width="540" height="1084" alt="01-splash" src="https://github.com/user-attachments/assets/7ad33bce-a3ab-4740-be76-91bf718b0348" /> <img width="540" height="1084" alt="02-auth" src="https://github.com/user-attachments/assets/88af4537-5a1f-4884-a0fe-724be49b5449" /> " width="220" alt="VOYAGO splash and authentication screen" /><br /><sub><b>Splash / Auth</b><br />LogoMark squircle UI</sub></td>
    <td align="center" width="33%"><img src=" <img width="540" height="1084" alt="03-home" src="https://github.com/user-attachments/assets/8318bf3b-5e54-4c61-977c-51b061e046a5" />" width="220" alt="VOYAGO home screen" /><br /><sub><b>Home</b><br />AI planner hero, Active Trip card, Popular Destinations</sub></td>
    <td align="center" width="33%"><img src="<img width="540" height="1084" alt="04-explore" src="https://github.com/user-attachments/assets/3b20a274-bbf3-4880-88ed-0aef812fc171" />" width="220" alt="VOYAGO explore screen" /><br /><sub><b>Explore</b><br />Category chips and curated India places</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="<img width="540" height="1084" alt="05-trips" src="https://github.com/user-attachments/assets/2c08bf4d-32eb-4f43-af93-32471754853c" />" width="220" alt="VOYAGO my trips screen" /><br /><sub><b>My Trips</b><br />Destination photos and status filters</sub></td>
  </tr>
</table>

<a id="features"></a>

## ✨ Key Features

- 🤖 **AI trip planner** — describe a destination, duration, budget and travel style, and get a personalized multi-day itinerary with budgets and route estimates.
- 🇮🇳 **Curated India, 24+ landmarks** — six categories (Heritage, Spiritual, Beaches, Hills & Nature, Wildlife, Adventure), each place shown with real photos from the Google Maps Platform Places API (New).
- 🧭 **Live trip execution** — completed stops, ETAs and distances, notes, memories, expenses and Google Maps turn-by-turn navigation while you travel.
- 🔔 **Branded Android notifications** — dedicated channels for Trips, Emergency & Safety, Account & Security and News & Updates, powered by Notifee and Firebase Cloud Messaging.
- 🆘 **Emergency SOS dashboard** — personal emergency contacts and regional helplines in one place.
- 🔐 **Security by design** — keychain-encrypted JWT storage, biometric app lock, API rate limiting, a CORS allowlist and Helmet-powered CSP/HSTS hardening.

### Notification channels

| Channel | What arrives here |
| --- | --- |
| 🔔 Trips | Trip reminders, stop ETAs and itinerary updates |
| 🆘 Emergency & Safety | SOS alerts and safety notices |
| 🔐 Account & Security | Sign-in and account-security alerts |
| 📰 News & Updates | Product news and release updates |

### 🔐 Security highlights

| Control | What it protects |
| --- | --- |
| Keychain-encrypted JWT storage | Session tokens are kept in encrypted device keychain storage via `react-native-keychain`, never in plain app storage |
| Biometric app lock | The app unlocks only with the device's registered biometrics |
| API rate limiting | Backend endpoints throttle abusive or runaway request volume |
| CORS allowlist | Only explicitly allowlisted origins may call the API |
| Helmet CSP / HSTS | Responses carry a strict Content-Security-Policy and HSTS headers |

<a id="tech-stack"></a>

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,ts,nodejs,express,mongodb,firebase,tailwind,vite,github,vercel&perline=10" alt="Tech stack icons: React, TypeScript, Node.js, Express, MongoDB, Firebase, Tailwind CSS, Vite, GitHub, Vercel" />
</p>

| Layer | Technologies |
| --- | --- |
| 📱 Android app | React Native 0.85 · TypeScript · React Navigation · Reanimated · React Native Paper · Vector Icons · react-native-keychain · Notifee · Firebase Messaging & Analytics |
| ⚙️ Backend | Node.js 20.x · Express · MongoDB + Mongoose · Socket.IO · Resend Email · OpenRouter AI |
| 🗺️ Google Maps Platform | Places API (New) · Routes API · Directions API · Distance Matrix API · Geocoding API |
| 🌐 Website & admin | React · Vite · Tailwind CSS |
| 🚀 Hosting | Render (backend) · Vercel (website) |

<a id="install"></a>

## 📲 Install on Android in 30 seconds

VOYAGO ships as **`VOYAGO-shareable.apk`**, a ready-to-install release build attached to the latest GitHub Release. No build tools, no dependencies, no setup.

| Step | Action |
| --- | --- |
| 1️⃣ **Download** | Open [Releases → latest](https://github.com/mmmishrikoti/VOYAGO/releases/latest) (v2.0.0) and download `VOYAGO-shareable.apk`. |
| 2️⃣ **Allow** | Tap the downloaded file. If Android asks, allow installs from your browser or Files app for this one install. |
| 3️⃣ **Install** | Tap **Install**, then **Open**. Create an account or sign in, and enable biometric app lock if you like. |
| 4️⃣ **Plan** | Pick a destination, duration, budget and travel style — your itinerary is ready in seconds. |

> ℹ️ The APK is the shareable build of the app. This showcase repository does not include the app's source code or build instructions.

<a id="support"></a>

## 💬 Support

Need a hand with VOYAGO, found a bug, or want to share feedback from your latest trip?

- 📧 **Email** — [support@getvoyago.in](mailto:support@getvoyago.in)
- 🌐 **Website** — [getvoyago.in](https://getvoyago.in)
- 👤 **Author** — [@mmmishrikoti on GitHub](https://github.com/mmmishrikoti)

<p align="center">
  <a href="mailto:support@getvoyago.in"><img alt="Email support@getvoyago.in" src="https://img.shields.io/badge/Email-support@getvoyago.in-0099CC?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://getvoyago.in"><img alt="Visit getvoyago.in" src="https://img.shields.io/badge/Website-getvoyago.in-1A1A1F?style=for-the-badge&logo=googlechrome&logoColor=48CAE4" /></a>
  <a href="https://github.com/mmmishrikoti"><img alt="GitHub mmmishrikoti" src="https://img.shields.io/badge/GitHub-mmmishrikoti-0099CC?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>

<p align="center">
  <a href="#top">⬆ Back to top</a>
</p>

<p align="center">
  <sub>© 2026 <b>VOYAGO</b> · AI-Powered Trip Assistant APP · Crafted by <a href="https://github.com/mmmishrikoti">@mmmishrikoti</a></sub>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1A1A1F,50:0077B6,100:48CAE4&height=180&section=footer&text=Safe%20travels!&fontSize=44&fontColor=E8F7FC&animation=fadeIn&fontAlignY=60" width="100%" alt="VOYAGO — safe travels!" />
</p>
