# 🔔 Notification Tracker

**Notification Tracker** is a mobile-first, zero-visit automation tool designed to monitor any website for updates automatically. Instead of manually visiting pages, the app continuously tracks your chosen URLs, fetches newly published notices and PDF links, filters them by your keywords, and dispatches instant push alerts directly to your device.

<div align="center">
  <h3>✨ Created by Sawan ✨</h3>
</div>

---

## 🚀 Key Features

### 1. Unlimited Tracking & Smart Section Filtering
* **Unlimited Websites:** Add and monitor any government portal, university page, job board, blog, or custom URL.
* **Interactive Connection & Link Selector:** Inside the **Check Connection & Preview** tool, inspect live detected links on a page and check/uncheck exact categories (e.g., enable *Results* and *Examinations*, disable *Tenders* or *Terms & Conditions*).
* **Searchable Preset Keyword Library:** Choose from an extensive built-in library of 45+ preset keywords across exams, jobs, academics, and general updates (with real-time search and category filters), plus an **Add Custom Keyword** option.

### 2. Zero-Visit Background Push Notifications
* **100% Automated:** The background worker runs continuously without needing the app to be open or running in the foreground.
* **Instant Wake-up:** Uses Firebase Cloud Messaging (FCM) to wake up your Android device's notification tray the moment a matching notice or PDF is published.

### 3. Clean Live Feed & One-Tap Cleanup
* **Chronological Stream:** View all detected notices in one clean feed with website badges, timestamps, matched keyword tags, and quick filters (`All`, `Unread`, `PDFs`, or by website).
* **Direct Delete:** A dedicated trash icon on every card—plus a bulk cleanup option—lets you immediately remove unwanted notices so they never clutter your feed again.

### 4. Personalization & Themes
* **Full Theme Support:** Switch seamlessly between **System Default**, **Light Mode**, **Dark Mode**, and **AMOLED Pitch Black (`#000000`)**.
* **Accent Color Customization:** Pick your favorite live accent color (Emerald, Royal Blue, Indigo, Amber, Crimson, Violet) to personalize buttons, badges, and highlights across the app.

### 5. Automatic Versioning & Data Carry-Forward
* **Seamless Updates:** Built-in schema versioning and automated release workflows ensure that when future updates or APK builds are installed, all your tracked websites, custom keywords, notification history, user profile, and theme settings carry forward automatically.

---

## 🛠 Tech Stack
* **Frontend:** React, TypeScript, Vite, Tailwind CSS, Lucide Icons
* **Mobile Shell:** Capacitor (`@capacitor/push-notifications`, `@capacitor/local-notifications`, `@capacitor/browser`, `@capacitor/share`)
* **Backend & Push:** Firebase Firestore, Firebase Authentication, Firebase Cloud Messaging (FCM)
* **Automation & CI/CD:** GitHub Actions Cron Workflows & Automated Android APK Release Pipeline

---

## ⚙️ Setup & Configuration

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/<your-username>/notification-tracker.git
   cd notification-tracker
   npm install
   ```

2. **Configure Firebase:**
   * Create a project in the [Firebase Console](https://console.firebase.google.com/).
   * Enable **Firestore Database**, **Authentication**, and **Cloud Messaging (FCM)**.
   * Add your Firebase Web App credentials to `.env`.

3. **GitHub Actions Secrets (For 24/7 Cloud Monitoring & Auto-APK Builds):**
   * `GOOGLE_SERVICES_JSON`: Contents of your Firebase Android `google-services.json` file.
   * `FIREBASE_SERVICE_ACCOUNT`: Your Firebase Admin SDK service account JSON key for background scraping and FCM dispatch.

---

## 👨‍💻 Creator
* **Created & Maintained by:** Sawan