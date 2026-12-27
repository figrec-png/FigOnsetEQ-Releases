# FigOnset EQ 1.4.4

The **Onset Engine** separates the first hit from the sound that rings out. Shape the pick of a guitar with the gold **Attack** curve and the ringing chord with the blue **Body** curve. Use **Solo Attack** or **Solo Body** to hear each part on its own.

Gold **A** and blue **B** mark the curves. The A/B buttons at the top still compare two sets of settings. Your DAW also uses Attack and Body for automation.

[Hear five passes of the same tuned guitar](https://figproaudio.com/figonseteq.html#pick-attack)

**New in 1.4.4** · Find **FigOnset EQ** under **Fig Audio** in your DAW. The Audio Unit and VST3 now have their own identifiers and matching filenames so hosts can scan them under the correct name. Audio processing, the 125 factory presets, your trial time and activation are unchanged.

## Rust in the Machine

The **125 factory presets** include five track settings from the song, with Init available separately. Open **Factory → Rust in the Machine** in the plug-in and choose a track.

- **Pulse Kick** adds punch around 89 Hz. **Bass** clears space for it in the low mids.
- **Rust Piston** shapes the low synth pulse. **Wire Rhythm** uses dynamic EQ at 110 Hz and 4.4 kHz.
- **Main Output** lifts the low and high shelves and softens the sustained mids.

**EQ only** and the preset arrows recall these five curves at 0 dB output. **Match song levels** recalls the original output trims. Check your meters before selecting Pulse Kick (+9.75 dB) or Wire Rhythm (+4.86 dB). All 120 previous presets remain available.

The same installer includes a **14-day trial** and Moonbase activation. The trial starts when the plug-in first loads, which may happen during a DAW scan. No sign-in is required for the trial. After it expires, audio passes through unprocessed until you activate a license.

[**Get the installers**](https://github.com/figrec-png/FigOnsetEQ-Releases/releases/tag/v1.4.4)

| Platform | Format | Installation |
| --- | --- | --- |
| macOS 12 or later on Apple silicon or Intel | Audio Unit and VST3 | Open the signed, Apple-notarized `.pkg` and select either format or both. |
| Windows x64 | VST3 | Run the `.exe` installer. **This Windows installer is unsigned.** Windows may display a SmartScreen warning. |

**If you used an earlier build**, save your settings as a user preset before updating. DAWs treat 1.4.4 as a new plug-in, so earlier projects need a fresh insert. Close your DAW, run the installer, then reopen your DAW and load the preset in FigOnset EQ. Rescan plug-ins if needed.

The installer replaces the earlier plug-in in the standard system folder for each selected format. On Mac, keep both formats selected to update both. It leaves your presets and DAW library alone.

To unlock the plug-in, click the trial indicator or choose **Activate license** in the gear menu and sign in with the account you used to buy it.

[Hear FigOnset EQ and see current pricing](https://figproaudio.com/figonseteq.html) · [First session guide](https://figproaudio.com/guides/getting-started-with-figonseteq/)

## What we tested

We compared the Mac VST3 to 1.4.3 with a 3 dB Attack boost at 3 kHz and a 2 dB Body cut at 300 Hz. All 234 parameter values matched, and the output matched sample for sample at 44.1, 48 and 96 kHz.

We checked fresh installs and upgrades from 1.4.3 on Mac and Windows. The Mac installer replaced only the selected formats. Both Mac formats passed pluginval level 10, and the Audio Unit passed strict Apple validation. The Windows x64 VST3 passed pluginval level 10 with GUI tests disabled. We also checked Windows uninstall and reinstall.

[Release notes and SHA-256 checksums](https://github.com/figrec-png/FigOnsetEQ-Releases/releases/tag/v1.4.4)

The ZIP and TAR archives that GitHub generates contain this download guide only. Use the installer for your platform.

[Fig Pro Audio](https://figproaudio.com/) · [Support](https://figproaudio.com/support.html)
