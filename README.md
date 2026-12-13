# DeutschFlow — Public APK Releases Hub

Welcome to the official public distribution repository for **DeutschFlow** (`com.deutschflow.app`) — a structured German language learning Android app (**A1 to B1**) based on the **Netzwerk neu** curriculum with Bengali grammar explanations, color-coded vocabulary (`der`/`die`/`das`), Redemittel, dialogues, and smart 10:00 PM daily reminders.

> **Note:** This repository hosts **public APK releases and changelogs only**. App source code is maintained privately.

---

## 📥 How to Download & Install the Latest APK

1. Go to the [**Latest Release**](https://github.com/apticorelearning/deutschflow-releases/releases/latest) page.
2. Under **Assets**, tap `DeutschFlow-vX.Y.Z.apk` to download it to your Android device.
3. Open the downloaded `.apk` file and allow **"Install from Unknown Sources"** when prompted by Android.
4. Launch **DeutschFlow** and tap **"Continue with Google"** to sync your progress privately.

---

## 🔄 Publishing a New Release (Maintainer Instructions)

1. Bump the version in `deutsch-flow-app/pubspec.yaml` (e.g., `version: 1.0.1+2`).
2. Update `CHANGELOG.md` in this repository with the release notes.
3. Build the release APK from the private app repository:
   ```bash
   flutter build apk --release
   ```
4. Gradle automatically outputs the versioned APK at `build/app/outputs/flutter-apk/DeutschFlow-v1.0.1.apk`.
5. Create a new GitHub Release in `apticorelearning/deutschflow-releases`:
   - **Tag version:** `v1.0.1` (must start with `v` and match `pubspec.yaml`)
   - **Release title:** `DeutschFlow v1.0.1`
   - **Description:** Paste the changelog section
   - **Attach binary:** Upload `DeutschFlow-v1.0.1.apk`
6. Publish the release. Both the **DeutschFlow Landing Page** and the **in-app Update Checker** automatically detect the new release via the GitHub Releases API.
