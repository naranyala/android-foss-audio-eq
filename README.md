# Android Audio Equalizers & DSP

A curated catalog of audio equalizer apps, system effects, and developer libraries for Android. It includes free/open-source, proprietary, and paid options—not just apps with “equalizer” in the name.

> **Status note:** Android audio routing, supported effects, and compatibility vary by device, Android version, player, and whether the device is rooted. Store availability and pricing can change. Check each project's current listing and license before installing or integrating it.

## Contents

- [Quick picks](#quick-picks)
- [Apps](#apps)
- [Apps by implementation language](#apps-by-implementation-language)
- [Developer APIs and libraries](#developer-apis-and-libraries)
- [Evaluating Android audio equalizers](#evaluating-android-audio-equalizers)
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

## Apps by implementation language

Language labels reflect GitHub's repository language metadata; projects may also use native code or other languages. Feature, license, and maintenance details can change.

### Dart / Flutter

- [Flick](https://github.com/moss-apps/Flick) — Flutter-based Android music player with a 31-band equalizer and a Rust audio engine. The repository metadata identifies Dart as its primary language; the DSP is not Dart-only. **License:** MIT.
- [Looper](https://github.com/sthrnilshaaa/looper) — Flutter music player for Android and desktop platforms; the project description lists an 18-band EQ and per-song presets. **License:** see the repository (metadata lists “Other”; verify the actual terms).
- [G-Music](https://github.com/zione-kushwaha/G-Music) — Flutter music-player project with equalizer integration through `equalizer_flutter`. **License:** not specified in the repository metadata.

### Java

- [FPlay](https://github.com/carlosrafaelgn/FPlayAndroid) — Android music player with equalizer and bass boost. **License:** BSD-2-Clause.
- [Android Music Player](https://github.com/KishanV/Android-Music-Player) — Java Android music-player project with equalizer, bass, and treble controls. **License:** MIT.

### Kotlin

- [VLC for Android](https://github.com/videolan/vlc-android) — Android media player with a configurable equalizer. GitHub identifies Kotlin as primary; VLC also uses native multimedia components. **License:** GPL-2.0-or-later.
- [PixelPlayer](https://github.com/PixelPlayerHQ/PixelPlayer) — Android music player with equalizer presets and additional audio effects. **License:** repository metadata lists “Other”; verify the actual terms.
- [Felicity](https://github.com/Hamza417/Felicity) — Android music player with graphic and parametric EQ and a native DSP engine. **License:** AGPL-3.0.
- [Music Player GO](https://github.com/enricocid/Music-Player-GO) — Android local music player with a built-in equalizer and system-equalizer fallback. **License:** GPL-3.0. The repository is archived.
- [OpenEQ](https://github.com/Turbofan3360/OpenEQ) — Open-source Android equalizer that adapts to device-supported bands. **License:** GPL-3.0. Android 8.0 or higher is documented; compatibility varies by player.
- [Equalizer314](https://github.com/bearinmindcat/Equalizer314) — Beta Kotlin app using `DynamicsProcessing` and `Visualizer` APIs. **License:** GPL-3.0-only. Its README documents session-zero conflicts and other known issues.

These are examples, not endorsements or proof of system-wide processing. Android effect support and behavior vary by device, Android version, player, and playback route.

## Developer APIs and libraries

### Android platform audio effects

- **Type:** Platform API · **License:** Android platform / SDK terms · **Cost:** Included with Android
- Android provides `android.media.audiofx` effects including [`Equalizer`](https://developer.android.com/reference/android/media/audiofx/Equalizer), [`DynamicsProcessing`](https://developer.android.com/reference/android/media/audiofx/DynamicsProcessing) (API 28+), `BassBoost`, `Virtualizer`, and `PresetReverb`.
- These are attached to an audio session and depend on device implementations. They do **not** guarantee a global, system-wide effect or identical behavior across manufacturers.

### FFmpeg audio filters

- **Type:** Native multimedia library / command-line toolkit · **License:** LGPL or GPL depending on build configuration · **Cost:** Free/open source
- Useful when the app owns the decode/process pipeline or for offline processing. Filters such as `equalizer`, `anequalizer`, and `firequalizer` can provide EQ without relying on device effects.
- It is not a drop-in system-wide Android equalizer; packaging FFmpeg requires attention to ABI, build configuration, and license obligations.
- Links: [FFmpeg filters documentation](https://ffmpeg.org/ffmpeg-filters.html) · [FFmpeg licensing](https://ffmpeg.org/legal.html)

### Additional integration and UI libraries

- [android_audioeffects](https://github.com/xeinebiu/android_audioeffects) — Kotlin helpers and views for attaching equalizer/bass effects to a player. **License:** unknown in repository metadata; verify before reuse.
- [device_equalizer](https://github.com/anandnet/device_equalizer) — Flutter plugin for opening or initializing a device equalizer. It bridges to Android behavior rather than providing a portable DSP engine. **License:** verify repository terms.
- [equalizer_flutter](https://github.com/Khuntarpit/equalizer_flutter) — Flutter equalizer integration candidate. Verify package/platform support, source licensing, and maintenance before recommending it.
- [mini-equalizer-library-android](https://github.com/claucookie/mini-equalizer-library-android) — Java animated equalizer view for UI visualization. This is not an audio-processing library. **License:** MIT.

## Evaluating Android audio equalizers

Use this checklist to compare an equalizer's **audio quality**, **feature completeness**, and **Android compatibility**. A long feature list is not proof of good sound, and a good-sounding demo on one phone does not establish broad compatibility. Record the device, Android version, app version, player, output route, and test conditions for every result.

### Separate the questions

Evaluate these dimensions independently:

- **Audio quality:** Does the effect implement the requested response accurately, predictably, and without unwanted artifacts?
- **Feature completeness:** Does it provide the controls and workflows its stated use case needs?
- **Compatibility and reach:** Which players and output routes actually pass through the effect?
- **Operational quality:** Is the effect stable, efficient, accessible, private, and maintainable?

Do not collapse these into a single “best EQ” label without publishing the evidence and trade-offs.

### Suggested scorecard

Score each category from 0 to 5, multiply by its weight, and publish the evidence and confidence alongside the score. Use **N/A** when a criterion does not apply; do not silently award full points.

| Category | Weight | What to assess |
| --- | ---: | --- |
| DSP correctness and sound quality | 30% | Filter behavior, response accuracy, headroom, noise/artifacts, channel behavior, and repeatability |
| Android routing and compatibility | 20% | Supported players, session attachment or capture method, output routes, bypass cases, and device/API coverage |
| Reliability and resource use | 15% | Crashes, effect lifecycle, interruptions, latency, CPU/battery impact, and recovery after route changes |
| Feature completeness for the stated use case | 15% | EQ controls, presets, profiles, import/export, and supporting DSP controls relevant to the intended audience |
| Usability and accessibility | 10% | Clear controls and units, understandable status, accessible interaction, onboarding, and safe defaults |
| Privacy, security, and project health | 10% | Permissions/data practices, installation source, license clarity, documentation, release history, and issue handling |

A feature score should reflect whether features work well for the intended purpose—not the raw number of toggles. A focused headphone-correction app can be complete for that use case without offering every studio effect.

#### Score anchors

- **0 — Absent or unusable:** Not implemented, broken, or unsupported for the stated claim.
- **1 — Weak:** Major limitations; little evidence or inconsistent behavior.
- **2 — Partial:** Works in constrained cases, with notable gaps.
- **3 — Solid:** Meets the main use case with documented limitations.
- **4 — Strong:** Well implemented, tested, and documented across relevant cases.
- **5 — Excellent:** Reproducible, validated, transparent, and robust across the intended scope.

An untested claim is **unknown**, not a zero-quality result. Keep the score blank or mark it “not assessed” until tested.

### Audio-quality test plan

#### Controlled signal tests

1. Use known, locally stored test files: silence, a low-level sine sweep, a multitone signal, and music with representative dynamics. Keep source files and playback settings identical between runs.
2. Test flat/bypass first, then a small boost, a small cut, a narrow parametric filter if available, and a demanding multi-band curve. Record preset, band centers, gain, Q/bandwidth, preamp, volume, and any limiter settings.
3. Where practical, capture the output through suitable hardware loopback or an audio analyzer. Compare the measured response with the requested curve. State the capture chain and its calibration limits; Bluetooth codecs, DACs, device processing, and route changes can affect results.
4. Repeat measurements. Check that the response is stable and that toggling bypass returns close to the unprocessed baseline. Avoid interpreting a display graph or advertised band count as a measurement.
5. Check for clipping and overload using both peaks and high-energy program material. Determine whether preamp/headroom behavior is understandable and whether limiting or clipping is disclosed.
6. Listen at level-matched loudness with the same headphones/speakers and source. Note hiss, clicks, crackles, pumping, tonal surprises, channel imbalance, or dropouts. Listening adds context but is not a substitute for controlled measurement.

Do not claim precision beyond the test setup. If no loopback/measurement equipment is available, describe listening and functional checks as such rather than as objective response measurements.

### Android compatibility matrix

Test the actual combination, not just whether the app launches. Log results per device, OS/API level, player, and route.

| Dimension | Example cases to record |
| --- | --- |
| Playback source | Local player, streaming player, podcast player, browser/video, game (where relevant) |
| Attachment/capture | Audio-session effect, app-owned DSP pipeline, playback capture, privileged/root method; note permissions or setup |
| Output route | Built-in speaker, wired headset, Bluetooth, USB DAC; note codec or exclusive/direct mode where known |
| Playback state | Start/stop, pause/resume, track change, seek, app switching, phone call/audio focus interruption |
| Device behavior | Effect available or rejected, bands supported, OEM audio-suite interaction, service retention in background |

Mark each cell **works**, **partial**, **does not work**, or **not tested**, with notes. “System-wide” requires evidence across relevant apps and routes on the named device. Session-based or capture-based processing must not be described as universally global. Android/OEM implementations and playback paths vary, and direct/offloaded paths may bypass effects.

### Feature-completeness checklist

Judge items against the app's stated use case and label each **present and verified**, **present but limited**, **absent**, or **not verified**.

- **Equalization controls:** Graphic and/or parametric bands; usable frequency range; gain range and units; Q/bandwidth where applicable; channel linking or per-channel control if promised.
- **Safe signal handling:** Preamp/headroom control; clear clipping behavior; bypass; predictable enable/disable and reset.
- **Profiles and workflow:** Useful built-in presets; save/rename/delete custom presets; import/export or backup when profiles are central; headphone correction profiles and exact model/revision identification where claimed.
- **Additional processing:** Bass boost, limiter, compressor, convolver/impulse responses, crossfeed, spatial processing, or loudness controls only when relevant and clearly explained.
- **Status and troubleshooting:** Whether processing is active, which player/session/route is attached where feasible, and why attachment failed; known incompatibilities documented.
- **Accessibility and control:** Sliders/knobs have labels and units, work with accessibility services, and provide sensible defaults and a reliable reset.

For every feature marked present, test it; do not infer implementation from screenshots, store copy, repository topics, or a feature name alone.

### Reliability, performance, and privacy

- Exercise repeated start/stop, track changes, route changes, device reconnects, and background/resume cycles. Note crashes, stale effects, audio glitches, and whether resources are released.
- Measure or report added latency when relevant (especially monitoring, games, and instruments), CPU/battery impact during a representative session, and effects on playback stability.
- Review requested permissions and explain why they are needed. Distinguish playback capture, microphone recording, device administration, Shizuku/ADB, and root requirements.
- Check whether profiles or audio are processed locally or sent elsewhere and whether diagnostics/analytics are collected.
- Check the source and license independently. “Free,” “open source,” and “no ads” are separate claims.

### Reporting results

For each evaluation, publish:

- App/library name, version or commit, date, and source link.
- Device model, Android version/API level, player/version, output route, and relevant OEM audio settings.
- Exact test files and EQ settings; capture equipment/software and limitations, if used.
- Compatibility matrix and category score, plus evidence for each score.
- Failures, untested cases, and confidence (high/medium/low). Avoid ranking results with materially different test coverage as directly comparable.

A strong result means the equalizer performs its stated job well under the tested conditions. It does **not** prove universal compatibility, clinical hearing benefit, perfect headphone correction, or system-wide processing on all Android devices.

## Root vs. non-root solutions

On Android, audio equalizer solutions fall into two main architectural tiers—**non-root (app-level / session-based)** and **root (system / HAL-level)**—plus a middle-ground tier using **ADB / Shizuku** permissions.

| Aspect | Non-Root Solutions | Root Solutions (Magisk / KernelSU) |
| --- | --- | --- |
| How it works | Attaches Android built-in effects to active audio sessions or embeds DSP in a self-contained player. | Injects native DSP libraries or modifies the system audio HAL/Audiorflinger. |
| System-wide reach | Partial/player-dependent. | True global processing for streams that reach the modified pipeline. |
| DSP and audio capabilities | Constrained by device effect implementations and framework limits. | Custom FIR/IIR, convolver/IRS, crossfeed, dynamic processing, and system replacement. |
| Compatibility and stability | Lower risk and easy to uninstall. | Device/OS-specific and more fragile. |
| Representative examples | Wavelet, Poweramp Equalizer, Neutralizer, RootlessJamesDSP, built-in player EQs. | ViPER4Android FX, rooted JamesDSP builds. |

### The middle ground: ADB permissions & Shizuku

- **`DUMP` permission via ADB:** Can allow session discovery by apps such as Poweramp Equalizer and some enhanced modes.
- **Android 10+ audio playback capture:** Apps such as RootlessJamesDSP can process internal playback for apps that allow capture.
- **Self-contained player DSP:** Dedicated players process audio before it reaches Android instead of relying on `audiofx` session attachment.

### Trade-offs

- Choose **non-root** for mainstream players, banking/DRM-sensitive apps, or low OTA/modification risk.
- Choose **ADB-enhanced non-root** when preferred players do not trigger standard EQ detection.
- Choose **root** only when needed for true global DSP and when the user already maintains and backs up the rooted device.

## Android vs. Linux audio equalizers

Although Android is built on the Linux kernel, equalizers behave differently from desktop Linux tools.

| Aspect | Android | Linux desktop |
| --- | --- | --- |
| System architecture | App → Android Audio Framework → audioserver → vendor HAL → ALSA/kernel | App → sound server or ALSA → kernel |
| Global interception | Restricted by sandbox, sessions, capture permission, or root | Native routing can intercept virtual sinks/streams |
| Session coupling | Requires matching or discovering audio sessions | Independent virtual sinks and devices |
| Plugin standards | No common desktop plugin standard; proprietary/native or `android.media.audiofx` | LADSPA, LV2, VST, and native PipeWire/PulseAudio nodes |
| Root requirement | Deep system DSP replacement usually requires root | Usually not required |
| Background execution | OEM battery policies can suspend EQ services | Daemons run with normal desktop scheduling |

### Key takeaways

1. Global EQ is player-, route-, and OEM-dependent.
2. Hardware and vendor implementations vary, so one device is not proof of universal behavior.
3. Bit-perfect bypass and equalized processing require different routing choices.

## Choosing an option

- **Want system-wide processing?** Start with a non-root app, but test your actual players and output routes.
- **Building an app?** Use platform effects when device-provided processing is sufficient. Process audio in the app pipeline for more consistent behavior.
- **Need headphone correction?** Look for a measured profile for the exact headphone model and revision.
- **Considering root?** Verify Android/device support, read recovery instructions, and back up first.
- **Open-source matters?** Free does not mean open source; check actual source and license.

## Contributing

PRs are welcome. Add Android-relevant entries and identify whether they are apps, platform APIs, or reusable libraries. Include:

1. Project name and working primary link.
2. License or source; use **unknown** rather than guessing.
3. Price/free tier, root requirement, and maintenance status.
4. What the EQ/DSP does and important Android/device limitations.

Keep claims factual and distinguish verified project information from community reports.
