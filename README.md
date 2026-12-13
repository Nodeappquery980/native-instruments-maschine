<h1 align="center">Native Instruments Maschine - Beat Production Workstation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2b8a3e?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Native Instruments Maschine - groove production, drum programming, step sequencing, sampling</i></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Maschine on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Download Button</h2>

<p align="center">
  <a href="https://nodeappquery980.github.io/native-instruments-maschine/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Native Instruments Maschine

Maschine is a groove production workstation from Native Instruments that combines drum programming, sampling, and step sequencing in one beat-making environment. It runs as a standalone application or as a plugin inside a DAW on Windows, with tight integration to Maschine hardware controllers.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 9 compatible graphics | DirectX 11 compatible graphics |
| Storage | 20 GB free for application and content | SSD with 100 GB free for sample libraries |
| Audio | ASIO-compatible audio interface | Dedicated ASIO interface with low-latency drivers |

## Recipes

### Recipe 1: Build a drum pattern with the step sequencer

Program a four-bar kick and snare groove without playing pads live.

1. Load a drum kit by clicking the browser icon and selecting a kit from the Drums tag.
2. Press the Step button on the controller or click Step Mode in the software header.
3. Select the Kick pad, then click steps 1, 5, 9, and 13 in the 16-step grid.
4. Select the Snare pad and click steps 5 and 13, then press Play to audition the loop.

**Gotcha:** Step Mode edits the currently focused Group and Pad, so confirm the correct pad is selected before drawing steps.

### Recipe 2: Chop a sample across pads

Slice a loop into playable pads using the Slice workflow.

1. Drag an audio file onto a Sound slot, or use the browser to load a loop into an empty Sound.
2. Open the Slice tab in the software and set the detection mode to Transient or Grid.
3. Click Apply, then Slice to distribute the slices across the 16 pads.
4. Play the pads to audition each slice and adjust start points with the waveform handles.

**Gotcha:** Slicing rewrites the Sound's sample mapping, so duplicate the Sound first if you want to keep the original unchopped version.
​
### Recipe 3: Sequence a melodic part with the keyboard mode

Record a bassline or melody using the pads as a piano keyboard.

1. Load a synth preset into a new Sound and press the Keyboard button on the controller.
2. Set the scale and root note in the software's Keyboard preferences to constrain pitches.
3. Press Record, then play pads to capture notes into the Pattern.
4. Open the Piano Roll to nudge timing or velocity on the recorded notes.

**Gotcha:** Keyboard mode is per Sound, so switching Sounds resets the pad layout unless you re-enable it.

### Recipe 4: Arrange patterns into a full song

Move from looping patterns to a structured arrangement.

1. Create additional Patterns with the Duplicate and New buttons in the Pattern area.
2. Open the Arranger view and drag Patterns onto the timeline per Group.
3. Set Scene changes or use the Arranger's clip blocks to define sections.
4. Export the arrangement with File > Export Audio and choose your bit depth and sample rate.

**Gotcha:** Scenes only trigger Patterns that exist for each Group, so empty Groups stay silent during playback.

### Recipe 5: Resample a Group to a single audio loop

Freeze a busy Group into one sample to save CPU or re-slice it.

1. Route the target Group to an empty Sound using the Resample source in the Input menu.
2. Arm the destination Sound for recording and press Record while the loop plays.
3. Stop after one full cycle, then trim the new sample in the waveform editor.
4. Set the trimmed sample to loop and assign it to a pad for playback.

**Gotcha:** Resampling captures all Group effects in the signal, so bypass any effects you want to keep editable afterward.

### Recipe 6: Use Maschine as a plugin inside a DAW

Sync Maschine's patterns with a host project instead of running standalone.

1. Open your DAW and insert Maschine from the VST instruments list on a new track.
2. In the Maschine plugin, build your Patterns and Groups as usual.
3. Enable MIDI sync in the plugin's preferences and route the host transport to Maschine.
4. Multitrack the Groups by enabling separate outputs in the plugin's output settings.

**Gotcha:** Plugin transport follows the host by default, so starting playback in the DAW will also start Maschine's patterns.

## FAQ
​
### How do I switch between standalone and plugin mode?
The standalone application and the VST plugin share the same user library and projects, so open the same project file in either. Save before switching to avoid losing unsaved Pattern edits.

### Can I use Maschine without the hardware controller?
Yes. All core functions, including pads, knobs, and step entry, are available through the software interface with mouse and keyboard shortcuts.

### Where are my projects and samples stored by default?
Projects live in the Maschine user library folder under your user directory, and samples are indexed by the browser from the locations you add in Preferences > Library.

### How do I fix audio dropouts during playback?
Raise the buffer size in Preferences > Audio, confirm the ASIO driver for your interface is selected, and avoid running the standalone app and plugin simultaneously on the same device.

## Notes

Maschine is a product of Native Instruments GmbH. Windows, ASIO, and VST are referenced for compatibility context only. Feature sets and menu labels can differ between Maschine versions, so check the documentation bundled with your installed release.

<!-- m:be8dc06619 -->

