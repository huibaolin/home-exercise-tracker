# Home Exercise Tracker

**Live Preview:** https://huibaolin.github.io/home-exercise-tracker/

An offline-ready **Progressive Web App (PWA)** for iPhone, iPad, and desktop with animated exercise demos, hands-free energetic Voice Coach, 3 workout levels (`Light · 2 sets`, `Standard · 3 sets`, `Intense · 4 sets`), Elliptical session timer, 7-day activity calendar, local workout log, offline PDF export, and Apple Health sync.

> **Privacy:** All workout logs, weights, reps, and durations are stored **100% locally** on your device (`localStorage`) and are never sent to any server.

---

## Install on iPhone or iPad

1. Open **https://huibaolin.github.io/home-exercise-tracker/** in **Safari** *(must be Safari on iOS/iPadOS)*.
2. Tap the **Share** button (square with an upward arrow).
3. Scroll down and tap **Add to Home Screen** → **Add**.
4. Open **Exercise Tracker** from your Home Screen — it launches full-screen, keeps the screen awake during active workouts, and works completely offline after the first load.

---

## Apple Health Sync (One-Time Setup on iPhone & iPadOS 17+)

The app sends your **actual elapsed workout minutes** to two simple 2-action Apple Shortcuts:

### 1. `Log Strength Workout`
1. Open the **Shortcuts** app → tap **`+`** → rename to **`Log Strength Workout`**.
2. Add **Get Numbers from Input** → tap **`Input`** → choose **`Shortcut Input`** *(if `Shortcut Input` isn't shown, tap **`ⓘ`** → turn **Show in Share Sheet** ON first, then select **`Shortcut Input`**)*.
3. Add **Log Workout** (Apple Health) → pick **`Traditional Strength Training`** → tap **`>`**:
   - **Date:** *(leave blank)*
   - **Duration:** press & hold (or right-click on iPad) → **Select Variable** → **`Numbers`**, unit **`minutes`**
   - **Calories:** `0`

### 2. `Log Elliptical Workout`
1. **Duplicate** `Log Strength Workout` → rename to **`Log Elliptical Workout`**.
2. In **Log Workout**, change the workout type to **`Elliptical`** and set **Distance** to `0`.

*(Ensure **Settings → [Your Name] → iCloud → Health** is ON to sync workouts between iPad and iPhone, and allow Shortcuts to write Workouts when prompted.)*

---

## Hosting / Updating on GitHub Pages

1. Upload the contents of `home_workout_pwa/` (`index.html`, `manifest.json`, `sw.js`, `README.md`, and `icons/`) to the root of your GitHub repository.
2. Enable **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
3. When updating later, upload the new `index.html` and `sw.js` — the bumped cache version updates the installed iPhone/iPad app automatically while preserving your saved history.
