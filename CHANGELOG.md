# Changelog

## Unreleased

- Document native data handling and app-specific privacy release requirements (#29); flag unverified third-party cookie and download/header boundaries for acceptance. No runtime behavior or release version changed.

- Added native repeating/shuffled playlist playback to Quantum NMP through `window.QuantumNMP.playPlaylist(serializedSources, shuffle)`.
- Playlist sequencing now remains Activity-owned and survives full-page WebView navigation without recreating an HTML `<audio>` element.
- Repeating the same playlist request is idempotent, so page bootstrap does not restart or reshuffle an already running soundtrack.
- Playlist entries pass through the same trusted HTTPS campaign-media validation as single-track playback.
- Added bounded newline playlist transport parsing and unit tests while keeping the existing `play(source, loop)` bridge API backward compatible.

## 0.1.0-beta12

Independent Sidebar/Bottom Tabs menus and URL-based presentation.

- Adds a bounded menu catalog, independent defaults and up to sixteen ordered
  exact/prefix path rules with optional exact trusted host filters.
- Applies the first matching rule as a whole; omitted values use defaults and
  visibility can show or hide any of the four navigation surfaces.
- Keeps the current WebView page and history when selections/layout change;
  Sidebar and Tabs independently retain their tree/first-five/Home behavior.
- Scopes group expansion to menu identity and observes navigation for inactive
  menus so returning to a destination reveals its active ancestors.
- Updates dynamic WebView/toolbar insets and Sidebar launcher state. Hiding or
  changing the Sidebar menu closes its drawer; tabs-only changes preserve it.
- Forwards page-start, visited-history and current finished-page URLs to the
  presentation controller. Existing trusted loading and link routing stay intact.
- Makes the existing attribution footer's inset follow currently visible bottom
  bars, preserving its completed timing and lifecycle.
- Rejects malformed catalog/rule JSON atomically, retaining the valid Standard
  menu and default visibility. Keeps API23 compatibility without new dependencies.
- Adds parser/matcher/selection/state tests and local production-source compilation.
  APK/device/WebView rendering acceptance remains open in NATIVE_NAVIGATION_MENUS.md.
- Increases Android versionCode to 12. No GitHub Actions validation is used.

## 0.1.0-beta11

Nested and collapsible native navigation groups.

- Adds Sidebar group headers with explicit IDs, configurable initial collapse and up to three group ancestors.
- Keeps existing flat link profiles valid and exposes the first five depth-first link destinations in Bottom Tabs.
- Supports normal and active group icons; a group is selected whenever one of its descendant destinations is selected.
- Opens active ancestors at startup and when the current URL changes, while preserving manual expansion choices on same-URL updates.
- Adds accessible expand/collapse actions, state descriptions and announcements to each group header.
- Uses 50 dp minimum targets and 12 dp indentation per ancestor to retain space in the 280 dp Sidebar.
- Bounds menus to 12 links, 12 groups and 24 total nodes; rejects malformed trees atomically before rendering any partial destinations.
- Retains empty group headers and provides a Home fallback when the entire menu has no link destinations.
- Adds pure Java tests for tree parsing, limits, ID validation, selected descendants and expansion state.
- Keeps Android 6 / API 23 compatibility and uses no new runtime dependency.
- Increases Android versionCode to 11.

## 0.1.0-beta10

Native navigation icons.

- Adds 20 original vector icons shared with the Quantum Builder catalogue.
- Adds optional normal and active icons to Sidebar and Bottom Tab menu entries.
- Supports custom PNG assets bundled by Builder, limited to 64 KiB and 256 pixels on each side.
- Applies foreground/accent tint to built-ins and preserves the original colors and aspect ratio of custom images.
- Updates the selected state in Sidebar and Bottom Tabs with WebView navigation.
- Keeps icon slots aligned in mixed menus and retains text-only layout for existing iconless profiles.
- Rejects remote image URLs, raw data URLs and asset paths outside the generated icon namespace.
- Falls back to the normal icon when a selected asset is unavailable, while preserving the menu label and action.
- Keeps Android 6 / API 23 compatibility; no new runtime dependency is required.

Previously unreleased runtime features included in beta10:

Custom splash replacement and post-load STU attribution.

- Generated apps may replace the visible STU production splash with one profile-provided custom splash; both splash images are never shown in sequence.
- The production splash stays packaged as a safe fallback when no valid custom resource exists.
- Custom-splash builds show the canonical STU attribution banner once after both intro completion and the first successful main-page load.
- Attribution display duration is bounded to 2 through 4 seconds and defaults to 3 seconds.
- The floating banner automatically clears enabled Bottom Tabs and Contextual Toolbar surfaces.
- Factory-splash builds and failed first-page loads never show the footer attribution banner.
- Splash and attribution lifecycles are controlled by separate components with a small tested coordination policy.
- Keeps Android 6 / API 23 compatibility and the existing Android 16 startup safeguards.

Native link handling runtime.

- Adds first-match-wins link rules for scheme, host and path-prefix matching.
- Link rules can keep trusted targets internal, delegate allowed targets externally, or block them.
- Adds profile-controlled target-blank/window.open policy for Blocked, Internal and External behavior.
- Internal new windows are folded into the existing WebView; temporary popup WebViews are destroyed after URL capture.
- Adds trusted custom-scheme deep links and resolves incoming intents only to trusted app HTTPS URLs.
- Centralizes Android external-link launching behind the same allowed-scheme policy.
- Keeps Android 6 / API 23 compatibility and the existing trusted-domain boundary.

Native Navigation runtime foundation.

- Adds native Top Bar, Sidebar, Bottom Tabs and Contextual Toolbar surfaces controlled by compiled app profiles.
- Top Bar shows the configured app title and native Home/Sidebar actions.
- Sidebar and Bottom Tabs share one ordered list of up to 12 trusted navigation destinations; Bottom Tabs expose the first five.
- Contextual Toolbar provides native Back, Home, Reload and Forward actions tied to WebView history.
- Relative menu targets resolve against the app start URL and all native navigation still passes through Quantum's trusted-domain loader.
- Adds profile-controlled navigation background, foreground and accent colors.
- Native bars reserve WebView layout space instead of covering page content.
- Keeps Android 6 / API 23 compatibility and the existing Android 16 lifecycle safeguards.

Runtime theme controls and page transitions.

- Adds Dark / Light / Auto WebView theme modes with system-theme resolution for Auto.
- Exposes the resolved theme to trusted pages through `data-quantum-theme` and CSS `color-scheme`.
- Uses AndroidX WebKit darkening support when available from the installed System WebView.
- Applies profile-controlled status bar, navigation bar and splash background colors.
- Chooses dark or light system-bar icons from configured color luminance.
- Adds optional native page-load fade transitions without changing the mandatory production splash.
- Keeps Android 6 / API 23 compatibility and the existing Android 16 system-bar lifecycle safeguards.

Profile-controlled public downloads.

- Adds a compiled Public Downloads runtime flag used by Android DownloadManager.
- Android 10+ writes enabled downloads to the shared user-visible Downloads directory.
- Android 6 through 9 request WRITE_EXTERNAL_STORAGE only when public downloads are enabled.
- Legacy devices fall back to app-specific external storage if storage permission is unavailable.
- Disabling Public Downloads intentionally keeps downloaded files inside app-specific external storage.
- Keeps authenticated download cookies, wrapper request headers and Android 6/API 23 compatibility.

Configurable native interface controls.

- Adds profile-controlled pull-to-refresh using Android SwipeRefreshLayout.
- Adds profile-controlled pinch-to-zoom without showing legacy zoom buttons.
- Applies Android WebView font scaling from 50% through 200%.
- Makes immersive fullscreen a real profile-controlled runtime option while keeping HTML5 media fullscreen independent.
- Pull-to-refresh reloads through Quantum's trusted navigation path so compiled request headers remain available.
- Keeps Android 6 / API 23 compatibility and preserves the wrapper's existing fullscreen default until a generated profile overrides it.

Runtime Web Overrides parity.

- Applies configured Custom CSS to trusted app pages without modifying external pages.
- Executes configured Custom JavaScript on trusted pages after navigation completes.
- Adds cookie persistence modes for encrypted persistent sessions, website/server defaults and session-only starts.
- Preserves legacy Quantum behavior by treating older `default` cookie settings as persistent.
- Keeps Android 6 / API 23 compatibility and the existing trusted-origin boundary.

Configurable native WebView loading indicators.

- Preserves the current top loading bar as the default for existing apps.
- Adds per-app modes for no indicator, top bar, bottom bar, centered spinner and fullscreen spinner.
- Adds configurable indicator color, bar thickness, spinner size and fullscreen overlay dimming.
- Loading UI remains separate from the mandatory STU production splash and follows the existing WebView navigation/progress callbacks.
- Implementation remains compatible with the Android 6 / API 23 baseline.

Dynamic image recovery through Quantum Asset Store.

- Trusted image requests below `/assets/` that miss the native store are now warmed immediately in parallel while WebView keeps its ordinary live request path.
- This covers images assigned after `onPageFinished()` (for example rotating combat/opponent portraits), which cannot be discovered by the existing page-finished resource scan.
- Only `image/*` asset types use the miss warm-up path; CSS, JavaScript, audio, video, API and HTML traffic keep their existing behavior.
- Existing host/path policy, cookie/request-header forwarding, file-size limits, TTLs and cache budget remain unchanged.
- The change is additive and API-23 compatible; a failed native warm-up never blocks the WebView request.

## 0.1.0-beta9

Android 6 / API 23 compatibility baseline.

- Lowered `minSdk` from API 26 to API 23 while keeping `compileSdk` and `targetSdk` at API 36.
- Added Android `lintDebug` to CI before unit tests and APK assembly so accidental newer-platform calls are caught against the API 23 minimum.
- Replaced API 24-only `URLConnection.getContentLengthLong()` calls in Quantum Asset Store and Quantum NMP campaign persistence with the API 1-compatible integer content-length accessor; the existing 64 MiB streaming limits remain authoritative.
- Replaced API 24-only `List.sort()` / `Comparator.comparingLong()` cache-eviction code with an API 23-safe `Collections.sort()` comparator.
- Isolated Android 11/API 30 `WindowInsetsController` code in a version-gated helper class while retaining the beta8 Android 16 lifecycle fix.
- Kept the legacy system-UI fullscreen path for Android 6 through Android 10 and the API 33 back-dispatcher path for current Android versions.
- Quantum NMP bridge behavior, persistent OGG ownership, Quantum Asset Store policy, trusted headers and Game URL remain unchanged.
- Android `versionCode` increased to 9.

## 0.1.0-beta8

Android 16 startup crash fix, confirmed on real hardware.

- Root cause confirmed in `MainActivity.enterImmersiveMode()`: immersive mode was requested before the Activity decor view existed, causing Android 16 `PhoneWindow.getInsetsController()` to throw a `NullPointerException` during `onCreate()`.
- `configureWindow()` no longer enters immersive mode before `setContentView()`.
- Immersive mode now obtains `WindowInsetsController` from the actual `DecorView` and posts the system-bar request until that view is ready.
- Restored the normal `MainActivity` launcher after successful beta8 diagnostic testing on a Samsung Galaxy S25+ running Android 16.
- Removed the temporary diagnostic launcher, crash logger and diagnostic `Application` subclass from the product build.
- Confirmed the fixed full wrapper starts in both normal phone mode and Samsung DeX; DeX desktop/freeform sizing remains best-effort.
- Kept the beta6 framework `MediaPlayer` Quantum NMP runtime, persistent campaign OGG store and Quantum Asset Store unchanged while service-based background playback is redesigned separately.
- Android `versionCode` remains 8 for the finalized beta8 build.

## 0.1.0-beta7-diagnostic

Startup-isolation build after beta6 still force-closed on real hardware in both normal Android and Samsung DeX.

- Added a dedicated launcher activity that did not inflate the normal wrapper WebView on startup.
- Added a process-wide uncaught Java exception logger stored in app-private files.
- Added staged tests for raw WebView creation and wrapper component initialization.
- Added a separate action to start the full `MainActivity` only after the diagnostic shell was already open.
- Added selectable/copyable diagnostic output and persisted crash display on the next launch.
- Captured the decisive Android 16 stack trace proving the crash occurred in pre-layout immersive-window setup.
- Android `versionCode` increased to 7.

This diagnostic build was temporary and is not the normal product launcher.

## 0.1.0-beta6

Emergency runtime rollback during startup-crash investigation.

- Removed Media3/ExoPlayer runtime dependencies from the wrapper while isolating the repeated cold-start force-close.
- Removed the MediaSessionService and MediaController client layer.
- Restored the beta3 Android framework `MediaPlayer` implementation for Quantum NMP.
- Restored the pre-Media3 manifest without foreground media-service declarations.
- Kept persistent campaign OGG storage, trusted-source validation, enabled/volume preferences and the existing `window.QuantumNMP` bridge contract unchanged.
- Kept Quantum Asset Store unchanged.
- Android `versionCode` increased to 6.

Later beta7 diagnostics proved the startup crash itself was caused by immersive-mode timing in `MainActivity`, not by Media3 initialization. The simpler `MediaPlayer` runtime is nevertheless retained in beta8 as the known-good playback baseline until background/lock-screen playback is reintroduced behind its own test cycle.

## 0.1.0-beta5

Startup crash hardening attempted during the Media3 investigation.

- Removed eager Media3 controller binding from `MainActivity` startup by creating the session client only when native soundtrack playback was actually requested.
- Added a fail-safe around Media3 session client creation so an initialization failure could not take down the Game Activity.
- Hardened `QuantumMediaPlaybackService` startup so a Media3/ExoPlayer initialization failure was logged and contained.
- Existing `window.QuantumNMP` bridge methods, campaign OGG persistence and trusted-source policy remained unchanged.
- Android `versionCode` increased to 5.

The later beta7 diagnostic trace showed this did not address the real startup fault because the crash happened earlier in immersive-window initialization.

## 0.1.0-beta4

Media3 background playback experiment for Quantum NMP.

- Replaced the Activity-owned Android framework `MediaPlayer` with Media3 ExoPlayer hosted by a dedicated `MediaSessionService`.
- Added a `MediaController` client layer so the existing `window.QuantumNMP` bridge contract could control the service without moving playback ownership back into the Activity.
- Active soundtrack playback was designed to continue while the Game Activity was backgrounded or the display was off.
- Media3 published standard Android media-session state for notification, lock-screen, headset/Bluetooth and other system playback controls.
- ExoPlayer used media audio attributes with audio-focus handling enabled.
- Campaign OGG persistence, trusted-source validation, enabled preference and volume preference remained owned by the existing Quantum NMP pipeline.
- Media notification titles were derived from campaign filenames through a small pure-Java metadata helper with unit tests.
- Added foreground-service and media-playback foreground-service manifest permissions and declared the Media3 session service.
- Added Media3 ExoPlayer/session dependencies.
- Android `versionCode` increased to 4.

The cold-start force-close observed during this phase was later traced to `MainActivity` immersive-mode timing rather than Media3 itself. Media3 is still deferred from beta8 so its background-playback behavior can be reintroduced and device-tested independently.

## 0.1.0-beta3

Quantum Asset Store for Game resources below `/assets/`.

- Trusted static assets are warmed into app-private persistent `files/quantum_assets` storage after a page has loaded.
- Later WebView requests use native cache hits through `shouldInterceptRequest()` while normal network loading remains the fallback on every miss or error.
- Cache scope is restricted to HTTPS resources on `game.starlight-unit.de` below `/assets/` with a supported static file type.
- API, HTML/PHP traffic, credential URLs, traversal attempts, redirects and HTML error/login responses are excluded from the store.
- Campaign soundtrack files below `/assets/sounds/campaign/` remain owned by Quantum NMP and are not duplicated in the generic Asset Store.
- Cache filenames are SHA-256-derived from the complete normalized asset URL including query strings, so Game cachebuster versions produce distinct native entries.
- Versioned assets use a 30-day native TTL, unversioned assets use a 24-hour TTL.
- Storage is capped at 64 MiB per entry and 256 MiB total with oldest-entry eviction.
- Wrapper request markers and available WebView cookies are reused for native warm-up requests.
- Android `versionCode` increased to 3.

## 0.1.0-beta2

Persistent native campaign audio storage.

- Campaign `.ogg` files are downloaded once by Quantum NMP into the app's private persistent `files` data directory instead of relying on WebView/cache storage.
- Stored files survive normal app restarts and app updates and are removed only when app data is cleared or the app is uninstalled.
- Downloads are written atomically through `.part` files and verified for the `OggS` stream signature before becoming playable persistent media.
- Persistent filenames are SHA-256-derived from the normalized source URL, preventing collisions across nested campaign paths and versioned query strings.
- Downloads are restricted to trusted HTTPS campaign sources, redirects are not followed, and individual files are capped at 64 MiB.
- If persistent download fails, Quantum NMP falls back to direct remote playback instead of breaking music playback.
- Android `versionCode` increased to 2.

## 0.1.0-beta1

Initial beta foundation.

- Java 17 Android WebView wrapper.
- Android 16 / API 36 target.
- Direct load of the Starlight Unit Game URL.
- Persistent cookies and DOM storage.
- File upload through the system document picker.
- Download integration through Android `DownloadManager`.
- Trusted STU-domain navigation in-app; external links handed to Android.
- Native/custom HTML fullscreen support.
- Immersive Android fullscreen UI.
- Back navigation that respects WebView history.
- Retry overlay for main-frame loading/TLS/HTTP failures.
- WebView Safe Browsing enabled.
- Cleartext HTTP and mixed content disabled.
- CI for unit tests and debug APK generation.
- Quantum NMP beta bridge with native OGG-capable Android media playback that survives ordinary WebView page navigation.
- Persistent native music enabled/volume preferences exposed to the game through `window.QuantumNMP`.
- Starlight wrapper/app/version request markers on trusted top-level GET navigation.
- Trusted-origin checks for side-effecting native media bridge commands.
