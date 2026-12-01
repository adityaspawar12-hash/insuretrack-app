# Insuretrack-app

# 🛡️ InsureTrack — Offline Mobile Insurance Renewal Calendar

**InsureTrack** is a lightweight, mobile-first Progressive Web App (PWA) designed for insurance agents to track client policy expirations, manage renewals via an interactive calendar, and send timely WhatsApp reminders—without requiring a backend server or external database.

---

## ✨ Key Features

- **100% Client-Side & Offline-Ready:** All agent credentials and policy records are stored locally in the browser (`localStorage`), backed by a Service Worker (`sw.js`) for full offline functionality.
- **One-Time Setup & WhatsApp Credential Delivery:** Simple login screen collecting User ID, Password, and Agent WhatsApp Number, sending login credentials directly to the agent's WhatsApp for safe keeping. Includes WhatsApp-verified account recovery.
- **Calendar-First Mobile UI:** Full-screen monthly calendar with color-coded renewal dots (`≤ 5 days`, `6–10 days`, and future dates) and a compact bottom drawer displaying the **next 2 upcoming policy renewal dates**.
- **Smart 10-Day & 5-Day WhatsApp Alert Engine:**
  - **10 Days & 5 Days Prior (To Agent):** Generates structured renewal alerts containing policyholder details, policy description, and contact info sent to the agent's own WhatsApp.
  - **5 Days Prior (To Policyholder):** Generates a clean, pre-typed courtesy renewal reminder sent directly from the agent's WhatsApp to the policyholder (excluding internal agent notes).
- **Daily 9:00 AM Mobile Alarm (`.ics` Export):** One-click generation of a recurring daily 9:00 AM calendar reminder compatible with Google Calendar and Apple Calendar.
- **Data Backup & Restore:** Export and import all client records anytime as a portable `.json` file.
- **PWABuilder Ready:** Configured with `manifest.json` and offline caching for instant packaging into an Android APK/AAB or desktop PWA via [PWABuilder](https://www.pwabuilder.com).

---

## 📁 Project Structure

```text
insure-track-pwa/
├── index.html        # Complete mobile UI, auth logic, calendar & WhatsApp triggers
├── manifest.json     # PWA manifest for standalone mobile installation & PWABuilder
├── sw.js             # Service worker for offline asset caching
├── icons/
│   ├── icon-192.png  # 192x192 app icon
│   └── icon-512.png  # 512x512 app icon
└── README.md         # Project documentation
