# Rebrand report — Harmony Music → Music Player

> **Status:** This is the pre-change analysis. The rebrand has since been applied in the initial rebrand commit. The tables below describe the original state and are kept as a reference.

The analysis was performed read-only. A build could not be run on this machine because `flutter`, `dart`, `java`, `adb`, and `sdkmanager` are not on `PATH`, and the default Android SDK location is absent. This is a static analysis report.

---

## 1. App name — exact files and lines

### Most important distinction

`pubspec.yaml` line 1 is:

```yaml
name: harmonymusic
```

That is the **Dart package name**, not the launcher label. Changing it would require updating **31 Dart files** that import `package:harmonymusic/...`. For a personal rebrand, **leave it as `harmonymusic`** unless you want a full package rename.

Likewise, keep `applicationId` and `namespace` as `com.anandnet.harmonymusic` unless you have a specific reason to change them (see “Package identity” below).

---

### A. Change these for the user-visible name

| Platform | File | Line | Current | Change to |
|---|---|---:|---|---|
| Android launcher | `android/app/src/main/AndroidManifest.xml` | 4 | `android:label="Harmony Music"` | `android:label="Music Player"` |
| iOS home-screen name | `ios/Runner/Info.plist` | 8 | `<string>Harmonymusic</string>` | `<string>Music Player</string>` |
| iOS bundle name | `ios/Runner/Info.plist` | 16 | `<string>harmonymusic</string>` | `<string>Music Player</string>` |
| In-app title | `lib/main.dart` | 46 | `title: 'Harmony Music'` | `title: 'Music Player'` |
| Settings/About title | `lib/ui/screens/Settings/settings_screen.dart` | 683 | `"Harmony Music"` | `"Music Player"` |
| Android notification channel | `lib/services/audio_handler.dart` | 40 | `'Harmony Music Notification'` | `'Music Player Notification'` |
| Desktop media title | `lib/services/audio_handler.dart` | 72 | `JustAudioMediaKit.title = 'Harmony music'` | `'Music Player'` |

If you build Windows, Linux, macOS, or web, also change these:

| Platform | File | Lines | What to change |
|---|---|---:|---|
| Windows window title | `windows/runner/main.cpp` | 30 | `L"Harmony Music"` → `L"Music Player"` |
| Windows EXE metadata | `windows/runner/Runner.rc` | 93, 98 | `FileDescription` and `ProductName` → `Music Player` |
| Windows installer | `windows/packaging/exe/inno_setup.iss` | 4, 34, 35, 38 | `AppName`, shortcut names, launch description |
| Windows package config | `windows/packaging/exe/make_config.yaml` | 4 | `display_name: Harmony Music` → `Music Player` |
| Linux window title | `linux/my_application.cc` | 63, 67 | `"harmonymusic"` → `"Music Player"` |
| Linux Debian package | `linux/packaging/deb/make_config.yaml` | 1 | `display_name` |
| Linux RPM package | `linux/packaging/rpm/make_config.yaml` | 13 | `display_name` |
| Linux AppImage | `linux/packaging/appimage/make_config.yaml` | 1 | `display_name` |
| macOS app name | `macos/Runner/Configs/AppInfo.xcconfig` | 8 | `PRODUCT_NAME = harmonymusic` → `Music Player` |
| Web manifest | `web/manifest.json` | 2, 3 | `name` and `short_name` |
| Web page title | `web/index.html` | 26, 32 | `apple-mobile-web-app-title` and `<title>` |
| Play Store metadata | `fastlane/metadata/android/en-US/title.txt` | 1 | `Harmony Music` → `Music Player` |

> macOS note: if you change `PRODUCT_NAME` in `AppInfo.xcconfig`, also check the product references in `macos/Runner.xcodeproj/xcshareddata/xcschemes/Runner.xcscheme` lines 18, 34, 68, 85 and `macos/Runner.xcodeproj/project.pbxproj` lines 70, 147, 252. Otherwise the Xcode scheme may still look for `harmonymusic.app`.

---

### B. Optional brand/URL/log references

These are not the launcher name, but still say “Harmony”:

