# Slammin Player

![Slammin Player main GUI](images/main-gui.png)

Slammin Player is a streamlined NAM model player for guitar and bass workflows. It loads Neural Amp Modeler `.nam` captures, pairs them with optional `.wav` impulse responses, and adds a stage-ready control surface for tuning, gating, model/IR browsing, MIDI preset recall, MIDI learn, tone shaping, oversampling, and output calibration.

This repository is the public release and download page. Source code is maintained privately.

![Slammin Player settings](images/settings.png)

## Downloads

Get the latest installers and checksums from the [Releases](https://github.com/SlamminMofo/Slammin-Player/releases) page.

V1.1.0 provides:

| Platform | Format | File |
| --- | --- | --- |
| Windows | VST3 x64 | `SlamminPlayer-V1.1.0-Windows-VST3-x64.zip` |
| macOS | AUv2 universal | `SlamminPlayer-1.1.0-macOS-AU-universal.zip` |

## Installation

Windows:

1. Download and unzip the Windows VST3 package.
2. Copy `Slammin Player.vst3` to `C:\Program Files\Common Files\VST3`.
3. Rescan plugins in your DAW.

macOS:

1. Download and unzip the macOS AU package.
2. Copy `Slammin Player.component` to `~/Library/Audio/Plug-Ins/Components`.
3. Rescan Audio Units or restart your DAW.
4. If macOS blocks the local build because of quarantine, run:

```sh
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/"Slammin Player.component"
```

## Core Workflow

Load a `.nam` model in the upper model slot, load an optional `.wav` IR in the lower slot, set input level, then shape the capture with the tone controls. The IR section can be bypassed, and the EQ can be placed before or after the captured model with the Pre/Post control.

The tuner supports flat or sharp note spelling and an adjustable A4 reference. The noise gate is designed for quick cleanup before the model stage. Output mode can be left raw, normalized for consistent model loudness, or calibrated around the input reference level.

## MIDI

Slammin Player exposes a MIDI input to the host. Open the MIDI popup from the round MIDI button below the tone-stack button to choose the receive channel, choose a MIDI target, enable MIDI, arm MIDI Learn, or clear a target mapping.

Program Change `0` through `30` recalls preset slots `0` through `30` on the selected receive channel. Set the receive channel to Omni to listen on all MIDI channels.

## Oversampling

Slammin Player uses a model-aware oversampling path rather than only wrapping the finished signal in a generic resampler. At 2x through 32x, the neural model is run at the selected multiple of its native rate with convolution dilation scaled to preserve timing and response. This keeps the capture behavior coherent while reducing aliasing on high-gain and bright models.

Low Latency is optimized for live monitoring. Normal Latency favors the higher-quality path. Live HQ and Offline HQ let you choose where to spend CPU when tracking versus rendering.

## Tone Stacks

Every voicing is available in Standard and HQ:

| Mode | Use it when |
| --- | --- |
| Standard | You want low CPU usage and smooth, familiar tone shaping. |
| HQ | You want the more detailed circuit-style interaction and can spend more CPU. |

Tone-stack library:

Default, Fend Bassdude 5F6-A, Fend BF AB763, Mars Plex, VX A30 TB, Watt 103, D-Style Rock, D-Style Jazz, Fen DLX 5E3, Z-Style, Sold SLO, Pevi 5100, Mes MK 2C, Mes Duo Rec, Lemon 120, Match D30, James, Baxandall, T-Wreck Xpress, Fen Brwn Vibro, Mars VH, D-Style SSS, Pevi 5103, Mars 800, Fen Prince Tweed, VX EF86, Apeg V4, Sun Model, Diez VH4, ANGL Sav, VTH Pit, Fried BE, Bog XTC, Mars Jubi, Lany AOR, Fen Twin HP, Supro Valco, River Knuck, Carve Legend.

Freq mode changes the visible knobs from level controls to frequency controls for deeper tailoring of Bass, Middle, and Treble. Presence and Depth are available where the selected voicing supports them.

## Presets

The built-in preset cycler provides 31 slots, numbered `0` through `30`. Use the minus/plus controls to move through slots, type a slot number directly, save the current setup into the active slot, and export/import individual `.gospreset` files.

The plugin also maintains an external preset-bank file in its application settings folder, so a DAW project can recall plugin state while your reusable local bank stays available across sessions.

## Credits

Slammin Player is based on [NeuralAmpModelerPlugin](https://github.com/sdatkinson/NeuralAmpModelerPlugin/) and the Neural Amp Modeler ecosystem.

[www.neuralampmodeler.com](https://www.neuralampmodeler.com/)
