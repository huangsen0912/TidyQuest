# TidyQuest Cross-Platform App (Android Pad & iPad)

Lightweight Capacitor wrapper for `https://quest.spoplar.cv` with native camera/photo permissions and tablet orientation support.

## Android Pad (APK)

1. Push this repository to GitHub (`https://github.com/huangsen0912/TidyQuest.git`).
2. Open the **Actions** tab on GitHub and run/open the **Build Android APK** workflow.
3. Download the `tidyquest-android-debug` artifact (`app-debug.apk`) and install it on your Android Pad.

## iPad (iOS / iPadOS)

Requires a Mac with **Xcode** and **CocoaPods** installed:

```bash
npm install
npx cap sync ios
npx cap open ios
```

In Xcode, select your **Team** under *Signing & Capabilities*, connect your iPad, and click **Run**.
