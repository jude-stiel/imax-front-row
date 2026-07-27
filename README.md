# Front row of the IMAX

Two self-contained HTML pages that simulate what an image looks like from the
front row of an IMAX theatre. No dependencies, no build step, no server — every
pixel is computed in your browser and nothing is uploaded anywhere.

## Pages

**[`index.html`](index.html) — the toy (meme) version.**
A spherize bulge you aim by clicking or dragging on the image, plus a
looking-up keystone tilt. Three sliders: bulge, radius, tilt. This reproduces
the classic "front row of the IMAX" meme look directly.

**[`optics.html`](optics.html) — the physically exact version.**
A per-pixel ray tracer. Your image is letterboxed onto a life-size IMAX screen
(IMAX GT 22 m × 15.4 m or IMAX Digital 19 m × 10 m, optionally cylindrically
curved, bottom edge 1 m off the floor), and light rays are traced from the
screen to an eye at a chosen seat — row distance, lateral seat offset, eye
height. All distortion follows from the seat geometry; there are no tuned
fudge factors.

The one thing geometry cannot decide is how to flatten a 100°-plus visual
field into a rectangle, so the projection is a parameter ("eye model"):

- **stereographic** — locally shape-preserving; closest to how wide scenes feel (default)
- **equidistant fisheye** — uniform in angle; retina-like
- **rectilinear pinhole** — straight lines stay straight; a flat screen becomes a pure homography (keystone, never a bulge)
- **iPhone 1× / 0.5×** — rectilinear at the true field of view of the 26 mm / 13 mm-equivalent lenses, fixed 4:3 landscape frame aimed at screen centre. Unlike the other models the frame does not auto-fit the screen, so from the front row the 1× lens physically cannot fit the screen in shot.

Ignored on purpose: binocular vision, focus, screen-gain brightness falloff,
Apple's proprietary residual distortion correction, and your brain's shape
constancy (which is why the real front row feels merely overwhelming rather
than looking like the meme).

## Usage

Open either file in a browser. Drop, paste, or choose an image; adjust the
sliders; **download png** re-renders at full resolution (the live preview is
downscaled for responsiveness). The guide circle in the toy version never
appears in downloads.

## How it works

Both pages are single files doing inverse-mapped warps with bilinear sampling
on a `<canvas>`. The toy version composes a radial `r^exponent` spherize with
a row-wise perspective foreshortening. The exact version, for every output
pixel, converts the pixel to a ray via the chosen projection, intersects it
with the screen plane or cylinder in metres, and samples the image at the hit
point's screen coordinates.
