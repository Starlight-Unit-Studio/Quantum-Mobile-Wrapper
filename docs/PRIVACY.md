# Quantum Mobile Wrapper: privacy and device data

Source inventory for the Android beta profile, 7 December 2026. This is technical product information, not a finished legal notice for every app made with the wrapper. The distributor and operator of a generated application must publish the actual app-specific privacy policy before release.

## Current Starlight Unit Game profile

The default Android package is de.starlightunit.game. It loads https://game.starlight-unit.de/index_01.html. The server-side Game account, messages, Ember, moderation, retention and deletion are described by the Game's privacy information at https://games.starlight-unit.de/datenschutz.html and the in-game privacy modal. Account deletion is initiated in the game or via https://game.starlight-unit.de/account_delete.html. The website and in-app copy must also explain the native data paths below before store release. The wrapper is not a separate Game account system.

## Native processing

| Data or capability | Actual source behavior |
| --- | --- |
| Connection and app markers | Requests send IP/network and WebView browser information through normal networking. Trusted top-level navigation adds wrapper, app and version headers. The custom User-Agent suffix also identifies the version. These markers are not authentication. |
| WebView storage | JavaScript, cookies and DOM storage are enabled. The current Game AppConfig permits third-party cookies. Their actual recipients and purpose depend on requested web resources; do not describe the app as having no cookies. |
| Session persistence | The default persistent mode snapshots cookies for the configured start URL into private SharedPreferences, using Android Keystore AES/GCM, and restores them on startup. Server mode follows the WebView/server cookie behavior; session mode clears cookies when starting a fresh session. The encrypted snapshot is cleared when capture finds no cookies or restore fails. Verify logout and invalidation on a real device; local persistence does not extend an expired server session. |
| Files | The Android file picker returns user-selected file references to the WebView. The destination web application's upload handling and retention are separate. |
| Downloads | Android DownloadManager receives the download URL, filename/MIME, User-Agent, permitted configured headers and cookies for the download URL. Public Downloads is enabled by the Game profile and may require legacy write permission through API 28. Otherwise use the app's external files directory. Public downloaded files may remain after app uninstall. |
| Local resources | App-private persistent campaign audio (quantum_nmp/campaign) and Quantum Asset Store (quantum_assets) cache trusted resources. The current native asset limits are 64 MiB per entry and 256 MiB total. WebView and service-worker storage are separate. |
| OS security | INTERNET and ACCESS_NETWORK_STATE are declared, plus WRITE_EXTERNAL_STORAGE through API 28. No microphone, camera, contact or location permission is declared by this manifest. Android backup is disabled. WebView Safe Browsing is enabled on API 26+; its system/provider behavior must be included in the applicable app assessment. |
| External links | Android handles external links under the configured navigation policy. External sites and applications have their own data practices. |

Clear app storage to remove private local storage, cookie snapshots and persistent assets; uninstall also removes app-owned private storage. This does not delete the server account, public downloads, or copies already shared. Users should log out and use the website's deletion and privacy rights workflow for server-held data.

## Boundaries and release blockers

- The current download listener accepts HTTP and HTTPS and attaches configured allowed headers and destination cookies. Do not equate WebView mixed-content restrictions with an end-to-end guarantee for every download. Review destination validation, redirect behavior and scope of custom headers before publishing security claims; never ship secrets in custom app headers.
- App profiles may alter cookie mode, trusted domain, third-party cookie setting, downloads, scripts, headers and web content. Verify the generated artifact rather than reusing the default profile's disclosures.
- The current source does not establish an exhaustive SDK/network inventory or the real server's storage periods. Check the actual release APK, WebView traffic, linked website and deployed backend.
- Independent app operators and distributors must establish their own controller identity, applicable legal bases, recipients, retention, rights and transfer safeguards. Do not make Starlight Unit Studios the default controller of unrelated apps.

See [Privacy release checklist](PRIVACY_RELEASE_CHECKLIST.md). Related Game privacy PR: https://github.com/Starlight-Unit-Studio/Starlight-Unit-The-Game/pull/371 .
