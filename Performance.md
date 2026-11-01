How fast encoding is depends mostly on the CPU. Whether HandBrakeCLI runs natively or in the Docker container matters less, and only on systems where Docker needs a virtual machine. The quality and size of the result don't depend on it: with the same preset, the native and the Docker encode below differ by a few bytes of container data, not in the video.

## Docker vs native, by operating system

| Host | How Docker runs | Encoding speed in Docker |
|---|---|---|
| Linux (Docker Engine) | No VM: the container is an isolated process on the host's kernel | About the same as native |
| macOS (Docker Desktop) | A Linux VM | Noticeably slower: about a third on an M1, see the measurements below |
| Windows (Docker Desktop) | A Linux VM under WSL2 | Expected to be similar to macOS; not measured yet |

Why it is slower on macOS:

- **The VM gets only what Docker Desktop gives it.** Under Settings → Resources, the number of CPUs and the memory are limits for every encode. x265 uses every core it gets, so fewer CPUs mean proportionally slower encodes (measured below).
- **Virtualization and a different build.** The Linux HandBrakeCLI in the image and the native macOS one use the same x265 version with the same ARM optimizations, but run under a VM and are compiled with a different compiler. Together that costs about a third of the speed on an M1. Changing x265's frame threads doesn't change this.
- **Apple-only features are missing.** Apple's AAC encoder (`ca_aac`, replaced by `av_aac`) and VideoToolbox hardware encoders only exist natively. Presets that copy the audio (passthrough) aren't affected.
- **The Mac may sleep.** The native worker keeps the Mac awake while it encodes (`caffeinate`); the container can't.

Where the source file lives makes no measurable difference: x265 reads only around 1 MB/s, and reading it from the NAS, from the Mac's disk or from a Docker volume gave the same speed within the normal variation of a few percent.

If you run Docker on a Mac and want the native speed, use [Setup C](Setup-C-Docker-and-Native-Encoding): the web UI and scans run in the container, the encoding natively.

## Measurements

Test system: Mac mini with Apple M1 (4 performance and 4 efficiency cores), 16 GB, macOS, Docker Desktop (Engine 29.8) with 8 CPUs and 12 GB for its VM. Library on a NAS over NFS.

Test: the same 3 minutes (4,316 frames) of a 1080p H.264 web release (6.5 Mbit/s), encoded with x265 preset `medium`, RF 20, audio passed through. HandBrakeCLI 1.11.2 natively (Homebrew) and in the image of Handlebreaks 3.21. Every variant ran twice or more, one after the other on an otherwise idle Mac; the table shows the average and the range.

| Variant | Frames per second | Time for the 3-minute clip | Compared with native |
|---|---|---|---|
| Native, source on the NAS | 30.9 (28.4–34.0) | 2:22 | — |
| Native, source on the Mac's disk | 31.7 (28.5–34.8) | 2:19 | same |
| Docker, source on the NAS | 20.1 (20.0–20.2) | 3:36 | 35 % slower |
| Docker, source on the Mac's disk | 21.3 (20.7–21.9) | 3:24 | 31 % slower |
| Docker, source in a Docker volume | 20.8 (19.8–21.8) | 3:30 | 33 % slower |
| Docker limited to 4 CPUs, source on the NAS | 13.7 | 5:16 | 56 % slower |
| Docker before 3.21.1, source on the NAS | 8.1 (8.0–8.2) | 8:56 | 74 % slower |

For a whole 2-hour film at that speed, that's roughly 1½ hours natively, 2 hours 20 minutes in Docker and 6 hours with an image before 3.21.1.

**Before version 3.21.1**, x265 in the Docker image ran without its thread pool on Docker Desktop and used only a few cores, so it was about 4 times slower than native. x265 was built with NUMA support, which needs kernel support that Docker Desktop's VM doesn't have. Since 3.21.1, HandBrakeCLI is built without NUMA. Update with `docker compose pull && docker compose up -d`. On a Linux host with a normal kernel, older images weren't affected.

### Scans

A scan first lists every video file of a share and reads its size and date, then probes new and changed files with ffprobe. The listing goes through Docker's file sharing and is slower in the container, but still only takes seconds:

| Listing 4,342 files on the NAS | First run | Repeated (cached) |
|---|---|---|
| Native | 4.0 s | 0.1 s |
| Docker | 5.3 s | 1.5 s |

Probing with ffprobe in the container took about 2–3 seconds per 100 files (8 in parallel, `FFPROBE_WORKERS`). Only new or changed files are probed, so after the first scan this hardly matters.

### Measuring it yourself

The speed of the current encode is shown on the Status page and by `zsh status.sh` (`avg … fps`). To compare two setups, encode the same short part of a file in both, for example 3 minutes starting at minute 20:

```bash
HandBrakeCLI --preset-import-file presets/<id>.json -Z "<preset name>" \
  --start-at seconds:1200 --stop-at seconds:180 -i <file> -o /tmp/test.mkv 2>&1 | grep '^encoded'
```

In Docker, run the same command with `docker compose exec encoding` in front (paths as seen in the container: presets in `/data/presets/`, the library under `/media/`). Pause the queue first (Status page → Stop all), otherwise the running encode takes CPU from the test. The line `x265 [info]: Thread pool created using N threads` in the output shows how many threads x265 uses; if it says `No thread pool allocated`, it uses only a few cores.
