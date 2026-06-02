# 📱 Tambang App - Android

Aplikasi mobile Android untuk sistem manajemen operasional pertambangan dengan fitur offline-first dan real-time sync.

## 🎯 Fitur Utama

### Phase 1 ✅
- [x] Login & Autentikasi Firebase + JWT
- [x] Database lokal (Room) dengan sync otomatis
- [x] Input Laporan Kuari
- [x] Input Laporan Crusher
- [x] Offline-first capability

### Phase 2 🔄
- [ ] Input Laporan AMP
- [ ] Input Laporan BBM Solar
- [ ] Manajemen Stok Material
- [ ] PDF Export

### Phase 3 📊
- [ ] Dashboard dengan grafik
- [ ] Real-time notification (FCM)
- [ ] Approval workflow UI
- [ ] Photo capture & upload

## 🛠️ Tech Stack

```
Framework:     Android (Kotlin)
Database:      Room + Datastore
Networking:    Retrofit + OkHttp
Authentication: Firebase + JWT
Async:         Coroutines + Flow
DI:            Hilt
State Mgmt:    ViewModel + StateFlow
UI:            Material Design 3
```

## 📁 Project Structure

```
android/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── kotlin/com/tambang/app/
│   │   │   │   ├── di/              # Dependency Injection (Hilt)
│   │   │   │   ├── data/
│   │   │   │   │   ├── local/       # Room database
│   │   │   │   │   ├── remote/      # API service
│   │   │   │   │   └── repository/  # Data layer
│   │   │   │   ├── ui/
│   │   │   │   │   ├── auth/        # Login screen
│   │   │   │   │   ├── dashboard/   # Dashboard
│   │   │   │   │   ├── kuari/       # Kuari module
│   │   │   │   │   ├── crusher/     # Crusher module
│   │   │   │   │   └── profile/     # Profile
│   │   │   │   ├── service/         # Services
│   │   │   │   ├── util/            # Utilities
│   │   │   │   └── TambangApp.kt    # Application entry point
│   │   │   ├── res/                 # Resources (layouts, drawables, etc)
│   │   │   └── AndroidManifest.xml  # App configuration
│   │   └── test/                    # Unit tests
│   ├── build.gradle                 # App module dependencies
│   └── proguard-rules.pro           # ProGuard rules
│
├── build.gradle                     # Root build configuration
├── settings.gradle                  # Project settings
├── gradle.properties                # Gradle configuration
└── README.md
```

## 🚀 Setup Instructions

### Prerequisites
- Android Studio Electric Eel+
- JDK 11+
- Android SDK 33+
- Firebase project setup

### Installation

1. **Clone & Setup**
```bash
git clone https://github.com/azzahraalfathunnisaalmeera0-code/tambang-app.git
cd tambang-app/android
```

2. **Firebase Setup**
   - Download `google-services.json` dari Firebase Console
   - Letakkan di: `android/app/google-services.json`

3. **Environment Configuration**
```bash
cp app/.env.example app/.env
# Edit .env dengan API URL dan Firebase config
```

4. **Build & Run**
```bash
# Gradle build
./gradlew build

# Run on emulator/device
./gradlew installDebug

# Run tests
./gradlew test
```

## 📡 API Integration

Aplikasi berkomunikasi dengan backend via Retrofit:

```kotlin
// Login
POST /api/v1/auth/login
{
  "email": "operator@tambang.local",
  "password": "password"
}

// Submit Kuari Report
POST /api/v1/kuari/report
{
  "reportDate": "2026-06-02",
  "equipmentName": "Excavator CAT 330",
  "operatorName": "Budi Santoso",
  "workHours": 8.5,
  "ritase": 45,
  "tonnage": 150.5,
  ...
}

// Submit Crusher Report
POST /api/v1/crusher/report
{
  "reportDate": "2026-06-02",
  "abuBatu": 25.5,
  "batu11": 30.2,
  "batu12": 28.0,
  ...
}
```

## 💾 Local Database (Room)

Aplikasi menyimpan data lokal untuk offline capability:

**Tables:**
- users
- kuari_reports
- crusher_reports
- amp_reports
- bbm_reports
- material_stock
- sync_logs

Data otomatis disync ke server saat ada koneksi internet.

## 🔐 Authentication Flow

```
1. User login dengan email & password
2. Backend return JWT access token + refresh token
3. Token disimpan di Datastore (encrypted)
4. Setiap request menambah "Authorization: Bearer <token>" header
5. Token auto-refresh jika expired
6. Logout menghapus token & clear local data
```

## 📦 Offline-First Strategy

1. **Local Storage**: Data tersimpan di Room database
2. **Automatic Sync**: WorkManager sync data saat online
3. **Conflict Resolution**: Server timestamp wins
4. **User Feedback**: Status badge (Synced/Syncing/Failed)

## 🧪 Testing

```bash
# Unit tests
./gradlew test

# Instrumented tests (Android device required)
./gradlew connectedAndroidTest

# Code coverage
./gradlew testDebugUnitTestCoverage
```

## 📈 Performance & Best Practices

- ✅ Coroutines untuk async operations
- ✅ Flow untuk reactive data streams
- ✅ View binding untuk type-safe layouts
- ✅ ViewModel untuk lifecycle-aware data
- ✅ Hilt untuk dependency injection
- ✅ ProGuard untuk production builds

## 🐛 Debugging

**Logs:**
```bash
adb logcat | grep "TambangApp"
```

**Firebase Debugging:**
```bash
adb shell setprop log.tag.FA VERBOSE
```

**Database Inspection:**
```bash
# Use Android Studio Database Inspector
# Right-click project > Open Profiler > Database Inspector
```

## 📝 Build Variants

```gradle
buildTypes {
    debug {
        // Development with full logging
        minifyEnabled false
    }
    release {
        // Production optimized build
        minifyEnabled true
        proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
    }
}
```

## 🚢 Release Checklist

- [ ] Update version code/name
- [ ] Test on multiple devices
- [ ] Verify ProGuard rules
- [ ] Check Firebase config
- [ ] Run tests
- [ ] Build APK/AAB
- [ ] Sign with release keystore
- [ ] Upload to Play Store

## 📞 Support & Contact

Untuk issues atau questions, silakan buka GitHub Issues atau hubungi tim development.

---

**Last Updated**: June 2026  
**Version**: 1.0.0 (Alpha)
