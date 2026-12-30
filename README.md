# HEY NAKSHATRA Android starter

This is a fresh native Android/Jetpack Compose starter with an animated mood avatar, basic Android speech recognition, Android Text-to-Speech setup, and a text input UI.

## Important status
- This is a UI/voice-interaction prototype, NOT the complete NAKSHATRA AI assistant.
- The chat reply is currently a placeholder. No Gemini/GPT/open-weight model, web search, camera, file/video analysis, cross-device sync, wake-word service, or real phoneme lip-sync is connected yet.
- Speech recognition and voice output depend on the Android device's installed speech/TTS services and supported languages. The initial recognition locale is Tamil (India); multilingual switching needs further implementation.
- Avatar mouth animation is a speaking-state animation, not accurate phoneme-driven lip-sync.

## Build APK without a laptop (GitHub Actions)
1. Create a new empty GitHub repository using the GitHub mobile app/browser.
2. Upload all files and folders from this project, including `.github/workflows/build-apk.yml`.
3. Open the repository's **Actions** tab, select **Build HEY NAKSHATRA APK**, and tap **Run workflow**.
4. When the run succeeds, open it and download the `HEY-NAKSHATRA-debug-apk` artifact.
5. Extract the downloaded artifact ZIP on your phone and install `app-debug.apk`. Android may ask permission to install apps from that source.

No API key is included. The project uses free Android platform speech/TTS services where available.
