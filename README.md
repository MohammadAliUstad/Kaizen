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

## 📱 Screenshots

<p align="center">
  <img src="Screenshots/IMG_0336.JPG" alt="Kaizen screenshot" width="32.6%"/>
  <img src="Screenshots/IMG_0338.JPG" alt="Kaizen screenshot" width="32.6%"/>
  <img src="Screenshots/IMG_0340.JPG" alt="Kaizen screenshot" width="32.6%"/>
</p>

<p align="center">
  <img src="Screenshots/IMG_0342.JPG" alt="Kaizen screenshot" width="32.6%"/>
  <img src="Screenshots/IMG_0344.JPG" alt="Kaizen screenshot" width="32.6%"/>
</p>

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

No license has been chosen for Kaizen yet, so all rights are reserved for now.

---

## 🙏 Credits

- Quotes from [FavQs](https://favqs.com/)

---

## Contact

Found a bug or have an idea? [Open an issue](https://github.com/MohammadAliUstad/Kaizen/issues) or [send an email](mailto:mohammadaliustad@gmail.com).

Kaizen is made by [Mohammad Ali Ustad](https://github.com/MohammadAliUstad) under [Yugen Tech](https://play.google.com/store/apps/developer?id=Yugen+Tech).
