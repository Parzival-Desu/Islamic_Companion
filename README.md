# 🕌 Islamic Companion App

Aplikasi Islamic Companion dengan fitur Qibla Direction dan Prayer Times untuk UTS Pemrograman Mobile 2.

---

## ✨ Features

- ✅ Splash Screen dengan animasi
- ✅ Login & Register System
- ✅ Qibla Direction (Real-time Compass)
- ✅ Prayer Times Calculator
- ✅ Bottom Navigation
- ✅ Dark Mode Toggle
- ✅ About Page dengan Copyright

---

## 🛠️ Tech Stack

- **Flutter** 3.0+
- **flutter_qiblah** - Qibla direction
- **adhan** - Prayer times calculation
- **geolocator** - Location services
- **provider** - State management

---

## 🚀 Quick Start

### 1. Clone & Install
```bash
git clone https://github.com/Parzival-Desu/Islamic_Companion/.git
cd islamic-companion-app
flutter pub get
```

### 2. Run
```bash
flutter run
```

---

## 📁 Project Structure
```
lib/
├── main.dart
├── providers/
│   ├── auth_provider.dart
│   └── theme_provider.dart
└── screens/
    ├── splash_screen.dart
    ├── login_screen.dart
    ├── register_screen.dart
    ├── home_screen.dart
    ├── qibla_screen.dart
    ├── prayer_times_screen.dart
    └── about_screen.dart
```

---

## 🔧 Build APK
```bash
flutter build apk --release
```

APK ada di: `build/app/outputs/flutter-apk/app-release.apk`

---

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| Compass gak jalan | Test di HP real, bukan emulator |
| Location error | Grant permission di Settings |
| Prayer times kosong | Aktifkan GPS & grant permission |
| Gradle error | `flutter clean && flutter pub get` |

---

## 👨‍💻 Developer

**[Rayhan Khadafi]**  
NPM: [23552011002]  
Universitas Teknologi Bandung  
Pemrograman Mobile 2 - TIF RP 23 CID A

**Dosen:** Nova Agustina, S.T., M.Kom.

---

## 📸 Screenshots

<table>
  <tr>
    <td align="center">
      <img src="Screenshots/SplashScreen.jpg" width="250"/><br>
      <sub>Splash Screen</sub>
    </td>
    <td align="center">
      <img src="Screenshots/Login.jpg" width="250"/><br>
      <sub>Login Page</sub>
    </td>
    <td align="center">
      <img src="Screenshots/Register.jpg" width="250"/><br>
      <sub>Register Page</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="Screenshots/Qibla.jpg" width="250"/><br>
      <sub>Qibla Compass</sub>
    </td>
    <td align="center">
      <img src="Screenshots/PrayerTimes.jpg" width="250"/><br>
      <sub>Prayer Times</sub>
    </td>
    <td align="center">
      <img src="Screenshots/About.jpg" width="250"/><br>
      <sub>About Page</sub>
    </td>
  </tr>
</table>

---

## 📄 License

Copyright © 2025 [Rayhan Khadafi]_[23552011002]  
All Rights Reserved

---

**Made with ❤️ for UTS Pemmob 2**