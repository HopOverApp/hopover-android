<p align="center">
  <img src=".github/hopover-logo.svg" alt="HopOver" width="140" height="140">
</p>

<h1 align="center">HopOver for Android</h1>

<p align="center">
  <b>Free app for local clubs and meetups</b>, starting in Vilnius, Lithuania.<br>
  Runs, hikes, board games, language cafés and more. Every feature free, no ads, no data selling.
</p>

<p align="center">
  <a href="https://github.com/hopOverApp/hopover-android/releases/latest/download/hopover.apk"><b>⬇ Download the latest APK</b></a>
  &nbsp;·&nbsp;
  <a href="https://get.hopoverapp.com">Step-by-step install guide</a>
  &nbsp;·&nbsp;
  <a href="https://hopoverapp.com">hopoverapp.com</a>
</p>

---

This repository holds the signed Android releases of HopOver. HopOver isn't on Google Play yet, so Android installs it straight from here. There's no source code in this repository.

## Install

1. **Samsung only:** turn off *Settings → Security and privacy → Auto Blocker* while you install (you can turn it back on afterwards).
2. Download [`hopover.apk`](https://github.com/hopOverApp/hopover-android/releases/latest/download/hopover.apk). If the browser warns about the file, choose **Download anyway**.
3. If Android asks, allow your browser to install apps (**Allow from this source**). It only asks the first time.
4. Tap **Install**. Google Play Protect may ask to scan it first: tap **Scan app**, then **Install**.
5. Open HopOver and sign in with Google or your email.

Pictures of each step: **[get.hopoverapp.com](https://get.hopoverapp.com)**

**Needs** Android 7.0 or newer and about 200 MB of free space.

## Updates

You only install from here once. When a new version is out, HopOver tells you and installs it from inside the app (Android asks once to allow HopOver to install updates). Every version is listed under [Releases](https://github.com/hopOverApp/hopover-android/releases).

## Check the download is genuine

Every release is signed with the same HopOver key. Its certificate fingerprint (SHA-256):

```
C8:07:84:FE:14:43:37:7C:D0:22:1B:65:66:41:B0:68:F4:66:C5:6C:63:E5:DE:2B:DB:59:01:76:25:79:A2:13
```

Check it with `apksigner verify --print-certs hopover.apk` (Android SDK build tools). Each release also lists the APK's own SHA-256; compare it with `shasum -a 256 hopover.apk` (Mac), `sha256sum hopover.apk` (Linux) or `certutil -hashfile hopover.apk SHA256` (Windows).

**"App not installed"?** You probably have a copy signed with a different key, such as a test version. Uninstall HopOver and install it again: your account, groups and events are kept.

## Other ways to use HopOver

- **iPhone:** [App Store](https://apps.apple.com/lt/app/hopover-clubs-meetups/id6846373863) (Lithuania and India)
- **Any browser:** [app.hopoverapp.com](https://app.hopoverapp.com)

## Help

Questions or problems: [hopoverapp.com/contact](https://hopoverapp.com/contact) or hello@hopoverapp.com
