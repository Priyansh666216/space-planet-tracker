# space-planet-tracker
# 🌌 Star & Planet Tracker (v3.0)

A real-time AR-based sky exploration web application that allows users to explore stars, planets, satellites, and exoplanets using device orientation and location.

Inspired by tools like Stellarium, this project brings an interactive space experience directly to the browser using modern full-stack technologies.

---

## 📌 Overview

The Star & Planet Tracker provides a real-time 3D sky map where users can:

* View celestial objects based on their location
* Detect objects in the direction they are pointing
* Explore detailed information about planets and exoplanets
* Track satellites like the ISS live

This project combines astronomy data, real-time APIs, and 3D rendering to create an immersive educational tool.

---

## 🎯 Objectives

* To build an interactive AR-based sky tracking system
* To integrate real-time astronomical data using free APIs
* To provide educational insights about space objects
* To implement full-stack development with real-time features

---

## 🚀 Features

### 🌠 AR Sky View

* Real-time 3D sky rendering using Three.js
* 100,000+ stars with accurate brightness and color
* Live planetary positions using NASA APIs
* Constellation overlays

### 🧭 North-Facing Object Detection (NEW)

* Detects celestial objects when device faces a direction
* Real-time compass-based tracking
* Live banner displaying object names and distances

### 🪐 Exoplanet Tap-to-Info (NEW)

* Click/tap on exoplanets in sky view
* Displays detailed info card including:

  * Mass, radius, temperature
  * Habitability status
  * Discovery details
  * Fun facts

### 🛰️ Satellite & ISS Tracker

* Real-time ISS tracking
* Satellite data using TLE datasets
* Visible pass predictions

### 🚀 Travel Time Calculator

* Calculate travel time to planets and exoplanets
* Supports custom speed inputs
* Includes relativistic calculations

### 🌙 Moon Phase & Eclipse Tracker

* Real-time moon phase updates
* Eclipse prediction system

### 📡 Offline Mode (PWA)

* Works without internet
* Cached star and planet data

---

## 🧠 System Architecture

User → Frontend (React + Three.js) → Backend (Spring Boot) → Database (MySQL) → External APIs

* Frontend handles UI and 3D rendering
* Backend processes astronomy calculations and APIs
* Database stores celestial and user data

---

## 🛠️ Tech Stack

### Frontend

* React 18
* Three.js
* Tailwind CSS
* Framer Motion

### Backend

* Java 17
* Spring Boot 3
* Spring Security (JWT Authentication)

### Database

* MySQL 8

### DevOps & Tools

* Docker & Docker Compose
* GitHub Actions (CI/CD)
* Redis (Caching)
* Swagger (API Documentation)

---

## 🌐 APIs & Data Sources

* NASA JPL Horizons API
* NASA Open API
* NASA Exoplanet Archive
* Open-Notify API (ISS Tracking)
* Celestrak Satellite Data
* Open-Meteo API
* HYG Star Database

---

## 📂 Project Structure

```
/frontend        → React Application
/backend         → Spring Boot Application
/database        → SQL schema & scripts
/docs            → Documentation files
```

---

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/your-username/star-tracker.git
cd star-tracker
```

### 2. Backend Setup

```bash
cd backend
./mvnw spring-boot:run
```

### 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## ▶️ Usage

* Open the app in browser
* Allow location and orientation permissions
* Move your device to explore the sky
* Tap on objects to view details

---

## 👥 Team Members

* Member 1 — Backend & API Development
* Member 2 — Frontend & UI/UX

---

## 📅 Development Timeline

* Week 1-2: Setup & Architecture
* Week 3-4: Backend Development
* Week 5-6: Astronomy Engine
* Week 7-8: 3D Sky View
* Week 9-10: Advanced Features
* Week 11-12: Testing & Deployment

---

## 🧪 Testing

* Backend: JUnit, Mockito
* Frontend: Jest
* Integration testing for APIs

---

## 🔒 Security

* JWT-based authentication
* Secure API endpoints
* Data validation and protection

---

## 🚧 Challenges Faced

* Handling real-time compass accuracy
* Processing astronomical calculations
* Managing API rate limits
* Rendering large datasets efficiently

---

## 🔮 Future Scope

* Mobile app (Android/iOS)
* AI-based constellation detection
* Voice-controlled navigation
* Multiplayer sky exploration

---

## 📸 Screenshots

(Add screenshots of your project here)

---

## 📜 License

This project is for educational purposes only.

---

## 🙌 Acknowledgements

* NASA APIs for astronomical data
* Open-source libraries and tools
* Inspiration from space visualization platforms

---

## 📬 Contact

(Add your GitHub profiles or contact details here)
