# Security Review

I checked ShiftMate against the CM3147 Android Security Checklist.

| Area | Status | Evidence |
|---|---|---|
| Authentication | N/A | No accounts or logins |
| Data storage | Compliant | Private app storage only, `allowBackup="false"`, no external storage |
| Permissions | Compliant | Only INTERNET and POST_NOTIFICATIONS, with a rationale dialog |
| Networking | Compliant | HTTPS only, `usesCleartextTraffic="false"` |
| Input validation | Compliant | Profile fields are range and length checked; downloaded JSON is validated; Room uses parameterised queries |
| User data | Compliant | All data stays on the device; notifications show no pay data |
| WebView, credentials, API keys, cryptography | N/A | None used |
| IPC | Compliant | Only the launcher activity is exported; background work uses WorkManager |
| Dynamic code | Compliant | No external code is loaded; only JSON data is downloaded |

## Handling downloaded data
The tax rates file is fetched over HTTPS and never trusted blindly. Rates must be between 0 and 1, bands must be ordered, and the file size is capped. If validation or the network fails, the app uses its saved copy, then its built-in 2026/27 rates.

## Limitations
- Data is not encrypted at rest. This is acceptable for a prototype, but a Play Store release should use SQLCipher or similar.
- There is no app lock or biometric check, so anyone with the unlocked phone can see the shift history.
- The rates file is not digitally signed, so a compromised host could serve wrong, but valid-looking, rates.
- R8 code shrinking and optimisation is enabled for release builds (`optimization { enable = true }`), which makes reverse engineering the APK harder. It is not a defence against a determined attacker, so no secrets are stored in the app.