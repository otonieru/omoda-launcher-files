# omoda-launcher-files

Supporting repository for Omoda Launcher Project: files the launcher downloads.

## Google speech app, version 2 (launcher 4.94 and newer)

[`google-speech-2.apk`](google-speech-2.apk) is based on the APK published by [fangkampanat/google-tts-microg](https://github.com/fangkampanat/google-tts-microg), where its patch source and licence are. Changed here:

- Accepts microG RE builds signed by Morphe, so voice downloads work
- Indonesian and British English voices are included
- Signed with a different key: it can't be installed over the first version, which has to be uninstalled first (the launcher does that)

- Package `com.google.android.tts`, version code 210673049, ARM64
- SHA-256 `249e442f2d75a66342a70792e25c1dc3a8b859374bc4a88129661e10b52c6e97`

## Google speech app, first version (launcher 4.93 and older)

[`google-speech.apk`](google-speech.apk) is an unchanged copy of the APK published by [fangkampanat/google-tts-microg](https://github.com/fangkampanat/google-tts-microg), where its patch source and licence are.

- Package `com.google.android.tts`, version code 210673049, ARM64
- SHA-256 `dc06b9020696c060a3d40aa2d9ac75b933169b55d533ca9b70f2fa2439f72a76`

Unofficial. Not affiliated with Google. Don't replace or remove either file: each launcher version installs only the one with its SHA-256.
