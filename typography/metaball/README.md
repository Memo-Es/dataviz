# Metaball type

Letters that drift and fuse like liquid, read through a color ramp with grain. A 2D prototype built only from SVG filters, sharing the thermal pipeline's palette idea.

## Usage

Serve the folder and open `index.html` (it links `../ds.css`). There is no build step. Move the pointer over the preview to add a blob that merges with the letters. Space pauses.

## How it works

1. Each character of one `<text>` gets its own position every frame, on slow overlapping sine paths.
2. **Goo:** the alpha is blurred, then a steep alpha curve (`feComponentTransfer`) snaps it back to a hard edge, so shapes that touch fuse into one body. A fine displacement roughens the edge.
3. **Field:** the body is blurred again to give a soft value that is lowest at the edge and highest in thick parts, and drifting noise (an offset `feTurbulence`) is added for swirl.
4. **Color:** gain and shift place the field on the ramp (`feComponentTransfer` table), film grain is added first, and the result is clipped to the body.
5. An optional outline is the body minus its eroded copy; the ground is a flood behind everything.

## SVG source

Pick **SVG** under Source, choose a sample, or upload or drop an `.svg` on the preview. Every shape is flattened to white (stroke only shapes stay stroked), and each top level shape drifts like a letter, so touching shapes fuse. A single compound path stays still, so split it into separate shapes to animate it. `<use>`, gradients, masks and filters are dropped. Fit sets how much of the frame it fills.

## Notes

- Thin strokes shrink as the goo blur grows, so scale Blur with the font's stroke weight.
- Google fonts load from the network; without it the font falls back to the system sans.
- The filter id must not match any HTML id on the page (a `#meta` div once hid the filter).
- Not done yet: PNG and WebM export, URL state, the thermal stripe motion.

## WebGL2 version

`shader/index.html` is the same effect rebuilt as shaders, for quality. It needs `EXT_color_buffer_float` (any current desktop browser). Serve `typography/` and open `metaball/shader/`.

1. Text or SVG shapes are rasterised each frame on a 2D canvas and uploaded as a texture.
2. A separable Gaussian blur makes the soft mask, and a threshold gives the merged body.
3. Jump flooding turns that body into a signed distance field (two seed sets in one pass), which is blurred into a pillow.
4. The final pass samples the fields with bicubic filtering and anti-aliases the edge from the mask. The ramp coordinate is the depth plus a domain warped noise, `fbm(p + fbm(p + fbm(p)))`. The gradient of the height field gives normals for diffuse, specular and rim light. The ramp is a 512 step OKLab lookup. Grain is interleaved gradient noise.

Detail sets the simulation width (800, 1200 or 1600). PNG export renders at 1x, 2x or 4x of 1600x900.

### Color and style controls (WebGL2 page)

- Style presets: Mono, Pillow, Aura, Spectrum.
- Look: Mono (ink on ground), Duotone, Gradient (presets or generated from a base color and harmony in OKLCH), Spectrum (cyclic).
- Intensity: amount of white, brightness, contrast, reach, shift.
- Light: Flat to 3D master, light amount, gloss, sharpness, rim and rim color.
- Direction: a second ramp axis across the frame (the top to bottom color change in the Aura style).
- Glow: the shaded body is blurred and spread outside the shape as a halo.
- Soft edge: replaces the crisp mask edge with a fade.
