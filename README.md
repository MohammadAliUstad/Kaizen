<div align="center">

<h1>Kaizen</h1>

</div>

---

## Overview

Kaizen is a habit tracker inspired by the Japanese idea of continuous improvement: get a little better every day. Tick off your daily habits, look back at past days, and start each morning with a motivational quote.

Sign in with email or Google and your habits are saved to your account in the cloud.

---

## ✨ Key Features

### Habits
- **Daily Habits:** Mark each habit done for the day.
- **Look Back:** Pick a date to see how you did on past days.
- **Starter Habits:** A set of helpful habits is added the first time you open the app, so you can start right away.

### Motivation
- **Quote of the Day:** A motivational quote on your dashboard.

### Accounts
- **Sign In:** Email and password, or Google.
- **Cloud Storage:** Your habits are saved to your account with Firestore.
- **Profile Menu:** Your account and sign out, from the dashboard.

---

## Technical Architecture

Kaizen follows MVVM with repositories for habits, quotes and the signed-in user.

```text
Language:             Kotlin
UI Framework:         Jetpack Compose (Material 3)
Architecture:         MVVM + Repository pattern
Dependency Injection: Koin
Networking:           Ktor + Kotlinx Serialization
Preferences:          DataStore
Backend Services:     Firebase (Auth, Firestore)
Concurrency:          Kotlin Coroutines & Flow
API:                  FavQs (quotes)
Min / Target SDK:     26 (Android 8.0) / 35
```

### Tech Stack

* **Kotlin** - Modern, concise, and safe programming language.
* **Jetpack Compose** - Declarative UI toolkit for building native Android interfaces.
* **Material 3** - Material Design system for beautiful, accessible UIs.
* **MVVM Architecture** - Separation of concerns for maintainable code.
* **Koin** - Lightweight dependency injection.
* **Ktor** - Fetches the quote of the day.
* **DataStore** - Remembers first-time setup on the device.
* **Firebase** - Email and Google sign-in, and Firestore for your habits.
* **Coil** - Profile pictures.
* **Coroutines & Flow** - Asynchronous programming made simple.

---

## Setup & Installation

### Prerequisites

* Android Studio (latest version recommended)
* JDK 17 or higher
* Android SDK API 26+

### Steps

1. **Clone the Repository**
```bash
git clone https://github.com/MohammadAliUstad/Kaizen.git
cd Kaizen
```

2. **Firebase Configuration**
* Create a project in the [Firebase Console](https://console.firebase.google.com/)
* Download the `google-services.json` file and place it in the `app/` directory, replacing the one there
* In **Authentication**, enable the **Email/Password** and **Google** sign-in providers
* Create a **Cloud Firestore** database

3. **Build & Run**
* Open the project in Android Studio
* Sync Gradle files
* Select your target device/emulator
* Click Run ▶️

---

## 🤝 Contributing

Pull requests are welcome: fork the repo, make your change on a branch, and open a pull request against `master`.

---

## 📄 License

Kaizen is free and open source software, licensed under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`). See [`LICENSE`](LICENSE) for the full text and [`NOTICE.md`](NOTICE.md) for the copyright notice and additional terms.

In short, you may use, study, modify and share the code. If you distribute a modified version, you must release its full source code under the same license and keep the copyright notices.

- **Google libraries:** an additional permission allows the app to be built with Firebase and Google Play services.

### Name and branding

The license covers the code, not the brand. The **Kaizen** name, the **Yugen Tech** name, the logo and the app icon are **not** licensed under the GPL and remain all rights reserved.

If you publish a fork, give it a different name, icon and application ID, and don't present it as an official Kaizen release. You're welcome to describe it as "based on Kaizen" and link back here. See [`NOTICE.md`](NOTICE.md) for details.

### Contributing and licensing

By submitting a pull request, you agree that your contribution is licensed under GPL-3.0-or-later.

---

## 🙏 Credits

- Quotes from [FavQs](https://favqs.com/)

---

## Contact

Found a bug or have an idea? [Open an issue](https://github.com/MohammadAliUstad/Kaizen/issues) or [send an email](mailto:mohammadaliustad@gmail.com).

Kaizen is made by [Mohammad Ali Ustad](https://github.com/MohammadAliUstad) under [Yugen Tech](https://play.google.com/store/apps/developer?id=Yugen+Tech).
