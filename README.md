# movie_app

Movie App - Route Graduation Project.

A Flutter movie discovery app with onboarding, email/Google authentication, a
YTS-backed home and browse experience, search, movie details, a watch list, and
editable profiles stored in Cloud Firestore.

The project is public on GitHub:
<https://github.com/LeftanicIO/movie_app-main>

> The source lives on the `main` branch. If GitHub ever appears to show an empty
> repository, check that the branch selector says **main** and that you are
> signed in to the account that can view the link.

## Features

- Onboarding, login, registration, and password reset with English/Arabic
  localization and RTL support.
- Home hero carousel and "Popular" row backed by the YTS API.
- Browse by genre, debounced search, movie details, and recommendations.
- Firebase Authentication (email/password and Google) plus Cloud Firestore
  profile and watch-list storage.
- Responsive layouts for small phones, tablets, and landscape, including
  bounded system text scaling.

## Requirements

- Flutter 3.47 or newer (Dart 3.12 or newer).
  Run `flutter --version` to check.
- Android Studio / Android SDK for Android builds.
- Xcode and CocoaPods on macOS for iOS builds.
- An internet connection for the YTS API and Firebase.

The app currently ships Android and iOS platform folders. Web, Windows, macOS,
and Linux runners are not configured.

## Run on Android (recommended)

1. Clone the repository and enter it:

   ```sh
   git clone https://github.com/LeftanicIO/movie_app-main.git
   cd movie_app-main
   ```

2. Install dependencies:

   ```sh
   flutter pub get
   ```

3. Connect an Android phone with USB debugging enabled, or start an emulator,
   then verify Flutter can see it:

   ```sh
   flutter devices
   ```

4. Build and run:

   ```sh
   flutter run
   ```

   To produce an installable debug APK instead:

   ```sh
   flutter build apk --debug
   ```

   The APK is written to `build/app/outputs/flutter-apk/app-debug.apk`. Copy it
   to the phone and install it, or use `adb install -r` with the path above.

If the Gradle build complains about a stale Kotlin incremental cache, run
`flutter clean`, then `flutter pub get`, then build again. The Gradle wrapper is
committed, so a fresh clone does not need a separate wrapper download step.

Kotlin incremental compilation is disabled in `android/gradle.properties`. This
avoids a Windows-only Kotlin bug where the project and the Pub cache live on
different drives and the build fails with
`this and base files have different roots`. Builds are slightly slower, but
they work from any drive.

## Run on iOS

iOS builds require macOS with Xcode and CocoaPods installed.

```sh
flutter pub get
cd ios
pod install
cd ..
flutter run
```

The deployment target is iOS 15.0. Open `ios/Runner.xcworkspace` (not the
`.xcodeproj`) in Xcode when building manually.

## Firebase configuration

The graduation project uses the Firebase project `movie-app-graduation`. The
client configuration files are committed so the app can start immediately:

- `lib/firebase_options.dart`
- `android/app/google-services.json`
- `ios/Runner/GoogleService-Info.plist`

These files contain public client identifiers, not service-account secrets.
Firestore access is restricted by `firestore.rules`; deploy the rules with:

```sh
firebase deploy --only firestore:rules
```

Email/password registration works out of the box. Google Sign-In on Android
requires the signing certificate's SHA-1/SHA-256 fingerprint to be registered
for `com.example.movie_app` in the Firebase console. A debug build signed with a
different machine key will otherwise fail with
`UNREGISTERED_ON_API_CONSOLE`.

### Shared Android development signing

The Android debug build supports an optional shared **development-only**
certificate. This lets approved teammates and mentors use one Firebase Android
OAuth identity for Google Sign-In. It is separate from production/release
signing and its secret files are intentionally excluded from Git.

When `android/development-signing.properties` is absent, Gradle keeps Flutter's
standard per-machine debug signing configuration. This makes the shared setup
optional and preserves the normal fallback for contributors who do not need
Google Sign-In.

#### Create the shared certificate once

Only the designated project owner should run:

```sh
./tool/create_android_development_keystore.sh
```

The script creates these ignored files, generates strong random credentials,
and prints only the certificate fingerprints:

- `android/keystores/movie-app-development.jks`
- `android/development-signing.properties`

Do not run the script independently on every machine. Each run creates a
different certificate and therefore different Firebase fingerprints. Store the
two generated files together in the team's password manager or another
encrypted file-sharing channel. Never send their contents in chat, email, an
issue, or a pull request.

#### Configure a teammate or mentor machine

1. Clone the repository and check out `main`.
2. Obtain the two shared files from the project owner through the approved
   encrypted channel.
3. Place them at the exact paths listed above. The properties file refers to the
   keystore using `keystores/movie-app-development.jks`.
4. Restrict local access where supported:

   ```sh
   chmod 600 android/development-signing.properties \
     android/keystores/movie-app-development.jks
   ```

5. Build or run the debug application normally. Gradle detects the local
   properties file and signs debug builds with the shared certificate.

To inspect the certificate without putting a password in shell history, run the
following command and enter the shared store password when prompted:

```sh
keytool -list -v \
  -alias movie-app-development \
  -keystore android/keystores/movie-app-development.jks
```

The shared SHA-1 and SHA-256 fingerprints must be registered on the Android app
(`com.example.movie_app`) in the Firebase project. After registration, download
the refreshed `google-services.json` and replace `android/app/google-services.json`
in a reviewed change. No teammate-specific fingerprint is needed while everyone
uses this exact shared keystore.

