# Privacy and FAQ

## Privacy

Voela is built to keep your audio on your device.

- All processing, including YouTube extraction and vocal separation, runs locally.
- Nothing is uploaded, and the app needs no account.
- The app works offline once a track is on your phone.
- Files you export are written to your own `Music/Voela` folder. The working library is kept in the app's private storage and never leaves the device.

## Terms of use

Voela respects YouTube's Terms of Service. Please extract only audio that you have the right to use.

## FAQ

**Does Voela work offline?**
Yes. Extraction needs a network connection to reach YouTube, and the update check reaches GitHub, but separating, trimming, and splitting all work offline.

**How do I update the app?**
Voela checks for a new release once a day and prompts you when one is available. You can also check any time from Settings, under About Voela. Updates download and install from inside the app; nothing else is sent anywhere, only the version check and the APK download.

**Where are my files saved?**
Exports go to `Music/Voela`, split into `YouTube Downloads`, `Vocal Splits`, and `Audio Splits`. You can open this folder from Settings.

**What is the difference between the Fast and Best engines?**
Fast is quicker and good for most tracks. Best uses a higher-quality model and takes longer, with sharper separation.

**Why did a library item disappear?**
Library items can auto-clear after a period of disuse (7 days by default, configurable on the Library screen). Files you exported to Music are never removed by auto-clear.

**Which devices are supported?**
Android 8.0 (API 26) and newer, on arm64-v8a phones.

**Which formats can I export?**
M4A (AAC), MP3 at 320 or 192 kbps, and WAV.
