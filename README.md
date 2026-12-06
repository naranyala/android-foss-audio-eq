# Android Audio Equalizers & DSP

A curated catalog of audio equalizer apps, system effects, and developer libraries for Android. It includes free/open-source, proprietary, and paid options—not just apps with “equalizer” in the name.

> **Status note:** Android audio routing, supported effects, and compatibility vary by device, Android version, player, and whether the device is rooted. Store availability and pricing can change. Check each project’s current listing and license before installing or integrating it.

## Contents

- [Quick picks](#quick-picks)
- [Apps](#apps)
- [Developer APIs and libraries](#developer-apis-and-libraries)
- [Root vs. non-root solutions](#root-vs-non-root-solutions)
- [Android vs. Linux audio equalizers](#android-vs-linux-audio-equalizers)
- [Choosing an option](#choosing-an-option)
- [Contributing](#contributing)

## Quick picks

| Need | Start here |
| --- | --- |
| System-wide headphone correction without root | [Wavelet](#wavelet) |
| A standalone equalizer with extensive controls | [Poweramp Equalizer](#poweramp-equalizer) |
| Open-source Android DSP project to explore | [JamesDSP](#jamesdsp) |
| Build EQ into an Android app | [Android `android.media.audiofx`](#android-platform-audio-effects) |

## Apps

### Wavelet

- **Type:** App · **License:** Proprietary · **Cost:** Free with optional paid features (check current listing) · **Root:** Usually not required
- **Best for:** Headphone correction, AutoEq profiles, and per-app/system playback processing.
- Includes graphic and parametric EQ features; availability of features can depend on Android’s audio effects and playback path.
- Links: [Google Play](https://play.google.com/store/apps/details?id=com.pittvandewitt.wavelet) · [Website / support](https://pittvandewitt.com/)

### Poweramp Equalizer

- **Type:** App · **License:** Proprietary · **Cost:** Paid unlock / trial availability varies · **Root:** Usually not required
- **Best for:** A configurable system equalizer, especially with supported music players.
- Offers multi-band EQ, tone controls, and configurable processing. Compatibility is not universal; consult its help pages for your Android version and player.
- Links: [Google Play](https://play.google.com/store/apps/details?id=com.maxmpz.equalizer) · [Poweramp site](https://www.poweramp.com/)

### JamesDSP

- **Type:** App / Android DSP project · **License:** Open-source project (confirm the license in the specific repository) · **Cost:** Free · **Root:** Some builds and features require root
- **Best for:** Users interested in configurable DSP effects and community-maintained Android audio modifications.
- There are multiple forks and builds, and installation/compatibility can be device-specific. Review the project’s instructions carefully before installing system modifications.
- Links: [JamesDSP on GitHub](https://github.com/JamesDSP) *(project organization; check its repositories for the relevant Android build)*

### ViPER4Android FX

- **Type:** App / audio modification · **License:** Source and redistribution terms vary by component and fork · **Cost:** Free · **Root:** Generally required
- **Best for:** Experienced users of rooted devices seeking a broad collection of audio effects.
- A long-running Android audio-mod ecosystem rather than a dependable, universally compatible Play Store app. Active maintenance and Android-version support vary between forks.
- Links: [ViPER4Android community project](https://github.com/AndroidAudioMods/ViPER4Android)

### Neutralizer

- **Type:** App · **License:** Proprietary · **Cost:** Free (check current listing) · **Root:** Usually not required
- **Best for:** Personalizing headphone response through a hearing-based calibration workflow.
- Its availability and compatibility may vary. It is not a substitute for clinical hearing assessment.
- Links: [Google Play](https://play.google.com/store/apps/details?id=com.jazibkhan.neutralizer)

## Developer APIs and libraries

### Android platform audio effects

- **Type:** Platform API · **License:** Android platform / SDK terms · **Cost:** Included with Android
- Android provides `android.media.audiofx` effects including [`Equalizer`](https://developer.android.com/reference/android/media/audiofx/Equalizer), [`DynamicsProcessing`](https://developer.android.com/reference/android/media/audiofx/DynamicsProcessing) (API 28+), `BassBoost`, `Virtualizer`, and `PresetReverb`.
- These are attached to an audio session and depend on device implementations. They do **not** guarantee a global, system-wide effect, nor identical behavior across manufacturers. Check API-level requirements and runtime effect availability.

### FFmpeg audio filters

- **Type:** Native multimedia library / command-line toolkit · **License:** LGPL or GPL depending on build configuration · **Cost:** Free/open source
- Useful when your app owns the decode/process pipeline or for offline processing. Filters such as `equalizer`, `anequalizer`, and `firequalizer` can provide EQ without relying on device audio effects.
- It is not a drop-in system-wide Android equalizer; packaging FFmpeg requires attention to ABI, build configuration, and license obligations.
- Links: [FFmpeg filters documentation](https://ffmpeg.org/ffmpeg-filters.html) · [FFmpeg licensing](https://ffmpeg.org/legal.html)

## Root vs. non-root solutions

On Android, audio equalizer solutions fall into two main architectural tiers—**non-root (app-level / session-based)** and **root (system / HAL-level)**—plus a middle-ground tier using **ADB / Shizuku** permissions. Understanding how they attach to the audio pipeline clarifies why certain apps work everywhere while others miss specific players or require unlocking the bootloader.

| Aspect | Non-Root Solutions | Root Solutions (Magisk / KernelSU) |
| --- | --- | --- |
| **How it works** | Attaches Android's built-in `android.media.audiofx` (`DynamicsProcessing` / `Equalizer`) to active `AudioSessionId`s, or embeds DSP directly inside a self-contained media player. | Injects native C/C++ DSP libraries (`.so` effect libraries) directly into `/vendor/etc/audio_effects.xml` (or system audio HAL / AudioFlinger) to run inside `audioserver`. |
| **System-wide reach** | **Partial / player-dependent.** Works on apps that broadcast audio sessions (Spotify, YouTube Music, etc.). Often misses games, browsers, calls, or low-latency AAudio/OpenSL ES streams unless ADB `DUMP` is granted. | **True global processing.** Intercepts virtually every audio stream mixed by AudioFlinger, including games, browsers, system sounds, and apps that never open an effect session. |
| **DSP & audio capabilities** | Constrained by Android's `DynamicsProcessing` API (parametric/graphic EQ, multiband compressor, limiter) and OEM framework limits. | Full custom DSP pipelines: FIR/IIR convolution (VIPER-DDC / IRS impulse responses), crossfeed, tube simulators, analog modeling, dynamic bass, and custom spatializers. |
| **Compatibility & stability** | Safe and easy to install/uninstall. Rarely causes bootloops, though OEM battery optimization can kill the background service or OEM sound suites (Dolby/Dirac) may conflict. | Fragile across OS updates and OEMs. Requires unlocked bootloader, SELinux policy patching, and sometimes companion modules (like Audio Modification Library) when multiple audio mods are installed. |
| **Play Integrity / Banking apps** | Fully preserved; no bootloader unlock or system modification needed. | Bootloader unlock and root can trip Play Integrity / SafetyNet checks, requiring hiding/spoofing workarounds for banking, DRM, or work apps. |
| **Representative examples** | Wavelet, Poweramp Equalizer, Neutralizer, RootlessJamesDSP, built-in player EQs (Poweramp, USB Audio Player PRO). | ViPER4Android FX, Root JamesDSP, system-wide Dolby Atmos / Dirac ports. |

### The middle ground: ADB permissions & Shizuku (Rootless)

Several modern non-root equalizers bridge the gap without requiring an unlocked bootloader:

- **`DUMP` permission via ADB:** Granting `android.permission.DUMP` over USB/wireless debugging (e.g., `adb shell pm grant ... android.permission.DUMP`) allows apps like **Poweramp Equalizer** and **Wavelet** (legacy/enhanced mode) to inspect `AudioFlinger` / media session dumps and discover audio sessions from apps that do not explicitly broadcast `ACTION_OPEN_AUDIO_EFFECT_CONTROL_SESSION`.
- **Android 10+ Audio Playback Capture (`AudioPlaybackCapture` / Shizuku):** Apps such as **RootlessJamesDSP** can capture internal playback audio (for apps that allow capture) and process it through a full custom C++ DSP engine—bringing convolution and advanced effects to non-root devices, though DRM-protected streams (e.g., Netflix, some Spotify/Tidal tracks) or apps opting out of `allowAudioPlaybackCapture` are blocked by Android.
- **Self-contained player DSP:** Dedicated players (like Poweramp Music Player, Neutron, or USB Audio Player PRO) bypass Android's `audiofx` limitations by running their own 64-bit floating-point EQ/DSP engine before handing PCM audio to the OS or directly to a USB DAC.

### Trade-offs when choosing between root and non-root

- **Choose non-root** if you primarily listen through mainstream music/podcast apps, use banking or DRM-sensitive apps, or want zero risk of breaking system audio after an OTA update.
- **Choose ADB-enhanced non-root** if your preferred streaming apps fail to trigger standard EQ detection, or if you want RootlessJamesDSP features without unlocking your bootloader.
- **Choose root** only if you already maintain a rooted device (Magisk / KernelSU) and need true global DSP (including games, browsers, and non-session apps), custom convolver/IRS profiles across all streams, or removal/replacement of intrusive OEM audio tuning.

## Android vs. Linux audio equalizers

Although Android is built on top of the Linux kernel, equalizers behave very differently on Android compared to traditional desktop Linux (PulseAudio / PipeWire / ALSA). Understanding these differences helps explain why Android equalizers often face compatibility quirks.

| Aspect | Android Audio Equalizers | Linux Audio Equalizers (PipeWire / PulseAudio) |
| --- | --- | --- |
| **System architecture** | App $\rightarrow$ Android Audio Framework $\rightarrow$ `audioserver` (AudioFlinger) $\rightarrow$ Vendor Audio HAL $\rightarrow$ ALSA / Kernel. | App $\rightarrow$ Sound Server (PipeWire / PulseAudio / JACK) $\rightarrow$ ALSA $\rightarrow$ Kernel. |
| **Global interception** | **Restricted by sandbox.** Apps cannot freely tap into another app's stream without root, explicit session broadcasts, or ADB `DUMP` permission. | **Native and transparent.** PipeWire and PulseAudio treat every stream as a modular node; virtual sinks easily intercept any or all audio. |
| **Session coupling** | Requires matching the target app's `AudioSessionId`. If an app does not broadcast `ACTION_OPEN_AUDIO_EFFECT_CONTROL_SESSION`, standard EQs cannot attach. | Independent of target apps. Audio routing is managed at the sound server level regardless of player cooperation. |
| **Bypass & offloading** | **Frequent bypass.** Hardware DSP offloading (e.g. Qualcomm Hexagon), FastMixer, AAudio MMAP, and bit-perfect USB direct modes bypass `AudioEffect` entirely. | Software filters sit directly in the processing graph. Stream offloading rarely bypasses user-configured sinks unless explicitly directed to raw ALSA hardware. |
| **Plugin standards** | **No desktop plugin standard.** Uses proprietary NDK engines or Android's built-in `android.media.audiofx` / `DynamicsProcessing` APIs. | **Standardized plugin ecosystems.** Rich support for LADSPA, LV2, VST3, and CLAP plugins (e.g., via EasyEffects, Calf, LSP). |
| **Root requirement** | Non-root apps rely on OEM audiofx hooks. Deep system-wide DSP replacement (ViPER4Android, JamesDSP) requires Root / Magisk / KernelSU to patch HALs or `audio_effects.xml`. | Root is never required. Any desktop user can run full parametric EQ, convolution filters, and multiband dynamic processors. |
| **Background execution** | Aggressive OEM battery savers, Doze mode, and memory management can kill EQ background services or drop effects during playback. | Background audio daemons run uninterrupted with realtime scheduling (`RTKit`) without aggressive mobile task killing. |

### Key takeaways for Android users and developers

1. **Why "Global EQ" fails on some Android apps:** Streaming apps that use custom native audio engines (e.g. games, certain media players, or low-latency AAudio paths) frequently omit opening an `AudioEffect` session. Without root or ADB permission workarounds (like Wavelet's enhanced session listener), third-party non-root equalizers will simply not hear or process that audio.
2. **Hardware and Vendor fragmentation:** Every phone manufacturer (OEM) packages their own audio HAL, custom tuning (e.g., Dolby Atmos, Dirac, SoundAlive), and effect configuration (`audio_effects.xml`). An EQ app that works flawlessly on a Pixel may fail or sound distorted on a Xiaomi or Samsung device due to conflicting OEM audio effects.
3. **Bit-perfect vs. Equalized:** On Android, achieving bit-perfect high-resolution output to an external DAC requires bypassing Android's resampler and audio framework (using apps like USB Audio Player PRO or HibyMusic). Doing so completely circumvents non-root system equalizers. On Linux, PipeWire can route through floating-point equalizer filters while dynamically switching hardware sample rates or maintaining bit-perfect streams when desired.

## Choosing an option

- **Want system-wide processing?** Start with a non-root app, but test your actual players and output route (speaker, wired headphones, USB DAC, Bluetooth). Android may bypass or restrict effects on some paths.
- **Building an app?** Use the platform effects when device-provided processing is sufficient. For consistent sound across devices, process audio in your own playback pipeline instead.
- **Need headphone-specific correction?** Look for a measured profile for the exact headphone model and revision. EQ cannot restore information lost to clipping or compensate perfectly for individual fit and hearing.
- **Considering root or a Magisk module?** Verify that the project supports your Android release and device, read installation and recovery instructions, and back up first.
- **Open-source matters?** “Free” does not mean open source. Check the actual source repository and license for the app and any bundled DSP components.

## Contributing

PRs are welcome. Please add entries that are Android-relevant and identify whether they are apps, platform APIs, or reusable libraries. Include:

1. Project name and working primary link.
2. License (link to the license or source; use **unknown** rather than guessing).
3. Price/free tier, root requirement, and last-known maintenance status where available.
4. What the EQ/DSP does and any important Android/device limitations.

Keep claims factual and distinguish verified project information from community reports. Please update stale links and pricing rather than adding duplicate entries.
