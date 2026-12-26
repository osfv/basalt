# Renderer architecture

Basalt has two Blood packages. The `basalt` library owns geometry, scene
preparation, rendering and file codecs. The `basalt_cli` executable selects
a scene and runs the window loop, a benchmark or an export. All four paths
call the same renderer. The library has no window handles or graphics API
dependencies.

## Use the library

The root [package manifest](../package.blood) shows the dependency declaration
and capabilities. The host supplies `std.tasks.PoolTasks` and, for file I/O,
`std.sys.Host`. This function can live in the executable package.

```blood
namespace basalt_cli

fn render_example(path: str) needs { std.tasks.Tasks, std.sys.Fs } fails { basalt.Error } {
    let terrain = basalt.terrain.Config { seed: 42, width: 512, height: 512 }
    let settings = basalt.Settings { seed: terrain.seed, preset: terrain.preset, quality: .Medium }
    let heights = basalt.terrain.generate(terrain)?
    let scene = basalt.height_scene(heights, settings, .Some(terrain))?
    let e = basalt.engine(move scene, settings, 960, 540)
    basalt.render(mut e)
    basalt.capture(e, path)?
}
```

Pass `.None` as the third argument to `height_scene` for a measured grid.
For arbitrary indexed triangles, call `mesh_scene(move mesh, settings)?`.
Validate dynamic sizes with `supports_frame(width, height, samples)` before
calling `engine` or `resize`. Set `e.camera` or `e.mode` and render again to
reuse scene data. Set the initial camera on `scene.home` before constructing
the engine. Treat geometry and baked lighting as immutable. Build another
scene to change the terrain, materials, water level or sun.

## Coordinates and depth

| Quantity | Convention |
| --- | --- |
| World | Right-handed metres. +X east, +Y up, +Z south. Grid row zero is north. |
| Camera | Zero yaw faces −Z. Positive yaw turns toward +X. Positive pitch looks up. Yaw and pitch are radians internally, vertical FOV is in degrees. |
| Matrices | Rows stored explicitly. Column vectors. `P.mul(V).mul(M)` applies model, view, then projection. Normals use the inverse transpose of the linear transform. |
| Clip volume | `−w ≤ x,y ≤ w` and `0 ≤ z ≤ w`. Both public projections map near to 0 and far to 1 after the divide. |
| Raster | Front faces are counterclockwise before viewport Y inversion. The top-left pixel centre is (0.5, 0.5). |
| Depth test | Clear to zero. Larger values win. Perspective stores `1/w`, orthographic stores `2 − z/w`. Equal depth preserves submission order. |
| Colour | Linear RGB through filtering, lighting, fog and supersampling. The final top-down framebuffer contains `0x00RRGGBB` words. |

The perspective renderer reverses the internal clip-space Z mapping. This
forms the distant plane directly, avoiding cancellation when the world
origin is millions of metres from a small mesh. It leaves the public
projection helpers and reciprocal depth test unchanged.

## Prepare a scene

[Terrain generation](../engine/terrain/) evaluates seeded gradient noise,
warped frequency bands and ridges in world coordinates. Each preset has a
different large-scale landform. With erosion enabled, a flood from the sea and
the grid border finds the lowest exit of every hollow. Each cell then drains
toward its steepest lower neighbour or that exit, and accumulated catchment
area determines incision. Thermal passes transfer material between adjacent
samples, then an optional smoothing pass softens the surface.

[Rivers](../engine/terrain/rivers.blood) follow the finished surface. Streams cut
through shallow hollows and leave lakes in deep ones. Their width grows with
the square root of the catchment. Wet cells store the water surface as their
height and keep the depth separately, so the terrain mesh draws the water and
[shading](../engine/world/stream.blood) adds the bed, ripples and reflections.

Generated worlds continue beyond the requested grid with progressively
wider cells. The centre retains its original elevations and sample spacing.
[Imported surveys](talus.md) stop at their measured edges. Basalt preserves
their physical scale through lighting, sampling and rendering.

[Scene preparation](../engine/world/) computes slopes, curvature and
ambient occlusion from nearby heights at several radii. A sweep away from
the sun projects the highest blocking ray onto each following grid line.
The sweep uses actual distances, including the widening outer cells.
Material colour, Lambertian light and ambient sky light are baked into a
linear texture. A small input grid gets extra material samples between
vertices. Moving the camera does not repeat this work. OBJ scenes instead
use vertex shading and retain their supplied positions and winding. The
[importer](../engine/imports/obj.blood) moves a distant mesh to its own centre
before rounding to f32 and records the shift in `Scene.origin`.

## Render a frame

In shaded views with visible water, Basalt runs steps 1 to 3 for the main
camera and a lower-resolution [reflected camera](../engine/world/reflection.blood)
at the same time. Each view owns its detail levels, geometry and depth, and
workers that finish one help with the other. The serial path draws them in
turn. Both passes see the same shoreline, but chunks entirely above the
water use larger triangles in the smaller image. An oblique clip plane keeps
only geometry on the viewer's side of the water plane. From above this
reflects mountains, and from below it reflects the lakebed.