| File | Lines | Notes |
|---|---|---:|
| `lib/utils/helper.dart` | 8, 13, 18 | Log tags `"Harmony Music"` |
| `lib/utils/helper.dart` | 167 | GitHub update-check API URL |
| `lib/ui/screens/Settings/settings_screen.dart` | 60, 672 | GitHub/release URLs |
| `lib/ui/widgets/new_version_dialog.dart` | 33 | Update-dialog URL |
| `lib/models/playlist.dart` | 40 | Remote playlist-placeholder URL |
| `lib/ui/screens/Playlist/playlist_screen_controller.dart` | 560, 602, 604, 606 | Download folder name `HarmonyMusic` |
| `localization/pl.json` | 71 | Polish “about” text: `"O Harmony Music"` |
| `lib/utils/get_localization.dart` | 6560 | Generated copy of the Polish string |
| `.vscode/launch.json` | 8, 16, 25 | VS Code launch configuration names |
| `.github/workflows/win_exe.yml` | 85 | Windows artifact name |
| `README.md`, `CLOSE_SEARCH_ISSUES.md`, `.github/*` | various | Documentation/scripts only |

**Localization caveat:** `lib/utils/get_localization.dart` is auto-generated. Do not edit line 6560 directly. Edit `localization/pl.json` line 71, then run:

```bash
dart localization/generator.dart
```

That is the same step the CI workflow uses.

---

### C. Do NOT change unless doing a full package rename

These are package/identity references, not display strings:

| File | Lines | Why |
|---|---:|---|
| `pubspec.yaml` | 1 | Dart package name `harmonymusic`; 31 files import it |
| `android/app/build.gradle` | 61 | `namespace 'com.anandnet.harmonymusic'` |
| `android/app/src/main/kotlin/.../MainActivity.kt` | 1 | Kotlin package |
| `android/app/src/main/kotlin/.../Equalizer.kt` | 1 | Kotlin package |
| `android/app/src/main/kotlin/.../SDKInt.kt` | 1 | Kotlin package |
| `jnigen.yaml` | 12–13 | JNI class names |
| `lib/native_bindings/andrid_utils.dart` | many | Hardcoded `com/anandnet/harmonymusic/...` JNI lookup strings |
| `ios/Runner.xcodeproj/project.pbxproj` | 477, 494, 512, 528, 655, 677 | iOS bundle identifiers |
| `macos/Runner/Configs/AppInfo.xcconfig` | 11 | macOS bundle identifier |
| `windows/CMakeLists.txt` | 3, 7 | Windows project/binary name `harmonymusic` |
| `linux/CMakeLists.txt` | 7, 10 | Linux binary/application ID |

Changing the Android **namespace** is the dangerous one: the JNI code looks up `com.anandnet.harmonymusic.Equalizer` and `SDKInt`. If you change the namespace, you must move the Kotlin package folders, update `jnigen.yaml`, regenerate `lib/native_bindings/andrid_utils.dart`, and update all references. For a personal rebrand, don’t do it.

---

### D. If you want to install it alongside the official Harmony Music app

Keeping the same `applicationId` means Android treats it as the same app. If the official app is installed, your build will fail to install due to a signature mismatch.

For side-by-side installation, change only the app identity fields, not the namespace:

- Android: `android/app/build.gradle` line 45 `applicationId` → e.g. `com.yourname.musicplayer`
- iOS: `ios/Runner.xcodeproj/project.pbxproj` lines 477, 655, 677 → your own bundle ID
- macOS: `macos/Runner/Configs/AppInfo.xcconfig` line 11 → your own bundle ID

You can change `applicationId` without changing `namespace`, so JNI continues to work. You do **not** need to move the Kotlin files for an `applicationId`-only change.

---

## 2. Logo / icon setup

### Is `flutter_launcher_icons` already in `pubspec.yaml`?

**No.** It is not in `pubspec.yaml` and not in `pubspec.lock`. `flutter_native_splash` is also absent. All icons are checked-in manually.

### Current icon files

