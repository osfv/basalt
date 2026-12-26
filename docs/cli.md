# Command line

```text
basalt [OPTIONS] [TERRAIN]
```

With no arguments Basalt opens seed 42 in the alpine viewer at golden hour.
Pass one heightmap or OBJ mesh to replace the generated world. Quote
paths and coordinate triples in PowerShell. Use `--help` or `--version` for a
quick check.

```powershell
.\basalt.exe --preset alpine --seed 42
.\basalt.exe --preset volcanic --seed 1337 --time sunset
.\basalt.exe --mode wireframe --resolution 1920x1080 --fov 75
.\basalt.exe .\mountain.png
.\basalt.exe .\terrain.r16 --size 65x65
.\basalt.exe .\terrain.npy
.\basalt.exe .\mountains.obj
```

## Quality and camera

| `--quality` | Default resolution | Generated samples | Target cell edge in pixels |
| --- | --- | --- | --- |
| `low` | 960 × 540 | 256 × 256 | 19 |
| `medium` | 960 × 540 | 512 × 512 | 13 |
| `high` (default) | 1280 × 720 | 1024 × 1024 | 7.5 |
| `ultra` | 1920 × 1080 | 1536 × 1536 | 2 |

The target controls how quickly distant chunks shed detail. Actual edge
lengths depend on the source grid, slope and chunk distance. Imported files
retain their native sample count at every quality level.

| Option | Meaning |
| --- | --- |
| `--resolution WxH` | Exact export or benchmark size. Caps interactive resolution while preserving the window aspect ratio. |
| `--adaptive` | Target 30 FPS during interactive movement. The [viewer](controls.md) restores full size at rest. |
| `--mode NAME` | `shaded`, `wireframe`, `normals`, `depth` or `elevation`. Diagnostic modes show terrain beneath the water. |
| `--fov DEG` | Vertical field of view from 10° to 120°. |
| `--camera 'X,Y,Z'` | Eye position in metres. +Y is up. Grids are centred on the horizontal origin. Meshes use the coordinates in the file. |
| `--look-at 'X,Y,Z'` | Aim at a world point. The point must differ from the eye. |
| `--yaw DEG` | Heading clockwise from north (−Z), from −360° to 360°. |
| `--pitch DEG` | Tilt up or down from the horizon, from −90° to 90°. |

Choose a look-at point or yaw and pitch. Omitted values keep the starting
pose for that preset or file. A custom eye below the surface can see the
back of an open mesh. Use the [controls](controls.md) to reset the camera.

```powershell
.\basalt.exe --camera '-1600,2300,5480' --look-at '0,700,-640' --fov 55 --export captures\pass.png
```

## Terrain and lighting

| Option | Meaning |
| --- | --- |
| `--preset NAME` | `alpine`, `volcanic`, `coastal`, `highlands` or `badlands`. Selects surface materials on imported files. |
| `--seed N` | Unsigned 64-bit integer. Controls generated relief, materials, surface detail and clouds. |
| `--size WxH` | Number of samples, counting both ends. Generated axes can differ and range from 2 to 2048. On imports this declares or verifies dimensions. |
| `--scale M` | Side length of a generated square in metres, 1 to 1,000,000. Default 12,000. |
| `--elevation M` | Relief multiplier for generation, 1 to 1,000,000 m, default 2,600. Overrides the calibrated vertical span on imported grids. |
| `--persistence N` | Amplitude ratio between noise octaves, 0 to 1. Default 0.53. |
| `--lacunarity N` | Frequency ratio, 1 to 4. Default 2.08. |
| `--erosion N` | Number of thermal passes, 0 to 64. Default 4. Zero also skips runoff carving. |
| `--smoothing N` | Blend toward the final smoothed surface, 0 to 1. Default 0.12. |
| `--sea M` | Water elevation in metres. Generated terrain defaults to 0. |
| `--no-water` | Reveal the beds of seas, rivers and lakes and ignore water when framing the camera. |
| `--time NAME` | `dawn`, `noon`, `golden`, `dusk` or `night`. `golden-hour` and `sunset` are aliases for golden hour and dusk. |
| `--sun-azimuth DEG` | Direction toward the light, clockwise from north, −360° to 360°. |
| `--sun-altitude DEG` | Light elevation above the horizon, 0° to 90°. |
| `--exposure N` | Linear multiplier before tone mapping, 0.01 to 32. Default 1. |
| `--haze N` | Scale atmospheric density, 0 to 8. Default 1. |

`--metadata FILE.json` selects a sidecar, `--spacing M` overrides sample
spacing, and `--offset M` sets the elevation at normalized height zero.
`--units metres` reads NPY samples as absolute elevations instead of
normalized heights. These four options require a heightmap. See [Talus imports](talus.md) for
units, defaults, format limits and byte order.

## Rendering and timing

```powershell
.\basalt.exe --headless
.\basalt.exe --quality ultra --seed 42 --resolution 3840x2160 --ssaa 2 --export captures\alpine-4k.png
.\basalt.exe --cinematic --duration 15 --fps 30 --frames output
.\basalt.exe --quality medium --benchmark
.\basalt.exe --quality medium --benchmark --serial
```

- `--headless` renders one frame and prints its size and triangle count.
  `--export FILE.png` writes a still. Export, frame sequences and benchmarks
  always run without a window. Basalt creates missing folders and refuses
  existing filenames.
- `--ssaa N` takes 1, 2, 3 or 4 samples per axis on exports. `2` averages
  four samples per pixel in linear light. The internal image is limited to
  16,384 samples per axis and 35,389,440 samples total, including supersampling.
- `--cinematic` plays a loop in the viewer. Add `--frames DIR` to render
  one loop to `frame-000000.png`, `frame-000001.png` and so on. The default
  is 15 seconds at 30 FPS. `--duration` accepts 0.001 to 3600 seconds.
  `--fps` applies to frame exports and accepts 1 to 240. The frame count is
  the nearest integer to duration × FPS, with a minimum of one. Moving water
  completes whole loops within the clip. Stills show it at rest.
- `--benchmark` measures 120 frames after 12 warmups. It cannot be combined
  with output or cinematic options. `--serial` selects the single-threaded
  render path. Scene preparation can still use the worker pool. See
  [performance](performance.md) for the measured runs.

To encode a 30 FPS sequence with an existing [FFmpeg](https://ffmpeg.org/)
installation, run this optional command from the parent of `output`. Use
even dimensions for YUV 4:2:0 and match the framerate to your export.

```powershell
ffmpeg -framerate 30 -i output/frame-%06d.png -c:v libx264 -pix_fmt yuv420p -crf 18 landscape.mp4
```

Basalt never invokes FFmpeg.
