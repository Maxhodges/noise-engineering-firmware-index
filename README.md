# Noise Engineering Firmware Index

A comprehensive index of firmware available for Noise Engineering's Versio and Alia platforms.

## Description
This repository maintains a curated list of firmware for Noise Engineering's open platform modules (Versio and Alia), including both official and third-party firmware. The goal is to help the modular synthesis community discover and track available firmware options.

## Table of Contents
- [Official Firmware](#official-firmware)
- [Third-Party Firmware](#versio-third-party-firmware)
- [Installation Guide](#installation-guide)
- [Contributing](#contributing)
- [Resources](#resources)

## Official Firmware
The Versio platform is a line of stereo DSP modules with interchangeable firmware, allowing users to transform a single module into various effects by simply updating the firmware. Each version offers a unique sound-processing approach, from lush reverbs to gritty distortions.

### Versio Platform
| Firmware | Type | Description |
|----------|------|-------------|
| Yester Versio | Delay | Tape-style delay with feedback and warmth |
| Ampla Versio | Dynamics | Voltage-controlled amplifier and distortion with dynamics control |
| Desmodus Versio | Reverb | Atmospheric reverb with a haunting, otherworldly character |
| Electus Versio | Reverb | Reverse reverb with experimental ambient textures |
| Fala Versio | Filter | Stereo formant filter with wavefolding, saturation, and a clockable stereo LFO |
| Granulita Versio | Granular | Stereo granular chord generator and resynthesizer with built-in reverb |
| Imitor Versio | Delay | Multitap delay with up to 12 customizable delay lines |
| Lacrima Versio | Filter | Stereo resonant filter with dynamic modulation and phaser effects |
| Melotus Versio | Granular | Granular processor for time-stretching and stuttering sounds |
| Polydactyl Versio | Dynamics | Multiband dynamics processor for compression and expansion |
| Ruina Versio | Distortion | Brutal distortion and wavefolding for extreme sound mangling |

## Versio Third-Party Firmware

### Effects and Processing

| Firmware          | Developer      | Description                                                                                                                           | Last updated | Links                                                                                                                                                                                             |
| ----------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cithara Versio    | TricksterSam   | Microtonal sympathetic string resonator. Morph resonance from a piano sound board to a double bass to a timpani to a long tube.       | Jun 2026     | [Download](https://github.com/TricksterSam/CitharaVersio/releases/tag/tag) • [Manual](https://github.com/TricksterSam/CitharaVersio/blob/main/CitharaVersioManual.pdf)                            |
| Filterbank        | ericxgao       | Filter bank processor                                                                                                                 | -            | [Docs](https://www.reddit.com/r/modular/comments/1gx2rsg/try_a_filterbank_versio_firmware/) • [Download](https://drive.google.com/drive/folders/1TymSYNRyQrrKOXaNKrDPh3e37AdEoyjc?usp=drive_link) |
| Tapeo Versio      | onoma2         | Distorted echo effect                                                                                                                 | Oct 2021     | [GitHub](https://github.com/onoma2/TapeoVersio)                                                                                                                                                   |
| Megatron Versio   | joel.gilardini | Monotron-inspired delay                                                                                                               | -            | [Download](https://drive.google.com/file/d/13n_zqj1rz1h7niZOHWAtqhraHCXs4_jb/view?usp=share_link) • [Discussion](https://modwiggler.com/forum/viewtopic.php?t=282911)                             |
| Campestria Versio | -              | Reverb                                                                                                                                | -            | [Discussion](https://modwiggler.com/forum/viewtopic.php?t=282590)                                                                                                                                 |
| Multi Versio      | FluffyAudio    | Multi-effects processor                                                                                                               | -            | [Download](https://www.dropbox.com/s/9z1dyfbwr44ngku/MultiEffect_0.2.bin?dl=0) • [Discussion](https://modwiggler.com/forum/viewtopic.php?t=249058)                                                |
| WTF!              | DUB-Russell    | Granular / beat-repeat stereo FX with three modes (granular, repeat, cloud) and ~90s buffer                                           | Apr 2026     | [Site](https://2020.dubrussell.com/resources/wtf/)                                                                                                                                                |
| Pyros Versio      | Audiority      | Multi-mode stereo distortion (9 modes) with pre-LPF, post-HPF, bias, bipolar feedback, and radio mode                                 | Apr 2026     | [Site](https://www.audiority.com/shop/pyros-versio/)                                                                                                                                              |
| FRGMNTS Versio    | Acidclank      | Live-focused multi-effect hosting four curated effects (glitch/fragment, tape, WASH delay, reverb)                                    | May 2026     | [Gumroad](https://acidclank.gumroad.com/l/frgmntsversio) • [Video](https://www.youtube.com/watch?v=A62Lc0bWYQc)                                                                                   |
| VNY404 Versio     | Acidclank      | Lo-fi vinyl/cassette simulator (Roland SP-404-inspired) with wow & flutter pitch fluctuation and a compressor with trigger-in ducking | Jun 2026     | [Gumroad](https://acidclank.gumroad.com/l/VNY404) • [Video](https://www.youtube.com/watch?v=BCmB9jIeeHA)                                                                                          |
| Pleroma | Recursive Field Instruments | Reverb with adjustable near and far wall distances, three diffusion modes, freeze, and modulation | Oct 2026 | [Site / Download](https://recursivefieldinstruments.com/pleroma) |
| Resilio Versio | Jesse Bauer | Dub-style spring reverb with tape echo and clean, tape, or valve coloration | - | [GitHub](https://github.com/jeffebauer/resilio-versio) • [Site / Download](https://resilio-versio.vercel.app/) |
| Capicola Versio | Tim Cox / Heavy Light Industries | Keyframe time-stretcher, pitch-shifter, and transient-driven granular auto-slicer. Experimental: not yet tested on Versio hardware; build from source required | - | [GitHub](https://github.com/timncox/capicola-versio) |

### Loopers and Delays
| Firmware | Developer | Description | Last updated | Links |
|----------|-----------|-------------|--------------|--------|
| Triwalkma Versio | onoma2 | Three independent loopers | Oct 2021 | [GitHub](https://github.com/onoma2/TriwalkmaVersio) |
| Reticulum Versio | - | Asynchronous delay/looper | - | [Discussion](https://modwiggler.com/forum/viewtopic.php?t=280196) |
| Praetereo | Negative Theology | Drifting (delayed) looper | - | [Discussion](https://modwiggler.com/forum/viewtopic.php?t=276033) [Video](https://youtu.be/O1Q49RmoEiI?si=Sau_Ts6unt3-E5K7)|
| Repetit Versio | - | Looper | - | [Discussion](https://modwiggler.com/forum/viewtopic.php?t=261413) |
| CRCLTR | s3g | Dual stereo looper (loop 1 seamless crossfade, loop 2 click-avoid fades) built with Max/Gen + Oopsy | Jan 2024 | [GitHub](https://github.com/s3g/crcltr) |
| The Archivist | Detuned Transmissions (jhockman) | Granular and tape memory looper with tape emulation, sound capture, and granular processing | - | [GitHub / Download / Manual](https://github.com/jhockman/the-archivist) |
| Iterum Versio | Alessandro Capano | Clockable stereo delay with multiple routing options, reverse, and freeze | - | [GitHub](https://github.com/alexain/iterum-versio) |
| Smack Versio | Tim Cox | Live loop capture with slice reordering and per-slice glitch effects. Experimental: not yet tested on hardware | - | [GitHub](https://github.com/timncox/smack-versio) |
| Vitta Versio | Digital Hiss | Tape delay and spring reverb inspired by the Space Echo | - | [Gumroad](https://digitalhiss.gumroad.com/l/vittaversio) |
| Cohortis Versio | Digital Hiss | BBD delay with phaser and plate reverb | - | [Gumroad](https://digitalhiss.gumroad.com/l/cohortisversio) |

### Synthesis and Sequencing
| Firmware | Developer | Description | Last updated | Links |
|----------|-----------|-------------|--------------|--------|
| Rings Versio | ericxgao | Port of Mutable Instruments Rings | - | [Download](https://drive.google.com/drive/folders/1Reuhyh5iviwuRQ8M9sMCcs2WmEftjPLU?usp=sharing) |
| Acidus Versio | - | 303-style synth voice | - | [Discussion](https://modwiggler.com/forum/viewtopic.php?t=284269) |
| Proteus Versio | - | Generative sequencer/synth | - | [Discussion](https://modwiggler.com/forum/viewtopic.php?p=3831200#p3831200) |

### Drums and Percussion
| Firmware | Developer | Description | Last updated | Links |
|----------|-----------|-------------|--------------|--------|
| Stray Drum | Jasmine & Olive Trees | Drum synthesis firmware | - | [Official Site](https://jasmineandolivetrees.com/pages/stray-drum-versio-firmware) |
| Tremor Versio | Digital Hiss | Kick generator and sidechain compressor | - | [Gumroad](https://digitalhiss.gumroad.com/l/tremorversio) |

## Installation Guide
1. Download the desired firmware file (`.bin` format)
2. Follow Noise Engineering's [firmware update guide](https://noiseengineering.us/portal/firmware/)
3. Power cycle your module after installation

Some firmwares may require a different bootloader. Follow the guide at [flash.daisy.audio](https://flash.daisy.audio/) for Cithara Versio and other firmwares that will not install through Noise Engineering's firmware updater.

## Contributing
To add or update firmware information, please submit a pull request with:

1. Firmware name and developer
2. Brief description of functionality
3. Download link or source
4. Any additional documentation or discussion links
5. Installation instructions (if different from standard process)

Please maintain the existing format and include all relevant information in the tables.

## Resources
- [Noise Engineering Official Site](https://noiseengineering.us/pages/world-of-versio/)
- [Versio Development Documentation](https://noiseengineering.us/blogs/loquelic-literitas-the-blog/create-your-own-firmware-on-a-versio-module/)
- [Versio Development Guide](https://noiseengineering.us/pages/versio-dev-guide)

## License
MIT License

---
*Last updated: June 2026*