1. **Select detail.** The [grid](../engine/geometry/chunks.blood) partitions
   the surface into chunks of up to 32 × 32 cells. Projected cell size at
   the closest point of each bounding box selects a stride of 1, 2, 4, 8
   or 16. Surplus vertices move toward coarser neighbours over the transition.
   Both sides of a boundary use the same coarser stride and morph amount.
   Partial last rows and columns retain their endpoints. In distant ranges,
   an axis with widening cells keeps every vertex, and a chunk with a thin
   peak keeps its detail until the lost height would span about two pixels.
   Near the camera, [generated terrain](../engine/geometry/refinement.blood)
   subdivides individual cells into 4 × 4 patches. Height corrections follow
   the endpoint slopes and fade to the original triangles with distance.
   Subdivision starts from the same morphed vertices as adjacent chunks.
   Imported heights never receive these corrections.
   OBJ meshes have no levels of detail. At load, Basalt sorts their triangles
   along a Morton curve and [groups](../engine/geometry/clusters.blood) them in
   clusters of up to 512 with their own bounding boxes.
2. **Transform and clip.** Reject boxes outside the frustum and chunks
   [behind nearer terrain](../engine/geometry/occlusion.blood). A sweep away
   from the camera keeps the highest skyline formed by the chunk borders so
   far and skips chunks that lie below it. The reflected view skips this
   test. Then transform
   vertices once per chunk or mesh cluster. Outcodes skip wholly rejected
   faces and identify which planes to clip. Sutherland–Hodgman clips in
   homogeneous space and interpolates colours and UVs before division.
   The resulting convex polygon uses at most nine vertices. Wireframe hides
   diagonals introduced when triangulating the clipped polygon.
3. **Rasterize.** [Edge functions](../engine/render/raster.blood) operate on
   signed integers with eight fractional bits. Incremental steps and a
   top-left inclusion rule assign shared samples exactly once. The depth
   test runs before texture filtering. Dividing interpolated `attribute/w`
   by interpolated `1/w` recovers perspective-correct colour or UVs.
4. **Shade.** Reconstruct a world-space ray and hit point for each sample.
   Apply surface detail, aerial perspective and the procedural sky. A
   trilinearly filtered [rock volume](../engine/world/rock.blood) adds
   detail on steep nearby faces without stretching a flat texture.
   Water intersects a horizontal plane. Ripples perturb the reflected
   view. Two copies of them [drift](../engine/world/current.blood) with the
   wind and cross-fade, so the motion loops without a seam. Rays outside it can sample the heightfield directly. Water colour
   depends on depth, angle, sky light and sun glint.
   [Underwater](../engine/world/underwater.blood), light attenuates with
   travel distance at different rates for red, green and blue. The
   underwater surface shows refracted sky and terrain inside
   [Snell's window](https://dspacemainprd01.lib.uwaterloo.ca/server/api/core/bitstreams/eaa7374b-8c06-4e2f-bd52-40d5ff169969/content#page=38).
   Outside that cone the surface reflects the scene below. A short ray
   march approximates distant terrain in refraction and out-of-frame
   reflections, so very thin features can be missed.
5. **Resolve.** Average supersamples in linear light. A table combines the
   filmic curve with sRGB conversion. Diagnostic views bypass the filmic
   curve. Blocks of eight samples take a
   [vector path](../engine/world/wide.blood) with the same arithmetic as the
   scalar shader. Underwater views and the last few samples of an uneven row
   use the scalar one. [PNG encoding](../engine/image/png.blood) writes RGB8 scanlines
   with the Sub filter, zlib compression and chunk CRCs.

### Parallel ownership

After detail selection, each geometry task reads immutable vertices and
owns its transformed points, faces and tile lists. Tasks visit contiguous
ranges of a near-to-far chunk order, or of the fixed cluster order for a mesh. A prefix sum groups face IDs by
strips of 8 or 12 rows, depending on the image height. Extremely tall or heavily overlapping faces can exceed the
reference budget. In that case the strip scans the batch's ordered faces.

Each raster task borrows a disjoint mutable strip of the sample array and
processes batches in submission order. The resolve pass borrows disjoint
output rows after rasterization finishes. No lock or atomic depth update is
needed. The serial path visits the same faces in the same order. For both
paths the engine reuses depth storage, face capacity and tile lists across
frames. Resizing replaces size-dependent buffers.

### Camera and presentation

[Camera paths](../engine/cinematic.blood) sample one closed loop at
`frame / count`. A periodic cubic spline raises the path ahead of ridges.
Each pose also checks the actual cell diagonal and the water level. Free
flight remains unconstrained. OBJ meshes have no heightfield clearance test.

Only the [viewer](../src/viewer/) binds Win32. Each raw mouse count rotates
the camera by a fixed angle. Translation during turns uses the heading
halfway through the frame. Losing focus clears pending input. The viewer
[softens edges and enlarges](../src/viewer/smooth.blood) the frame, copies the
top-down DIB onto a reusable GDI bitmap with `StretchDIBits`, adds any visible overlays and copies the result to the
window in one [`BitBlt`](https://learn.microsoft.com/en-us/windows/win32/dwm/bestpractices-ovw).
PNGs always read the engine framebuffer. Closing the window or exiting
after an error releases capture and disposes of window and drawing resources.

See the [build guide](build.md), [controls](controls.md) and
[benchmark protocol](performance.md).
