# STRATA // 2.5D Relief & Material Studio

STRATA is a browser-based drawing tool for sculpting and shading 2.5D reliefs. Brush strokes modify a 2048 × 2048 heightmap and store material data alongside it. A WebGL2 render pass shades the surface in real time, so you can reposition the light after drawing. Export the full canvas as a transparent PNG or a JPEG composited over the selected background.

[Live Demo](https://<username>.github.io/strata/)

![STRATA Preview](./preview.png)

## Core Capabilities

- **Single-file offline operation.** `index.html` contains the HTML, CSS, vanilla JavaScript, and GLSL. Open it directly in a compatible browser.
- **Real-time WebGL2 relighting.** Adjust light angle (0–360°), elevation (10–85°), and bevel intensity without replaying strokes.
- **Ping-pong heightmap.** Two floating-point framebuffers alternate read and write roles as brush segments update the relief.
- **Pressure and symmetry.** The engine interpolates pointer samples by distance and uses pen pressure to vary brush radius and relief strength. Symmetry supports Off, Horizontal, Vertical, Both, and radial 4×, 8×, and 16×.

## Material Brushes

| Key | Brush | Surface and stroke behavior |
| --- | --- | --- |
| 1 | Plasticine | Rounded, matte relief with fine grain. |
| 2 | Molten Metal | Glossy metal with sharp highlights and optional periodic weld seams. |
| 3 | Carved Metal | Metallic stroke with a sharp ridge along its centerline. |
| 4 | Recycled Plastic | Satin relief with scattered colored chips. |
| 5 | Fused Drops | Chrome-like relief with smooth blending where raised deposits meet. |
| 6 | Ribbed Metal | Directional ribs follow the stroke, with bright crests and darker grooves. |
| 7 | Ink | Stippled marks whose dot size and coverage respond to relief height. |
| 8 | Negative Ink | In Raise, Stack, and Plate, clears the stroke center and lays a fading stippled band around it. Can cut through existing Ink. |

## Draw Modes

| Key | Mode | Heightmap operation |
| --- | --- | --- |
| Q | Raise | Merges the brush profile into the existing relief, with a small height gain in overlapping areas. |
| W | Stack | Adds brush height on top of the existing surface. |
| E | Plate | Drives the stroke interior toward a uniform height and blends along the edge. |
| R | Press | Lowers the existing surface under the brush. |
| T | Erase | Returns height to the base and clears material where the relief disappears. |

## Controls & Keyboard Shortcuts

| Input | Action |
| --- | --- |
| Primary pointer drag | Draw with the selected brush and mode. |
| Shift + primary drag | Draw a straight line. Hold Shift when starting the stroke. |
| Scroll wheel | Zoom around the pointer. |
| Space + drag or middle-button drag | Pan the canvas. |
| 0 | Restore the fitted canvas view at 100%. |
| 1–8 | Select a material brush. |
| Q / W / E / R / T | Select Raise, Stack, Plate, Press, or Erase. |
| Ctrl / Cmd + Z | Undo. |
| Ctrl / Cmd + Shift + Z or Ctrl / Cmd + Y | Redo. |
| ? or **Keys** | Open the shortcut list. |

Use **Size**, **Convexity**, **Roughness**, **Dents**, and **Grain** to shape the stroke. Each material includes five swatches and a custom color picker with HEX entry. STRATA remembers the last chosen color for each material when browser storage is available.

**Clear** removes the relief and can be undone. **Reset** clears the relief and restores the default controls and view. Both export formats use the full 2048 × 2048 canvas, independent of the current pan and zoom.

## Local Usage & GitHub Pages Deployment

### Run offline

1. Save `index.html` locally.
2. Open it directly in a browser with WebGL2 and the `EXT_color_buffer_float` extension.

### Publish on GitHub Pages

1. Push `index.html` and `README.md` to the root of the `main` branch in a repository named `strata`.
2. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.
3. Once Pages publishes the site, replace `<username>` in the demo URL with the repository owner's account name. Add `preview.png` to the repository root to populate the preview slot.

[GitHub Pages publishing source documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Technical Architecture

1. **Stamp pass.** A GLSL fragment shader reads the current heightmap and applies batches of interpolated stroke segments to the alternate framebuffer. Each RGBA texel stores height, a packed material and palette key, texture parameters, and stroke direction.
2. **Surface normals.** The display shader samples height on both sides of each texel along X and Y. It uses those height differences to calculate the local slope and normalizes the resulting 3D normal.
3. **Lighting.** Azimuth and elevation define the light vector. The shader evaluates diffuse and material-specific specular terms, estimates ambient occlusion from surrounding heights, and uses the gradient magnitude to control the bevel contribution.
4. **Output.** The display and export passes use the same shading code. PNG preserves the relief's alpha coverage. JPEG composites it over the selected background.
