# Notification-Tracker-
An automated, multi-website monitoring application that continuously tracks custom web pages for new notices and PDFs. Features interactive link filtering, a searchable keyword preset library, direct feed cleanup, custom accent themes, and native Android APK support.
# Notification Tracker

**Notification Tracker** is a mobile-first, zero-visit automation tool designed to monitor any website for updates automatically. Instead of manually visiting pages, the app continuously tracks your chosen URLs, fetches newly published notices and PDF links, filters them by your keywords, and dispatches instant push alerts directly to your device.

<div align="center">
  <h3>✨ Created by Sawan ✨</h3>
</div>

## 🚀 Key Features

### 1. Unlimited Tracking & Keyword Filtering
* **Unlimited Websites:** Add and monitor any government portal, university page, job board, or custom URL.
* **Smart Section Selection:** Inside the **Check Connection & Preview** tool, you can see live detected links and check/uncheck exact categories (e.g., enable *Results* and *Examinations*, disable *Tenders*).
* **Searchable Preset Library:** Choose from an extensive library of 50+ preset keywords across exams, jobs, and academics (with instant search and category filtering), plus an **Add your own custom keyword** option.

### 2. Zero-Visit Background Push Notifications
* **100% Automated:** The background worker runs continuously without needing the app to be open or running in the foreground.
* **Instant Wake-up:** Uses Firebase Cloud Messaging (FCM) to wake up your device's notification tray the moment a matching notice is detected.

### 3. Clean Feed & One-Tap Cleanup
* **Chronological Stream:** View all detected notices in one clean feed with website badges, timestamps, and matched keywords.
* **Direct Delete:** A dedicated trash icon on every card lets you immediately remove unwanted notices from your feed so you never see them again.

### 4. Personalization & Themes
* **Full Theme Support:** Switch seamlessly between **System Default**, **Light Mode**, **Dark Mode**, and **AMOLED Pitch Black**.
* **Accent Color Customization:** Pick your favorite live accent color (Emerald, Royal Blue, Indigo, Amber, Crimson, Violet) to personalize buttons and highlights.

### 5. Automatic Versioning & Data Carry-Forward
* **Seamless Updates:** Built-in schema versioning ensures that when future updates or APK releases are installed, all your tracked websites, custom keywords, notification history, and theme settings carry forward automatically.

---

## 🛠 Tech Stack
* **Frontend:** React, TypeScript, Vite, Tailwind CSS, Lucide Icons
* **Mobile Shell:** Capacitor (`@capacitor/push-notifications`, `@capacitor/local-notifications`, `@capacitor/browser`)
* **Backend & Push:** Firebase Firestore, Firebase Cloud Messaging (FCM)
* **Automation:** GitHub Actions Cron Workflows

---

## 👨‍💻 Creator & Maintenance
* **Created by:** Sawan