| Platform | Current setup |
|---|---|
| Android legacy | `android/app/src/main/res/mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher.png` — 48, 72, 96, 144, 192 px |
| Android adaptive | `mipmap-anydpi-v26/ic_launcher.xml` references `ic_launcher_background`, `ic_launcher_foreground`, `ic_launcher_monochrome`; PNGs are 108, 162, 216, 324, 432 px |
| Android splash | `drawable/animated_splash_icon.xml` — a teal `#00C5C5` equalizer-bar vector, used by `drawable/launch_background.xml`, `drawable-v21/launch_background.xml`, `values-v31/styles.xml`, `values-night-v31/styles.xml` |
| Android notification | `lib/services/audio_handler.dart` line 38 uses `androidNotificationIcon: 'mipmap/ic_launcher_monochrome'` |
| iOS | `ios/Runner/Assets.xcassets/AppIcon.appiconset/` — 21 PNGs, 20 px through 1024 px, plus `Contents.json` |
| macOS | `macos/Runner/Assets.xcassets/AppIcon.appiconset/` — 16, 32, 64, 128, 256, 512, 1024 px |
| Windows EXE | `windows/runner/resources/app_icon.ico` referenced by `windows/runner/Runner.rc` line 55 |
| Windows tray | `assets/icons/icon.ico` used by `lib/utils/system_tray.dart` lines 21–23 |
| Linux packaging/tray | `assets/icons/icon.png` used by packaging YAMLs and the Linux tray |
| Web | `web/icons/Icon-192.png`, `Icon-512.png`, `Icon-maskable-192.png`, `Icon-maskable-512.png`, `web/favicon.png` |
| In-app sidebar logo | `assets/icons/icon.png` used by `lib/ui/widgets/side_nav_bar.dart` line 69 |
| Store listing | `fastlane/metadata/android/en-US/images/icon.png` |

The 700×466 `icon.png` in the project root is not the launcher icon; it appears to be a README/cover image.

### Recommended way to replace the launcher icon

Add to `pubspec.yaml`:

```yaml
dev_dependencies:
  flutter_launcher_icons: ^0.14.4

flutter_launcher_icons:
  android: true
  ios: true
  image_path: "assets/icons/app_icon.png"
  adaptive_icon_background: "#FFFFFF"
  adaptive_icon_foreground: "assets/icons/app_icon_foreground.png"
  adaptive_icon_monochrome: "assets/icons/app_icon_monochrome.png"
  remove_alpha_ios: true
  web:
    generate: true
    image_path: "assets/icons/app_icon.png"
    background_color: "#FFFFFF"
    theme_color: "#FFFFFF"
  windows:
    generate: true
    image_path: "assets/icons/app_icon.png"
    icon_size: 256
  macos:
    generate: true
    image_path: "assets/icons/app_icon.png"
```

Then:

```bash
flutter pub get
dart run flutter_launcher_icons
```

Use a **1024×1024 PNG** source. For Android adaptive icons, the foreground needs padding/safe zone; the background can be a solid color or a full-bleed image. The monochrome image should be a white silhouette on transparent for Android 13+ themed icons.

### What the generator will not update

You still need to handle these manually:

1. **Android splash vector** — `android/app/src/main/res/drawable/animated_splash_icon.xml`. Replace it, or use `flutter_native_splash` (not currently installed) if you want an automated splash.
2. **Android notification icon** — either replace `ic_launcher_monochrome` or change the reference in `lib/services/audio_handler.dart` line 38.
3. **In-app sidebar logo** — replace `assets/icons/icon.png`.
4. **Windows tray icon** — replace `assets/icons/icon.ico`.
5. **Linux tray/packaging icon** — replace `assets/icons/icon.png`.
6. **Fastlane store icon** — replace `fastlane/metadata/android/en-US/images/icon.png`.
7. **Web favicon** — replace `web/favicon.png` if the generated one isn’t what you want.

### Manual replacement sizes

If you prefer not to add `flutter_launcher_icons`, replace these directly:

- Android legacy: 48, 72, 96, 144, 192 px.
- Android adaptive foreground/background/monochrome: 108, 162, 216, 324, 432 px.
- iOS: 20, 40, 60, 29, 58, 87, 40, 80, 120, 120, 180, 76, 152, 167, 1024 px (match `Contents.json`).
- macOS: 16, 32, 64, 128, 256, 512, 1024 px.
- Windows `.ico`: include 16, 32, 48, 64, 128, 256 px.
- Web: 192, 512, maskable 192/512, favicon 16/32/48.
- In-app/tray: 512×512 PNG; tray `.ico` 256×256.

---

## 3. Build issues and risks

### Known-good toolchain baseline

The repo’s own CI gives a strong hint:

