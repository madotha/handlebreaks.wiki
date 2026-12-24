HandBrake presets are managed on the web UI's **Presets** page.

## Managing presets

- **Create** a preset from any of HandBrake's built-in presets, as a copy of an existing one, or by importing a file exported from the HandBrake app (Presets → Export; files with several presets or preset folders are imported completely).
- **Edit** every setting in a form with the tabs of the HandBrake app:
  - **Summary:** name, container, web optimized, metadata, chapters
  - **Dimensions:** crop, maximum or forced size, upscaling, anamorphic, modulus, rotation and flip, borders
  - **Filters:** detelecine, interlace detection, deinterlace, denoise, chroma smooth, sharpen, deblock, deband, color space, grayscale, each with preset, tune or custom parameters
  - **Video:** encoder, speed, tune, profile, level, RF or bitrate with multi-pass, frame rate and mode, extra encoder options, hardware decoding, scaler
  - **Audio:** track selection, languages, allowed passthru, fallback encoder, and any number of tracks with encoder, mixdown, sample rate, bitrate or quality, gain, DRC, compression, dither, and audio filters (declick, noise reduction, compressor with a night mode, dialogue enhance, loudness normalization and more)
  - **Subtitles:** selection, languages, foreign audio search, closed captions, burn-in

  Settings the editor has no field for (e.g. from a newer HandBrake) appear under **More**. The full JSON stays available for anything else. HandBrakeCLI checks a preset before it's saved, and saving an unchanged form changes nothing.
- **Understand** every setting: the tabs are split into sections (e.g. Encoder, Quality and Frame rate under Video), and every setting has an ⓘ button that explains what it does (hover over it, or click it to show the text below the field, which is also how it works on phones). Under a dropdown, the text for the chosen option explains what that choice means (encoders, speed presets, tunes, profiles, levels, filters, mixdowns, …).
- **Save:** a dot marks every field and tab with changes, and the bar at the bottom says how many there are and in which tabs. **Discard** takes them back, and leaving the page with changes asks first. With the keyboard, the arrow keys go through the tabs.
- **Export** a preset as a HandBrake file, **make it the default**, or **delete** it (not while it's the default, assigned to a share, or used by queued files).

![The preset editor on its Video tab](images/preset-editor.png)

## Compatibility with HandBrakeCLI

**Encoding with …** at the top of the editor names the HandBrakeCLI that encodes (version and platform). It is marked **fully supported**, or opens with notes on what won't work: settings it doesn't know (e.g. from a newer HandBrake app, marked "ignored by the worker"), values it doesn't offer, and options tied to a platform or hardware ("macOS only" for VideoToolbox and Apple AAC, "Windows only" for Media Foundation, "needs an NVIDIA GPU" …).

- The choices in the editor and the list of built-in presets come from the HandBrakeCLI that encodes, so they always match its version: newer HandBrake versions bring their new encoders and presets along automatically.
- In the mixed setup ([Setup C](Setup-C-Docker-and-Native-Encoding)), the Mac's worker publishes what its HandBrakeCLI supports when it starts (`handbrake-worker.json`), and the editor uses that instead of the container's HandBrakeCLI.
- Deband, the BM3D denoiser and the audio filters need HandBrakeCLI 1.12 or later where the encoding runs. An older one ignores them, and the editor says so. On a Mac, `brew upgrade handbrake` updates it; do that while nothing is encoding.
- Without HandBrakeCLI (e.g. a web UI on a machine that doesn't encode), the editor offers a generic list and can't check presets.
- `python3 encoding.py preset-check` prints the same as a report for all presets (`--worker` checks against the published worker file).
- The Docker image's HandBrakeCLI (1.12, Linux) maps Apple's AAC encoder (`ca_aac`) to `av_aac` on its own.

## Which preset a file gets

1. The preset chosen when queueing (Files page: the list next to **Queue for encoding**; CLI: `queue … --preset <id>`),
2. otherwise the share's preset (`SHARE_N_PRESET`),
3. otherwise `DEFAULT_PRESET`.

## Where presets are stored

Presets are stored as HandBrake export files in `presets/` in the data folder, named by their id (e.g. `presets/1080p-x265-ger-eng-rf20.json`). The id is fixed when a preset is created, so renaming a preset doesn't affect shares or queued files. The output file's extension follows the preset's container (`.mkv`, `.mp4`, `.webm`).

The bundled preset `preset.json` (x265, RF 22, MKV, AAC 5.1) is imported as the first preset on first run. Its name says RF20, but its quality setting is 22.
