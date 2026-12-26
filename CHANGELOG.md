# Changelog

## Unreleased

- Render about 1.5 to 1.65 times as many frames per second as 1.2.0 with the
  same picture. The reflection and the main view draw at the same time, terrain
  is transformed eight vertices at a time, and shorelines, rivers and
  supersampled exports use the vector shader.
- Start about 40% faster. Weathering, river routing and noise take less time and
  give the same terrain for the same seed.
- Encode exported frame sequences in parallel. This uses about 100 MB more
  memory below 4K.
- Keep the shape and surface detail of OBJ meshes in survey coordinates, however
  far they lie from the origin. Small ones used to turn blocky, with bright and
  dark patches.

## 1.2.0

- Add connected rivers and lakes to generated terrain. Runoff now crosses every
  hollow, streams widen as they join, and deep hollows hold lakes above sea
  level. The same seed gives different relief from 1.1.0 along its valleys.
- Give free flight momentum that feels the same at any frame rate. The camera
  slides along terrain instead of passing through it.
- Keep the shape of distant rock formations. Groups of spires beyond the main
  map no longer merge into one dome until the camera comes close, and thin
  peaks keep their tips until the difference is about two pixels on High.
- Smooth jagged edges in the viewer and enlarge the picture without blocks when
  the window is bigger than the render size. Exports are unchanged.
- Move the water. Ripples drift with the wind above and below the surface, and
  cinematic exports loop without a seam. Stills are unchanged.
- Pause the water with **T**. The viewer now keeps drawing moving water at up
  to 30 FPS when idle, reusing the terrain from the last frame.
- Stop redrawing a still view when the pointer merely passes over the window.
- Skip land hidden behind nearer terrain. Draw reflections of high ground with
  fewer triangles. Shade land, sky and water eight pixels at a time and test
  triangle coverage the same way.
- Render 19 to 30% faster than 1.1.0 across five benchmark settings on an Intel
  Core i5-11400F, including the cost of rivers. Alpine at 1280 × 720 on High
  rises from 44 to 58 FPS. See [performance](docs/performance.md#120-compared-with-110).

## 1.1.0

- Prepare OBJ geometry in parallel and skip clusters outside the view. A mesh
  with 977,202 triangles renders about twice as fast at 960 × 540 on an
  Intel Core i5-11400F. Existing triangle meshes render identically.
- Import OBJ quads and larger polygons, including concave faces. Read
  per-vertex colours and ignore points and lines.
- Remove bright streaks along distant shorelines where reflections showed the
  sky or far mountains through the bank.
- Light shallow water by the bed beneath it. Shaded shores no longer have a
  bright outline that flickers as the camera moves.
- Add `--units metres` for NPY heightmaps with absolute elevations.

## 1.0.0

First version of Basalt for Windows 11 x86-64.

### Renderer

- Render indexed meshes and heightfields with a Blood CPU rasterizer.
  The serial and parallel paths share the clipper, depth test and
  perspective-correct interpolation.
- Generate alpine, volcanic, coastal, highland and badland landscapes from
  a seed. Terrain adapts to camera distance and preserves shared edges
  between chunks.
- Shade rock, snow, grass, soil and sand with cached sunlight, terrain
  shadows and ambient occlusion. Time presets control the sky and lighting.
- Render water from both sides with terrain reflections, refraction,
  depth-dependent attenuation and shoreline transitions.

### Viewer and exports

- Explore a landscape in free flight, orbit the focus point or play a
  cinematic loop. Toggle fullscreen, adaptive resolution, help and performance
  statistics. Free flight allows dives and travel through the terrain.
- Inspect wireframe, normals, depth and elevation. Capture PNGs without the
  user interface or export a deterministic sequence with supersampling.
- Measure frame-time percentiles and triangle throughput on a repeatable
  camera path. Run renders, tests and benchmarks without a visible window.

### Interoperability

- Load 8-bit and 16-bit grayscale PNG, unsigned little-endian RAW and R16,
  float32 NPY and triangulated OBJ. Read Talus JSON sidecars and preserve
  grid spacing, vertical scale and sea level.
- Use the `basalt` library independently of the Windows viewer. The
  [architecture guide](docs/architecture.md) includes a minimal render example.
