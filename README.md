<h1 align="center">
  <a href="docs/brand/BasaltDisplay.ttf" title="Basalt Display (TrueType)"><img src="docs/brand/basalt.svg" alt="Basalt" width="300"></a>
</h1>

<div align="center">

**A CPU-based 3D terrain engine written entirely in [Blood](https://github.com/anomalyco/blood).**

[Download](#download) · [Build](#build-and-launch) · [Fly](#fly-the-camera) · [Gallery](docs/gallery.md) · [Performance](#performance) · [Film](#launch-film)

</div>

[![A turquoise lake winds between alpine ridges at dusk. Open the camera settings for this view.](docs/images/panorama.png)](docs/gallery.md#dusk-panorama)

## Download

[Download the latest release](https://github.com/osfv/basalt/releases/latest) for
**Windows 11 x64** and double-click the EXE. It needs a CPU with AVX2 and no
installer or other files.

## Build and launch

To build from source, install [Blood 0.0.22](https://github.com/anomalyco/blood/releases/tag/v0.0.22),
LLVM with LLD, the MSVC x64 build tools and the Windows SDK.
Follow the [build guide](docs/build.md) to put `blood.exe`, `clang.exe` and
`lld-link.exe` on `PATH`. Then run these commands in PowerShell from the
repository root.

```powershell
blood build --opt 3 -o basalt.exe
.\basalt.exe
```

Basalt opens above an [alpine lake at golden hour](docs/gallery.md#alpine-lake-at-golden-hour)
with seed `42`. You can run the resulting `basalt.exe` on Windows 11 without the build tools.

## Fly the camera

Click inside the window to look around. Fly with **WASD**, rise with **Space**
and dive with **Ctrl**. Hold **Shift** to accelerate or roll the wheel to change
speed. Look up from below the lake to see the [sky through the water](docs/gallery.md#looking-up-through-the-lake).

- **O** orbits the scene. **C** plays the cinematic loop. **R** resets the camera and speed.
- **F** toggles fullscreen. **Tab** shows frame times. **F1** shows [all controls](docs/controls.md).
- **F2–F6** switch between shaded, wireframe, normals, depth and elevation views.
- **P** saves a clean PNG. **Esc** releases the pointer. Press it again to exit.

For smoother flight, try `--quality medium`. In the viewer, `--adaptive`
lets Basalt lower the resolution in motion and restore it at rest.

## Choose a landscape

<p align="center">
  <a href="docs/gallery.md#dawn-at-sea"><img src="docs/images/dawn.png" alt="Coastal islands reflected at dawn" width="49%"></a>
  <a href="docs/gallery.md#volcanic-terrain"><img src="docs/images/volcanic.png" alt="Low sunlight on the flanks of a volcano" width="49%"></a>
</p>

The five presets are `alpine`, `coastal`, `volcanic`, `highlands` and `badlands`.
Keep the preset and seed fixed, then change `--time` to see the same terrain in different light.

```powershell
.\basalt.exe --preset coastal `
    --time dawn

.\basalt.exe --preset volcanic `
    --seed 1337 --time sunset
```

To load your own terrain, pass a [Talus heightmap](docs/talus.md) or an
OBJ mesh. Basalt reads 8- and 16-bit grayscale PNG, RAW, R16 and
float32 NPY. Keep the JSON sidecar beside the heightmap for scale and sea level.
For NPY elevations in metres, add `--units metres` and the sample `--spacing`.

```powershell
.\basalt.exe .\terrain.npy
.\basalt.exe map.r16 --size 65x65
```

## Render without a window

Export a 4K still with four samples per pixel, or render one 15-second
camera loop as 450 PNGs at the default resolution.

```powershell
.\basalt.exe --quality ultra `
    --resolution 3840x2160 `
    --ssaa 2 `
    --export captures\lake-4k.png

.\basalt.exe --cinematic `
    --duration 15 --fps 30 `
    --frames frames
```

Basalt creates missing folders and refuses to overwrite files.
Run `.\basalt.exe --help` for options, browse [18 example renders](docs/gallery.md)
or [encode the frames with FFmpeg](docs/cli.md#rendering-and-timing).

## Performance

Run `.\basalt.exe --benchmark` to test your CPU. We measured the alpine scene
on an **Intel Core i5-11400F** with 12 render workers, 16 GB of RAM and
Windows 11. Both versions ran in turn, with other applications open.

| Render settings | 1.1.0 FPS | 1.2.0 FPS | 1.2.0 p95 (ms) |
| --- | ---: | ---: | ---: |
| Medium · 960 × 540 | 91.52 | 113.17 | 10.26 |
| High · 1280 × 720 | 44.26 | 57.74 | 19.71 |
| Medium · 1920 × 1080 | 26.88 | 34.00 | 38.04 |
| High · 1920 × 1080 | 20.73 | 25.19 | 48.29 |

Each row shows the middle of three runs. The [benchmark](docs/performance.md)
times 120 frames after 12 warmups along a fixed camera path (seed `42`).
The p95 column gives the 95th percentile frame time in milliseconds.
Timings exclude loading, window presentation and file output.

## Development

The viewer, benchmark and PNG exporter share one [rendering library](docs/architecture.md).
It generates terrain with seeded noise, runoff and erosion. Adjacent chunks
share edge vertices as detail changes with distance. The rasterizer divides
the frame into rows for parallel drawing, with depth testing and
perspective-correct interpolation.

Run `blood check`, `blood lint` and `blood test` from the repository root.
The [build guide](docs/build.md#verify-the-build) also covers tests with memory guards.

## License

The Basalt engine source code is available under the [MIT License](LICENSE).
The license excludes the Basalt and Tersa Labs branding, the Basalt Display
typeface, the gallery images and the launch film.

## Launch film

https://github.com/user-attachments/assets/9dc0b6e4-b97b-4d31-935d-089e26856dce

Unmute for sound · [Download MP4 (38 seconds)](docs/media/basalt.mp4?raw=true) · [English captions](docs/media/basalt.en.srt)

We turned the contour lines in our logo into a heightmap for the opening
shot. Basalt rendered the terrain offline on an Intel Core i5-11400F.
The film plays at 60 FPS.

---

<p align="center">
  <a href="https://tersalabs.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/brand/tersa-labs-dark.png">
      <img src="docs/brand/tersa-labs-light.png" alt="Made by Tersa Labs" width="172">
    </picture>
  </a>
</p>
