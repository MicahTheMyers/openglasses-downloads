# OpenGlasses downloads

Public Android APK releases and update metadata. App source and signing keys stay in a separate private repository.

## Install

Download the single **OpenGlasses** APK from [v0.7.0](https://github.com/MicahTheMyers/openglasses-downloads/releases/tag/v0.7.0) or [browse releases](https://github.com/MicahTheMyers/openglasses-downloads/releases).

From 0.7.0, Stock and Lab are consolidated into one app. The unified APK updates the former Lab installation in place, retaining its glasses link, settings and history. Legacy Stock uses a different Android package; its private data is not automatically merged. Keep or disable it if you need that data.

Android 12+ is required. These are debug-signed beta builds. Android may ask to allow installation from your chosen source. No GitHub login or access token is needed.

## Features and testing

1080p and 60/30/24/15 fps are ordinary Capture settings, with no Lab enable switch. Physical tests on one Pixel 10 Pro and linked glasses measured 1080 × 1920 at about 59.7 fps with phone microphone audio. Actual results depend on device and connection; Studio effects may reduce frame rate.

Local AI uses Gemini Nano on supported phones. Initial model setup can need internet and storage. Local mode has no API key or automatic cloud fallback. Name and personality are configurable. Cloud providers remain optional and use your credentials. Live local speech/TTS, disconnected-network operation and sustained concurrent local AI/recording need further validation.

## Updates

Settings → App updates offers Beta and Stable channels. Automatic checks run at most once per day when opened. Downloads require a tap and default to unmetered connections. APK size, checksum, package/version and signing identity are verified before Android's installer opens.

The existing experimental feed key is retained internally for former Lab compatibility; it now points to the single unified APK. The legacy Stock entry remains at its final release. Assets are uploaded and verified before updates.json is published.

GitHub-generated source archives contain only these public files, not application source. Test recordings, logs and signing material are never included here. Meta device/registration requirements and cloud/platform eligibility still apply.
