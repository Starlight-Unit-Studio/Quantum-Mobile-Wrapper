# Per-app privacy release checklist

Required evidence for any externally distributed Quantum Mobile Wrapper app; do not treat this as completed Google Play declarations.

- [ ] Record app name, package, actual publisher/controller, support/privacy contact and publicly accessible, app-specific privacy policy URL. Include a discoverable link/text within the app, before account creation where applicable. Independent targets must never silently use the Game notice.
- [ ] Inspect final Android manifest, SDKs/dependencies, configured web origins, redirects, file picker, permissions, Safe Browsing, external links, custom scripts, header scope, downloads, cookies and DOM storage, native media/assets and service-worker storage. Inventory local versus server-side processing and recipients.
- [ ] Review necessity of third-party cookie access and persistent session cookies. Assess section 25 TDDDG and GDPR purpose/consent requirements for each device access. Test all three persistence modes, logout, server invalidation, app data clear, reinstall, and isolation across generated packages.
- [ ] Review HTTP downloads and custom headers in AppDownloadListener. Confirm no secrets/cookies are exposed to unauthorized destinations or insecure transport; test redirects, external links, and public versus private storage. This item is open, not claimed fixed.
- [ ] Test privacy access on Android API 23 and API 36, on small screens, without an account and after logout. Ensure app target policy and the in-app text agree.
- [ ] If distributing via Google Play: complete Data safety from the actual app/backend including collection/sharing, purposes, security, and deletion. Supply the live privacy URL in Play Console; if account creation is available, provide discoverable in-app and external deletion paths and disclose justified retention. Verify the target's actual process.
- [ ] Confirm GDPR controller details, legal bases, recipients, transfers, retention, rights, processor agreements and any applicable special category/minor requirements. Document the release sign-off separately.
- [ ] Run Android lint, unit tests, APK build, API 23 smoke test and target-specific device acceptance. Do not record unrun tests as passed.

References:
- https://support.google.com/googleplay/android-developer/answer/10144311
- https://support.google.com/googleplay/android-developer/answer/13327111
- https://eur-lex.europa.eu/eli/reg/2016/679/oj
- https://www.gesetze-im-internet.de/ttdsg/__25.html
