# 🌱 UrbanRoots

**An Android app that helps city dwellers grow food in small spaces.** UrbanRoots recommends crops that suit limited spaces, schedules planting and watering reminders, and gives urban growers a community to share progress and tips.

## ✨ Features

- **Crop discovery:** browse and search crops suited to balconies, rooftops and small gardens, with detailed growing guides
- **My crops:** add the crops you're growing and track each one's progress
- **Care calendar:** schedule watering, fertilising and other care tasks on a calendar
- **Reminders:** push notifications for upcoming care tasks via Firebase Cloud Messaging
- **Community:** share posts, comment on other growers' updates and view their profiles
- **Accounts:** sign-up, login and editable user profiles with Firebase Authentication
- **Admin panel:** a dedicated admin area for managing the app

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| Language | Java 11 |
| UI | Android Jetpack Navigation, Material Components, RecyclerView, CardView, ConstraintLayout |
| Backend | Firebase Authentication, Cloud Firestore, Cloud Storage, Cloud Messaging |
| Other | Google Play Services Location, OkHttp |
| Target | Android 7.0+ (minSdk 24), targetSdk 36 |

## 🏗️ Project structure

```
app/src/main/java/com/example/urbanroots/
├── MainActivity.java              # Single-activity host for navigation
├── *Fragment.java                 # Screens: Login, Dashboard, FindCrops, CropDetails, Calendar, Community, Profile, Admin...
├── Crop, CareTask, Post, Comment  # Data models
├── *Adapter.java                  # RecyclerView adapters
└── MyFirebaseMessagingService.java  # Push-notification handling
```

## 🚀 Getting started

1. Clone the repository and open it in **Android Studio**.
2. Create a Firebase project and add an Android app with the package name `com.example.urbanroots`.
3. Download your own `google-services.json` and place it in `app/`.
4. Enable Authentication (Email/Password), Firestore, Storage and Cloud Messaging in the Firebase console.
5. Sync Gradle and run the app on an emulator or device (Android 7.0+).

## 📄 License

Released under the [MIT License](LICENSE).
