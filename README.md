<div align="center">

# 🗺️ GeoFitWARS

**Capture the world. One run at a time.**

[![Platform](https://img.shields.io/badge/platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Node.js](https://img.shields.io/badge/backend-Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org)
[![Firebase](https://img.shields.io/badge/cloud-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)
[![Mapbox](https://img.shields.io/badge/maps-Mapbox-000000?style=for-the-badge&logo=mapbox&logoColor=white)](https://mapbox.com)

> GeoFitWARS is a **location-based Android game** where players capture territory by physically completing running loops.  
> Strap on your shoes — every run is a battle for your city.

</div>

---

## 🎮 How It Works

GeoFitWARS turns your real-world runs into in-game territory captures. Go outside, run a closed loop, and watch the map fill in your color. Other players can contest your zones — so the more you run, the more you hold.

```
🏃 You lace up → 📍 GPS tracks your path → 🔁 Loop detected
     ↓
🛡️ Anti-cheat validates the run → ✅ Run accepted
     ↓
🗺️ Territory captured → ⚡ XP awarded → 🏆 Leaderboard updated
```

---

## ⚙️ Core Features

| Feature | Description |
|---|---|
| 🛰️ **Live GPS Tracking** | A persistent foreground service continuously samples your location, drawing your path in real time with sub-second updates |
| 🗺️ **Mapbox Rendering** | Your route and captured territories are rendered live on an interactive Mapbox map inside Jetpack Compose |
| 🔁 **Loop Detection** | The app detects when your path closes back to the start point — only then is a run eligible for territory capture |
| 🛡️ **Anti-Cheat Engine** | Every run is tested for invalid speed, GPS spoofing, teleport jumps, jitter patterns, and insufficient loop closure before submission |
| 🏰 **Territory Capture** | Accepted loops are sent to the backend which uses PostGIS spatial queries to compute and assign the captured area |
| ⚡ **XP & Rewards** | Completing runs earns XP. The amount scales with loop distance and contested territory difficulty |
| 📡 **Realtime Updates** | Socket.IO pushes live territory changes to all connected players — you can watch the map shift as rivals run |
| 👥 **Social Layer** | Factions, friends list, leaderboards, and player profiles give the game its competitive backbone |

---

## 🧱 Tech Stack

### 📱 Android Client

| Layer | Technology | Role |
|---|---|---|
| UI | Jetpack Compose | Declarative, reactive UI for all screens and map overlays |
| Language | Kotlin | 100% Kotlin codebase with coroutines for async work |
| DI | Hilt | Compile-time dependency injection across the app |
| Networking | Retrofit + OkHttp | Typed REST API client with interceptor-based auth |
| Realtime | Socket.IO Client | Receives live territory events pushed from the server |
| Maps | Mapbox Maps SDK | Custom-styled maps, route rendering, territory polygon overlays |
| Auth/Cloud | Firebase SDK | Authentication, Firestore, and remote config |

### 🖥️ Backend

| Layer | Technology | Role |
|---|---|---|
| Runtime | Node.js + Express | HTTP server handling run submissions and game state |
| Database | PostgreSQL + PostGIS | Spatial storage and territory geometry queries |
| Geo Logic | Turf.js | Server-side loop area calculation and spatial validation |
| Realtime | Socket.IO | Broadcasts territory updates to all connected clients |
| Validation | Firebase Cloud Functions | Serverless run validation support and trigger-based logic |

---

## 🗂️ Project Structure

```
GeoFitWARS/
│
├── 📁 app/                        ← Android client
│   ├── src/main/
│   │   ├── java/                  ← Kotlin source (features, services, DI)
│   │   │   ├── location/          ← Foreground GPS service
│   │   │   ├── map/               ← Mapbox rendering & route drawing
│   │   │   ├── anticheat/         ← Run validation logic
│   │   │   ├── faction/           ← Faction system
│   │   │   ├── leaderboard/       ← Rankings
│   │   │   └── profile/           ← User profile & XP
│   │   └── res/                   ← Layouts, assets, map styles
│   └── google-services.json       ← Firebase config (not committed)
│
├── 📁 GeofitWarsBackend/          ← Node.js game backend
│   ├── routes/                    ← Express route handlers
│   ├── services/                  ← Territory logic, run processing
│   ├── db/                        ← PostgreSQL/PostGIS queries
│   └── socket/                    ← Socket.IO event handlers
│
└── 📁 functions/                  ← Firebase Cloud Functions
    └── src/                       ← Run validation triggers
```

---

## 🛡️ Anti-Cheat Details

The validation pipeline runs on every submitted run — both client-side (for fast feedback) and server-side (for enforcement):

```
Submitted Run
      │
      ├─ ❌ Loop not closed?         → Rejected (start/end too far apart)
      ├─ ❌ Distance too short?       → Rejected (minimum loop size enforced)
      ├─ ❌ Speed too high?           → Rejected (superhuman pace detected)
      ├─ ❌ Teleport jump detected?   → Rejected (sudden GPS displacement)
      ├─ ❌ GPS spoofing signals?     → Rejected (mock provider or signal flags)
      ├─ ❌ Jitter pattern?           → Rejected (stationary noise mimicking movement)
      │
      └─ ✅ All checks pass          → Accepted → Territory + XP awarded
```

---

<div align="center">

*Built for runners. Designed for competition. Powered by real movement.*

</div>
