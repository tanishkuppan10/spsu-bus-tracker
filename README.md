# 🚌 SPSU Bus Tracker

> **Real-time campus bus tracking for Sir Padampat Singhania University, Udaipur**

[![Live App](https://img.shields.io/badge/Live%20App-studenttrack3.web.app-3b82f6?style=for-the-badge&logo=firebase)](https://studenttrack3.web.app/)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Web-22c55e?style=for-the-badge&logo=android)](https://studenttrack3.web.app/)
[![Built With](https://img.shields.io/badge/Built%20With-HTML%20%7C%20CSS%20%7C%20JS%20%7C%20Firebase-f59e0b?style=for-the-badge&logo=javascript)](https://studenttrack3.web.app/)

---

## 📖 Project Overview

**SPSU Bus Tracker** is a real-time bus tracking web application designed for students and faculty of **Sir Padampat Singhania University (SPSU), Udaipur, Rajasthan**. It allows users to monitor the live location of campus buses, reducing wait times and improving daily commute planning.

The web application was built using modern front-end technologies and hosted on **Firebase Hosting**. It was then converted into an **Android APK** using **Antigravity IDE (GoNative)**, making it accessible as a native mobile app.

---

## 🌐 Live Web Application

🔗 **URL:** [https://studenttrack3.web.app/](https://studenttrack3.web.app/)

The web app is a **Progressive Web App (PWA)**-style single-page application with:
- An animated **splash screen** featuring a bus animation that drives across the screen revealing the SPSU logo
- A **login/landing page** with glassmorphism design cards and floating background circles
- **Real-time bus location tracking** powered by Firebase Realtime Database
- A clean, **dark-themed UI** built with the Inter typeface for a premium feel

---

## ✨ Features

### 🗺️ Real-Time Bus Tracking
- Live bus location displayed on an interactive map
- Firebase Realtime Database integration for sub-second data sync
- Location markers with animated indicators for each active bus

### 🔐 User Authentication
- Student/user login page with animated entry cards
- Role-based access (students vs. administrators/drivers)

### 📱 Mobile-Friendly Design
- Fully responsive layout for phones and tablets
- Optimized for Android WebView (via GoNative/Median wrapper)
- Smooth page transitions and micro-animations

### 🚌 Animated Splash Screen
- Bus-drives-across animation using CSS keyframes
- Logo reveal with clip-path animation
- Dark radial gradient background (#1a1b26 → #0a0e1a)

### 📵 Offline Support
- Custom offline page with retry functionality
- Automatic dark/light mode detection on the offline screen
- Supports Android's offline page display after 10 seconds of no connection

### 📞 Contact Integration
- Sidebar menu with direct phone contact support (+91-98765-43101)

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Database** | Firebase Realtime Database (v10.12.0) |
| **Hosting** | Firebase Hosting |
| **Fonts** | Inter (Google Fonts) |
| **Icons** | FontAwesome, Material Design Icons |
| **APK Wrapper** | Antigravity IDE (GoNative / Median.co) |
| **Analytics** | Firebase Analytics |

---

## 🎨 Design System

The application uses a sophisticated dark design system with:

```css
/* Core Color Palette */
--bg-primary:        #0a0e1a   /* Deep navy background */
--accent-blue:       #3b82f6   /* Primary blue accent */
--accent-violet:     #8b5cf6   /* Violet gradient partner */
--accent-cyan:       #06b6d4   /* Cyan highlights */
--accent-green:      #22c55e   /* Success / online status */
--accent-red:        #ef4444   /* Bus markers / alerts */

/* Typography */
Font: Inter (300 → 900 weight range)
```

Key design elements:
- **Glassmorphism** cards with `backdrop-filter: blur`
- **CSS animations** for splash screen and page transitions
- **Radial gradients** for atmospheric depth
- **Box shadows with glow** for premium card elevation

---

## 📦 Android APK

The web application was packaged into an Android APK using **Antigravity IDE** (powered by GoNative/Median platform).

### APK Details

| Property | Value |
|----------|-------|
| **App Name** | SPSU Bus Tracker |
| **Package Name** | `co.median.android.nmjmwoa` |
| **Initial URL** | `https://studenttrack3.web.app/` |
| **Signing Key** | Release |
| **Offline Page** | ✅ Enabled (10-second timeout) |
| **Pull to Refresh** | ❌ Disabled (Android) |
| **Navigation Bar** | Hidden (full-screen web view) |
| **Theme** | Auto (Light/Dark) |
| **Status Bar** | `#5C5C5C` (Dark grey) |
| **Accent Color** | `#009688` (Teal) |

### Internal Navigation Rules
- All `*.web.app` links → open **internally** in the app
- Google Maps, Facebook, Instagram, LinkedIn, Twitter/X → open in **in-app browser**
- Phone links (`tel:`) → open **externally** (phone dialer)

---

## 📁 Project Structure

```
New folder/
│
├── app-release (5).apk          # Android APK (release build)
│
└── README.md                    # This file
```

> **Note:** The source code (HTML, CSS, JS) is hosted at:
> 🔗 [https://studenttrack3.web.app/](https://studenttrack3.web.app/)

---

## 🚀 How to Use

### Web App
1. Open your browser and navigate to [https://studenttrack3.web.app/](https://studenttrack3.web.app/)
2. Wait for the animated splash screen to complete
3. Log in with your SPSU student/staff credentials
4. View the live bus locations on the map

### Android App
1. Transfer `app-release (5).apk` to your Android device
2. Enable **"Install from unknown sources"** in your device settings:
   - Go to **Settings → Security → Install Unknown Apps**
3. Locate the APK file in your file manager and tap to install
4. Open **SPSU Bus Tracker** from your app drawer
5. Ensure you have an active internet connection for real-time tracking

---

## 📋 Requirements

### Web App
- Modern browser (Chrome, Firefox, Edge, Safari)
- Active internet connection
- JavaScript enabled

### Android App
- Android 5.0 (Lollipop) or higher
- Active internet connection for real-time bus data
- ~7.3 MB free storage space

---

## 🏫 About SPSU

**Sir Padampat Singhania University (SPSU)** is a private university located in **Udaipur, Rajasthan, India**. This bus tracking system was built to help the SPSU community track campus transportation in real time, improving the daily commute experience for students and faculty.

---

## 👥 Contributors

> Built with ❤️ by the SPSU Bus Tracker Team

---

## 📄 License

This project was developed for internal use at **Sir Padampat Singhania University, Udaipur**. All rights reserved.

---

<div align="center">
  <strong>🚌 SPSU Bus Tracker — Never Miss Your Bus Again!</strong><br>
  <a href="https://studenttrack3.web.app/">studenttrack3.web.app</a>
</div>
