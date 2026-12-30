# FigOnset EQ 1.4.6

The **Onset Engine** separates the first hit from the sound that rings out. Shape the pick of a guitar with the gold **Attack** curve and the ringing chord with the blue **Body** curve. Use **Solo Attack** or **Solo Body** to hear each part on its own.

Gold **A** and blue **B** mark the curves. The A/B buttons at the top still compare two sets of settings. Your DAW also uses Attack and Body for automation.

[Hear five passes of the same tuned guitar](https://figproaudio.com/figonseteq.html#pick-attack)

**New in 1.4.6** · Live mode reduces processing spikes at 192 kHz with 32- and 64-sample buffers. The latency your DAW reports stays the same. If a busy session still crackles, try 128 samples. This release also improves spectral dynamics performance and updates the plug-in to JUCE 9.0.7.

## Rust in the Machine

The **125 factory presets** include five track settings from the song, with Init available separately. Open **Factory → Rust in the Machine** in the plug-in and choose a track.

- **Pulse Kick** adds punch around 89 Hz. **Bass** clears space for it in the low mids.
- **Rust Piston** shapes the low synth pulse. **Wire Rhythm** uses dynamic EQ at 110 Hz and 4.4 kHz.
- **Main Output** lifts the low and high shelves and softens the sustained mids.

**EQ only** and the preset arrows recall these five curves at 0 dB output. **Match song levels** recalls the original output trims. Check your meters before selecting Pulse Kick (+9.75 dB) or Wire Rhythm (+4.86 dB). All 120 previous presets remain available.

The same installer includes a **14-day trial** and Moonbase activation. The trial starts when the plug-in first loads, which may happen during a DAW scan. No sign-in is required for the trial. After it expires, audio passes through unprocessed until you activate a license.

[**Get the installers**](https://github.com/figrec-png/FigOnsetEQ-Releases/releases/tag/v1.4.6)

| Platform | Format | Installation |
| --- | --- | --- |
| macOS 12 or later on Apple silicon or Intel | Audio Unit and VST®3 | Open the signed, Apple-notarized `.pkg` and select either format or both. |
| Windows x64 | VST3 | Run the `.exe` installer. **This Windows installer is unsigned.** Windows may display a SmartScreen warning. |

**Updating from 1.4.4 or 1.4.5?** Quit your DAW and run the installer. Your projects keep the same plug-in IDs and your existing license still works. Reopen your DAW and look for **Fig Pro Audio → FigOnset EQ**. Rescan if needed.

**Using 1.4.3 or earlier?** Save your settings as a user preset before installing. In those projects, insert FigOnset EQ again and load the preset.

The installer replaces the earlier plug-in in the standard system folder for each selected format. On Mac, keep both formats selected to update both. It leaves your presets and DAW library alone.

To unlock the plug-in, click the trial indicator or choose **Activate license** in the gear menu and sign in with the account you used to buy it.

[Hear FigOnset EQ and see current pricing](https://figproaudio.com/figonseteq.html) · [First session guide](https://figproaudio.com/guides/getting-started-with-figonseteq/)

## What we tested

On Mac, we compared 1.4.6 with 1.4.5 using saved sessions, factory presets and automation. All 1,228 audio comparisons matched sample for sample across Audio Unit and VST3 on Apple silicon and under Rosetta. Both Mac formats passed pluginval at strictness 10, and the Audio Unit passed Apple’s strict validation.

We checked upgrades from 1.4.3 and 1.4.5 on Mac and Windows. On Windows, we also tested a clean install, VST3 validation and uninstall.

[Release notes and SHA-256 checksums](https://github.com/figrec-png/FigOnsetEQ-Releases/releases/tag/v1.4.6)

The ZIP and TAR archives that GitHub generates contain this download guide only. Use the installer for your platform.

[Fig Pro Audio](https://figproaudio.com/) · [Support](https://figproaudio.com/support.html)

A paid license covers two of your own computers. [Read the license terms](https://figproaudio.com/terms.html#license).

VST is a registered trademark of Steinberg Media Technologies GmbH.
