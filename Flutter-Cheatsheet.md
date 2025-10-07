# Flutter Notes

> Meta-description summary goes here

Code with Andrea
- https://codewithandrea.com/articles/vscode-shortcuts-extensions-settings-flutter-development/

Very Good Analysis
- https://pub.dev/packages/very_good_analysis

Harrison Pope says

> Your Flutter journey should begin with the Google-provided well-written up-to-date documentation. To install Dart and Flutter, visit <https://docs.flutter.dev/get-started/install> and read the section for your operating system. Then:
>
> -   On <https://dart.dev/>:
>   -   Read the entire [Dart Language Tour](https://dart.dev/language/).
>   -   Skim the [Core Libraries](https://dart.dev/guides/libraries/).
>   -   Do the [Dart Codelabs](https://dart.dev/codelabs/).
> -   On <https://flutter.dev/>:
>   -   Read the overview material.
>   -   Do the [Flutter Codelabs](https://docs.flutter.dev/codelabs/).
>   -   Skim the [Cookbook](https://docs.flutter.dev/cookbook/).
>
> Flutter changes fast, with releases happening almost monthly. Because of this we recommend you use caution when looking at content that is more than 6 months old as it may no longer be accurate/current. Here are some list of videos, courses and books that are curated by Flutter:
> -   <https://docs.flutter.dev/resources/videos>
> -   <https://docs.flutter.dev/resources/books>


```
# Web
flutter build web --wasm

# iOS
flutter build ios

# Android
flutter build apk  # For a single APK
flutter build appbundle  # For an app bundle (recommended for Google Play)

# macOS
flutter build macos

# Windows
flutter build windows

# Linux
flutter build linux
```

Tooling
- Xcode
- Android Studio / Android SDK
  - commandline tools
    - Settings => Language & Frameworks => Android SDK => SDK Tools => Android SDK Command-line Tools
- Chromium
- cmd + . => wrap in widget
- ctrl + space => show constructor

New Project
- Flutter, Dart, CoPilot
- Choose Flutter AGAIN

Project Anatomy
- Project
- Plugin
  - cross-platform module, platform-specific bits
  - bi-directional messaging system
- Package
  - The thing that contains code that installs
  - Pure dart / flutter
- pub.dev Package
  - Maybe platform, maybe Flutter
- Module
  - pre-built binary
  - embed / "Add to App"

Widget
- App
- Stateless
- Stateful
- Constraints
  - https://docs.flutter.dev/ui/layout/constraints
- Theme
  - https://rydmike.com/flexcolorscheme/themesplayground-latest/
- Architecture
  - https://docs.flutter.dev/app-architecture/case-study
  - https://engineering.verygood.ventures/architecture/
  - https://docs.flutter.dev/cookbook/design/tabs

Generated code to commit
- android, ios, web, linux, windows, etc
- lib (the code)

Splash screen is native
- https://pub.dev/packages/flutter_native_splash

Bloc
Streams
- Producer
- Consumer

Responsive
