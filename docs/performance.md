# Performance on Windows 11

In 1.0.0, the alpine benchmark reached **108.66 FPS at 960 × 540 on Medium** and
**49.92 FPS at 1280 × 720 on High**. Both exceeded the project targets
of 60 and 30 FPS respectively. At 1920 × 1080, Medium averaged 31.22 FPS
in the middle run and dipped below 30 FPS in one run. For more consistent
navigation at that window size, try `--adaptive` or cap the render size at
1280 × 720.

## 1.2.0 compared with 1.1.0

The two release executables alternated for three rounds on the test system
below. Other applications used about two of the twelve logical processors, so
an idle machine should run both faster. Each value comes from the run with the
middle average FPS. Version 1.2.0 also draws rivers and lakes.

| Scene · quality · resolution | 1.1.0 FPS | 1.2.0 FPS | 1.2.0 FPS range | 1.2.0 p95 (ms) |
| --- | ---: | ---: | ---: | ---: |
| Alpine · Medium · 960 × 540 | 91.52 | 113.17 | 102.81–126.81 | 10.26 |
| Alpine · High · 1280 × 720 | 44.26 | 57.74 | 56.96–61.06 | 19.71 |
| Alpine · Medium · 1920 × 1080 | 26.88 | 34.00 | 33.49–38.35 | 38.04 |
| Alpine · High · 1920 × 1080 | 20.73 | 25.19 | 24.21–29.94 | 48.29 |
| Coastal · High · 1280 × 720 | 37.27 | 44.20 | 39.45–50.74 | 26.58 |

The rest of this page records the 1.0.0 measurements.

## Test system

- Intel Core i5-11400F, 6 cores and 12 logical processors, 16 GB RAM
- Windows 11 Pro x86-64, build 26300
- Blood 0.0.22 (`bf91a928`), LLVM and LLD 22.1.8, MSVC 14.44,
  Windows SDK 10.0.26100.0
- Native build with `blood build --opt 3 -o .\basalt.exe`, 12 workers,
  one sample per pixel, water enabled and adaptive sizing off

## Reproduce the benchmark

Run these commands sequentially with the [build tools](build.md) on `PATH`.
Close other CPU-intensive applications before timing. The last two commands
provide a serial comparison with identical settings.

```powershell
$env:BLOOD_THREADS = '12'
blood build --opt 3 -o .\basalt.exe
foreach ($run in 1..3) {
    .\basalt.exe --benchmark --quality medium
    .\basalt.exe --benchmark --quality high
    .\basalt.exe --benchmark --quality medium --resolution 1920x1080
    .\basalt.exe --benchmark --quality high --resolution 1920x1080
    .\basalt.exe --benchmark --preset coastal --quality high
}
.\basalt.exe --benchmark --quality medium --serial
.\basalt.exe --benchmark --quality high --serial
```

The [benchmark](../src/cli/benchmark.blood) uses the preset's home camera,
seed 42, golden hour and shaded mode. Medium generates a 512 × 512 grid and
High generates 1024 × 1024. The first 12 camera positions warm the renderer.
Timing restarts at frame zero and samples one loop at `i / 120` for
`i = 0…119`. Every run includes the camera update and completed CPU pixels.
Startup, terrain generation, cached lighting, file output, input processing,
window scaling and presentation are outside the timer.

These results are from 1.0.0. Later benchmarks also animate the water.

## Results

For each parallel configuration, the row comes from the run with the
middle average FPS. The range includes all three runs. Frame times are
milliseconds. FPS is the frame count divided by total wall time. The median
averages the middle two samples. p95 and p99 use the nearest rank.

| Scene · quality · resolution | FPS | FPS range | Mean | Median | p95 | p99 | M triangles/s |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Alpine · Medium · 960 × 540 | 108.66 | 82.73–114.50 | 9.20 | 9.21 | 10.46 | 10.83 | 2.78 |
| Alpine · High · 1280 × 720 | 49.92 | 49.34–53.11 | 20.03 | 20.13 | 22.54 | 23.27 | 5.53 |
| Alpine · Medium · 1920 × 1080 | 31.22 | 26.88–32.39 | 32.03 | 31.67 | 36.32 | 38.99 | 2.04 |
| Alpine · High · 1920 × 1080 | 23.81 | 21.99–24.69 | 41.99 | 41.34 | 47.28 | 50.65 | 4.65 |
| Coastal · High · 1280 × 720 | 39.21 | 37.81–40.09 | 25.50 | 25.34 | 28.65 | 30.05 | 5.76 |

