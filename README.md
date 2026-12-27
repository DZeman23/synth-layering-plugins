# Synth layering plugins

Three effects that make layered synths sound like one instrument. For Windows and Mac, not for sale or commercial use.

**[Download them here](../../releases/latest)**

| Plugin | What it does |
|---|---|
| **Synth Reverb** | A hall for synths. Chords stay clear, steady notes stay even, and old notes that clash with new ones step back. |
| **Synth Chorus** | Six players around the synth, each drifting a little in pitch. The bass isn't touched. |
| **Hall Saturation** | First every note gets new overtones, then a hall fills up with the sound, so it grows fuller, warmer and wider. |

## Windows (64-bit)

1. Download **Synth-layering-plugins-Windows.zip** and unpack it.
2. Copy the three `.vst3` folders to `C:\Program Files\Common Files\VST3`.
3. Let your DAW scan for new plugins. It has to support VST3.

## Mac (Apple chip or Intel, macOS 10.13 or newer)

> The Mac download is in its last tests and will be added here shortly.

1. Download **Synth-layering-plugins-Mac.zip** and double-click it.
2. In the Finder, choose Go > Go to Folder and open `~/Library/Audio/Plug-Ins`.
3. Copy the three `.component` files to **Components** (Logic, GarageBand) and the three `.vst3` files to **VST3** (most other DAWs).
4. The plugins aren't registered with Apple, so macOS blocks them at first. Open Terminal, paste this and press Return:

   ```
   find ~/Library/Audio/Plug-Ins \( -name "Synth Reverb.*" -o -name "Synth Chorus.*" -o -name "Hall Saturation.*" \) -exec xattr -dr com.apple.quarantine {} +
   ```

5. Restart your DAW and let it scan for new plugins.

## Where to put them

- **On the group with all your layers:** Hall Saturation, so they fill the same hall together.
- **On a single synth:** Synth Chorus or Hall Saturation.
- **On a send:** Synth Reverb with *Mix* at 100%. Straight on a track, 32% is a good place to start.

Double-click a knob to put it back. Click a value to type a number.
