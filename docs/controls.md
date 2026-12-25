# Windows viewer

Run `basalt` to open the landscape. Left-click inside the window to capture
the pointer, then move the mouse to look around. The arrow keys work without
mouse capture. Press **Esc** once to release a captured pointer. Press it
with the pointer free to exit.

## Camera

| Input | Free flight | Orbit |
| --- | --- | --- |
| Mouse or arrows | Look around | Rotate around the scene's focus point |
| W / S | Move forward / backward along the viewing direction | Move closer / farther away |
| A / D | Strafe left / right | Circle left / right |
| Space / Ctrl | Rise / descend along the world Y axis | Raise / lower the camera around the focus point |
| Shift | Hold for four times the movement speed | Accelerate movement |
| Mouse wheel | Adjust base speed | Adjust base speed |
| + / − | Zoom in / out | Zoom in / out |
| O | Enter orbit | Return to free flight |
| C | Start or stop the cinematic path | Switch to the cinematic path |
| R | Reset the camera and speed | Reset to free flight |

Zoom changes the vertical field of view between 10° and 120°. The initial
movement speed scales with the scene. Four wheel notches double or halve
it. Hold **Ctrl** to dive or look down and fly forward. Flight takes a
moment to reach full speed and to stop. The camera slides along the ground
and cliffs. It can pass through the surface of the sea down to its bed.
Imported meshes have no collision. In shaded mode, looking up from below water reveals the sky inside a rippling
circle, with reflections around it. Press **R** to return to the starting
viewpoint.

The cinematic path loops. Moving, turning or zooming takes control at the
current pose. Switching away from the window releases capture, clears held
keys and pauses playback. Click again to resume mouse control.

## Display and capture

| Key | Action |
| --- | --- |
| F | Toggle borderless fullscreen on the current monitor |
| Tab | Toggle performance and camera statistics |
| F1 | Toggle the controls reference |
| F2 | Shaded landscape |
| F3 | Wireframe |
| F4 | Surface normals |
| F5 | Depth |
| F6 | Elevation |
| T | Pause or resume the moving water |
| P | Save the current frame to a PNG in the working directory |

Resizing changes the camera aspect ratio. The requested resolution caps
the internal render size. The viewer softens jagged edges in the shaded view
and enlarges the frame smoothly to the client area. **Tab** shows the actual render size, frame time, visible and culled
triangles, terrain grid, active level of detail, process working set and
camera settings.

**P** saves the selected visualization at the full viewport resolution, including
wireframe and diagnostic modes. Files use `basalt-<timestamp>.png`, with a
numeric suffix if the name exists. Edge smoothing, controls, statistics and
notifications stay out of screenshots and cinematic exports.

Water keeps moving while you rest, at up to 30 FPS. Only the
water shading is repeated until the camera moves. The
viewer waits for input in dry scenes, diagnostic modes and while the water is
paused. Keep
statistics visible to render continuously, or run `basalt --benchmark` for repeatable timing.

## Adaptive resolution

Use `basalt --adaptive` to target 30 FPS during navigation and cinematic
playback. The viewer lowers each render dimension in small steps, down to
half its usual size. It ignores isolated stalls and waits for sustained
headroom before increasing detail. **Tab** shows the current render size.

The image can look softer in motion. A quarter second after movement stops,
the viewer restores the full size allowed by the window and resolution cap.
**P** also restores that size before rendering the screenshot. Geometry,
supersampling and very large scenes can still limit frame rate.

Adaptive resolution is off by default and applies only to the viewer.
