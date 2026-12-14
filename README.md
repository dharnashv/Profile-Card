# Profile Card App

A responsive profile card mobile application built for **Task 1: Profile Card App: Your First Mobile App**.

## Stack

- **Framework:** Flutter (Dart, Material 3)
- **Packages:** `url_launcher` (for `mailto:` email links and `https://` LinkedIn profile links)

## Implemented Features

- **Profile Card Screen** (`lib/screens/profile_screen.dart`): Displays the profile photo, name, role, short bio, wrapping skill chips, and action buttons for **Email me** and **LinkedIn**.
- **Centralized Theme** (`lib/theme/flutter_theme.dart`): Defines colours (`primary`, `accent`, `ink`, `muted`) and typography (`headlineSmall`, `titleMedium`, `bodyMedium`) in one `AppTheme.light()` configuration.
- **Responsive & Accessible Layout**: Scrollable `LayoutBuilder` + `Wrap` layout verified in both **portrait** and **landscape** orientations and with a **2.0x system font scale**.
- **Android Link Queries** (`android/app/src/main/AndroidManifest.xml`): Configured `<queries>` intents for `mailto` and `https` on Android 11+.

## How to Run (From a Fresh Clone)

1. Ensure [Flutter](https://docs.flutter.dev/get-started/install) is installed and on your `PATH`.
2. Clone the repository and navigate into the Flutter project directory:
   ```bash
   git clone <your-repo-url>
   cd virtualworks-app-development-task-1/profile_card_app
   ```
3. Install dependencies:
   ```bash
   flutter pub get
   ```
4. Run automated checks and tests:
   ```bash
   flutter analyze
   flutter test
   ```
5. Run the app on an emulator, connected phone, or Chrome:
   ```bash
   flutter run
   ```

## Screenshots

Add 2 screenshots captured from your device or emulator (for example, portrait and landscape) to `screenshots/` and link them below before pushing to GitHub:

| Portrait | Landscape |
| --- | --- |
| ![Portrait Screenshot](screenshots/portrait.png) | ![Landscape Screenshot](screenshots/landscape.png) |

## Pre-Submission Checklist

- [x] App builds and runs from a fresh clone by following this `README.md`
- [x] Text stays readable with a larger system font size (tested at `2.0x` text scale in portrait and landscape)
- [x] Screen checked for portrait and landscape layouts
- [x] No API keys or passwords committed in the repository
