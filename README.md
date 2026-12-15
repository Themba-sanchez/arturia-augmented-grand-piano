<h1 align="center">Arturia Augmented Grand Piano - Hybrid Piano Instrument for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-4c9a2a?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Arturia Augmented Grand Piano - hybrid piano plugin, morph pad, macro controls, Windows VST3</i></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Augmented Grand Piano on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">▶️ Open Install Guide</h2>

<p align="center">
  <a href="https://themba-sanchez.github.io/arturia-augmented-grand-piano/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Morph pad snapshot browser that recalls saved blend positions from the preset panel with a single click.
* Fixed an audio drop-out that occurred when switching sample layers while a MIDI sustain pedal was held down.
* Improved sample streaming so large layered presets load roughly 30 percent faster on machines with slower drives.
* Renamed the macro slots in the editor to Macro 1 through Macro 8 and moved their assignment menu to the right-click context menu.
* Updated the bundled VST3 wrapper to the current SDK build for better host compatibility in recent DAW versions.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2.7.0 | 2026-02-18 | Morph pad snapshots, faster sample loading, macro slot renaming |
| 2.6.2 | 2026-01-09 | Sustain pedal drop-out fix, VST3 wrapper update |
| 2.6.1 | 2025-11-27 | Preset browser search fix, corrected velocity curve default |
| 2.6.0 | 2025-10-14 | New synthetic layer pack, macro reordering, UI scaling |
| 2.5.3 | 2025-08-30 | Crash fix on project close, reduced idle CPU usage |

## Core features

* Combine acoustic grand piano samples with synthetic and processed layers inside one instrument.
* Blend two sound sources continuously with the Morph pad and record pad movement as automation.
* Assign up to eight macro controls to parameters and recall them per preset.
* Browse factory and user presets with tag filtering, search, and favorite marking.
* Shape tone with built-in EQ, reverb, delay, and dynamics sections on the effects page.
* Load as a VST3 plugin in any compatible Windows host or run the standalone application.
* Save and share user presets in the native preset format with all macro and morph settings included.

## Migration from previous versions

Version 2.7 keeps the 2.6 preset format, so existing user presets load without conversion. The one visible change is that macro slots are now labeled Macro 1 through Macro 8 and their assignment menu lives in the right-click context menu instead of the editor toolbar. Presets created before 2.6 that used the older layer names are still read correctly, but resaving them writes the new names.

To upgrade, run the 2.7 installer over the existing installation and let it replace the VST3 file in your plugin folder. Before installing, copy your user preset folder from Documents to a backup location so you can restore it if needed. After the first launch, confirm your preset folder path under Settings, then reopen one project to verify that macro assignments resolve to the correct slots.

## FAQ

### Does the Morph pad record movement as automation in my DAW?

Yes. Enable the pad's automation output in the plugin header, then arm the track in your host and move the pad. The host records the movement as standard parameter automation that plays back with the project.

### Can I use my own samples in the synthetic layers?

The synthetic layers are fixed factory content. You can adjust their level, tuning, and filter settings, and blend them with the acoustic piano layer, but replacing the underlying samples is not supported in 2.7.

### Where are user presets stored on Windows?

User presets live in the Augmented Grand Piano folder under Documents. The preset browser reads that folder on startup, and any preset saved there appears in the User category with its tags and favorites intact.

### Will projects saved with version 2.5 open correctly in 2.7?

Yes. Projects from 2.5 and 2.6 open with their sound and macro settings intact. Only the macro slot labels differ in the editor, and the audio output matches what the project rendered before the update.
​
## Notes

Arturia and Augmented Grand Piano are trademarks of Arturia. Windows is a trademark of Microsoft Corporation. All other product names belong to their respective owners. Feature availability and behavior may differ by plugin host and installed version.

<!-- m:cebdbdf9f6 -->

