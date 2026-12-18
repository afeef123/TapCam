# TapCam
> **One tap. Clear, intentional recording.**
TapCam is an Android camera project focused on starting a recording quickly and continuing capture while you use other apps. It is built for transparent, consent-based recording. Follow local laws, respect privacy, and let people nearby know when recording is in progress.
[![Android build](https://github.com/afeef123/TapCam/actions/workflows/build-apk.yml/badge.svg?branch=main)](https://github.com/afeef123/TapCam/actions/workflows/build-apk.yml)
## What it does
- Start and stop a camera recording with a simple tap
- Keep capture available while the app is in the background, subject to Android permissions and foreground-service rules
- Package the Android project and build it through GitHub Actions
> Background camera access is controlled by Android. Recording must follow system permission, notification, and device requirements; TapCam is not intended for covert recording.
## Get the project
Download the [TapCam Android source ZIP](https://github.com/afeef123/TapCam/raw/refs/heads/main/TapCam-Android-v2.0.zip). An installable APK is not published as a GitHub release yet. Check the [Actions build page](https://github.com/afeef123/TapCam/actions) for build status and available artifacts.
## Build
1. Download and extract the source ZIP.
2. Open the Android project in Android Studio with the Android SDK installed.
3. Allow the required camera, microphone, and notification permissions when prompted.
4. Build and install the app on your Android device.
The GitHub Actions build workflow is available in the .github/workflows folder.
## Privacy and responsible use
Camera and microphone access are sensitive. Use TapCam only where you have the right to record and the people involved understand recording is taking place. Android may stop background capture depending on permissions, battery settings, device manufacturer, or OS version.
## About this project
TapCam is an independent Android project by [Afeef](https://github.com/afeef123). Contributions and issue reports are welcome.
