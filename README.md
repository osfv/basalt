# Basalt

**Basalt is a CPU-based 3D terrain rendering engine written entirely in Blood.**

![Snow-lit mountains reflected in an alpine lake at golden hour](docs/images/alpine.png)

[Watch the launch film](docs/media/basalt.mp4?raw=true) · 38 seconds · [English captions](docs/media/basalt.en.srt)

We turned the contour lines in the Tersa Labs logo into a heightmap for
the opening shot. Basalt rendered the terrain offline on an Intel Core
i5-11400F. The film plays at 60 FPS. See [performance](#performance) for
interactive frame rates.

## Build and launch

Basalt targets Windows 11 x86-64. Install [Blood 0.0.22](https://github.com/anomalyco/blood/releases/tag/v0.0.22),
LLVM with LLD, the MSVC x64 build tools and the Windows SDK. Put
`blood.exe`, `clang.exe` and `lld-link.exe` on `PATH`.
See [Build on Windows](docs/build.md) for the tested versions and setup.

From the repository root in PowerShell, run

```powershell
blood build --opt 3 -o .\basalt.exe
.\basalt.exe
```

The executable needs only Windows at runtime. Start with a generated
landscape or pass a heightmap or mesh.

```powershell
.\basalt.exe --preset coastal --time dawn
.\basalt.exe --preset volcanic --seed 1337 --time sunset
.\basalt.exe .\terrain.npy
.\basalt.exe .\terrain.r16 --size 65x65
.\basalt.exe --help
```

## What the engine does

- Generate alpine ridges, volcanic slopes, coastlines, highlands and
  badlands with seeded noise, runoff and erosion. Control the grid,
  relief and world scale independently.
- Load [Talus terrain](docs/talus.md) from grayscale PNG, RAW, R16 or
  float32 NPY with JSON metadata. Both bytes of a 16-bit sample survive
  decoding. Basalt also reads triangulated OBJ meshes.
- Draw clipped, depth-tested triangles with perspective-correct attributes.
  Workers rasterize disjoint rows. Terrain chunks share their boundary
  vertices as detail changes with distance.
- Cache terrain shadows and lighting, then shade the sky, atmosphere,
  reflected mountains and submerged terrain for each view. Win32 handles
  input and presents the finished CPU image.
- Use the [rendering library](docs/architecture.md) without a window or
  use the same engine for the viewer, benchmarks and PNG exports.

## Fly the camera

Click inside the window to look around. Fly with **WASD**, rise with
**Space** and dive with **Ctrl**. Hold **Shift** to accelerate. The wheel
adjusts speed. **R** returns to the starting view.

| Keys | Action |
| --- | --- |
| O / C | Orbit the focal point / play the cinematic loop |
| F / Tab / F1 | Fullscreen / statistics / controls |
| F2–F6 | Shaded / wireframe / normals / depth / elevation |
| P | Save a clean PNG in the working directory |
| Esc | Release the pointer, then exit |

For slower machines, try `--quality medium` or `--adaptive`. See the
[controls reference](docs/controls.md) for zoom, frame sizing and capture.

## Render without a window

```powershell
.\basalt.exe --quality ultra --resolution 3840x2160 --ssaa 2 --export captures\alpine-4k.png
.\basalt.exe --cinematic --duration 15 --fps 30 --frames frames
```

The first command takes four samples per pixel. The second writes 450 PNGs
for a single loop at the default resolution. Add the same quality, resolution
and supersampling flags for a 4K sequence. Choose fresh output names each
time. The [CLI reference](docs/cli.md) includes an optional FFmpeg command.

[Browse all 18 renders and camera settings](docs/gallery.md)

| Coastal dawn | Volcanic dusk |
| --- | --- |
| ![Coastal hills reflected at sunrise](docs/images/dawn.png) | ![Sunset on a volcanic cone](docs/images/volcanic.png) |

## Performance

The table shows the middle of three runs on an Intel Core i5-11400F with
16 GB RAM, Windows 11 and 12 render workers. The benchmark follows a fixed
alpine camera path with seed 42. Each run times 120 frames after 12 warmups.
It excludes scene loading, window presentation and file output.

| Quality | Resolution | Average FPS | p95 frame time |
| --- | --- | ---: | ---: |
| Medium | 960 × 540 | 108.66 | 10.46 ms |
| High | 1280 × 720 | 49.92 | 22.54 ms |
| Medium | 1920 × 1080 | 31.22 | 36.32 ms |
| High | 1920 × 1080 | 23.81 | 47.28 ms |

Run `.\basalt.exe --benchmark` to measure the default scene. The
[performance report](docs/performance.md) includes run ranges, serial
results, stage timings and 4K export costs.

## Development

Run `blood check`, `blood lint` and `blood test` from the repository root.
See [build verification](docs/build.md#verify-the-build) for optimized tests
with memory guards and [the changelog](CHANGELOG.md) for version history.

Tersa Labs · Basalt 1.0.0
