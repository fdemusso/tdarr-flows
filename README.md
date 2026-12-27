# Tdarr flows

Two [Tdarr](https://home.tdarr.io/) flows that normalise a media library for direct play (Jellyfin, Infuse, Apple TV, browsers), with Italian as the preferred audio language.

| File | Flow | Meant for |
|---|---|---|
| [`1080 Flow.json`](1080%20Flow.json) | Netflix-like 1080p SDR HEVC AAC | Movies, series, anime |
| [`UHD Flow.json`](UHD%20Flow.json) | UHD HDR HEVC 25 Mbps E-AC3 | A separate 4K library |

> [!WARNING]
> Both flows **replace the original file**. Try them on copies in a test library first.

Log messages, node names and code comments inside the flows are in Italian.

## How they work

Each flow has three custom JavaScript nodes:

1. **PLAN** reads the ffprobe/MediaInfo data and decides, stream by stream, what to do.
2. **VIDEO** builds the encoder arguments for the hardware of the node running the job.
3. **VERIFY** checks the output *before* it replaces the original.

```mermaid
flowchart TD
    A[Input file] --> P{PLAN}
    P -->|already compliant| S[Nothing to do]
    P -->|audio / subs / container only| X[FFmpeg, video copied]
    P -->|video needs encoding| V[Pick encoder, VIDEO]
    P -->|cannot be handled| F[Fail]
    V --> X
    X --> C{VERIFY}
    C -->|ok| R[Replace original]
    C -->|not ok| K[Fail, original untouched]
```

The UHD flow has one more branch: files that are 1080p or smaller are handed to the 1080p flow.

## 1080p flow

**Video** is copied if it is already HEVC, at most 1920×1080, SDR BT.709, progressive, at most 61 fps and at most 9000 kbps. Otherwise it is re-encoded:

- HEVC Main10, scaled down to 1080p, peak capped at 10 Mbps
- `hevc_nvenc` (preset p7, CQ 24) if the node has it, else `libx265` (preset slow, CRF 22)
- HDR10 / HLG tone-mapped to SDR (BT.2390: `tonemapx`, then `libplacebo`, then `zscale` as fallbacks)
- deinterlaced if needed, high frame rates halved until they are 61 fps or less

**Audio**: one Italian track plus one in the original language (or English). AAC, at most 5.1 (384k for 5.1, 192k for stereo). A compatible AAC track is copied. Multichannel AAC with a non-standard layout is re-encoded, because Safari, iOS and Apple TV reject it.

## UHD flow

**Video** is copied if it is already HEVC, at most 3840×2160, at most 61 fps and at most about 27.5 Mbps. Otherwise:

- HEVC Main10, never above 25 Mbps and never above the source's equivalent bitrate
- `hevc_nvenc` (CQ 21), else `hevc_qsv`; **there is no CPU fallback**
- HDR10 / HLG is preserved

**Audio**: same language selection; E-AC3, AC3 and AAC are copied, everything else becomes E-AC3 (640k for 5.1).

## Common to both

- Commentary and audio-description tracks are removed.
- Subtitles kept: Italian, English, undetermined, the original language and the languages of the kept audio tracks.
- Cover art, data streams and duplicated streams are removed. Output is always MKV.
- Dolby Vision without an HDR10/HLG base layer (profile 5) fails on purpose. Other profiles lose the DV metadata only when the video is re-encoded.
- VERIFY checks codec, resolution, colour, audio tracks, container and duration. A re-encode done only to save bitrate is discarded if it is not smaller.

## Requirements

- Tdarr server and at least one node with a **GPU transcode worker** (the 1080p flow also works with a CPU worker, slowly).
- The **FFmpeg 7.x** bundled with Tdarr (`ffmpegVersion=7` on server and nodes). Dolby Vision sources need 7.1 or newer. The UHD flow uses the `spatial_aq` / `temporal_aq` option names, which FFmpeg 8 no longer accepts.
- For encoding, one of:
  - NVIDIA GPU with HEVC NVENC, 10-bit
  - Intel Quick Sync with HEVC 10-bit (UHD flow only; it uses VAAPI decoding, so a Linux node)
  - any CPU (1080p flow only, `libx265`)
- A cache folder with room for the output of every file being processed at once.
- Write access to the libraries.

### My setup

| Component | What |
|---|---|
| Host | Proxmox, Intel i5-9500 |
| Tdarr server | Docker in an LXC, plus a local node used only for health checks |
| Transcode node | A separate PC with an RTX 4070, 4 GPU workers |
| Storage | NAS in a second LXC (Samba), also holding the Tdarr cache |

Server side of the `compose.yaml`, trimmed:

```yaml
services:
  tdarr:
    image: ghcr.io/haveagitgat/tdarr:latest
    environment:
      - serverPort=8266
      - webUIPort=8265
      - internalNode=false
      - ffmpegVersion=7
    ports:
      - 8265:8265
      - 8266:8266
    volumes:
      - ./server:/app/server
      - ./configs:/app/configs
      - ./logs:/app/logs
      - /path/to/media:/media
      - /path/to/tdarr-cache:/temp
```

A remote node must see the same files as the server. If its paths differ, set up path translators on the node.

## Import

1. In Tdarr, open **Flows**, add a flow with **Import JSON** and paste the file contents. Import the 1080p flow first.
2. In the UHD flow, open the **Go To Flow** node (`Vai al flow 1080p`) and check that it points to your imported 1080p flow.
3. In each library, enable **Flows** and select the right one.
4. Optional: add the library variable `origLang` (for example `jpn` for anime) to set the original audio language.

## Customising

Settings are in the `CFG` object at the top of the JavaScript nodes. It is **repeated in PLAN, VIDEO and VERIFY**, so change all three.

The preferred language (Italian) is not a `CFG` option: it is hard-coded in the audio and subtitle selection inside PLAN.

## The whole stack

![Diagram of the media stack](arr-stack.svg)

Tdarr is one piece of it: requests go through [Seerr](https://github.com/seerr-team/seerr), Sonarr and Radarr send downloads to qBittorrent, and Jellyfin plays the result.

Two boxes are my own code: **arr-curator**, a script that adds a rotating batch of recommendations, and **cinema**, a private side project for movie nights on Discord. cinema is an extra: it is not needed by the stack or by the flows, and it is not part of this repo.
