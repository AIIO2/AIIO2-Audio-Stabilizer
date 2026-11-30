<div align="center">

# AIIO² Audio Stabilizer

### AS-2 | Dedicated Pre-Master Audio Processor

**STABILIZE. PRESERVE. REFINE.**

*Less Digital. More Music.*

![Version](https://img.shields.io/badge/V2.10-PUBLIC_BETA-D98B35)
![Platform](https://img.shields.io/badge/macOS-14%2B-555555)
![Architecture](https://img.shields.io/badge/Apple_Silicon-Native-555555)
![License](https://img.shields.io/badge/License-Proprietary-555555)
![Price](https://img.shields.io/badge/Public_Beta-Free-39805A)

<br>

![AS-2 V2.10 Application Interface](assets/interface-as2-v210.png)

*Actual AS-2 V2.10 BETA application interface.*

<br>

[![Download AS-2](https://img.shields.io/badge/DOWNLOAD_AS--2-FREE_BETA-D98B35?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/AIIO2/AIIO2-Audio-Stabilizer/releases/download/v2.10-beta-build10025/AS-2-V2.10-BETA-Build10025.zip)

**V2.10 BETA · Build 10025 · macOS 14+ · Apple Silicon**

[User Manual (PDF)](https://github.com/AIIO2/AIIO2-Audio-Stabilizer/releases/download/v2.10-beta-build10025/AS-2-User-Manual.pdf) · [Installation](#installation) · [Homebrew](#alternative-installation-via-homebrew) · [Release Notes](../../releases/tag/v2.10-beta-build10025)

[License](LICENSE.txt) · [Privacy](PRIVACY-NOTICE.txt) · [Bug Reports](../../issues) · [Community](../../discussions) · [Contact](mailto:RonnyK.1980@icloud.com)

</div>

---

## Overview

AIIO² Audio Stabilizer (AS-2) is a dedicated standalone pre-master audio processor for macOS, combining intelligent long-term gain stabilization, adaptive analog-inspired sound processing, comprehensive audio monitoring and an interactive pre-master preparation workflow.

Originally developed to address the challenges of AI-generated music, AS-2 is equally intended for conventional and AI-assisted music production.

Its purpose is not to master your music.

**Its purpose is to give your mastering chain a better starting point.**

AS-2 focuses on preserving musical dynamics, improving structural level consistency and gently refining unwanted digital sound characteristics.

All audio processing takes place locally on your Mac.

No cloud processing. No account. No subscription.

---

## Development Philosophy

Even musically impressive productions can contain inconsistent section levels, unstable spectral textures, metallic artifacts and unpleasant digital harshness.

The development of Audio Stabilizer began with a practical question:

**What if we could make an existing mix sound a little better without fundamentally changing its musical identity?**

The objective is not to eliminate every artifact, filter out every imperfect component or reshape the music into something else.

Instead, AS-2 is designed to make the existing signal:

- More consistent.
- Slightly softer.
- More open.
- Less digitally harsh.
- More pleasant to listen to.
- Better prepared for subsequent mastering.

Rather than forcing audio into predefined loudness targets or relying exclusively on conventional frequency correction, its processing architecture responds to the musical material itself.

AS-2 deliberately avoids aggressive processing as its primary objective.

Many of the tasks addressed by AS-2 can also be performed manually in a DAW or with dedicated audio plugins.

AS-2 brings these tasks together in a specialized environment designed to make pre-master preparation more convenient, consistent and less time-consuming.

> [!IMPORTANT]
> AS-2 does not replace your mastering chain and is not intended to do so. Dedicated restoration, corrective EQ, compression, limiting and final loudness decisions remain part of the subsequent production and mastering workflow.

**Prepare the signal. Preserve the music. Let mastering do the rest.**

---

## What's New in V2.10

V2.10 introduces a substantially redesigned preparation workflow with greater control, improved visual feedback and more flexible track-specific editing.

### Interactive Workflow Assistant

- Four dedicated workflow stages.
- Expandable workflow panels.
- Context-sensitive parameter explanations.
- Animated processing principle illustrations.
- Interactive parameter displays.
- Visual parameter selection indicators.

### Advanced Gain Stabilizer

- Dedicated protection editing mode.
- Manually adjustable protection areas.
- Independent CUSTOM protection category.
- Persistent manual gain and protection edits during reanalysis.
- Undo/Redo for protection editing.
- Improved gain correction visualization.

### Analog Reconstruction Engine

- Individually adjustable stereo signature intensity for all four tube profiles.
- Established harmonic processing architecture preserved.

### Customizable Workspace

- Expanded waveform display.
- Adjustable waveform appearance.
- Visible fade curves.
- Optional virtual rack mounting.
- Original V2.00 waveform appearance retained as the default.

### Level Check & Export

- Redesigned output analysis workflow.
- Adjustable True Peak preparation target.
- Independent export level adjustment.
- Improved scan validation and export feedback.

### Session Management

- Save and restore track-specific processing sessions.
- Persistent manual gain and protection edits.
- Custom user preset management.

Tempo stabilization has been removed to maintain the application's focus on audio refinement and pre-master preparation.

[Complete Release Notes](../../releases/tag/v2.10-beta-build10025)

---

## Application Interface

A hardware-inspired rack interface brings all major processing, monitoring and analysis modules together in a single workspace.

- Interactive waveform and gain correction curves.
- Dedicated Gain Stabilizer.
- Four independent analog-inspired character processors.
- Configurable spectrum analyzer.
- Stereo field visualization.
- Comprehensive loudness and peak metering.
- Interactive Workflow Assistant.
- Integrated Level Check.
- Custom user presets and session management.
- Dedicated audio configuration and playback diagnostics.
- Integrated software updates.

The interface combines the visual character of studio hardware with the flexibility of modern digital audio processing.

No plugin chains. No complex routing.

One dedicated environment for pre-master preparation.

---

## Interactive Workflow Assistant

AS-2 V2.10 introduces an integrated four-stage Workflow Assistant.

| Stage | Function |
|---|---|
| 01 — GAIN STABILIZER | Analyze and refine long-term level consistency |
| 02 — ANALOG RECONSTRUCTION ENGINE | Refine spectral texture and analog-inspired character |
| 03 — LEVEL CHECK | Analyze processed output and prepare export headroom |
| 04 — EXPORT | Configure and render the final pre-master WAV |

Each stage can be expanded to display relevant parameters, explanations and contextual illustrations.

Adjusting a hardware control automatically selects the corresponding parameter context.

Parameters can also be selected directly within expanded workflow panels without changing their values.

The selected parameter is identified by an orange outline.

The Workflow Assistant is designed to help users understand the processing rather than simply follow unexplained automatic recommendations.

Workflow stages remain freely accessible. The user retains control over the processing order and creative decisions.

> [!NOTE]
> Processing principle illustrations explain conceptual behavior. They are not live audio measurements. Workflow status indicators do not constitute an independent assessment of audio quality.

---

## Gain Stabilizer

The Gain Stabilizer is designed to reduce unwanted long-term level inconsistencies between comparable musical sections.

It is not a conventional compressor, limiter or loudness normalization processor.

Rather than controlling individual transients or forcing the entire track toward a fixed LUFS target, the Gain Stabilizer focuses on sustained increases and decreases in signal level across longer musical passages.

This is particularly useful when different sections of an otherwise consistent production exhibit unintended level differences.

Musical dynamics remain an essential part of the production rather than an obstacle to be eliminated.

### Arrangement Protection

Dedicated arrangement protection helps preserve intentional musical contrasts.

The available protection categories include:

- INTRO
- OUTRO
- BREAKS
- BEATLESS
- CUSTOM

Each category can be controlled independently.

Short protected passages can smoothly bridge surrounding gain corrections, while longer passages can gradually return toward neutral gain before correction resumes.

Adjustable analysis, correction strength, smoothing, protection and gain limits allow the stabilization behavior to be adapted to individual productions.

Automatic arrangement analysis is heuristic and should always be evaluated in the context of the music.

### Edit Gain

The automatically prepared gain correction can be refined manually.

Features include:

- Editable gain keyframes.
- Relative and numeric gain adjustments.
- Keyframe insertion at the playhead.
- Correction range editing.
- Smooth transitions.
- Undo and Redo.

Removing a correction range affects the correction curve, not the underlying audio content.

The gain correction line follows the actual prepared gain map.

### Edit Protection

A dedicated waveform editing mode provides direct control over arrangement protection.

Users can:

- Resize existing protection areas.
- Move protection areas along the timeline.
- Delete unwanted protection areas.
- Create new CUSTOM protection areas.
- Select overlapping areas using the context menu.
- Undo and redo protection edits.

Manually created CUSTOM areas are displayed in cyan.

Edited automatic protection areas retain their original category identity.

Overlapping active protection areas are combined within the gain-planning architecture rather than applying multiple additive protection corrections.

Disabling a protection category removes its active contribution without deleting the associated areas.

### Reanalyze

Reanalyzing the current source refreshes the automatic analysis while preserving track-specific manual gain and protection edits.

Previously deleted automatic protection areas remain recorded rather than being deliberately recreated during reanalysis.

Automatic protection overrides are associated with category and source-time information.

Importing a different audio source clears source-specific protection edits.

### Gain Stabilizer Bypass

The Gain Stabilizer can be bypassed independently of the Analog Reconstruction Engine.

Bypassing the module removes its active automatic correction and manual gain edits from the signal path without deleting the saved editing information.

---

## The Analog Reconstruction Engine

### Beyond conventional frequency correction

The proprietary Analog Reconstruction Engine (ARE) is the sonic core of AS-2.

Conventional equalization primarily modifies the amplitude of selected frequency regions. Specialized spectral denoising identifies and attenuates unwanted spectral components.

Both are valuable tools. However, digital roughness and unwanted textures can be closely intertwined with desirable musical information.

The ARE approaches this challenge differently.

It combines adaptive spectral refinement, nonlinear signal shaping, harmonic enrichment and analog-inspired processing.

Its algorithms respond to the structure, energy and behavior of the musical signal itself.

The objective is not simply to remove unwanted sound, but to refine its digital character while preserving musical substance, texture and detail.

Four complementary processors form its sonic architecture.

### VELVET

**Weight. Foundation. Substance.**

An analog-inspired nonlinear processing stage designed to enhance the perceived body and coherence of low-frequency material.

- Nonlinear line-stage processing.
- Balanced push-pull foundation architecture.
- Subtle harmonic enrichment.
- Enhancement of existing low-frequency content.
- Oversampled nonlinear processing.
- No synthetic sub-bass generation.

VELVET is designed to add substance to the existing signal rather than simply boost a predefined frequency range.

Its effect depends on the low-frequency content already present in the source.

### SATIN

**Texture. Balance. Character.**

A bipolar midrange refinement processor offering two complementary sonic directions.

- Negative values: warmer, VELVET-inspired nonlinear character.
- Positive values: smoother, SILK-inspired spectral refinement.
- Neutral center position.
- Independent module activation.
- Signal-dependent processing rather than conventional EQ.

The positive and negative directions represent different processing architectures, not conventional midrange boost and cut.

SATIN allows the user to refine the character of the middle register while retaining control over musical articulation and presence.

### SILK

**Clarity without unnecessary harshness.**

SILK uses adaptive, multi-stage spectral processing designed to address perceived digital roughness, metallic textures and excessive high-frequency harshness.

Its approach differs from conventional noise-profile-based spectral denoising.

Rather than relying on a predefined noise profile, SILK evaluates the local structure and behavior of the musical signal.

- Adaptive multi-stage spectral refinement.
- Signal-dependent processing.
- Transient and harmonic protection.
- Stereo-linked spectral treatment.
- Reduction of perceived digital harshness.
- No conventional noise profile required.

This approach is particularly relevant when unwanted digital textures are embedded within the musical material itself rather than existing as a clearly separable noise source.

SILK aims to achieve a smoother and more pleasant upper register without unnecessarily stripping the identity of percussion, harmonics or ambience.

Depending on the material, gentle spectral refinement before mastering may reduce the need for aggressive subsequent high-frequency attenuation.

SILK does not reconstruct missing audio information and cannot perfectly distinguish unwanted artifacts from musical detail.

### TUBE

**Harmonics. Depth. Analog-inspired character.**

A dynamic nonlinear processing architecture inspired by the sonic characteristics of classic vacuum tube circuits.

Four distinct listening signatures are available:

| Profile | Sonic character |
|---|---|
| 12AU7 | Restrained, intimate and softly rounded |
| 12AX7 | Forward, expressive and harmonically rich |
| 6SN7 | Silky, balanced and cohesive |
| 300B | Warm, flowing and gently luminous |

The processing incorporates dynamic saturation, shared stereo energy behavior, sag-inspired response and profile-dependent stereo presentation.

These profiles are original digital interpretations, not measured reproductions of specific physical hardware units.

### Adjustable Tube Stereo Signatures

V2.10 introduces individual stereo signature intensity controls for each tube profile through the service settings.

- Adjustment range: 0–200%.
- Default intensity: 100%.
- Independent settings for all four tube profiles.
- Settings can be retained in presets and sessions.

At 100%, the established stereo signature is preserved.

At 0%, the additional profile-specific stereo contribution is removed while the harmonic processing remains active.

The stereo signature intensity does not replace the TUBE processing amount.

### Processing Architecture

The ARE incorporates:

- Adaptive spectral processing.
- Nonlinear harmonic processing.
- Residual-based signal reconstruction.
- Signal-dependent processing.
- Transient and harmonic protection.
- Oversampling in designated nonlinear stages.
- Double-precision calculations in relevant DSP stages.
- Independent module activation.
- Global ARE bypass.

The ARE is neither a conventional equalizer nor a traditional spectral denoiser.

Specialized spectral denoising and restoration remain valuable when dealing with severe artifacts, persistent noise or heavily damaged recordings.

**The goal is to preserve the music while refining its digital character.**

---

## Waveform Workspace

The expanded waveform workspace provides a central environment for analyzing and editing the loaded track.

### Signal Visualization

- Original waveform.
- BASE waveform predicting gain processing before ARE.
- Prepared gain correction curve.
- Arrangement protection areas.
- Manually edited protection areas.
- Fade-in and fade-out curves.
- Playhead and seek controls.

BASE represents the prepared gain-processing stage.

It is not a measurement of the complete ARE-processed output.

### Waveform Appearance

The waveform display can be customized independently of audio processing.

Available settings include:

- Waveform colors.
- Transparency.
- Visual smoothing.
- Waveform height.
- Curve thickness.
- Display visibility.

The original V2.00 waveform appearance is retained as the default.

A dedicated restore option returns the waveform display to its original appearance.

Waveform appearance settings do not alter the underlying audio signal or exported WAV.

---

## Audio Analysis & Monitoring

AS-2 provides an integrated environment for evaluating both the original and processed signal.

- Real-time spectrum analyzer.
- Configurable spectrum bands and display scales.
- Stereo field visualization.
- Stereo correlation analysis.
- Momentary and short-term LUFS.
- Playback-integrated loudness.
- True Peak metering and peak hold.
- Peak and RMS metering.
- Interactive waveform visualization.
- Configurable meter visibility and response.
- Level-matched A/B monitoring.

Monitoring tools allow processing decisions to be evaluated both visually and by listening.

### Direct A/B Monitoring

PROCESSED and UNPROCESSED monitoring allows comparison at corresponding musical positions.

The original source remains unchanged.

Audio timing is preserved.

### MATCH

The MATCH function is designed to compensate for loudness differences during monitoring.

This allows processing decisions to be evaluated without being unnecessarily influenced by changes in perceived volume.

MATCH is a monitoring function and does not change the exported audio.

### Playback vs. Export Level

The final export level adjustment is independent of the listening level.

Changes made through the Level Check export adjustment do not directly alter the playback level.

This allows the user to continue evaluating the processed signal without being distracted by final headroom preparation.

---

## Streaming Audio Architecture

AS-2 uses persistent, block-based streaming DSP.

Rather than repeatedly recalculating extensive portions of the track, gain correction maps are prepared in advance and the audio signal is processed continuously through the active processing stages.

The architecture incorporates:

- Persistent DSP processing states.
- Prepared gain correction maps.
- Bounded processing look-ahead.
- Reusable spectral processing resources.
- Persistent filter and oversampling histories.
- Shared processing architecture for playback, export and output scanning.

Protection editing is integrated into the gain-planning architecture without adding protection calculations to the real-time audio callback.

Completed editing gestures trigger the preparation of updated correction maps.

### Audio Options

| Setting | Function |
|---|---|
| Output Device | Select the Core Audio output |
| Output Buffer | Configure the hardware output buffer |
| Processing Buffer | Small, Medium or Large processing reserve |
| Estimated Latency | Estimated overall playback delay |
| Buffer Underruns | Counter for missing prepared audio samples |
| Playback Diagnostics | Save local diagnostic information |

Larger buffers can improve resistance to temporary scheduling interruptions at the expense of additional monitoring latency.

Buffer settings do not reduce exported audio quality.

AS-2 prioritizes audio preparation and stable monitoring over ultra-low-latency live performance.

---

## Level Check

LEVEL CHECK is the integrated technical output analysis and headroom preparation stage.

It is designed to evaluate the processed signal before export.

The analysis focuses on:

- Available headroom.
- Maximum estimated True Peak level.
- Sample peak overload conditions.
- True Peak overload conditions.
- Stereo correlation and potential mono compatibility issues.
- Final export level preparation.

The output scan includes active audio processing, fades and conversion to the selected export sample rate.

The scan takes place before final integer quantization and dithering.

### Adjustable True Peak Target

| Parameter | Specification |
|---|---|
| Default target | −6 dBTP |
| Adjustable range | −24 to −0.1 dBTP |
| Adjustment method | Constant final export gain |

The default −6 dBTP target provides a practical starting point for subsequent mastering.

It is not a universal mastering requirement or final release loudness target.

### APPLY

After a valid output scan, APPLY determines the final export gain required for the selected True Peak preparation target.

APPLY is not a limiter, compressor or dynamic audio processor.

It uses the existing scan information to calculate a constant gain adjustment.

The exported signal is rendered and its peak level is evaluated again during the export process.

### Scan Validation

Relevant changes to the processing configuration invalidate the previous output scan.

These include:

- Gain Stabilizer adjustments.
- Manual gain edits.
- Protection changes.
- ARE processing changes.
- Tube stereo signature changes.
- Fade changes.
- Export sample rate changes.

Visual appearance and monitoring adjustments do not invalidate the output scan.

Changes to the selected True Peak target can be applied using valid existing scan information.

### LEVEL OFF

Final export level adjustment can be disabled.

A valid output scan remains necessary before export.

This allows the processed signal to be exported without automatic final headroom adjustment.

### Important

The Level Check provides technical information to support user decisions.

A green workflow status does not guarantee that the audio is free from clipping, phase issues, audible artifacts or other production problems.

Always review the displayed findings and verify the exported audio by listening.

---

## Audio Export

| Feature | Specification |
|---|---|
| Output format | Stereo WAV |
| Integer PCM | 16-bit / 24-bit |
| Floating-point | 32-bit float |
| Sample rate | Original or selectable |
| Selectable sample rates | 44.1–192 kHz |
| Dithering | Optional TPDF for integer PCM |
| Export level | Adjustable True Peak preparation |
| Fade-in / Fade-out | Adjustable |
| Fade characteristics | Multiple selectable curves |
| Metadata | Optional clean tags |
| Export destination | User-selectable |
| Session export | Optional session sidecar |

Export summaries provide information about the applied processing configuration, including CUSTOM protection status and manual protection records.

The original source file is never overwritten.

The exported WAV is intended for further mastering or other subsequent production stages.

---

## Presets & Session Management

AS-2 distinguishes between reusable processing presets and track-specific sessions.

### User Presets

User presets allow preferred processing configurations to be saved and recalled.

They are intended for settings that can be reused across multiple productions.

Track-specific gain edits and source-time protection edits are not stored as reusable preset data.

A NEUTRAL configuration provides a clean starting point.

### Session Files

AS-2 session files use the `.as2session` extension.

They allow track-specific processing information to be saved and restored.

Session data may include:

- Gain Stabilizer settings.
- Manual gain edits.
- Manual protection areas.
- Automatic protection overrides.
- Protection deletion records.
- ARE configuration.
- Tube stereo signature settings.
- Fade and export settings.
- Source identification information.

Session files do not contain embedded source audio.

The original audio file must therefore remain available separately.

### Session Restoration

Complete session restoration can recover source-specific editing information for the associated track.

Settings-only session import does not copy source-time protection edits.

A fresh output scan is required after session restoration.

Earlier session files without the newly introduced protection records remain readable.

---

## Service Settings

Additional technical and visual configuration options are available through the service interface.

These include:

- Audio configuration.
- Playback diagnostics.
- Playback recovery controls.
- Meter configuration.
- Tube stereo signature intensity.
- Virtual Rack Mount.

### Virtual Rack Mount

The optional Virtual Rack Mount introduces decorative hardware-inspired mounting rails, mounting holes and blank rack panels.

It is enabled by default and uses surplus window space.

The feature is purely visual.

It does not change audio processing, routing, export quality or processing settings.

The preference is stored independently of presets and track-specific sessions.

---

## Recommended Production Workflow

A typical AI-assisted music production workflow:

**Generated stereo mix → AS-2 → Pre-master WAV → Mastering chain**

### 01 — GAIN STABILIZER

Load the original audio, review the automatic gain analysis and refine the correction where necessary.

Review arrangement protection and create additional CUSTOM areas when appropriate.

### 02 — ANALOG RECONSTRUCTION ENGINE

Adjust VELVET, SATIN, SILK and TUBE to suit the source material.

Use PROCESSED / UNPROCESSED comparison and MATCH to evaluate the effect by listening.

### 03 — LEVEL CHECK

Finalize fades and select the intended export sample rate.

Scan the processed output, review the findings and apply the desired headroom adjustment if appropriate.

### 04 — EXPORT

Select the WAV format, bit depth, dithering and export destination.

Export the prepared audio and optionally save the corresponding session.

Continue with your preferred mastering chain.

For conventional productions with stable section levels, the Gain Stabilizer can be bypassed and the ARE used independently.

AS-2 does not include:

- A conventional mastering equalizer.
- A multiband mastering compressor.
- A loudness maximizer.
- A brickwall limiter.
- Stem separation.
- Comprehensive audio restoration.

These remain separate creative and technical decisions within the wider production workflow.

---

## System Requirements

| Requirement | Specification |
|---|---|
| Operating system | macOS 14 or later |
| Processor | Apple Silicon |
| Architecture | Native ARM64 |
| Application type | Standalone |
| Input | Stereo audio |
| Supported source rates | 8–384 kHz |
| Supported input includes | WAV, AIFF, FLAC |
| Export format | Stereo WAV |
| Internet for audio processing | Not required |
| Account or activation | Not required |

Intel Macs, Windows and Linux are not currently supported.

Display scaling or an external monitor may be useful depending on the available display workspace.

### Apple Silicon Compatibility

AS-2 is designed for native Apple Silicon operation.

Playback performance may vary with processor generation, sample rate, active processing modules, audio device and available system resources.

Larger processing and output buffers may improve playback stability on slower systems.

**Real-world performance validation on M1-family Macs remains pending.**

No universal minimum RAM requirement has been validated.

---

## Free Public Beta

### AS-2 V2.10 BETA — Build 10025

AIIO² Audio Stabilizer is currently provided free of charge under its proprietary beta license.

- Free for personal music production.
- Free for professional and commercial music production.
- No subscription.
- No account required.
- No online activation.
- No scheduled beta expiration.
- Proprietary, closed-source software.
- Local audio processing.

This is public beta software. Unexpected behavior and compatibility limitations may occur.

Retain your original audio files and verify processed exports before using them in production.

Future versions may be offered under different licensing terms.

[Read the Public Beta License](LICENSE.txt)

---

## Download

<div align="center">

[![Download AS-2](https://img.shields.io/badge/DOWNLOAD_AS--2-FREE_BETA-D98B35?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/AIIO2/AIIO2-Audio-Stabilizer/releases/download/v2.10-beta-build10025/AS-2-V2.10-BETA-Build10025.zip)

**V2.10 PUBLIC BETA**

macOS 14+ · Apple Silicon · Build 10025

[User Manual (PDF)](https://github.com/AIIO2/AIIO2-Audio-Stabilizer/releases/download/v2.10-beta-build10025/AS-2-User-Manual.pdf) · [All Releases](../../releases)

</div>

The release ZIP contains AS-2.app.

The User Manual is available as a separate PDF download.

### SHA-256

Official Build 10025 release archive:

```text
6e28f60ca26300a01553080972153b99ba34e7ee1211cfcf9d430cbb7597d6ee
```

---

## Installation

1. Download the official ZIP package from this repository.
2. Extract the downloaded ZIP archive.
3. Move AS-2.app to your Applications folder.
4. Launch AS-2.

No additional installation software, account registration or online activation is required.

### Updating an Existing Installation

1. Quit AS-1 or AS-2.
2. Back up your existing application.
3. Download and extract the current AS-2 release.
4. Replace the previous application in your Applications folder.
5. Launch AS-2 and review AUDIO OPTIONS.

AS-2 retains its existing bundle identifier.

Review existing presets and processing settings after updating, as earlier versions may contain settings for features that are no longer available.

Homebrew-managed installations should be updated through Homebrew instead.

### Important — First Launch on macOS

The Public Beta is ad hoc signed but is not currently Developer ID signed or notarized by Apple.

When launching AS-2 for the first time, macOS Gatekeeper may display a message stating that Apple could not verify the application.

This is not, by itself, a specific malware detection. However, it also does not establish that the application is safe.

Only proceed if you have obtained the application from the official repository and trust its source.

If you decide to open the application:

1. Click Done to dismiss the initial warning.
2. Open System Settings.
3. Select Privacy & Security.
4. Scroll down to the Security section.
5. Locate the message concerning AS-2.
6. Click Open Anyway, if available.
7. Authenticate if requested and confirm your decision.

For German macOS installations:

**Datenschutz & Sicherheit → Dennoch öffnen**

[Apple's official instructions for opening applications safely](https://support.apple.com/en-us/102445)

> [!IMPORTANT]
> Never globally disable Gatekeeper or other macOS security protections. Do not override a specific malware detection or a warning that the application is damaged.

---

## Alternative Installation via Homebrew

The existing official Homebrew Tap and cask identifier are retained for AS-2.

The historical cask name `as-1` remains unchanged to preserve compatibility with existing installations.

### Install

```bash
brew tap aiio2/as1
brew trust --cask aiio2/as1/as-1
brew install --cask aiio2/as1/as-1
```

The explicit trust command is required by Homebrew versions that enforce trust restrictions for third-party taps.

Only grant trust if you trust the official developer and repository.

### Update

```bash
brew update
brew upgrade --cask aiio2/as1/as-1
```

Quit the application before updating.

### Uninstall

```bash
brew uninstall --cask aiio2/as1/as-1
```

### Switching from a Manual Installation

Quit the application and move your existing AS-1.app or AS-2.app to a safe backup location before installing through Homebrew.

Homebrew verifies the SHA-256 checksum of the official release package during installation.

The standard macOS security requirements still apply.

[Official AIIO² Homebrew Tap](https://github.com/AIIO2/homebrew-as1)

**Homebrew is entirely optional.**

The standard ZIP download remains available and does not require Homebrew.

---

## Integrated Software Updates

AS-2 includes a native software update system.

- Automatic update checks at startup.
- Configurable automatic update preference.
- Manual update checks through UPDATE or Check for Updates.
- Native in-app ZIP downloads.
- Selectable download destination.
- Download progress indication.
- Download cancellation.
- Show in Finder after successful download.
- Direct access to official release notes.
- Integrated Homebrew update instructions.

Automatic update checks are enabled by default and can be disabled through the saved update preference.

AS-2 compares numeric build numbers and offers only newer compatible releases.

The application does not automatically install downloaded updates or replace itself.

Installation remains under the user's control.

Homebrew users should continue updating through Homebrew.

---

## Documentation

The English User Manual has been updated for AS-2 V2.10 BETA — Build 10025.

It provides documentation for the application interface, processing architecture, editing tools and recommended preparation workflow.

Topics include:

- Product philosophy.
- Installation and compatibility.
- Quick-start workflow.
- Interface overview.
- Interactive Workflow Assistant.
- Gain Stabilizer.
- Manual gain editing.
- Arrangement protection.
- CUSTOM protection areas.
- Analog Reconstruction Engine.
- Waveform workspace.
- Audio analysis and monitoring.
- Playback and MATCH.
- Audio options and diagnostics.
- Level Check.
- Audio export.
- Presets and session management.
- Service settings.
- Software updates and privacy.

<div align="center">

[![User Manual](https://img.shields.io/badge/USER_MANUAL-PDF-D98B35?style=for-the-badge&logo=readthedocs&logoColor=white)](https://github.com/AIIO2/AIIO2-Audio-Stabilizer/releases/download/v2.10-beta-build10025/AS-2-User-Manual.pdf)

</div>

---

## Release History

AS-2 represents the second generation of AIIO² Audio Stabilizer, previously distributed as AS-1.

| Version | Build | Major changes |
|---|---|---|
| V2.10 BETA | 10025 | Interactive workflow, advanced gain and protection editing, session management and redesigned Level Check |
| V2.00 BETA | 10019 | Persistent streaming DSP, redesigned monitoring, AS-2 branding and integrated updates |
| V1.01 BETA | 10010 | AS-1 improvements and maintenance |
| V1.00 BETA | — | Initial public release |

Detailed changes and historical releases are available separately.

[Current Release Notes](../../releases/tag/v2.10-beta-build10025) · [Complete Release History](../../releases)

---

## Quality Assurance & Beta Limitations

Targeted development verification for Build 10025 includes:

- 78 automated assertions covering protection editing, persistence, reanalysis, Undo/Redo, session handling and scan invalidation.
- 16 deterministic offline PCM references matched Build 10024 byte-for-byte when no manual protection edits were active.
- Live-worker and offline sample comparisons with edited gain maps.
- Output scanning, export level adjustment and WAV export tests.
- Sample rate conversion and session sidecar verification.
- Strict ad hoc application signature verification.
- Targeted interface snapshot reviews.

The documented audio comparisons include multiple sample rates, all four tube profiles, positive and negative SATIN settings, module bypass configurations, fades and gain keys.

No buffer underruns were reported by the workers in the documented targeted comparison tests.

These results apply only to the executed test scenarios and do not establish universal hardware compatibility.

### Current Limitations

- Apple Silicon only.
- Standalone application, not an AU or VST plugin.
- Heuristic arrangement detection.
- Hardware-dependent real-time processing performance.
- Increased monitoring latency with larger buffers.
- Potential differences between preview and offline export, particularly around playback initialization and seeking.
- No independently certified metering suite.
- No guaranteed artifact removal.
- No final-stage mastering processors.
- Ad hoc signing without Apple notarization.

Physical M1-device testing, subjective listening tests with real music for this build and extended multi-hour playback stress testing have not been completed as part of the documented Build 10025 verification.

Comprehensive hardware compatibility validation remains outstanding.

---

## Privacy

All audio processing takes place locally on your Mac.

AS-2 does not require:

- Cloud-based audio processing.
- Audio uploads.
- User registration.
- Online activation.
- A subscription.

Processing preferences, preset names, waveform appearance, interface settings and audio configuration may be stored locally.

User-created session files may contain track-specific processing settings, source identification information and manual editing data.

Session files do not contain embedded source audio.

Playback diagnostics are saved as local files and are only shared if the user chooses to send them.

The integrated update system contacts GitHub to check for available releases.

Automatic checks are enabled by default and can be disabled. User-selected downloads and release-note links also use the official GitHub infrastructure.

GitHub receives ordinary technical connection information when these services are accessed.

Audio processing remains available offline.

The application does not include built-in usage analytics, audio-upload telemetry or device-identifier tracking.

Runtime network behavior has not been independently audited.

Homebrew is an optional third-party package management tool with its own privacy and analytics policies.

[Homebrew Analytics Documentation](https://docs.brew.sh/Analytics)

[Read the complete Privacy Notice](PRIVACY-NOTICE.txt)

---

## Feedback & Community

Audio Stabilizer is an independently developed audio software project.

Constructive feedback, listening experiences, compatibility reports and bug reports are welcome.

Special thanks to the early beta testers whose feedback helped shape the AS-2 architecture and the V2.10 workflow.

### Bug Reports

Please use [GitHub Issues](../../issues).

When reporting a problem, include:

- Application version and build number.
- macOS version.
- Mac model or processor.
- Available RAM.
- Source audio format and sample rate.
- Relevant processing settings.
- Description and steps to reproduce the issue.

For playback-related issues, also include:

- Audio output device.
- Output buffer setting.
- Processing buffer setting.
- Active ARE modules.
- Buffer underrun count.
- Whether the issue affects playback, offline export or both.

Local playback diagnostics can be saved through AUDIO OPTIONS.

Please do not publicly upload copyrighted or confidential audio material without permission.

### Community Discussions

Use [GitHub Discussions](../../discussions) to share listening experiences, preferred settings, production workflows, feature suggestions and constructive feedback.

---

## About This Repository

This is the official distribution, documentation and support repository for AIIO² Audio Stabilizer.

Audio Stabilizer is proprietary, closed-source software.

The application source code and proprietary DSP algorithms are not publicly distributed.

This repository provides official application releases, product documentation, release notes, bug reporting and community support.

The automatically generated source archives provided by GitHub contain only the public repository files, not the application source code.

The official Homebrew Tap is maintained separately:

[AIIO2/homebrew-as1](https://github.com/AIIO2/homebrew-as1)

The free Public Beta does not imply that future versions will necessarily be distributed free of charge.

[Public Beta License](LICENSE.txt) · [Privacy Notice](PRIVACY-NOTICE.txt)

---

## Developer & Contact

**Ronny Künniger**

Independent audio software development

Germany

Contact: [RonnyK.1980@icloud.com](mailto:RonnyK.1980@icloud.com)

---

<div align="center">

**AIIO² AUDIO LAB**

**STABILIZE. PRESERVE. REFINE.**

*Less Digital. More Music.*

Copyright © 2026 Ronny Künniger.

</div>
