# Lenger — Non-Functional Requirements

| ID | Area | Requirement |
|---|---|---|
| NFR-01 | Privacy | No bank, card or payment-provider connection. Card names are user-chosen labels, never card numbers. No ads and no data sales |
| NFR-02 | Data | Data stored in the cloud per user account. No offline mode in Phase 1: saving is blocked without a connection and form input is kept |
| NFR-03 | Compliance | Terms and privacy consent at sign-up. In-app account deletion removes all data permanently (KVKK / GDPR, App Store). Full CSV export before deletion |
| NFR-04 | Security | Generic login error; 15-minute lock after 5 failed attempts; password ≥ 8 characters with upper, lower case and a number; reset links single-use, valid 60 minutes, resend at most every 60 s; other sessions signed out after a reset; account deletion re-confirms with password or Google |
| NFR-05 | Integrity | Price history is never rewritten (versioned records). Double-tapping Save cannot create duplicates. Duplicate names warn but don't block |
| NFR-06 | Localisation | Device language by default, English fallback. English, Turkish, Spanish, Portuguese, German, Japanese. Decimal separator follows the language |
| NFR-07 | Accessibility | Field help opens on tap (no hover on mobile). Errors use colour plus icon and text. Dark theme by default, light theme available |
| NFR-08 | Transparency | The Info screen and History note state that amounts are user-declared, not verified payments |
| NFR-09 | Platform | Phase 1 PWA, installable. iOS web push requires the app to be added to the home screen. A future native iOS app with Google sign-in must also offer Sign in with Apple |
| NFR-10 | Notifications | Delivered at 09:00 local time; at most one budget alert per threshold per month; notifications kept 90 days |
| NFR-11 | Performance | Home pot animation ~2 s (overflow ~2.4 s) and must not block interaction. *Proposed:* respect the OS "reduce motion" setting |
