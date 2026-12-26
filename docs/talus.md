# Import terrain from Talus

Save the heightmap and its JSON sidecar in the same directory. Open the heightmap with Basalt. You can use the files from the [Talus web generator](https://talus.tersalabs.com/#generate) or the [Python exporter](https://github.com/osfv/talus/blob/master/docs/ENGINE_EXPORT.md). Basalt runs without Talus or Python installed.

```powershell
.\basalt.exe .\mountains.png
.\basalt.exe .\talus-4_mountains_42_65.r16
.\basalt.exe .\coast.npy --preset coastal --time dawn --export coast-view.png
.\basalt.exe .\mountains.obj
```

By default, `mountains.png` reads `mountains.json`. The browser's `stem_65.r16` also looks for `stem.json`. To select a different sidecar, pass `--metadata path.json`. Basalt reads the dimensions and spacing for the selected format from `files.png16` or `files.r16` when present. The Python exporter stores them at the top level.

## File formats

| Input | Interpretation |
| --- | --- |
| `.png` | 8-bit or 16-bit grayscale. Basalt checks chunk CRCs, inflates the exact expected byte count and reverses the five PNG filters, including Adam7 passes. The decoder reads both bytes of each 16-bit sample before converting to metres. It ignores display gamma. |
| `.raw`, `.r16` | Headerless little-endian unsigned 16-bit values in row order. Supply dimensions in samples with `--size WIDTHxHEIGHT` when the sidecar omits them. The original Talus 3 and 4 browser filenames ending in `_65.r16` identify a 65 × 65 grid even without a sidecar. Basalt checks the exact file length. |
| `.npy` | A two-dimensional float32 array with shape `(height, width)` and finite values in [0, 1], or elevations in metres with `--units metres`. Versions 1.0, 2.0 and 3.0, either byte order and C or Fortran layout are supported. Object arrays, pickles and additional dimensions are rejected. |
| `.obj` | Polygonal geometry with optional UVs, vertex normals and `x y z r g b` vertex colours. Basalt splits faces with up to 256 corners into triangles, including concave ones. Supports positive and relative indices, including Talus `v//vn` faces. Positions are already in metres. Grid options do not apply. Material libraries, points and lines are ignored. |

Columns increase east along +X. Rows increase south along +Z. Elevation increases along +Y. The mesh loader preserves OBJ winding and splits vertices at UV and normal seams. For corners without normals, it averages the incident face normals weighted by face area. Vertex colours are read as sRGB values from 0 to 1 and replace the procedural ground materials.

Meshes in survey coordinates keep their shape and detail at any distance. When a mesh lies more than 64 times its own size from zero, Basalt stores its vertices relative to its centre. `--camera`, `--look-at` and the position in the viewer still use the coordinates in the file.

An imported tile stops at its measured edges. You may see its outline from above or when looking across a narrow grid. Fly closer or narrow the field of view to fill the frame. Only generated terrain extends into procedural mountains beyond the grid.

## Horizontal and vertical scale

A 64 × 64 Talus tile contains 63 intervals between its first and last samples. The native sample spacing is 64 m. Its **footprint is 4,032 m** even though the tile covers 4,096 m. The 65 × 65 Unity export keeps that footprint and takes one sample every 63 m. Basalt prefers `footprint_m`, checks it against `cell_size_m`, and uses `extent_m` only when both are absent.

For integer samples, first divide by 255 or 65,535 to get a normalized height `h`. NPY already stores `h`. Basalt uses the full calibrated range, even when a tile contains only a few metres of relief.

On imported grids smaller than 512 samples along both axes, Basalt evaluates materials between grid points. This adds detail to the colours and shadows while preserving the original vertex positions and elevations.

| Source | Elevation in metres | Water in metres |
| --- | --- | --- |
| [Talus 4 browser](https://github.com/osfv/talus/blob/65edc724a5851b4887ed69d49ed559312f9e8c05/site/src/js/exports.js) | `9500 × h − 500` | 0.5 |
| [Python export](https://github.com/osfv/talus/blob/65edc724a5851b4887ed69d49ed559312f9e8c05/src/nullscape/export/engine.py) with a 9,500 m range and zero base | `9500 × h` | 500.5 |
| Talus 3 defaults | `1200 × h` | 240 |

`max_height_m` is the vertical span. The zero sample sits at `min_height_m` or the negative of `datum_offset_m`. An explicit `sea_level_m` takes precedence over normalized `sea_level`. Basalt checks an explicit `max_elevation_m` against the endpoints. Supplying the Python sidecar keeps the mesh and heightmap in the same vertical coordinate system.

Without metadata, Basalt assumes Talus 4 browser heights and 64 m spacing, or 63 m for a 65 × 65 grid. A filename starting with `talus-3_` selects the older vertical defaults. For other sources, set the scale explicitly. This example loads a 257 × 129 grid with 8 m cells, elevations between −100 m and 500 m, and water at 0 m.

```powershell
.\basalt.exe .\ridge.raw --size 257x129 --spacing 8 --offset -100 --elevation 600 --sea 0
```

For survey data stored as float32 metres, use `--units metres`. The samples are absolute elevations, `--offset` is added to them and `--elevation` does not apply. Water defaults to 0 m. A sidecar supplies only dimensions, spacing and `sea_level_m`. Fill missing samples before importing, since Basalt rejects NaN.

```powershell
.\basalt.exe .\survey.npy --units metres --spacing 30
```

Scale flags override the corresponding metadata values. Dimensions must agree with the file and sidecar. Use `--no-water` to see terrain below the waterline.

## Limits

Grid dimensions range from 2 to 8,192 samples per axis, with at most 4,198,401 samples in total. Heightmap files are limited to 64 MiB, sidecars to 1 MiB and NPY headers to 64 KiB. OBJ files can contain up to 2,097,151 distinct vertices and 4,194,304 triangles within 256 MiB.

## Reproduce the import check

The [Talus 4 parity fixtures](https://github.com/osfv/talus/tree/65edc724a5851b4887ed69d49ed559312f9e8c05/site/test/fixtures/talus-4) contain [PyTorch reference samples](https://github.com/osfv/talus/blob/65edc724a5851b4887ed69d49ed559312f9e8c05/scripts/export_web.py) as 64 × 64 little-endian float32 arrays. To reproduce the mountain input, prepend this 128-byte NPY header to the 16,384 bytes of `case1.heights.bin`, leaving every sample unchanged.

| Byte offsets | Contents |
| --- | --- |
| 0–9 | Hex `93 4E 55 4D 50 59 01 00 76 00` |
| 10–70 | ASCII `{'descr': '<f4', 'fortran_order': False, 'shape': (64, 64), }` |
| 71–126 | 56 ASCII spaces |
| 127 | Hex `0A` |

The SHA-256 of the resulting `case1.npy` is `86bfa003e701dabed2fd31fc332929fc9e5713afa68961154281495fd38bc256`. Open it with the Talus 4 defaults. The elevation range is approximately 1,993.57 to 2,847.95 m.

Talus credits the Earth training data to Copernicus WorldDEM-30 © DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018. The European Union and ESA provided these data through Copernicus. All rights reserved. See the [Talus attribution](https://github.com/osfv/talus/tree/65edc724a5851b4887ed69d49ed559312f9e8c05#license).
