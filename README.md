# 🎓 Presidency Campus Navigator

A professional, interactive campus navigation web application designed specifically for **Presidency University**. This single-page application (SPA) helps students explore campus buildings, visualize layouts, track real-time security presence, and engage through a community-driven point system.

---

## 🌟 Key Features

### 🗺️ Interactive Mapping

* **Campus Overview**: Stylized grid layout representing major campus buildings arranged around a central animated plaza.
* **Building Views**: Click on any building to explore detailed internal layouts.
* **Visual Feedback**: Pulse and highlight animations to indicate live activity and points of interest.

### 🛡️ Real-Time Intelligence

* **Security Guard Tracking**: Students can drop "Guard" pins to notify others about security presence.
* **Community Reports**: Share real-time updates such as crowded canteens, free library spots, or charging station availability.
* **Live Activity Feed**: A dynamic feed displaying recent campus events and reports.
* **Live Chat**: Built-in real-time chat allowing students to communicate instantly within the campus platform.

### 🏆 Gamification

* **Points System**: Earn points by contributing accurate and helpful campus data.
* **Leaderboard**: Weekly rankings of top contributors.
* **Ranks**: Progress from *Newbie* to *Campus Legend* based on participation.

### 🎨 Modern UI/UX

* **Professional Design**: Clean, modern interface inspired by premium dashboards.
* **Smooth Animations**: Powered by GSAP for transitions, scroll effects, and micro-interactions.
* **Responsive Layout**: Optimized for both mobile and desktop screens.

---

## 🛠️ Tech Stack

* **Frontend**: React + Vite
* **Styling**: Tailwind CSS
* **Animations**: GSAP (GreenSock)
* **Routing**: React Router
* **Real-Time**: Socket.IO (Live chat & updates)
* **Build Tool**: Vite

> ⚠️ Note: Real-time features like chat require a running backend server.

---

## 🚀 Getting Started

### Prerequisites

* Node.js (v18 or later recommended)
* npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/noshinck/live-campus-navigator.git

# Navigate to the project directory
cd live-campus-navigator

# Install dependencies
npm install
```

### Run Locally

```bash
npm run dev
```

The app will be available at:

```
http://localhost:5173
```

---

## 🌍 Deployment (GitHub Pages)

This project can be deployed using **GitHub Pages**:

```bash
npm run deploy
```

Live URL:

```
https://noshinck.github.io/live-campus-navigator/
```

---

## 📂 Project Structure

```
client/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── hooks/
│   ├── pages/
│   ├── services/
│   ├── App.jsx
│   └── main.jsx
├── index.html
├── package.json
├── tailwind.config.js
└── vite.config.js
```

---

## 📖 Usage Guide

1. **Launch the App** – Open the deployed or local URL.
2. **Explore Campus** – Navigate through buildings using the interactive map.
3. **Drop Pins** – Report guards, facilities, or crowd levels.
4. **Earn Points** – Contribute updates to climb the leaderboard.

---

## 🔮 Future Enhancements

* [ ] Turn-by-turn pathfinding and navigation
* [ ] Backend integration (Firebase / Supabase)
* [ ] Global real-time data sync
* [ ] 3D campus models (Three.js)
* [ ] Class schedule and timetable integration

---

## 📜 License

This project is for educational and demonstration purposes. Feel free to fork and improve.

---

**Presidency Campus Navigator** — *Navigate Smarter.*
