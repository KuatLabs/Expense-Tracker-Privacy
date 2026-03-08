# Google Play Data Safety Draft

Last updated: 2026-03-08

This draft is based on the current app codebase and should be reviewed in Play Console before submission.

## Product summary used for this draft

- App: `Expense Tracker`
- Developer: `Kuat Coding Lab`
- Package: `com.quwat.expensetracker`
- Optional Google sign-in: `Yes`
- Optional cloud backup: `Yes`
- Ads SDK included: `No`
- Analytics SDK included: `No`
- Exchange-rate endpoint used: `Yes`
- Default storage mode: `On device`

## High-confidence Play Console answers

### Does your app collect or share any of the required user data types?

- Answer: `Yes`

Reason:

- Optional Google sign-in collects account data.
- Optional cloud backup uploads user-created finance data.

### Is all user data collected by your app encrypted in transit?

- Answer: `Yes`

Reason:

- Firebase Authentication / Firestore use HTTPS/TLS.
- The exchange-rate endpoint is HTTPS.

### Do you provide a way for users to request that their data is deleted?

- Recommended answer for current build: `No in-app mechanism`

Reason:

- The app currently does not expose a dedicated in-app deletion flow for optional cloud backup data.
- The privacy policy includes a developer-contact deletion request path, but Play Console wording should be reviewed carefully before claiming a built-in deletion mechanism.

## Recommended data declarations

### 1. Personal info -> Email address

- Collected: `Yes`
- Shared: `No`
- Optional: `Yes`
- Purpose:
  - App functionality
  - Account management

Why:

- Google sign-in returns the user's email when the user chooses to sign in.

### 2. Personal info -> Name

- Collected: `Yes`
- Shared: `No`
- Optional: `Yes`
- Purpose:
  - App functionality
  - Account management

Why:

- Google sign-in may return a display name.

### 3. Personal info -> User IDs / identifiers

- Collected: `Yes`
- Shared: `No`
- Optional: `Yes`
- Purpose:
  - App functionality
  - Account management

Why:

- Firebase user ID / Google-auth identity is used to associate cloud backup records with the signed-in user.

### 4. Financial info -> Other financial info

- Collected: `Yes`
- Shared: `No`
- Optional: `Yes`
- Purpose:
  - App functionality

Why:

- When cloud backup is enabled, the app uploads transactions and related finance records to Cloud Firestore.

## Recommended "not collected" declarations

Mark these as `No`, unless you later add the feature:

- Location
- Contacts
- Photos and videos
- Audio files
- Files and docs
- Calendar
- Health and fitness
- Messages
- App activity
- Web browsing history
- Search history
- Device or other IDs for advertising

## Important review notes

### Exchange-rate service

The app requests exchange rates from a remote HTTPS service. This draft does not declare that service as collecting a Play data type because the current app code does not itself submit user-entered personal fields there. If your service logs or stores identifiable request data in a way that should be disclosed, review this answer before submission.

### Cloud backup scope

Cloud backup is optional, but because users can enable it and upload financial records, Play data declarations should still treat that data type as collected.

### Data sharing

Recommended answer: `No`

Reason:

- The current app uses service providers for app operation, not advertising or sale of data.
- Review this carefully if any third-party business use is added later.

## Closed testing note

For Closed testing, the Data safety section still needs to be completed before rollout.

## Suggested final Play Console wording workflow

1. Open `Policy and programs` -> `App content` -> `Data safety`.
2. Use the declarations above as the first pass.
3. Re-check the wording of the deletion question before submitting.
4. Keep the public privacy policy URL ready:
   - if you publish the included HTML via GitHub Pages, use the final public page URL there.
