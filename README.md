# Trivex — multi-role delivery management app

Trivex is an Android delivery application built with Kotlin and Jetpack Compose. The codebase contains separate user experiences for drivers, clients and companies, with delivery requests, order assignment, route/map screens, notifications and delivery history. Firebase Authentication and Cloud Firestore are used for account and order-related data.

## Repository contents

- `MainActivity.kt` and `AppNav.kt` — app entry point and navigation.
- `LoginScreen.kt`, `ForgotPasswordScreen.kt`, `AccountStore.kt` — account and sign-in flow.
- `OrderRepository.kt` — Firestore-backed delivery request operations and listeners.
- `DeliveryManager.kt` — delivery workflow state, trip stages, history and notifications.
- `MapScreen.kt` and `Models.kt` — map presentation and delivery/location models.
- Client, driver and company screens — role-specific app experiences.
- `app/build.gradle.kts` — dependencies and Android build configuration.

## Technology stack

Kotlin, Android SDK, Jetpack Compose, Navigation Compose, Firebase Authentication, Cloud Firestore, MapLibre, ZXing

## Run locally

Open the project in Android Studio, sync Gradle and configure the Firebase project required by the app. Add the matching Firebase configuration file and ensure the Firestore database ID/configuration matches `FirebaseFirestoreConfig`. Run the `app` configuration on an Android 10+ device or emulator. Some driver statistics, sample orders and notification content are initialized with local demo data, so not every displayed value should be interpreted as live backend data.

## Project notes

The README describes the implementation visible in the repository. External service configuration, device permissions, and runtime behaviour should be verified in the source and on a configured Android device before deployment.

## Author

Aymen ELYAAKOUBI · [GitHub](https://github.com/Aymen-ELYAAKOUBI)
