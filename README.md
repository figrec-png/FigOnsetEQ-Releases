# FigOnset EQ 1.4.3

The **Onset Engine** separates the first hit from the sound that rings out. Shape the pick of a guitar with the gold **Attack** curve and the ringing chord with the blue **Body** curve. Use **Solo Attack** or **Solo Body** to hear each part on its own.

Gold **A** and blue **B** mark the curves. The A/B buttons at the top still compare two sets of settings. The new names also appear in your DAW’s automation list.

[Hear five passes of the same tuned guitar](https://figproaudio.com/figonseteq.html#pick-attack)

This update keeps the same sound, parameter IDs, preset order, licenses and trial time. Existing sessions open with their saved settings.

## Rust in the Machine

The **125 factory presets** include five track settings from the song, with Init available separately. Open **Factory → Rust in the Machine** in the plug-in and choose a track.

- **Pulse Kick** adds punch around 89 Hz. **Bass** clears space for it in the low mids.
- **Rust Piston** shapes the low synth pulse. **Wire Rhythm** uses dynamic EQ at 110 Hz and 4.4 kHz.
- **Main Output** lifts the low and high shelves and softens the sustained mids.

**EQ only** and the preset arrows recall these five curves at 0 dB output. **Match song levels** recalls the original output trims. Check your meters before selecting Pulse Kick (+9.75 dB) or Wire Rhythm (+4.86 dB). All 120 previous presets remain available.

The same installer includes a **14-day trial** and Moonbase activation. The trial starts when the plug-in first loads, which may happen during a DAW scan. No sign-in is required for the trial. After it expires, audio passes through unprocessed until you activate a license.

[**Get the installers**](https://github.com/figrec-png/FigOnsetEQ-Releases/releases/tag/v1.4.3)

| Platform | Format | Installation |
| --- | --- | --- |
| macOS 12 or later on Apple silicon or Intel | Audio Unit and VST3 | Open the signed, Apple-notarized `.pkg` and select either format or both. |
| Windows x64 | VST3 | Run the `.exe` installer. **This Windows installer is unsigned.** Windows may display a SmartScreen warning. |

Close your DAW before installing. If you are updating, install over your existing copy and select the same formats. Leave your old preset folders and plug-in files in place. Reopen your DAW and look for **FigOnset EQ** under **Fig Audio**. Rescan your plug-ins if needed.

To unlock the plug-in, click the trial indicator or choose **Activate license** in the gear menu and sign in with the account you used to buy it.

[Hear FigOnset EQ and see current pricing](https://figproaudio.com/figonseteq.html) · [First session guide](https://figproaudio.com/guides/getting-started-with-figonseteq/)

## What we tested

We opened a saved 1.4.2 VST3 state in 1.4.3 on Mac. All 234 parameter IDs and values matched, and the audio matched sample for sample. Both Mac formats passed pluginval level 10, and the Audio Unit passed strict AU validation. On Windows x64 we checked installation, VST3 validation at level 10 with the GUI disabled, and uninstall.

[Release notes and SHA-256 checksums](https://github.com/figrec-png/FigOnsetEQ-Releases/releases/tag/v1.4.3)

The ZIP and TAR archives that GitHub generates contain this download guide only. Use the installer for your platform.

[Fig Pro Audio](https://figproaudio.com/) · [Support](https://figproaudio.com/support.html)