- Flutter **3.24.2** — `.github/workflows/code_quality.yml` line 18 and `win_exe.yml` line 14
- JDK **17** — `code_quality.yml` lines 20–24
- `pubspec.lock` requires Dart `>=3.5.0`, Flutter `>=3.24.0`
- Gradle **8.9** — `android/gradle/wrapper/gradle-wrapper.properties`
- Android Gradle Plugin **8.6.0**, Kotlin **2.1.0** — `android/settings.gradle`
- NDK **26.1.10909125** — `android/app/build.gradle` line 28
- Java/Kotlin target **17** — `android/app/build.gradle` lines 30–37
- `compileSdkVersion` is inherited from Flutter; with Flutter 3.24.2 that is **API 34**

Treat **Flutter 3.24.2 + JDK 17** as the safest known-good combination.

### Most likely problems

| Problem | Likely error | Fix |
|---|---|---|
| Using the latest Flutter instead of 3.24.x | AGP 8.6 is older than the Flutter default `compileSdk`; compileSdk 36 needs newer AGP | Pin Flutter 3.24.2, or upgrade AGP/Gradle/Kotlin together. Do not blindly use Flutter 3.35+/3.38+ |
| No Flutter/Dart/JDK/Android SDK installed or on PATH | `flutter: command not found`, `java: command not found`, `SDK location not found` | Install Flutter 3.24.2, Temurin JDK 17, Android SDK platform 34 + build-tools 34.0.0; set `JAVA_HOME`, `ANDROID_HOME`, PATH |
| Missing `android/local.properties` | `flutter.sdk not set in local.properties` if running Gradle directly | Let `flutter build`/`flutter pub get` generate it, or create it with `sdk.dir` and `flutter.sdk` |
| Missing Gradle wrapper files | `gradlew`/`gradlew.bat`/`gradle-wrapper.jar` are absent | These are gitignored (`android/.gitignore` lines 1–5). Flutter normally injects them on first build. If not, run `flutter create .` or `gradle wrapper --gradle-version 8.9` |
| NDK not installed | `NDK not configured`, `No version of NDK matched 26.1.10909125` | Install **NDK 26.1.10909125** via Android Studio SDK Manager. `package:jni` and `audiotags` both compile native code |
| CMake not installed | `CMake 3.22.1 not found`, `configureCMake...` failure | Install CMake 3.21+ (3.22.1 is the usual AGP default) via SDK Manager |
| `audiotags` downloads a prebuilt `.so` during build | `Could not download android.tar.gz` / CMake configure failure if offline | The asset currently exists at GitHub release v1.4.2; ensure network/proxy access during the first build |
| `compileSdk` too low after dependency changes | `Dependency ... requires compileSdk 35` | Set `compileSdkVersion 35` explicitly; with AGP 8.6, 35 is the upper practical limit |
| `multidex` support library + Jetifier | Duplicate-class or Jetifier warnings | Remove `implementation 'com.android.support:multidex:2.0.1'`; minSdk 21 already uses native multidex. You can also set `android.enableJetifier=false` if nothing else needs it |
| Old splashscreen beta | Possible resource/theme warnings on Android 12+ | Update `androidx.core:core-splashscreen:1.0.0-beta02` to stable `1.0.0` or newer |
| Release APK uses debug signing | Build succeeds, but cannot publish/update properly | For personal use it is installable. For store/publishing, add a keystore and a `signingConfigs.release` block |
| Deleting `pubspec.lock` or running major upgrades | Resolution changes/failures, API breakage | Keep `pubspec.lock`. Do not run `flutter pub upgrade --major-versions` blindly |

### Outdated dependencies

The lockfile pins several old packages. Current pub.dev versions are much newer, but upgrading them is not a drop-in change:

| Package | Locked | Latest (as of today) |
|---|---:|---:|
| `app_links` | 3.5.1 | 7.2.2 |
| `flutter_lyric` | 2.0.4+6 | 4.1.0 |
| `just_audio` | 0.9.46 | 0.10.6 |
| `jni` | 0.14.0 | 1.2.1 |
| `audiotags` | 1.4.2 | 1.4.5 |
| `permission_handler` | 11.3.1 | 13.0.2 |
| `file_picker` | 8.3.7 | 13.4.1 |
| `share_plus` | 10.1.4 | 13.3.1 |

