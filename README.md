# Shiv Misal Snacks Center — POS (Point of Sale)

A modern, lightweight, and offline-capable Point of Sale (POS) system built for **Shiv Misal Snacks Center**. This application is designed to handle orders efficiently across multiple platforms (Desktop, Android, and iOS) using Progressive Web App (PWA) technology.

## 🚀 Key Features

- **Multi-Platform Support**: Works seamlessly on Desktop, Android, and iOS.
- **PWA (Progressive Web App)**: Installable on mobile devices with offline capabilities and a native app feel.
- **Real-time Synchronization**: Powered by Firebase Firestore for instant order updates across devices.
- **User Authentication**: Secure login system using Firebase Auth to protect business data.
- **Order Management**: Easily add, track, and manage orders for different categories (Shiv Misal, Chinese, etc.).
- **Excel Export**: Integrated with SheetJS to export order history and sales data to Excel files for accounting.
- **Responsive Design**: Intuitive UI optimized for both touchscreens and desktop use.

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3 (Vanilla), JavaScript (ES6+)
- **Backend/Database**: Firebase Firestore (NoSQL)
- **Authentication**: Firebase Authentication
- **External Libraries**: 
  - [SheetJS](https://sheetjs.com/) (Excel Export)
  - [Google Fonts](https://fonts.google.com/) (Typography)
- **Deployment**: Firebase Hosting

## 📱 Installation (PWA)

Since this is a PWA, you can install it directly from your browser:
1. Open the app URL in Chrome (Android/Desktop) or Safari (iOS).
2. Tap the "Add to Home Screen" or "Install App" button in the browser menu.
3. The app will now appear on your home screen/launcher.

## 📂 Project Structure

- `public/index.html`: Main application interface and Firebase integration logic.
- `public/manifest.json`: PWA configuration for cross-platform installation.
- `public/sw.js`: Service Worker for offline caching and performance.
- `firebase.json`: Hosting configuration for Firebase.

## 🤝 Contribution

This project was developed to streamline the ordering process for small-scale eateries, focusing on speed and simplicity.

---
Developed by **Sejal Chandak**