Throughput counts triangles submitted to the main raster pass after
clipping and culling. It includes triangles that fail the depth test,
excludes reflection geometry and uses the total measured time.

### Where a frame spends time

Stage times are means in milliseconds. Geometry includes shared detail
selection, transformation, clipping and binning. Reflection includes the
second view's geometry and rasterization. Resolve includes sky, water,
surface detail, atmospheric effects and conversion to display RGB. Totals
can differ slightly from the frame mean due to the camera update and rounding.
Later versions draw the reflection alongside the main view, so its time
overlaps geometry and rasterization and the stages add up to more than a frame.

| Scene · quality · resolution | Reflection | Geometry | Rasterization | Resolve |
| --- | ---: | ---: | ---: | ---: |
| Alpine · Medium · 960 × 540 | 1.27 | 0.57 | 2.65 | 4.71 |
| Alpine · High · 1280 × 720 | 3.91 | 2.27 | 5.54 | 8.31 |
| Alpine · Medium · 1920 × 1080 | 2.68 | 1.24 | 9.33 | 18.77 |
| Alpine · High · 1920 × 1080 | 6.74 | 3.98 | 11.93 | 19.33 |
| Coastal · High · 1280 × 720 | 3.35 | 2.70 | 5.43 | 14.02 |

On the coastal path, more pixels show water. At the same output size,
resolve takes 14.02 ms compared with 8.31 ms in the alpine view. A camera
underwater, a dense imported mesh or a different seed will give different
timings. Use **Tab** to measure the interactive viewer, including display
costs. Screen recording can also affect the result.

### Serial comparison

The final build's serial path uses the same visibility, LOD, clipping and
shading rules. Scene preparation can still run on the worker pool. The
serial runs below were each measured once. The parallel column repeats
the middle run from the table above.

| Alpine setting | Serial FPS | Mean ms | Median ms | p95 ms | p99 ms | M triangles/s | Parallel FPS | Speedup |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Medium 960 × 540 | 18.11 | 55.22 | 54.36 | 64.77 | 84.33 | 0.46 | 108.66 | 6.00× |
| High 1280 × 720 | 9.10 | 109.87 | 108.24 | 121.93 | 138.05 | 1.01 | 49.92 | 5.49× |

The two paths submitted identical triangle counts, 3,067,110 on Medium
and 13,300,198 on High over 120 frames. Five separate export comparisons,
including underwater and vertical camera positions, yielded byte-identical
PNGs. A 12-frame sequence also matched across 1, 4 and 9 workers.

### Optimization history

Before introducing workers, the original single-threaded baseline measured
15.06 FPS on Medium and 8.26 FPS on High. The first tiled version of that
renderer measured 85.59 and 35.05 FPS with matching output. Those early
builds used different terrain and shading from 1.0. Use the final serial
comparison above to isolate the current cost of parallelism.

[Spatial culling and shared edges](architecture.md#render-a-frame) limit
the geometry. Workers prepare batches, rasterize exclusive strips of 8 or 12 rows
and resolve disjoint rows. The renderer reuses geometry storage, depth,
colour and bin buffers. The reflection image uses fewer pixels while
retaining the same geometry at the waterline. Chunks hidden behind nearer
terrain never reach the geometry stage of the main view.

## Offline 4K

```powershell
.\basalt.exe --quality ultra --resolution 3840x2160 --ssaa 2 --headless --export captures\alpine-4k.png
```

A fresh process took **1.89 seconds** to create the scene and write one
3840 × 2160 RGB8 PNG. Peak observed working set was **1,039 MiB**. Ultra
used a 1536 × 1536 grid. Each output pixel combined four linear-light
samples from a 7680 × 4320 internal render.

The [cinematic export](cli.md#rendering-and-timing) used the same quality
settings, 10 workers and below-normal process priority. It wrote 450 frames
in 362 seconds, using 3.29 GiB of disk space and a peak observed working
set of 1,060 MiB. Other development checks ran during that export. Frame
zero matched the still byte for byte. The sequence plays for 15 seconds at
30 FPS. The render time excludes optional video encoding.
