# 📚 Study Shield — Android App

A production-ready Android app that **automatically blocks distracting apps** during your study sessions using Accessibility Service.

---

## 🚀 Quick Setup in Android Studio

### Step 1 — Open Project
1. Open Android Studio (Hedgehog or newer)
2. **File → Open** → Select the `StudyShield` folder
3. Wait for Gradle sync to complete

### Step 2 — Set SDK Path
Edit `local.properties` and set your Android SDK path:
```
sdk.dir=/Users/yourname/Library/Android/sdk        # macOS
sdk.dir=C\:\\Users\\yourname\\AppData\\Local\\Android\\Sdk  # Windows
sdk.dir=/home/yourname/Android/Sdk                  # Linux
```

### Step 3 — Build & Run
1. Connect your Android device (API 26+) or create an emulator
2. Click **Run ▶** or press `Shift+F10`

---

## ✅ First Launch — Required Permissions

After installing, grant these permissions for full blocking to work:

| Permission | Where to enable | Required? |
|---|---|---|
| **Accessibility Service** | Settings → Accessibility → Study Shield Blocker → ON | ✅ Critical |
| **Usage Access** | Settings → Apps → Special Access → Usage Access → Study Shield | ✅ Critical |
| **Battery Optimization** | Settings → Battery → Unrestricted → Study Shield | ⚠️ Recommended |
| **Notifications** | Prompted on first launch | Optional |

The **Settings screen** in the app shows the status of all permissions and links directly to each settings page.

---

## 📱 Features

### 🔒 App Blocking
- Accessibility Service detects when a blocked app opens
- Immediately shows fullscreen blocking screen
- Continues working after device reboot
- Works on Android 8.0 – 15 (API 26–35)

### 📅 Study Schedules
- Create multiple schedules (e.g., "Morning Study 6AM–8AM")
- Choose specific days (weekdays, weekends, or custom)
- Toggle schedules on/off instantly
- AlarmManager triggers exactly at start/end times

### 📊 Statistics & Streaks
- Daily study time tracking
- 7-day bar chart (custom Canvas-drawn)
- Streak counter with completion tracking
- Blocked attempt counter

### ⏱ Pomodoro Timer
- 25-min focus / 5-min break (configurable)
- Pause, resume, reset
- Multiple round tracking

### 🔐 PIN Protection
- Optional PIN to prevent disabling the app
- SHA-256 hashed PIN stored in DataStore

### ⚙️ Settings
- Dark mode (persists across sessions)
- Daily study goal slider
- Battery optimization guide
- Full data reset

---

## 🗂️ Project Structure

```
com.studyshield.app/
├── data/
│   ├── database/         # Room DB (entities, DAOs)
│   ├── preferences/      # DataStore preferences
│   └── repository/       # Data repositories
├── service/
│   ├── StudyAccessibilityService.kt   # Core blocker
│   └── StudyForegroundService.kt      # Schedule monitor
├── receiver/
│   ├── BootReceiver.kt   # Auto-start after reboot
│   └── AlarmReceiver.kt  # Schedule start/end triggers
├── ui/
│   ├── blocking/         # Fullscreen block screen
│   ├── dashboard/        # Home screen + Pomodoro
│   ├── apps/             # App selector
│   ├── schedule/         # Schedule manager
│   ├── statistics/       # Stats + weekly chart
│   └── settings/         # Settings screen
└── utils/                # Time, permission, app helpers
```

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| Kotlin | Primary language |
| Room Database | Local data persistence |
| DataStore | Lightweight preferences |
| Accessibility Service | App detection & blocking |
| Navigation Component | Bottom nav + fragments |
| LiveData + ViewModel | MVVM architecture |
| Coroutines | Async operations |
| Material 3 | UI components |
| WorkManager | Reliable background scheduling |

---

## ⚠️ Known Limitations

1. **MIUI / OneUI / ColorOS**: Some OEM Android skins aggressively kill background services. Guide users to enable "Auto-start" for Study Shield in their phone's battery settings.
2. **Android 12+**: Exact alarms require `SCHEDULE_EXACT_ALARM` permission — handled gracefully with fallback.
3. **Accessibility Service**: Some phones label it differently in Settings. Users should search for "Study Shield" in Accessibility settings.

---

## 📦 Building a Release APK

```bash
./gradlew assembleRelease
```

APK will be at: `app/build/outputs/apk/release/app-release.apk`

For Play Store, build a signed AAB:
```bash
./gradlew bundleRelease
```

---

## 📄 License

MIT License — free to use, modify and distribute.
