# How It Works

Voela is a single-activity Android app built with Kotlin and Jetpack Compose. Everything, including audio extraction and separation, runs on the device.

## App structure

- **UI**: Jetpack Compose with Material 3, dark mode only. Navigation Compose handles screen transitions.
- **State**: each screen has a ViewModel that exposes a StateFlow of UI state.
- **Background work**: long tasks (extraction, separation, saving, splitting) run in WorkManager foreground workers, so they survive the app being sent to the background.
- **Preferences and library**: stored with DataStore.

## On-device vocal separation

Voela separates vocals from the instrumental with no server involved.

- **Fast engine**: a Spleeter model run through the sherpa-onnx runtime. Quick, and good for most tracks.
- **Best engine (DTTNet)**: a native pipeline written in C. Audio is read as a stream, transformed to the frequency domain with an STFT (using KissFFT), run through the DTTNet model with ONNX Runtime, then converted back with an inverse STFT. It processes in overlapping windows and streams through the track, so memory use stays low even for long audio.
- The model is bundled with the app (about 22 MB), so separation works fully offline.
- The instrumental stem is produced by subtracting the estimated vocals from the original mix.

## Audio extraction

- YouTube extraction uses youtubedl-android (a yt-dlp wrapper) running on the device.
- Voela downloads a single pre-muxed audio stream, so it does not need ffmpeg for extraction.

## In-app updates

- Voela queries the GitHub Releases API for the latest release and compares its version against the installed one.
- A new release is downloaded to a private cache and handed to the system installer through a FileProvider, using the install-packages permission. No third-party update library is involved.
- The check is throttled to once a day, and a version you dismiss is remembered so it does not prompt again.

## Formats and encoding

- **M4A (AAC)** is produced with Media3 Transformer.
- **MP3** (320 or 192 kbps) is encoded with a bundled build of LAME.
- **WAV** is written as uncompressed PCM.
- Audio splitting cuts losslessly where possible (a stream copy for AAC sources) and only re-encodes when the target format requires it.

## Storage model

Voela keeps two clearly separated storage zones.

- **App-private library**: working copies of completed items, kept inside the app's private storage. These are tracked, show their size, and can expire through auto-clear.
- **Public exports**: anything you save lands in your own Music folder under `Music/Voela`, in `YouTube Downloads`, `Vocal Splits`, or `Audio Splits`. These files are yours and are never removed by the app.

## Tech stack

- Kotlin, Jetpack Compose, Material 3
- Navigation Compose, Lifecycle ViewModel, StateFlow
- Media3 ExoPlayer and Transformer
- WorkManager foreground workers
- DataStore for preferences and library state
- Native JNI: KissFFT and ONNX Runtime for DTTNet, LAME for MP3
- youtubedl-android for YouTube extraction
- Target: arm64-v8a, minSdk 26, compileSdk 36, dark mode only
