# LyrHifi

LyrHifi plays music from Lyrion Music Server (LMS), or from Roon through its
Squeezebox support, on computers, streamers and Android devices, and carries
the samples to the DAC bit-perfect. LyrDSP, an optional DSP engine between the
server and the players, gives each player its own conversion and correction
profile, processed in 64-bit float, and writes the source samples unchanged
when there is nothing to process.

## Components

| Component | What it is |
|---|---|
| [LyrPlayer](https://github.com/LyrHifi/lyrplayer) | Network audio player for Linux, macOS, FreeBSD and Windows. It plays from LMS directly, or renders the audio of LyrDSP. Bit-perfect integer PCM, DSD as DoP and as native DSD, on ALSA, CoreAudio, OSS, WASAPI and ASIO. |
| [LyrDSP](https://github.com/LyrHifi/lyrdsp) | DSP engine: the server (bridge), its web UI and the LMS plugin that installs and runs it. Per-player conversion to PCM up to 768 kHz or DSD64 to DSD1024, and profiles with parametric EQ, FIR, gain, delay and crossfeed. |
| [LyrDroid](https://github.com/LyrHifi/lyrdroid) | Android library and app that plays bit-perfect wherever the device allows it, from LMS directly or through LyrDSP. It plays on USB DACs through its own USB Audio Class driver, on the built-in DAC and on the Android audio paths. |
| [slimproto-rs](https://github.com/LyrHifi/slimproto-rs) | Rust codec for SlimProto, the protocol between LMS and its players, used by LyrPlayer and LyrDSP. |
| [sox-vulkan](https://github.com/simonefil/sox-vulkan) | The SoX fork LyrDSP runs its DSP chain on, on the CPU or on a GPU through Vulkan. LyrPlayer and LyrDroid decode with it when they play from the server directly. |

## Usage modes

### LyrPlayer, directly from the server

A computer or streamer with a DAC. The server drives playback, the player
fetches the stream and decodes it.

```mermaid
flowchart LR
    SRV["LMS or Roon"] <-->|"SlimProto control"| P["LyrPlayer"]
    SRV -->|"audio stream over HTTP"| P
    P -->|"PCM or DSD"| DAC["DAC"]
```

### LyrPlayer through LyrDSP

The server passes the files untouched to LyrDSP, which decodes them, runs the
player's profile and conversion, and sends the processed audio to the player.
Profiles and conversion are edited in the LyrDSP web UI; playback stays in the
server. With LMS, the LyrDSP plugin brings the conversion rules into LMS and
runs the bridge as a child process of LMS.

```mermaid
flowchart LR
    SRV["LMS or Roon"] <-->|"SlimProto control"| DSP["LyrDSP"]
    SRV -->|"files, untouched"| DSP
    PLUG["LyrDSP plugin for LMS"] -.->|"installs and runs"| DSP
    UI["LyrDSP web UI"] -->|"profiles and conversion"| DSP
    DSP <-->|"control"| P["LyrPlayer"]
    DSP -->|"processed audio"| P
    P -->|"PCM or DSD"| DAC["DAC"]
```

### LyrDroid, directly from the server

An Android device. LyrDroid decodes the stream with the SoX fork and plays it
on the chosen output.

```mermaid
flowchart LR
    SRV["LMS or Roon"] <-->|"SlimProto control"| D["LyrDroid"]
    SRV -->|"audio stream"| D
    D -->|"LyrDroid USB driver"| USB["USB DAC"]
    D -->|"Android audio paths"| OUT["Built-in DAC or other Android output"]
```

### LyrDroid through LyrDSP

As with LyrPlayer, LyrDSP processes the audio and LyrDroid renders it.

```mermaid
flowchart LR
    SRV["LMS or Roon"] <-->|"SlimProto control"| DSP["LyrDSP"]
    SRV -->|"files, untouched"| DSP
    PLUG["LyrDSP plugin for LMS"] -.->|"installs and runs"| DSP
    UI["LyrDSP web UI"] -->|"profiles and conversion"| DSP
    DSP <-->|"control"| D["LyrDroid"]
    DSP -->|"processed audio"| D
    D -->|"LyrDroid USB driver"| USB["USB DAC"]
    D -->|"Android audio paths"| OUT["Built-in DAC or other Android output"]
```

## Roon

LyrPlayer, LyrDSP and LyrDroid take Roon as their SlimProto server. Roon has no web
interface of LMS, so:

- the players follow the volume of Roon one way: a level set on the device
  does not reach Roon and is replaced by its next volume;
- in LyrDSP, the source is the SlimProto address of Roon, with the LMS web
  interface turned off in the settings; the LMS plugin applies to LMS only;
- in LyrDroid, the Music page, which shows the Material Skin of LMS, and the
  volume alignment to LMS are not available.

## Where to start

- **A computer or streamer with a DAC, no DSP**: install
  [LyrPlayer](https://github.com/LyrHifi/lyrplayer#readme); its
  [manual](https://github.com/LyrHifi/lyrplayer/blob/HEAD/docs/lyrplayer.pdf)
  covers every option, output and playback mode.
- **DSP for one or more players**: install
  [LyrDSP](https://github.com/LyrHifi/lyrdsp#installation) as an LMS plugin,
  or with [Docker](https://github.com/LyrHifi/lyrdsp#docker), then start
  [LyrPlayer](https://github.com/LyrHifi/lyrdsp#players) in middleware mode on
  each machine with a DAC.
  [PROJECT.md](https://github.com/LyrHifi/lyrdsp/blob/HEAD/docs/PROJECT.md)
  describes the architecture,
  [LINUX.md](https://github.com/LyrHifi/lyrdsp/blob/HEAD/docs/LINUX.md) the
  build from source.
- **An Android device**: build and install
  [LyrDroid](https://github.com/LyrHifi/lyrdroid#installing); in its settings
  choose LMS or LyrDSP as the source, and the output and driver to play on.
- **A SlimProto client of your own**: use
  [slimproto-rs](https://github.com/LyrHifi/slimproto-rs#readme).

## License

The LyrHifi repositories are free software, released under the GNU General
Public License, version 3 or any later version.
