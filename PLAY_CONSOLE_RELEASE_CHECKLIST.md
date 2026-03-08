# Play Console Release Checklist

Last updated: 2026-03-08

## Current Android release snapshot

- App name: `Expense Tracker`
- Developer / publisher name: `Kuat Coding Lab`
- Package name: `com.quwat.expensetracker`
- Version name: `1.0.0`
- Version code: `1`
- Min SDK: `24`
- Target SDK: `36`
- Release bundle: `build/app/outputs/bundle/release/app-release.aab`
- Firebase project id: `expense-tracker-4f3b7`
- Upload certificate SHA-1: `74:19:42:14:0F:59:FE:E2:44:23:26:93:BA:6D:3F:38:4C:F0:B6:ED`
- Upload certificate SHA-256: `AD:A8:2E:7C:FF:16:40:30:D2:05:EC:35:A2:13:F5:63:76:9B:37:75:37:77:68:CD:62:A8:B0:1A:5C:C4:4E:49`

## Already prepared in this project

- Release signing is configured with a non-debug upload keystore.
- `flutter build appbundle --release` completes successfully.
- App icon is prepared and generated for Android and iOS.
- In-app About dialog includes:
  - developer name
  - privacy policy summary
  - MIT license reference
- MIT license file exists at `LICENSE`.
- Google services config exists for Android: `android/app/google-services.json`.

## Manual Play Console items still required

- Add a public support email in Play Console.
- Host the privacy policy from `docs/PRIVACY_POLICY.md` on a public, non-editable URL.
- Prepare store listing text:
  - app title
  - short description
  - full description
- Prepare listing graphics/screenshots:
  - phone screenshots
  - 512x512 icon is already available from the app assets
- Choose app category and tags in Play Console.
- Complete the content rating questionnaire.
- Confirm the app does not show ads. Current codebase does not include ad SDKs.
- Review Data safety answers before submission.
- Verify developer profile/contact details in Play Console.

## Data safety working draft

This is a release-prep draft based on the current codebase. Final answers must be confirmed in Play Console before publishing.

### Core behavior

- Offline/local use is supported.
- Optional Google sign-in is available.
- Optional cloud backup is available after Google sign-in.
- Exchange rates are fetched from a remote HTTPS exchange-rate service.

### Data that may be transmitted off-device

- Google account data when the user signs in:
  - email address
  - user ID
  - display name
  - profile photo URL
- Cloud backup payload when the user enables cloud backup:
  - transactions
  - categories
  - recurring plans
  - planner/settings data contained in the backup payload
- Network/request metadata that is normally present in HTTPS requests to Firebase/Google services and the exchange-rate service

### Draft answers to verify

- Data collected:
  - `Personal info -> Email address`: likely `Yes` when Google sign-in is used
  - `Personal info -> Name`: likely `Yes` if Google profile name is returned
  - `Photos and videos`: likely `No`
  - `Financial info`: likely `Yes` if cloud backup is enabled because user-created finance records are uploaded
  - `App activity`: likely `No`
  - `Device or other IDs`: likely `Yes` for Firebase/Google account identifiers if Play interprets Firebase user IDs under identifiers
- Data shared:
  - `No` for selling/sharing with third-party advertisers
  - `Transferred to service providers` should be reviewed for Google/Firebase and the exchange-rate endpoint
- Data is encrypted in transit:
  - `Yes`, based on HTTPS endpoints in the current code
- Data can be deleted on request:
  - `Needs product decision / implementation review`

## Important release risk

- The app offers optional Google sign-in and cloud backup, but there is currently no dedicated in-app flow to delete backed-up account data. Before production rollout, review whether Play Console will require an account deletion answer or flow for this app.

## Upload steps

1. Create the app in Play Console with package name `com.quwat.expensetracker`.
2. Enroll in Play App Signing when prompted.
3. Upload `build/app/outputs/bundle/release/app-release.aab`.
4. Complete Store listing, App content, and Data safety sections.
5. Start with an internal testing track before production.

## Official references

- App signing / Play App Signing:
  - https://developer.android.com/guide/publishing/app-signing.html
- Prepare app for release:
  - https://developer.android.com/studio/publish/preparing
- Upload Android App Bundle:
  - https://developer.android.com/studio/publish/upload-bundle
- Target API requirements for Google Play apps:
  - https://support.google.com/googleplay/android-developer/answer/11926878
- User Data / privacy policy requirements:
  - https://support.google.com/googleplay/android-developer/answer/10144311
- Developer contact information in Play Console:
  - https://support.google.com/googleplay/android-developer/answer/139626
- Google Play package registration / developer verification:
  - https://developer.android.com/developer-verification/guides/google-play-console
