# OpenGlasses downloads

Public Android APK releases and update metadata. Application source is maintained
separately in a private repository. This repository contains release information,
not the app's source code or signing keys.

## Install

Open [Releases](https://github.com/MicahTheMyers/openglasses-downloads/releases)
and download the matching APK:

- **OpenGlasses Stock** uses the ordinary Meta camera SDK.
- **OpenGlasses Lab** has the same media, AI and theme features plus experimental
  higher camera requests. Higher requests do not prove 1080p/60 delivery.

Android 12 or newer is required. Update the matching installed app to retain its
local settings and history. Stock and Lab install separately. Install version
0.5.0 once to gain Settings → App updates for subsequent releases. Android asks
you to approve installation and may require allowing installs from the chosen
download source. No GitHub login or access token is needed for these downloads.

## Update channels

Beta is the development channel and currently the default. Stable is reserved
for deliberately promoted builds. In-app automatic checks run at most once per
day when opened; downloads require a tap and default to unmetered connections.
The app checks APK size, checksum, package/version and signing identity, then
opens Android's installer. Stop active capture/voice sessions before installation.

`updates.json` is the public channel feed. The feed is published after its APK
assets are available. GitHub's generated source archives contain only the public
files in this repository; they do not contain the application source.

## Development status

These are debug-signed development builds. Automated checks do not replace
physical phone/glasses testing. Use your own AI provider credentials and streaming
destinations. Camera availability, higher rates, audio/video behavior and live
services require device/account validation. Meta registration requirements and
provider/platform costs or eligibility still apply.