This development certificate must never be reused for Play Store or other
production signing.

## Verification

Run these before handing the project over:

```sh
flutter analyze
flutter test
flutter build apk --debug
```

`flutter test` includes responsive widget coverage for compact phones, tablets,
landscape layouts, and increased text scale.

## Performance and responsive layout

- `AppLayout` provides shared, clamped scaling for the 430px Figma frames and
  reserves space for system gesture insets.
- Main tabs are created on first visit and retained afterwards. Hidden tabs
  disable tickers so the Home carousel does not animate off-screen.
- Home, Explore, and Search support responsive content padding; Home and
  Explore also support pull-to-refresh.
- YTS list, details, and suggestion results use a short in-memory cache to
  avoid duplicate requests during tab switches and movie-detail revisits.
- Poster decoding is capped to the rendered width to reduce memory pressure.
- System text scaling is bounded to keep fixed-frame layouts readable without
  disabling accessibility scaling.

Responsive widget coverage lives in
`test/responsive/screens_responsive_test.dart` and exercises compact phones,
tablets, landscape layouts, and increased text scale.

## Home screen implementation notes

The Home tab follows Figma `Movies (Copy)`, frame `47:1248`.

- `HomeHero` is 640 design pixels tall (plus the system top inset). Its
  background (`home_bg.png`) and bottom-black / top-clear gradient are drawn
  full-bleed, behind the status bar.
- The carousel and `Group 7.png` overlay live inside `HomeHero`'s `SafeArea`, so
  they clear the notch/camera hole. `Group 7.png` is placed at its native
  `354 x 632` design size and already contains the hero typography and button;
  no duplicate `Text`/`FilledButton` is drawn over it.
- `HomeCarousel` uses `carousel_slider` with an infinite, auto-playing slider.
  Carousel images use `BoxFit.fill` so they fill their cards without being
  cropped. Page dots are driven by a `ValueNotifier` so changing the active dot
  does not rebuild (and reset) `CarouselSlider`.
- Each Home component lives in its own file under
  `lib/features/home/presentation/widgets/`.

## Explore screen notes

The Explore tab follows Figma `Movies (Copy)`, frame `50:462` ("Browse").

- The four top genre buttons mirror the Figma groups `Group 9`-`Group 12`
  (`Action`, `Adventure`, `Animation`, `Biography`). They are horizontally
  scrollable and filter the YTS-backed grid.
- The 2 x 2 card grid mirrors the six poster groups in the frame. Each card uses
  keyed slots: `explore_movie_slot_<index>` for the whole card and
  `explore_rating_slot_<index>` for the rating badge.
- Loading, empty, and error states are handled inline.

## Project structure

Every folder under `lib/` contains real Dart source code. There are no
placeholder `.gitkeep` files and no empty scaffolding folders.

```text
lib/
  main.dart                     app entry point and Firebase bootstrap
  firebase_options.dart         generated Firebase client configuration
  app/
    app.dart                    root MovieApp widget
    router/app_router.dart      go_router routes and auth redirects
    shell/main_shell.dart       bottom navigation and tab retention
  core/
    constants/app_assets.dart   asset paths
    layout/app_layout.dart      responsive scaling helpers
    localization/               locale controller, scope, and storage
    network/yts_api_client.dart Dio client for the YTS API
    theme/                      colors, text styles, and ThemeData
    widgets/app_bottom_navigation_bar.dart
  features/
    onboarding/                 onboarding screen and page indicator
    authentication/             data, domain, and presentation layers
    home/                       Home tab screen and hero/carousel widgets
    explore/                    genre browsing screen and cards
    search/                     debounced movie search screen
    movies/                     shared YTS data/domain layer, details screen
    profile/                    Firestore profile data/domain/presentation
    watchlist/                  Firestore watchlist data/domain/presentation
  l10n/                         English/Arabic ARB files and generated classes
assets/                         images, icons, and Inter font files
test/                           unit, widget, and responsive tests
tool/                           development signing helper
```

`lib/features/movies/` is the shared data/domain layer for movie content. The
Home, Explore, Search, and Details screens are presentation features that reuse
it, which is why those folders contain presentation code rather than duplicate
`data/` and `domain/` layers.

### Where each feature starts

| Feature | Entry point |
| --- | --- |
| App startup | `lib/main.dart` |
| Routing | `lib/app/router/app_router.dart` |
| Bottom tabs | `lib/app/shell/main_shell.dart` |
| Onboarding | `lib/features/onboarding/presentation/screens/onboarding_screen.dart` |
| Login / register | `lib/features/authentication/presentation/screens/login_screen.dart` |
| Home | `lib/features/home/presentation/screens/home_screen.dart` |
| Explore | `lib/features/explore/presentation/screens/explore_screen.dart` |
| Search | `lib/features/search/presentation/screens/search_screen.dart` |
| Movie details | `lib/features/movies/presentation/screens/movie_details_screen.dart` |
| Profile | `lib/features/profile/presentation/screens/profile_screen.dart` |
| Watchlist | `lib/features/watchlist/presentation/providers/watchlist_controller.dart` |

At the time of writing the app tracks 102 Dart files and roughly 8,700 lines of
Dart under `lib/`. Use `git ls-files lib | wc -l` after cloning to confirm the
source was checked out.

## Demo media

The `Demo/` folder contains the original screen recording and Firebase console
screenshots used during development. The recording is large; GitHub may take a
moment to render the folder, but it does not affect the app source or build.
