# Hello World Flutter App

A minimal Flutter app that displays "Hello, World!" on the screen.

## Project structure

```
hello_world_flutter/
├── pubspec.yaml
└── lib/
    └── main.dart
```

## How to run it

1. Make sure you have the Flutter SDK installed: https://docs.flutter.dev/get-started/install
2. Create a new Flutter project shell (this gives you the platform folders like android/, ios/, etc.):
   ```
   flutter create hello_world_flutter
   ```
3. Replace the generated `pubspec.yaml` and `lib/main.dart` with the two files from this folder.
4. From inside the project folder, fetch dependencies:
   ```
   flutter pub get
   ```
5. Run the app on a connected device, emulator, or in Chrome:
   ```
   flutter run
   ```

## What it does

Shows a single screen with an app bar titled "My First Flutter App" and the text "Hello, World!" centered on the page.
