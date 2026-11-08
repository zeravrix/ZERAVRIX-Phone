<div align="center">

<img src=".github/assets/zeravrix_cover.png" alt="ZERAVRIX Phone Banner" width="100%" />

# ZERAVRIX Phone 2.0

### High-Performance Manga, Manhwa, and Comics Reader for Android

[![Official Website](https://img.shields.io/badge/Website-zeravrix.pages.dev-0066FF.svg?style=flat)](https://zeravrix.pages.dev/)
[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B-3DDC84.svg?style=flat&logo=android)](https://github.com/zeravrix/ZERAVRIX-Phone)
[![Engine](https://img.shields.io/badge/Engine-Native%20%2B%20Universal%20Extensions-blue.svg?style=flat)](https://github.com/zeravrix/ZERAVRIX-Phone)
[![License](https://img.shields.io/badge/License-GPLv3-green.svg?style=flat)](LICENSE)
[![Latest Release](https://img.shields.io/badge/Release-v2.0.4-purple.svg?style=flat)](https://github.com/zeravrix/ZERAVRIX-Phone/releases)

<br/>

ZERAVRIX Phone delivers an ultra-fast, smooth, and unified reading experience for manga, manhwa, manhua, and comics on Android. Built on modern Android architecture with Material Design 3, it combines the speed and battery efficiency of native source parsers with the boundless ecosystem of universal community extensions.

[Official Website](https://zeravrix.pages.dev/) &bull; [Download Latest APK](https://github.com/zeravrix/ZERAVRIX-Phone/releases) &bull; [Specifications](#specifications) &bull; [Key Capabilities](#key-capabilities) &bull; [Architecture](#architecture) &bull; [Building from Source](#building-from-source)

</div>

---

## Specifications

| Specification | Value |
|---|---|
| Application ID | org.zeravrix.android |
| Current Version | 2.0.4 (Build 2004) |
| Minimum Android | Android 8.0 (API 26) |
| Target Android | Android 14 (API 34) |
| Supported Extensions | Universal Extension APKs (Library Versions 1.2, 1.3, 1.4, 1.5, 1.6) |
| Primary Database | SQLite via Android Jetpack Room (KSP) |
| Networking Engine | OkHttp 5 + Conscrypt + Brotli and Zstandard (zstd) Compression |
| Image Pipeline | Coil 3 + Subsampling Scale ImageView (SSIV) |
| In-App Updates | Anonymous GitHub Releases API Integration |

---

## Key Capabilities

### Universal Extension Architecture
- <b>Universal Extension Compatibility:</b> Install and run community source APKs seamlessly with full support for extension library versions 1.2 through 1.6.
- <b>Multi-Language Source Catalog:</b> Browse extensions across dozens of languages with localized display names (Arabic, English, Japanese, Korean, Spanish, French, Indonesian, and more) and dedicated language filtering.
- <b>Native Android System Installer:</b> Clean integration with the standard Android system package installer for APK source additions.
- <b>Automatic Extension Trust:</b> Verified compatible community sources are automatically trusted and ready to use without repetitive confirmation dialogs.
- <b>Single Source of Truth:</b> All native and extension sources integrate into the Room database, guaranteeing instant search, pinning, reordering, and usage tracking.

### Resilient Reading & Ordering
- <b>Correct Chapter Sequence:</b> Manhwa and manga chapters are arranged in proper chronological reading order, starting from the first chapter to the latest.
- <b>Exact Reading Progress Restoration:</b> Automatically tracks and saves the exact page number you reached, resuming directly at that page even after restarting the app.
- <b>Persistent Chapter Memo Caching:</b> Session tokens and chapter identifiers are securely persisted across process restarts, eliminating session expiration errors.
- <b>Automatic Background Refresh:</b> If a chapter list expires while reading, ZERAVRIX silently refreshes tokens and fetches updated pages without interrupting your session.

### High-Speed Performance & Caching
- <b>Multi-Tier Image Caching:</b> Aggressive memory and disk caching for cover art, thumbnails, and chapter pages to avoid redundant downloads.
- <b>Smart Page Preloading:</b> Preloads upcoming pages in the background for continuous, stutter-free reading.
- <b>Full Brotli & Zstandard Pipeline:</b> Complete unstripped compression pipeline delivers maximum throughput and low data consumption across high-traffic CDNs.
- <b>Safe Source Browsing:</b> Safe property resolution prevents application crashes when browsing catalogs with incomplete metadata.

### Immersive Reader Engine
- <b>Multiple Reading Formats:</b> Continuous vertical Webtoon scroll with zero gap, Right-to-Left, Left-to-Right, and Dual-Page landscape viewing.
- <b>Advanced Image Processing:</b> Dynamic split-image rendering for double spreads, automatic border cropping, and night mode color inversion.
- <b>Material Design 3 Interface:</b> Fully dynamic Monet color theming that adapts to your Android wallpaper, with pure black AMOLED dark mode.

### Offline Library & In-App Updates
- <b>Multi-Threaded Background Downloads:</b> Download full chapters and series for offline access with pause, resume, and custom storage location support.
- <b>Encrypted Backups:</b> Backup and restore your library, reading history, and bookmarks securely to local storage or cloud targets.
- <b>Seamless In-App Updates:</b> Check for new releases directly within Settings -> About, download the update APK in one tap, and install without visiting external browsers.

---

## Architecture

```mermaid
graph TD
    UI["UI Layer: Explore, Extensions, Reader, Library"] --> SourcesRepo["MangaSourcesRepository"]
    SourcesRepo --> RoomDB[("Room Database: sources table")]
    SourcesRepo --> Factory["MangaRepository Factory"]
    
    Factory --> NativeParsers["Native Parsers Repository"]
    Factory --> ExtRepo["Universal Extension Repository"]
    
    ExtRepo --> SourceGate["SourceGate: 429 Throttle & Limiter"]
    SourceGate --> ExtLoader["ExtensionLoader: PathClassLoader"]
    ExtLoader --> ExtAPK["Extension APK Sandbox"]
    
    ExtAPK --> Injekt["Injekt DI & NetworkHelper"]
    Injekt --> OkHttp["Shared OkHttp 5, Brotli & Zstandard Engine"]
    OkHttp --> Internet["Content Providers & CDNs"]
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Architecture | Model-View-ViewModel (MVVM) + Clean Architecture + Hilt DI |
| Language | Kotlin 2.0 with Coroutines and StateFlow |
| Networking | OkHttp 5 + Brotli + Zstandard (zstd) + Conscrypt + JSoup |
| Image Loading | Coil 3 + Subsampling Scale ImageView (SSIV) |
| Local Database | Android Jetpack Room (SQLite) with KSP |
| Extension Sandbox | Parent-First PathClassLoader + Injekt API |
| Design System | Google Material Design 3 + Dynamic Colors (Monet) |

---

## Building from Source

### Prerequisites
- JDK: OpenJDK 17 or 21 (or Android Studio JBR)
- Android SDK: Build Tools 35.0.0, Platform SDK 34
- Gradle: 9.0 (included via Gradle Wrapper)

### Build Commands

1. Clone the repository:
```bash
git clone https://github.com/zeravrix/ZERAVRIX-Phone.git
cd ZERAVRIX-Phone
```

2. Assemble the Debug APK:
```bash
./gradlew assembleDebug
```

3. Assemble the Signed Release APK:
Configure your signing credentials in local.properties:
```properties
signing.key.path=/path/to/your/release.jks
signing.store.password=YourStorePassword
signing.key.alias=zeravrix
signing.key.password=YourKeyPassword
```
Then run:
```bash
./gradlew assembleRelease
```

---

## Contributing

Pull requests and issues are welcome. Please ensure:
1. Code formatting follows Kotlin and Android official coding conventions.
2. Unit tests and assemble tasks pass cleanly.
3. Commit messages are clear and reference relevant components.

---

## License

ZERAVRIX Phone is open-source software licensed under the GNU General Public License v3.0 (GPLv3).

<div align="center">
  <sub>Built with care by the ZERAVRIX Team &bull; <a href="https://github.com/zeravrix/ZERAVRIX-Phone">github.com/zeravrix/ZERAVRIX-Phone</a></sub>
</div>
