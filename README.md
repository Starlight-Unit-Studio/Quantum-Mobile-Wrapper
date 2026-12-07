# Quantum Mobile Wrapper

[![DOI](https://zenodo.org/badge/1358596056.svg)](https://doi.org/10.5281/zenodo.22420025)

Native Android shell for Starlight web applications.

## Beta target

The first app target is:

`https://game.starlight-unit.de/index_01.html`

Package: `de.starlightunit.game`

Version: `0.1.0-beta12`

Beta8 fixed the Android 16 cold-start crash identified with the temporary beta7/beta8 diagnostic builds. The root cause was an immersive-mode request before the Activity `DecorView` existed. `MainActivity` now enters immersive mode only after `setContentView()` and obtains modern window-insets APIs from a version-isolated compatibility path. The fixed full wrapper was confirmed on a Samsung Galaxy S25+ running Android 16 in normal phone mode and Samsung DeX.

Beta9 extends the Android compatibility baseline down to Android 6.0 / API 23 without lowering the modern compile or target SDK. CI now runs Android lint before unit tests and APK assembly so accidental calls to unavailable platform APIs are caught before merge.

Beta10 adds native navigation icons: 20 built-in vector symbols, bundled custom PNGs and independent selected-state icons for Sidebar and Bottom Tabs. The Android 6 / API 23 baseline remains in place.

Beta12 adds independent Sidebar/Bottom Tabs menus and ordered URL rules for menu selection and all four surfaces' visibility. Presentation follows page and reported WebView history changes, preserves the current page and keeps expansion state separate for every menu. See `docs/NATIVE_NAVIGATION_MENUS.md`.

Beta11 adds collapsible Sidebar groups with up to three nested levels. Groups support normal and active icons, open to reveal the current destination on navigation, and retain manual expansion choices while the current URL stays the same. Bottom Tabs use the first five destinations in depth-first menu order.

## Included in the current beta shell

- Collapsible Sidebar groups with nested destinations, active ancestor state and accessible expand/collapse actions
- Native Sidebar and Bottom Tab icons, including custom PNG assets and active-state variants
- Secure HTTPS-only WebView configuration
- JavaScript and DOM storage for the existing game client
- Cookies and third-party cookies for web compatibility
- Internal navigation for `starlight-unit.de` and its subdomains
- External links handled by Android instead of silently loading inside the game
- File picker support through HTML file inputs
- DownloadManager integration with session cookies
- HTML fullscreen support for media and game content
- Android 6-to-16 compatible immersive fullscreen paths
- Back button integration with WebView history
- Offline and main-frame error overlay with retry
- Release builds with WebView debugging disabled
- Unit-tested domain navigation policy
- GitHub Actions build and Android API compatibility lint against API 36 tooling
- Quantum NMP native music bridge for persistent soundtrack playback across WebView page navigation
- Android framework `MediaPlayer` playback runtime while service-based background playback is redesigned separately
- Native handling for the complete `/assets/sounds/campaign/` media tree
- Campaign `.ogg` files are downloaded once into app-private persistent data storage instead of WebView/cache storage
- Persisted campaign audio survives normal app restarts and application updates
- Quantum Asset Store for trusted static Game resources below `/assets/`
- Native asset warm-up after page load and cache-hit interception on later navigations
- URL-versioned cache keys so Game cachebuster query strings produce separate persistent entries
- Asset Store safety limits of 64 MiB per entry and 256 MiB total
- Starlight wrapper/app/version request markers on trusted top-level GET navigation

## Android support

Beta9 baseline:

- Minimum SDK: Android 6.0 / API 23
- Compile SDK: API 36
- Target SDK: API 36 / Android 16

Compatibility is implemented with explicit platform-version paths rather than reducing the target SDK. Android 6 uses the legacy immersive-system-UI path; Android 11/API 30 and newer use `WindowInsetsController`; Android 13/API 33 and newer use the modern back dispatcher. WebView Safe Browsing is enabled only where the platform API exists.

The persistent Asset Store and campaign OGG store avoid API 24-only URLConnection methods so their size limits continue to work on API 23. The download stream limits remain authoritative even when an old server/platform cannot provide an exact content length.

Samsung DeX can run the wrapper, but desktop/freeform window sizing is currently best-effort; the primary UI target remains the phone layout.

## Configuration

Runtime product values are centralized in:

`app/src/main/java/de/starlightunit/wrapper/config/AppConfig.java`

This keeps the shell reusable without scattering URLs and host rules through Activity code.

Native navigation groups and their profile contract are documented in `docs/NATIVE_NAVIGATION_GROUPS.md`. Icon configuration is documented in `docs/NATIVE_NAVIGATION_ICONS.md`.

Quantum NMP is documented in `docs/QUANTUM_NMP.md`. Its bridge is exposed to trusted game pages as `window.QuantumNMP`.

Quantum Asset Store is documented in `docs/QUANTUM_ASSET_STORE.md`. Generic Game assets are stored under app-private `files/quantum_assets`. Campaign soundtrack files are excluded from this generic store so Quantum NMP remains the single owner of persistent campaign audio.

Campaign OGG files managed by Quantum NMP are stored under the app-private Android files directory in `quantum_nmp/campaign`. This is persistent application data, not cache. Android removes it when the user clears app storage or uninstalls the application.

The custom request headers identify the wrapper to the web application, but they are intentionally documented as client markers rather than authentication because arbitrary HTTP clients can spoof static headers.

## Privacy and release readiness

The wrapper's native data paths and the default Game target are documented in [Privacy and device data](docs/PRIVACY.md). Every generated app needs a target-specific privacy notice and verified release disclosures; use the [privacy release checklist](docs/PRIVACY_RELEASE_CHECKLIST.md). The default Game notice does not cover independent apps.

## Build

Requirements:

- JDK 17 or newer
- Android SDK 36
- Android Build Tools 36.0.0

Linux/macOS:

```bash
./gradlew lintDebug test assembleDebug
```

Windows:

```bat
gradlew.bat lintDebug test assembleDebug
```

The wrapper JAR is bootstrapped once from the official Gradle repository and verified against the Gradle 9.6.0 wrapper SHA-256 checksum.

Debug APK output:

`app/build/outputs/apk/debug/app-debug.apk`

## Signing

No release keystore is stored in this repository. Release signing should be supplied by CI secrets or a local `keystore.properties` setup before public distribution.

## Branding note

The current launcher star is a temporary neutral placeholder. Replace it with the approved Starlight Unit game artwork before the public store release.

## License

Quantum Mobile Wrapper is source-available under the **Starlight Unit Studios Mobile Wrapper Community Source License 1.0**.

Important practical distinction:

- You may build and commercially distribute your own generated application.
- Your generated application may use entirely independent branding.
- Using an unmodified wrapper build does not require you to publish unrelated app, website or backend source code.
- Publicly distributed modifications to the wrapper itself must make the corresponding modified wrapper source available under the same license.
- The wrapper itself may not be resold or operated as a paid web-to-app, APK/AAB-generation or white-label wrapper service without individual written permission.

The legally controlling license text is `LICENSE.de.md`. See `LICENSE.md`, `COMMUNITY_POLICY.md`, `NOTICE.md`, `COPYRIGHT.md`, `TRADEMARKS.md` and `LICENSE_HISTORY.md` for the complete project notices.
