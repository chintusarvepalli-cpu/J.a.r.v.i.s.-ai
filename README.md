# JARVIS AI — Android starter

This is Phase 1: a native Kotlin + Jetpack Compose Android app with:
- A futuristic blue dashboard
- Microphone permission request
- Tap-to-talk speech recognition (English India locale initially)
- Text-to-Speech response
- Basic commands: YouTube, Settings, Calculator, time and date

## Important limitations
- This starter does **not** implement an always-on "Hey Jarvis" hotword. Android background microphone restrictions mean this needs a separate, carefully permissioned foreground-service/wake-word phase.
- Telugu speech recognition availability depends on the speech service installed on the phone. Telugu TTS also depends on installed voice data.
- AI chat is not connected yet. Add it later through a secure backend; never put an API key in the APK.

## Build APK using GitHub on your phone
1. Create a GitHub repository and upload all files in this project.
2. Open the repository's **Actions** tab.
3. Select **Build JARVIS Android APK** and tap **Run workflow** (or push to `main`).
4. Open the completed workflow run.
5. Under **Artifacts**, download `jarvis-debug-apk`.
6. Extract the ZIP and install `app-debug.apk` on your Android phone. You may need to allow installation from your browser/files app.

## Local build
Requires JDK 17 and Gradle 8.9:
`gradle assembleDebug`

The APK is generated at:
`app/build/outputs/apk/debug/app-debug.apk`
