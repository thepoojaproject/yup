# Recharge Reminder

A simple recharge-expiry reminder app packaged for Android using Capacitor.

## Build APK with GitHub Actions

1. Create a new GitHub repository.
2. Upload/push all files from this project to the repository.
3. Open **Actions** in GitHub.
4. Run **Build Recharge Reminder APK** (or push to `main`/`master`).
5. Open the completed workflow run.
6. Download the `recharge-reminder-debug-apk` artifact.

The APK is a debug APK for testing and sideloading. For Play Store publishing, create a signed release build with your own signing key.

## Local development

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

## Data storage

Recharge records are stored in browser LocalStorage on the device. Clearing app data or uninstalling the app may remove locally stored records. Export records regularly.