Specific warning: `flutter_lyric 2.0.4+6` is from 2022 and declares `sdk: ">=2.12.0 <3.0.0"`. It is currently kept alive by `pubspec.lock`; deleting the lockfile or doing a fresh major resolution may force a package upgrade with API changes.

### Git dependencies

`pubspec.yaml` uses four Git forks from `anandnet`:

- `just_audio_media_kit`
- `sidebar_with_animation`
- `terminate_restart`
- `youtube_explode_dart`

I verified those repositories are currently reachable, but `flutter pub get` needs network access to GitHub. If any fork disappears, the build fails until you repoint the dependency.

### Platform-specific issues

**Android**
- The current locked plugin versions do include Android `namespace` declarations, so the classic AGP 8 “Namespace not specified” error is unlikely with this exact lockfile.
- `android/app/build.gradle` uses `compileSdkVersion`/`minSdkVersion` inherited from Flutter. If you bump Flutter, also review AGP.
- `android:requestLegacyExternalStorage` and `MANAGE_EXTERNAL_STORAGE` are present. They do not break local builds, but `MANAGE_EXTERNAL_STORAGE` is a Play Store policy problem.
- If you target Android 15+ for distribution, check that the prebuilt native libraries (`audiotags`, `jni`) support 16 KB page sizes. Sideloading is unaffected.

**iOS / macOS (requires macOS + Xcode; cannot build on Windows)**
- iOS deployment target is **11.0** in `ios/Flutter/AppFrameworkInfo.plist` and `ios/Runner.xcodeproj/project.pbxproj`. Flutter 3.24 and the current plugins expect at least **iOS 12**; set `platform :ios, '12.0'` in `ios/Podfile` and update the Xcode deployment target to 12.0 (or 13.0 if a plugin demands it).
- `ios/Podfile.lock` is stale: it still references `device_equalizer`, which is no longer in `pubspec.yaml`. Run `pod install --repo-update` after `flutter pub get`; CocoaPods should remove it.
- macOS `Podfile` is set to macOS 10.14, which is fine for Flutter 3.24.x.

**Windows**
- Requires Visual Studio 2022 with **Desktop development with C++** and the Windows 10/11 SDK.
- `media_kit`, `smtc_windows`, `window_manager`, and `tray_manager` add native dependencies.
- Inno Setup is only needed for the installer packaging step, not for `flutter build windows`.

**Linux**
- Requires GTK 3 development headers, `libmpv`, `libappindicator`, CMake/Ninja/Clang, and `pkg-config`. The Debian/RPM packaging configs list the runtime dependencies.

**Web**
- The repo has `web/` files, but the README only claims Android/Windows/Linux. The app imports `dart:io` and JNI code, so do not assume `flutter build web` works.

---

## 4. Recommended checklist

1. **Back up / initialize Git** before changes. The folder is currently not a Git repo.
2. **Install the toolchain:** Flutter 3.24.2, JDK 17, Android SDK 34, build-tools 34.0.0, NDK 26.1.10909125, CMake 3.22.1.
3. Run `flutter doctor` and `flutter pub get`.
4. **Change the display name only** in the table in section 1A.
5. **Change the launcher icon** with `flutter_launcher_icons` (section 2), then manually update the splash vector, notification icon, sidebar logo, tray icon, and fastlane icon.
6. **Decide package identity:**
   - Keep `applicationId` / bundle IDs to update an existing install.
   - Change only `applicationId` / bundle IDs for a side-by-side install.
   - Do not change Android `namespace` or Kotlin package paths unless you also update JNI.
7. Run `flutter build apk --release` first. If it fails, check in this order:
   - `flutter doctor`
   - missing `local.properties` / Gradle wrapper
   - missing NDK / CMake
   - `compileSdk` mismatch
   - `audiotags` download failure
8. After the first successful build, optionally update the cosmetic URLs/log tags/download-folder name.
9. If you build Windows/Linux/macOS, apply the platform-specific name changes in section 1A and test each platform separately.

**Bottom line:** for a personal “Music Player” rebrand, change the display strings and icons, but keep `harmonymusic`, `com.anandnet.harmonymusic`, the namespace, and the native binary names. The biggest build risks are the old pinned toolchain, the missing local Android toolchain on this machine, the hardcoded NDK, and the old native dependencies.
