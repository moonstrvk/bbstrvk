# bbstrvk

**Bloodborne on PC with path tracing, optimized for smoother performance.**

An unofficial, non-commercial fan project. bbstrvk is a fork of [Bloodborne Path Tracing by BigYig](https://github.com/BigYig/bloodborne_path_tracing), which builds on [Supermedo's Bloodborne for Windows](https://github.com/Supermedo/bloodborne_pc). They made path-traced Yharnam possible. This fork is about making it run evenly, fit every screen and feel finished.

![Cathedral Ward with path tracing and fog](docs/images/yharnam.jpg)

> **Status: in testing.** The changes below work in our test build but **are not uploaded yet**. The code in this repository is still BigYig's v1.0.0, and there is no bbstrvk download. To play today, use [BigYig's release](https://github.com/BigYig/bloodborne_path_tracing/releases).

## Why this fork exists

Path tracing looks incredible in this game, but it is heavy. When the game ran out of video memory we got freezes, uneven frames, and on some screens a picture that did not fit. The goal here is simple: **a steady 30 FPS or better with path tracing, reflections and fog on, without making the picture worse to get there.**

## What is different

### Smoother
- **Even frame times.** Frames are timed to your screen's own refresh rate: 30 FPS at 60 and 120 Hz, 33 at 165 Hz.
- **Fewer freezes.** The big scene rebuilds and memory overflows behind most freezes are gone in our test route. See [Performance](#performance).
- **The game keeps real time** when the frame rate dips, instead of going into slow motion.

### Quieter
- **Quiet mode** (optional, NVIDIA only) runs the graphics card only as fast as your frame limit needs, with the same picture settings. It finds the right speed for your card by itself and slows down further when the card gets hot.
- Windows asks for permission once, for a small helper that sets the card's speed. The game itself gets no administrator rights.

### Fits your screen
- Fills **16:10, 16:9, 21:9 and 32:9** screens without stretching, with menus, health bars and the lock-on dot in the right place. 16:10 and 21:9 are tested in the game; the other shapes are still being checked.
- Picks a picture size that suits your screen and your card's memory by itself.
- Opens on the monitor you choose.

### A map
- Press **M** for a map of the area in the game's own style. It shows only where you have walked, unless you ask for everything.
- A **PC Map** page in the System menu turns the map, place names, lamp travel and more on or off.
- The map is drawn on your PC from your own game files.

| System menu | Map |
|---|---|
| ![System menu with the PC pages](docs/images/system-menu.jpg) | ![Map of Cathedral Ward](docs/images/map.jpg) |

### Fixes
- Water and fog no longer turn deep blue in some areas.
- Characters no longer stay dark for several seconds after loading.
- Damage that ticks every frame no longer hits harder at 33 FPS than at 30.

## Performance

Compared with [Bloodborne Path Tracing v1.0.0](https://github.com/BigYig/bloodborne_path_tracing), at the same picture size, settings and frame limit.

| | |
|---|---|
| **Frame limit** | 33 FPS for both versions, on a 165 Hz monitor (165 divides evenly by 33, so every frame stays on screen equally long) |
| **Hardware** | RTX 4060 Laptop (8 GB), Intel i9-13900HX, 16 GB RAM, Windows 11, fans at maximum |
| **Settings** | 1920x1080, DLSS Ray Reconstruction at Ultra Performance, path tracing with two bounces, reflections, water and fog |
| **Test** | The same scripted route through Cathedral Ward, two runs per version, averaged |

| Result | Original v1.0.0 | bbstrvk | Difference |
|---|---|---|---|
| Average FPS | 24 | 33 (the limit) | **+37%** |
| Slowest 1% of frames | 2.6 FPS | 30 FPS | **+1,056%** |
| Freezes over 100 ms | 134 | 0.5 | **-99%** |
| Longest frame | 1452 ms | 55 ms | **-96%** |
| Video memory used by the game | 7.1 GiB | 5.2 GiB | **-27%** |

**How to read this**
- These are approximate results from one PC and one demanding area. Other hardware, areas and settings will give other numbers, and the gap should be smaller where the original does not freeze.
- Without a frame limit, the original runs faster than 33 FPS in light scenes. The gain here is in the heavy moments.
- The original was built from its public source with one addition, a position readout the test script needs. Its freezes slowed the walk, so its runs ended after 4 and 5 of the route's 11 checkpoints. Ours reached all 11.
- AMD and Intel graphics cards have not been tested with these changes.

At higher resolutions, with the same hardware, limit and effects:

| Screen | Picture made at | Average | Slowest 1% |
|---|---|---|---|
| 3440x1440 | 2712x1136 | 33 FPS (the limit) | 29 FPS |
| 2560x1600 | 2224x1392 | 33 FPS (the limit) | 28 FPS |

### Quiet mode

Same hardware, route and 33 FPS limit, at 3440x1440. The laptop's fans were on automatic.

| Result | Quiet mode off | Quiet mode on |
|---|---|---|
| Time until the 85 °C test limit | about 2 minutes | not reached in 9.5 minutes (peak 82 to 84 °C) |
| Graphics card power | about 70 W | about 56 W |
| Average FPS | 33 (the limit) | 33 (the limit) |

The cost is a few more slightly late frames: the slowest 1% ran at about 26 FPS, against 27 to 29 FPS at full speed with the fans at maximum. Tested on one laptop so far.

## Roadmap

- [x] Steady 33 FPS with Medium effects
- [x] 16:10 and 21:9 screens
- [x] Map and its settings page
- [x] Quiet mode for NVIDIA cards
- [ ] Test quiet mode on more cards
- [ ] Check other screen sizes and smaller cards
- [ ] Use less video memory, for a sharper picture
- [ ] High effects at a steady 30 FPS
- [ ] Upload the source
- [ ] First Windows download

## What you need

- Your own decrypted retail copy of Bloodborne, with update **1.09**. **No game files are included here, and please do not ask for them.**
- 64-bit Windows 10 (1903 or later) or Windows 11
- A Vulkan 1.3 graphics card with hardware ray tracing. Ray Reconstruction needs a GeForce RTX card.

Back up your saves before trying any port.

**Found a bug?** If it happens in BigYig's release, [his Discord](https://discord.gg/U3JJJhCj8) is the place. Please do not report bbstrvk problems there: they are ours to fix.

## Building from source

This builds the code that is here now, BigYig's v1.0.0.

Install the MSYS2 CLANG64 packages in the [Windows build guide](packaging/windows/README.md).
The six [pinned dependencies](docs/DEPENDENCIES.md) are included. From the project root, run

```bash
bash build.sh --public
```

This builds `out/gpu-public/bb-probe.exe` with the public PT controls. Use `bash build.sh --dev`
for the World Editor. The [PT guide](docs/PATH_TRACING.md) explains settings and the
[renderer guide](docs/RT_SHADOWS.md) maps the lighting passes to their source files.
To create a Windows package, follow the packaging prerequisites in the build guide and run
`bash packaging/windows/package.sh`.

## Credits

**bbstrvk would not exist without:**

- **[BigYig](https://github.com/BigYig/bloodborne_path_tracing)**: the path tracing, its lighting, water and fog
- **[Mohammed Albarghouthi (Supermedo)](https://github.com/Supermedo/bloodborne_pc)**: the Windows port
- **[deadinside28](https://github.com/deadinside28/bloodborne_pc)**: bbport, and **[shadPS4](https://github.com/shadps4-emu/shadPS4)** underneath it all
- **[Yharnam Together](https://github.com/Amanises-Yharnam-Together/BBSC-Yharnam-Together)**, built on bbport: the map. Our map screen is adapted from theirs and drawn with their code
- **[Lantern Engine by Awaken](https://github.com/Awakenchan/LanternEngine)**: several of our speed changes are adapted from it
- **[Yharnam Traced by Patricklumowa](https://github.com/Patricklumowa/Yharnam-Traced)**, the path tracing fork of Lantern Engine: inspiration for making path tracing faster

The rest of this section comes from the original project.

Thank you to FromSoftware and Japan Studio for the original game, and to everyone who
worked on [the Windows port by Mohammed Albarghouthi (Supermedo)](https://github.com/Supermedo/bloodborne_pc/releases/tag/windows-v1.9.9),
[bbport](https://github.com/deadinside28/bloodborne_pc) and [shadPS4](https://github.com/shadps4-emu/shadPS4).
The [original bbport README](https://github.com/Supermedo/bloodborne_pc/blob/windows-v1.9.9/docs/original-readme/README.md) records the history of the port.

Bloodborne Path Tracing v1.0.0 adds path-traced lighting, reflections, water, volumetric
fog, quality presets and optional DLSS Ray Reconstruction to Windows 1.9.9.

Online play uses the network, NP and shadNet code of [shadPS4](https://github.com/shadps4-emu/shadPS4)
0.20 and the shadNet server of the [shadPS4](https://shadps4.net) team, put together for this port
by **Awaken** ([BloodBorneButPc](https://github.com/Awakenchan/BloodBorneButPc)), whose online code
bbport now uses (see [gpu/bbnet/SHADNET-PORT.md](gpu/bbnet/SHADNET-PORT.md)). Thanks to Wozzardman's
[shadp2p](https://github.com/Wozzardman/shadp2p), which bbport's first online version was built on.

The low-VRAM profile for 4 GB graphics cards comes from the 4 GB mod by **fixdag** and
**bashiku**.

The optional `bbport_dlss.dll` bridge is adapted from
[IFreemz/shadPS4-Bloodborne-DLSS-FSR](https://github.com/IFreemz/shadPS4-Bloodborne-DLSS-FSR).
The bridge source uses the [MIT license](gpu/dlss_bridge/LICENSE.txt). It uses the
[NVIDIA DLSS SDK and NGX](https://github.com/NVIDIA/DLSS) for Super Resolution
(`nvngx_dlss.dll`), Frame Generation (`nvngx_dlssg.dll`) and Ray Reconstruction
(`nvngx_dlssd.dll`). NVIDIA's SDK and runtimes are separately licensed by NVIDIA.
Windows packages with DLSS include `licenses/bbport_dlss-LICENSE.txt` and
`licenses/NVIDIA-DLSS-LICENSE.txt`.

Other components include [FSR-Vulkan](https://github.com/FireBurn/FSR-Vulkan), the AMD FidelityFX SDK
(FSR), FSR 4 assets from [FireBurn/Q2RTX](https://github.com/FireBurn/Q2RTX),
[LibAtrac9](https://github.com/Thealexbarney/LibAtrac9), [SDL3](https://github.com/libsdl-org/SDL),
[FFmpeg](https://ffmpeg.org), [Dear ImGui](https://github.com/ocornut/imgui),
[sirit](https://github.com/shadps4-emu/sirit), [magic_enum](https://github.com/Neargye/magic_enum),
[miniz](https://github.com/richgel999/miniz), [xbyak](https://github.com/herumi/xbyak),
[wepoll](https://github.com/piscisaureus/wepoll), [cpp-httplib](https://github.com/yhirose/cpp-httplib),
[Protocol Buffers](https://protobuf.dev), [OpenSSL](https://www.openssl.org),
[miniupnpc](https://miniupnp.tuxfamily.org), [JSON for Modern C++](https://github.com/nlohmann/json),
[Vulkan Memory Allocator](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator),
[MSYS2](https://www.msys2.org) / [LLVM](https://llvm.org), [PyInstaller](https://pyinstaller.org)
and [Pillow](https://python-pillow.org). Game patches by Kyo, Lance McDonald, auser1337,
illusion, emoose and the Bloodborne community. The offline Chalice catalog comes from
BB.Chalices.Reborn. The package includes its license in `licenses/LICENSE-BB.Chalices.Reborn.txt`.

NVIDIA, GeForce RTX and DLSS are trademarks of NVIDIA Corporation. The icon is original
artwork.

This project is not affiliated with or endorsed by Sony Interactive Entertainment or FromSoftware. Bloodborne and its images belong to their owners.

## License

The port’s own code is GNU GPL v2 or later ([LICENSE](LICENSE)). The FSR 4.1 launcher files (`launcher/bbport_fsr41*.py`, `launcher/bbport_fsr412.py`,
`launcher/bbport_driver_runtime.py`) use GPL v3 or later. The program built from them together is therefore distributed
under the GNU GPL v3 or later (`licenses\GPL-3.0.txt` in the download). Third-party components keep their own
licenses (see `licenses\` in the download).
