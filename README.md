# WebGL Experiments 🕳️🌍

Real-time renderings in the browser, published on GitHub Pages. The home page (`index.html`)
lists all the experiments.

Each experiment has its own folder, with one subfolder per version. Every version is a
standalone page (`index.html`) with its home-page thumbnail (`thumbnail.jpg`, 800×500).

| Folder | Experiment |
|---|---|
| [`black-hole/opus55/`](black-hole/opus55/) | Animated black hole (main version) |
| [`black-hole/qwen4/`](black-hole/qwen4/) | Black hole, first and simpler version |
| [`earth/opus55/`](earth/opus55/) | The Earth seen from low orbit |
| `earth/reference.png` | Reference photo for the Earth's framing and lighting |

To add an experiment or a version: create a folder with its `index.html` and `thumbnail.jpg`,
then add a card to the root `index.html`, in the experiment's section (one section per
experiment, one card per version, labeled with its folder name).

## Black hole

### Main version (`black-hole/opus55/`)

A black hole and its accretion disk rendered in real time with WebGL2, inspired by the video
`o55a5zqngj6i1.mp4`. No external dependencies: a single file.

- **Rendering**: ray tracing along curved light paths around the black hole, with a thin,
  streaked inner disk sampled where each ray crosses its plane.
- **Disk**: Keplerian rotation (faster near the center), Doppler beaming, and a thick layer of
  volumetric "smoke" lit by the inner disk, with cast shadows and colored absorption.
- **Sky**: Milky Way band and stars seen through the gravitational lens (stars stretch into
  arcs), plus a distant source behind the black hole whose image forms an Einstein ring that
  breaks into arcs and closes again.
- **Effects**: photon ring, bloom (dual Kawase filter), orbiting dust drawn as glowing streaks,
  ACES tone mapping, vignette, film grain.
- **Interaction**: the camera follows the mouse slightly; double-click toggles full screen.
- **Performance**: adaptive resolution, rendering paused while the tab is hidden.
- **URL parameters**:
  - `?q=0.7`: force the render resolution;
  - `?bloom=0.5`: bloom strength (1 by default).

### First version (`black-hole/qwen4/`)

The first, simpler attempt in WebGL 1: a single fragment shader, no external dependencies.

- **Rendering**: "pseudo-geodesic" ray marching (light bending around the horizon, tilted
  accretion disk, lensed image of the far side of the disk above the shadow).
- **Disk**: Keplerian rotation (faster near the center), procedural turbulence,
  white → orange → red temperature gradient, Doppler boost (the approaching side is brighter).
- **Atmosphere**: twinkling star field, warm nebulosity, ambient haze, film grain,
  vignette, ACES tone mapping.
- **Performance**: adaptive resolution (automatically lowers the resolution when the frame rate
  drops), pauses when the tab is hidden, handles WebGL context loss.

## Earth (`earth/opus55/`)

The Earth seen from orbit, slowly rotating (one turn every 30 minutes), rendered with WebGL2.

- **Real satellite imagery** (`earth/opus55/textures/` folder, ~21 MB): NASA Blue Marble surface
  colors, real cloud cover, and a land/sea mask derived from it. The maps are 8K on desktop
  and 4K on small screens or limited GPUs.
- **Clouds**: opacity is derived from the photo's luminance. Bicubic filtering and a light
  fractal noise (3D texture) sharpen the edges when magnified. The relief comes from the slope
  of the cloud cover, with shadows cast on the sea and between clouds.
- **Atmosphere**: Rayleigh scattering (the blue halo along the Earth's edge) and Mie scattering (haze).
- **Framing and lighting of the reference photo** (`earth/reference.png`): close-up view from
  low orbit, diagonal limb, sun just out of frame in the upper-right corner. The sun glints off
  the ocean below the limb, and the image is deliberately dark.
- **Night side** (out of view with this lighting): softened terminator, city lights.
- **URL parameters**:
  - `?speed=2`: rotate twice as fast (the former `?vitesse=2` still works);
  - `?q=0.5`: force the render resolution;
  - `?tex=4k`: lighter textures;
  - `?t=120`: start 120 s further into the rotation.
- **Credits**:
  - surface: [NASA Visible Earth – Blue Marble](https://visibleearth.nasa.gov/collection/1484/blue-marble)
    (public domain);
  - clouds: [Solar System Scope](https://www.solarsystemscope.com/textures/), CC BY 4.0 license.

  The credits are also shown at the bottom of the page.

The images do not load when the file is opened directly (`file://`): it has to be served by a
web server (GitHub Pages, or `python -m http.server` locally, see below).

## Publishing on GitHub Pages

1. Push the repository to GitHub (`master` branch):

   ```bash
   git add -A
   git commit -m "Experiments gallery"
   git push origin master
   ```

2. On GitHub: **Settings** → **Pages** → under *Build and deployment*, choose
   **Deploy from a branch**, branch `master`, folder `/ (root)` → **Save**.

3. The site is live one to two minutes after each push:

   ```
   https://sebsebseb1982.github.io/space/          (home page)
   https://sebsebseb1982.github.io/space/black-hole/opus55/
   https://sebsebseb1982.github.io/space/black-hole/qwen4/
   https://sebsebseb1982.github.io/space/earth/opus55/
   ```

The `.nojekyll` file disables Jekyll processing, so the files are served as is.

## Local development

Serve the folder (required for the Earth page, which loads images):

```bash
python -m http.server 8000
# then http://localhost:8000
```
