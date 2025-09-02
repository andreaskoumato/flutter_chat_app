# chatapp

A cross-platform chat application built with Flutter.

## Features

- User authentication (sign up & login) using Firebase Authentication
- Responsive UI with Material Design
- Platform support: Android, iOS

## Project Structure

```
├── android/         # Android native files & build config
├── ios/             # iOS native files & build config
├── lib/             # Dart source code (main app logic)
│   └── screens/
│       └── auth.dart   # Authentication screen (login/signup)
├── assets/          # App assets (images, etc.)
├── web/             # Web support files (index.html, manifest.json)
├── windows/         # Windows native files & build config
├── macos/           # macOS native files & build config
├── linux/           # Linux native files & build config
├── pubspec.yaml     # Dart/Flutter dependencies and assets
└── README.md        # Project documentation
```

## Dependencies

- [Flutter](https://flutter.dev/) (see `environment` in [pubspec.yaml](pubspec.yaml))
- [firebase_core](https://pub.dev/packages/firebase_core)
- [firebase_auth](https://pub.dev/packages/firebase_auth)
- [cupertino_icons](https://pub.dev/packages/cupertino_icons)
- [flutter_lints](https://pub.dev/packages/flutter_lints) (dev)

## Firebase Setup

- Android: [android/app/google-services.json](android/app/google-services.json)
- iOS: [ios/Runner/GoogleService-Info.plist](ios/Runner/GoogleService-Info.plist)

Make sure you have set up your Firebase project and added the correct configuration files for each platform.

## Getting Started

1. **Install Flutter**  
   Follow the [Flutter installation guide](https://docs.flutter.dev/get-started/install) for your OS.

2. **Install dependencies**
   ```sh
   flutter pub get
   ```

3. **Run the app**
   - Android/iOS:
     ```sh
     flutter run
     ```
   - Web:
     ```sh
     flutter run -d chrome
     ```
   - Windows/macOS/Linux:
     ```sh
     flutter run -d windows   # or macos, linux
     ```

4. **Build for release**
   See [Flutter build documentation](https://docs.flutter.dev/deployment).

## Authentication

The authentication UI is implemented in [`lib/screens/auth.dart`](lib/screens/auth.dart).  
It supports both login and signup using Firebase Authentication.

## Assets

- App icon: `assets/images/chat.png`

## Linting

This project uses the recommended Flutter lints. See [analysis_options.yaml](analysis_options.yaml).

## Notes

- Make sure to configure Firebase for each platform you target.
- For iOS/macOS, open the `Runner.xcworkspace` in Xcode for platform-specific changes.
- For web, update `web/index.html` and `web/manifest.json` as needed.

---

For more information, see the [Flutter documentation](https://docs.flutter.dev/).
