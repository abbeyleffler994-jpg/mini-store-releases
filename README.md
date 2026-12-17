# Mini Store APK Releases

Public GitHub Releases repository for the two Android apps powered by the shared `my-mini-store2` Firebase Firestore backend.

| App | Source | Android package ID | App name |
|---|---|---|---|
| User Mini Store | `index.html` | `com.hamza.ministore` | Mini Store |
| Mini Store Admin Panel | `admin.html` | `com.hamza.ministore.admin` | Mini Store Admin |

## Publish a release

Use a distinct tag for each app and version:

- User app: `ministore-v1.0.0`
- Admin app: `admin-v1.0.0`

1. Build the corresponding APK in Android Studio or your build system.
2. Rename the output clearly, for example:
   - `mini-store-v1.0.0.apk`
   - `mini-store-admin-v1.0.0.apk`
3. Open **Releases** on this repository and choose **Create a new release**.
4. Enter the app-specific tag exactly as named above.
5. Create or select the matching GitHub tag.
6. Add release title and notes.
7. Drag the `.apk` file into **Attach binaries**. Do not place it in Git LFS.
8. Publish the release.

### Admin Panel APK URL

For the Admin Panel release asset, copy this direct download format:

```text
https://github.com/abbeyleffler994-jpg/mini-store-releases/releases/download/admin-v1.0.0/mini-store-admin-v1.0.0.apk
```

Replace `admin-v1.0.0` and `mini-store-admin-v1.0.0.apk` with the exact tag and uploaded filename. Paste the resulting URL into the Admin Panel's **APK URL** field.

## Pre-release checklist

- [ ] This repository is set to **Public** so APK downloads do not require authentication or special repository permissions.
- [ ] The user app uses package ID `com.hamza.ministore`.
- [ ] The admin app uses package ID `com.hamza.ministore.admin`.
- [ ] Both package IDs are kept distinct so installing or updating one app does not overwrite the other.
- [ ] Release tags identify the app and version, without mixing app releases.
- [ ] The `.apk` filename and tag in the direct URL exactly match the uploaded asset.
- [ ] Both apps use the shared live `my-mini-store2` Firestore configuration.
- [ ] No demo, seed, test, or placeholder data is written to live Firestore.

## Live data rule

The repository and apps must remain aligned with a zero-demo-data setup: Firestore collections used in production should contain real application data only. Do not commit service-account keys, admin credentials, API secrets, or demo seeding scripts that are configured to run against live data.
