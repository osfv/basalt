# Render gallery

Basalt wrote every image here directly to PNG. To reproduce a view, run
the command from the repository root with a fresh output filename. Omit
`--ssaa 2 --export …` to explore that camera in the viewer. Each export
uses four samples per pixel and excludes the controls and statistics.

[Alpine](#alpine-lake-at-golden-hour) · [Other landscapes](#volcanic-terrain) ·
[Underwater](#looking-up-through-the-lake) · [Talus](#talus-4-heightmap) ·
[Diagnostic views](#wireframe)

## Alpine lake at golden hour

![A sunlit snow peak rises above a lake between a shaded wall and a warm, rocky slope.](images/alpine.png)

```powershell
.\basalt.exe --quality ultra --resolution 1920x1080 --ssaa 2 `
    --export captures\alpine.png
```

## At the water’s edge

![Grass and fractured rock meet clear water along the near shore.](images/viewpoint.png)

```powershell
.\basalt.exe --quality ultra --resolution 1280x720 --camera '990,87,2860' --yaw -25 `
    --pitch 7 --fov 79 --ssaa 2 --export captures\viewpoint.png
```

## Noon snow cover

![Snow sits on the ridges and gentler slopes, leaving steep faces exposed.](images/noon.png)

```powershell
.\basalt.exe --quality ultra --resolution 1280x720 --time noon --camera '380,1410,4000' `
    --look-at '720,1470,-1600' --fov 37 --ssaa 2 --export captures\noon.png
```

## Above the ridge

![The central summit fills the view from the ridge above the valley.](images/ridge.png)

```powershell
.\basalt.exe --quality ultra --resolution 1280x720 --camera '240,1020,1600' `
    --look-at '850,1500,-1200' --fov 54 --ssaa 2 --export captures\ridge.png
```

## Dusk panorama

![Backlit mountain ranges recede into orange haze around the lake.](images/panorama.png)

```powershell
.\basalt.exe --quality ultra --resolution 1600x680 --camera '-2900,1950,4450' `
    --look-at '1450,799,-560' --fov 40 --time dusk --haze 1.75 --exposure 1.25 --ssaa 2 `
    --export captures\panorama.png
```

## Night

![Cool light traces the ridge and reflects on the dark lake.](images/night.png)

```powershell
.\basalt.exe --resolution 1280x720 --time night --ssaa 2 --export captures\night.png
```

## Volcanic terrain

![Low light picks out drainage channels down a volcanic cone.](images/volcanic.png)

```powershell
.\basalt.exe --quality ultra --resolution 1280x720 --preset volcanic --seed 1337 `
    --time dusk --sun-azimuth -52 --sun-altitude 12 --exposure 1.4 `
    --camera '-2300,2100,4990' --look-at '400,1100,-820' --fov 39 --ssaa 2 `
    --export captures\volcanic.png
```

## Badlands

![A shadow crosses the eroded valley floor between stepped cliffs.](images/badlands.png)

```powershell
.\basalt.exe --quality high --resolution 1280x720 --preset badlands --ssaa 2 `
    --export captures\badlands.png
```

## Highlands

![Morning light reaches green ridges between the hills.](images/highlands.png)

```powershell
.\basalt.exe --quality ultra --resolution 1280x720 --preset highlands --time dawn `
    --ssaa 2 --export captures\highlands.png
```

## Coastal terrain

![Sandbars and rocky islands break the blue water of a sheltered bay.](images/coastal.png)

```powershell
.\basalt.exe --quality ultra --resolution 1280x720 --preset coastal --time noon `
    --ssaa 2 --export captures\coastal.png
```

## Dawn at sea

![A low sun and coastal hills reflect on the water.](images/dawn.png)

```powershell
.\basalt.exe --quality ultra --resolution 1280x720 --preset coastal `
    --camera '-2700,65,3440' --yaw 30 --pitch -3 --time dawn --ssaa 2 `
    --export captures\dawn.png
```

## Looking up through the lake

![The sun and sky appear inside a curved window of refracted light.](images/underwater.png)

```powershell
.\basalt.exe --quality high --resolution 1280x720 --camera '200,-25,4100' --yaw 65 `
    --pitch 39 --time noon --fov 78 --ssaa 2 --export captures\underwater.png
```

## Below the shoreline

![The submerged bank meets its reflection along the surface.](images/bed.png)

```powershell
.\basalt.exe --quality high --resolution 1280x720 --camera '845,-28,3000' --yaw 45 `
    --pitch 9 --time noon --ssaa 2 --export captures\bed.png
```

## Talus 4 heightmap

![Low sunlight reveals snow patches on the slopes of an imported 64 × 64 Talus tile.](images/talus.png)

Create `case1.npy` with the [Talus fixture instructions](talus.md#reproduce-the-import-check).

```powershell
.\basalt.exe .\case1.npy --resolution 1280x720 --time golden --ssaa 2 `
    --export captures\talus.png
```

## Wireframe

![The visible triangles of a 128 × 128 alpine terrain appear in pale lines.](images/wireframe.png)

```powershell
.\basalt.exe --quality low --resolution 1280x720 --size 128x128 --mode wireframe `
    --ssaa 2 --export captures\wireframe.png
```

## Surface normals

![World-space normal directions are encoded in red, green and blue.](images/normals.png)

```powershell
.\basalt.exe --resolution 1280x720 --mode normals --ssaa 2 `
    --export captures\normals.png
```

## View depth

![Near surfaces are lighter and distant surfaces are darker.](images/depth.png)

```powershell
.\basalt.exe --resolution 1280x720 --mode depth --ssaa 2 --export captures\depth.png
```

## Elevation

![Low terrain is dark green and the highest peaks are pale.](images/elevation.png)

```powershell
.\basalt.exe --resolution 1280x720 --mode elevation --ssaa 2 `
    --export captures\elevation.png
```
