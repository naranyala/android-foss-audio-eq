# Evaluating Android Audio Equalizers

Use this checklist to compare an equalizer's **audio quality**, **feature completeness**, and **Android compatibility**. A long feature list is not proof of good sound, and a good-sounding demo on one phone does not establish broad compatibility. Record the device, Android version, app version, player, output route, and test conditions for every result.

## 1. Separate the questions

Evaluate these dimensions independently:

- **Audio quality:** Does the effect implement the requested response accurately, predictably, and without unwanted artifacts?
- **Feature completeness:** Does it provide the controls and workflows its stated use case needs?
- **Compatibility and reach:** Which players and output routes actually pass through the effect?
- **Operational quality:** Is the effect stable, efficient, accessible, private, and maintainable?

Do not collapse these into a single “best EQ” label without publishing the individual evidence and trade-offs.

## 2. Suggested scorecard

Score each category from 0 to 5, multiply by its weight, and publish the evidence and confidence alongside the score. Use **N/A** when a criterion genuinely does not apply; do not silently award full points. Weights are a comparison aid, not a universal definition of quality.

| Category | Weight | What to assess |
| --- | ---: | --- |
| DSP correctness and sound quality | 30% | Filter behavior, response accuracy, headroom, noise/artifacts, channel behavior, and repeatability |
| Android routing and compatibility | 20% | Supported players, session attachment or capture method, output routes, bypass cases, and device/API coverage |
| Reliability and resource use | 15% | Crashes, effect lifecycle, interruptions, latency, CPU/battery impact, and recovery after route changes |
| Feature completeness for the stated use case | 15% | EQ controls, presets, profiles, import/export, and supporting DSP controls relevant to the intended audience |
| Usability and accessibility | 10% | Clear controls and units, understandable status, accessible interaction, onboarding, and safe defaults |
| Privacy, security, and project health | 10% | Permissions/data practices, installation source, license clarity, documentation, release history, and issue handling |

A feature score should reflect whether features work well for the intended purpose—not the raw number of toggles. A focused headphone-correction app can be complete for that use case without offering every studio effect.

### Score anchors

- **0 — Absent or unusable:** Not implemented, broken, or unsupported for the stated claim.
- **1 — Weak:** Major limitations; little evidence or inconsistent behavior.
- **2 — Partial:** Works in constrained cases, with notable gaps.
- **3 — Solid:** Meets the main use case with documented limitations.
- **4 — Strong:** Well implemented, tested, and documented across relevant cases.
- **5 — Excellent:** Reproducible, validated, transparent, and robust across the intended scope.

An untested claim is **unknown**, not a zero-quality result. Keep the score blank or mark it “not assessed” until tested.

## 3. Audio-quality test plan

### Controlled signal tests

1. Use known, locally stored test files: silence, a low-level sine sweep, a multitone signal, and music with representative dynamics. Keep source files and playback settings identical between runs.
2. Test flat/bypass first, then a small boost, a small cut, a narrow parametric filter if available, and a demanding multi-band curve. Record preset, band centers, gain, Q/bandwidth, preamp, volume, and any limiter settings.
3. Where practical, capture the output through a suitable hardware loopback or audio analyzer. Compare the measured response with the requested curve. State the capture chain and its calibration limits; Bluetooth codecs, DACs, device processing, and route changes can affect results.
4. Repeat measurements. Check that the response is stable and that toggling bypass returns close to the unprocessed baseline. Avoid interpreting a display graph or advertised band count as a measurement.
5. Check for clipping and overload using both peaks and high-energy program material. Determine whether preamp/headroom behavior is understandable and whether limiting or clipping is disclosed. A limiter may prevent overload but can also alter dynamics; report what it does.
6. Listen at level-matched loudness with the same headphones/speakers and source. Note hiss, clicks, crackles, pumping, tonal surprises, channel imbalance, or dropouts. Listening is useful context, but not a substitute for controlled measurement.

Do not claim precision beyond the test setup. If you have no loopback/measurement equipment, describe the listening and functional checks as such rather than presenting them as objective response measurements.

## 4. Android compatibility matrix

Test the actual combination, not just whether the app launches. Log results per device, OS/API level, player, and route.

| Dimension | Example cases to record |
| --- | --- |
| Playback source | Local player, streaming player, podcast player, browser/video, game (where relevant) |
| Attachment/capture | Audio-session effect, app-owned DSP pipeline, playback capture, privileged/root method; note permission or setup needed |
| Output route | Built-in speaker, wired headset, Bluetooth, USB DAC; note codec or exclusive/direct mode where known |
| Playback state | Start/stop, pause/resume, track change, seek, app switching, phone call/audio focus interruption |
| Device behavior | Effect available or rejected, bands actually supported, OEM audio suite interaction, service retained in background |

Mark each cell **works**, **partial**, **does not work**, or **not tested**, with notes. “System-wide” requires evidence across the relevant apps and routes on the named device; session-based or capture-based processing must not be described as universally global. Android/OEM implementations and playback paths vary, and direct/offloaded paths may bypass effects.

## 5. Feature-completeness checklist

Judge items against the app's stated use case and label each **present and verified**, **present but limited**, **absent**, or **not verified**.

- **Equalization controls:** Graphic and/or parametric bands; usable frequency range; gain range and units; Q/bandwidth where applicable; channel linking or per-channel control if promised.
- **Safe signal handling:** Preamp/headroom control; clear clipping behavior; bypass; predictable enable/disable and reset.
- **Profiles and workflow:** Useful built-in presets; save/rename/delete custom presets; import/export or backup when profiles are a central use case; headphone correction profiles and exact model/revision identification where claimed.
- **Additional processing:** Bass boost, limiter, compressor, convolver/impulse responses, crossfeed, spatial processing, or loudness controls only when relevant and clearly explained. More effects do not automatically mean a better equalizer.
- **Status and troubleshooting:** Shows whether processing is active, which player/session/route is attached where feasible, and why attachment failed; documents known incompatibilities.
- **Accessibility and control:** Sliders/knobs have labels and units, work with accessibility services, and provide sensible defaults and a reliable reset.

For every feature marked present, test it; do not infer implementation from screenshots, store copy, repository topics, or a feature name alone.

## 6. Reliability, performance, and privacy

- Exercise repeated start/stop, track changes, route changes, device reconnects, and background/resume cycles. Note crashes, stale effects, audio glitches, and whether resources are released.
- Measure or report added latency when relevant (especially monitoring, games, and instruments); CPU/battery impact during a representative listening session; and any effect on playback stability.
- Review requested permissions and explain why they are needed. Distinguish playback capture, microphone recording, device administration, Shizuku/ADB, and root requirements; do not imply that one grants another.
- Check whether profiles or audio are processed locally or sent elsewhere, and whether diagnostics/analytics are collected.
- Check the app's source and license independently. “Free,” “open source,” and “no ads” are separate claims.

## 7. Reporting results

For each evaluation, publish:

- App/library name, version or commit, date, and source link.
- Device model, Android version/API level, player/version, output route, and relevant OEM audio settings.
- Exact test files and EQ settings; capture equipment/software and limitations, if used.
- Compatibility matrix and score by category, plus evidence for each score.
- Failures, untested cases, and confidence (high/medium/low). Avoid ranking results with materially different test coverage as if they were directly comparable.

### Interpreting a result

A strong result means the equalizer performs its stated job well under the tested conditions. It does **not** prove universal compatibility, clinical hearing benefit, perfect headphone correction, or system-wide processing on all Android devices. Keep those claims scoped to the evidence.
