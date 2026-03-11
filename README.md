## GeoFitWARS

GeoFitWARS is a location-based Android game where players capture territory by physically completing running loops. The app tracks GPS movement in real time, renders the route on Mapbox, validates the run with anti-cheat checks, and awards territory/XP when a loop is accepted by the backend.

### What it does

- Tracks live runs with a foreground location service
- Draws the player path and run state in a Jetpack Compose UI
- Uses Mapbox for live map rendering
- Validates loop distance, closure, speed, teleport jumps, spoofed GPS, and jitter patterns
- Submits completed runs to a backend for territory capture and XP rewards
- Receives real-time territory updates over Socket.IO
- Includes faction, leaderboard, friends, and profile views

### Tech stack

- Kotlin + Jetpack Compose
- Hilt for dependency injection
- Retrofit + OkHttp for REST APIs
- Socket.IO for realtime events
- Firebase services and Cloud Functions
- Mapbox Maps SDK
- Node.js backend with Express, PostgreSQL/PostGIS, Turf.js, and Socket.IO

### Project structure

- `app/` Android client
- `GeofitWarsBackend/` Node/Express realtime game backend
- `functions/` Firebase Cloud Functions for run validation support

### Local setup

1. Use JDK 17 and Android Studio with the Android SDK installed.
2. Add the required secrets:
   - `MAPBOX_ACCESS_TOKEN`
   - `MAPBOX_DOWNLOAD_TOKEN`
3. Make sure `app/google-services.json` is present for Firebase.
4. Start the backend in `GeofitWarsBackend/` on `http://10.0.2.2:5000` for the Android emulator.
5. Build the Android app with:

```bash
./gradlew assembleDebug
```
