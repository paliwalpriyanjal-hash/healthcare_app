# 🏥 MediCore AI — Intelligent Healthcare Android App

**MediCore AI** is a production-ready, API-driven healthcare mobile application built using **Kotlin + Jetpack Compose**, designed to deliver intelligent medical assistance, emergency response, and seamless appointment management.

---

## 🚀 Overview

MediCore AI follows a **clean architecture + MVVM pattern** where all intelligence is powered by backend APIs (ML as a service).
The app focuses on delivering a **trustworthy, responsive, and clinically intuitive user experience** for patients, doctors, hospitals, and administrators.

---

## 🎯 Key Features

### 👤 User Module

* AI-powered symptom diagnosis (API-based)
* Emergency reporting with image upload & live location
* Nearby hospital discovery with real-time data
* Multi-step appointment booking system
* Health history & appointment tracking

### 🚨 Emergency System

* Upload images + description + location
* Risk classification (LOW / MEDIUM / HIGH)
* Automatic hospital assignment
* Real-time alerts & simulated FCM notifications

### 🧠 Diagnosis Engine

* Symptom + image-based analysis via API
* Risk percentage & severity classification
* Smart hospital recommendations
* Clinical explanation with disclaimer

### 📅 Appointment System

* Location-based hospital search
* Doctor selection with availability slots
* Calendar-based booking flow
* Appointment lifecycle management

### 🏥 Hospital Dashboard

* Real-time emergency alerts
* Patient request handling
* Ambulance dispatch system
* Doctor & profile management

### 👨‍⚕️ Doctor Dashboard

* Appointment request handling
* Weekly schedule management
* Patient interaction & completion tracking

### ⚙️ Admin Panel

* Full CRUD for Users, Doctors, Hospitals
* Appointment & emergency monitoring
* Analytics dashboard with insights

---

## 🏗️ Tech Stack

* **Language:** Kotlin
* **UI:** Jetpack Compose (Material 3)
* **Architecture:** Clean Architecture + MVVM
* **State Management:** StateFlow
* **Dependency Injection:** Hilt
* **Networking:** Retrofit + OkHttp
* **Image Loading:** Coil
* **Maps & Location:** Google Maps SDK + Fused Location
* **Notifications:** Firebase Cloud Messaging (FCM)
* **Local Storage:** DataStore

---

## 🧩 Architecture

```
Presentation (Compose UI + ViewModels)
        ↓
Domain (UseCases + Models)
        ↓
Data (Repository + API + Local Storage)
```

---

## 🔐 Authentication

* Role-based login system
* Supports: **User | Doctor | Hospital | Admin**
* Secure token-based session management
* Social login (Google / Apple / Microsoft)

---

## 🌐 API-First Approach

All intelligent features rely on backend APIs:

* `/diagnosis/analyze`
* `/emergency/report`
* `/appointments`
* `/hospitals/nearby`
* `/auth/*`

> ⚠️ No ML models are embedded in the app. All AI processing is handled externally.

---

## 🎨 Design Philosophy

* Clean, modern, and clinically trustworthy UI
* Material 3 design system
* Role-based UX personalization
* Smooth animations & state-driven UI
* Fully responsive with dark mode support

---

## 🔄 App Flow

```
Login → Role Detection → Dashboard
        ↓
Feature Access (Diagnose / Emergency / Booking)
        ↓
API Communication → Response Rendering
```

---

## 📌 Highlights

* 💡 Real-world healthcare use case
* ⚡ API-driven intelligent system
* 🔒 Secure & scalable architecture
* 🧠 AI-ready backend integration
* 📱 Production-grade UI/UX

---

## 🚫 Constraints

* No local ML models
* No hardcoded secrets
* No blocking UI thread
* 100% Jetpack Compose

---

## 🏁 Status

🚧 In Development (Production-ready architecture)

---

## 👨‍💻 Author

**Priyanjal Paliwal**
BTech Student | Aspiring Tech Entrepreneur

---
