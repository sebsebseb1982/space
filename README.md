# WebGL Experiments 🕳️🌍🪐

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
| [`moon/opus55/`](moon/opus55/) | The Moon, with a live phase control |
| `moon/reference.png` | Reference photo of the full Moon (contrast, framing) |
| [`jupiter/opus55/`](jupiter/opus55/) | Jupiter, with its atmosphere simulated in real time |
| `jupiter/reference.png` | Reference photo for Jupiter's colors and lighting (Voyager 1, NASA) |
| [`saturn/opus55/`](saturn/opus55/) | Saturn, its rings and moons |
| `saturn/reference.png` | Reference photo for Saturn's framing, colors and lighting (Voyager 2, NASA) |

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
  ACES tone mapping, vignette, photographic grain (the same as on the other opus55 pages).
- **Interaction**: the camera follows the mouse slightly; double-click toggles full screen.
- **Performance**: adaptive resolution, rendering paused while the tab is hidden.
- **URL parameters**:
  - `?q=0.7`: force the render resolution;
  - `?bloom=0.5`: bloom strength (1 by default);
  - `?grain=0`: no grain (`?grain=2`: twice as strong).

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
- **Whole Earth** (button at the top right, or **G**): the globe seen from the distance of
  geostationary orbit, lit as it is right now (the Sun's position is computed from the date and
  time, so the seasons and the day/night line are real). Drag to turn it, scroll or pinch to zoom.
  The procedural city lights are turned off there: they are not real cities.
- **Time bar** (whole Earth view): change the day (‹ ›, or Shift + ← →) and the time of day
  (slider, or ← → one hour at a time), let time run at one hour per second (▶ or Space), and
  go back to the present (**Now**). The slider's track shows day and night over the day at the
  center of the view. Times are local (the browser's time zone).
- **Real clouds** (whole Earth view): the clouds of the time shown, from EUMETSAT's world cloud
  map (infrared images of the geostationary weather satellites all around the Earth, one every
  3 hours since June 2021, about 1–2 hours behind real time). The page reads them directly from
  EUMETSAT's public map server (WMS, which allows it), so it stays a static page. Infrared
  measures temperature: a cloud is what is colder than the clear ground or sea around it (the
  warmest values over regions ~25° across, so that snow, cold seas and deserts in the morning
  don't pass for clouds); a larger gap is needed over land. The two images around the time shown
  are blended. The archive photo of the clouds fills the poles (not seen by these satellites) and
  takes over before June 2021, if the server can't be reached, or when the line under the time
  bar is clicked (choice remembered). Limits: low clouds, barely colder than the sea, are partly
  missed; the map is 4K (2K on small screens), against 8K for the photo.
- **Place names** (**Names** button, or **N**): about a hundred places (continents, oceans,
  seas, deserts, mountain ranges, rivers, summits, cities, launch sites, landmarks). On the globe,
  more names appear as you zoom in; from orbit, the places of the band that passes under the
  camera (about 17–38° N: Sahara, Nile, Arabia, Himalayas, China, Japan, Hawaii, Mexico, Florida…)
  are named as they go by. Names that would overlap a more important one are left out. A click on
  a name opens a card (kind, key figure, coordinates, a short note); **Go there** turns the globe
  onto the place, or, from orbit, spins the Earth until the place passes under the camera (or
  opens the globe if it never does). Esc closes the card; the choice to show names is remembered.
- **URL parameters**:
  - `?speed=2`: rotate twice as fast (the former `?vitesse=2` still works);
  - `?q=0.5`: force the render resolution;
  - `?tex=4k`: lighter textures;
  - `?t=120`: start 120 s further into the rotation;
  - `?view=globe`: start with the whole Earth;
  - `?time=2024-06-21T12:00Z`: show the globe at that date and time (instead of now);
  - `?clouds=photo`: the archive photo of the clouds instead of the real clouds;
  - `?labels=1`: start with the place names shown (`?labels=0`: hidden).
- **Credits**:
  - surface: [NASA Visible Earth – Blue Marble](https://visibleearth.nasa.gov/collection/1484/blue-marble)
    (public domain);
  - clouds: [Solar System Scope](https://www.solarsystemscope.com/textures/), CC BY 4.0 license;
  - real clouds: [EUMETSAT](https://view.eumetsat.int/) world cloud map (IR 10.8 µm), with the
    attribution "Contains modified EUMETSAT data" (shown while they are on screen).

  The credits are also shown at the bottom of the page.

The images do not load when the file is opened directly (`file://`): it has to be served by a
web server (GitHub Pages, or `python -m http.server` locally, see below).

## Moon (`moon/opus55/`)

The Moon as seen from the Earth, rendered in real time with WebGL2, with a control to change
its phase live.

- **Real maps** (`moon/opus55/textures/` folder, ~17 MB): the LRO Wide Angle Camera color
  mosaic (8K on desktop, 4K on small screens or limited GPUs) and the LOLA laser altimeter
  elevation map (4096 × 2048, or 2048 × 1024), from NASA's CGI Moon Kit. The elevation is stored
  as a 16-bit PNG (2 m steps) and decoded by the page itself: browsers would reduce it to 8 bits,
  which would turn the gentle slopes of the maria into terraces.
- **Phase**: the Moon always shows the Earth the same face; the phase is the direction of the Sun
  around it. Waxing, the lit side is on the right, as seen from the northern hemisphere.
- **Light**: the regolith's photometry (McEwen's lunar-Lambert law and the opposition surge), so
  the full Moon is as bright at the limb as at the center and the relief vanishes, while the
  quarters show it. Crater shadows are cast along the terminator by marching over the elevation
  map, with penumbrae from the Sun's disk; peaks catch the light beyond the terminator.
- **Earthshine**: sunlight reflected by the Earth lights the night side, bluish, strongest
  around new moon (when the Earth, seen from the Moon, is full).
- **Exposure**: like a camera, it partly compensates for the dimming of the Moon away from full.
- **Phase control**: a slider (the age of the Moon, in days since new moon), the eight principal
  phases as icons, a play button (one lunation every 30 s) and **Now**, which shows the phase of
  the moment (from the mean lunation, within half a day). Keyboard: ← / → one day
  (Shift: 0.1 day), space to play or pause, **H** to hide or show the control (the choice is
  remembered). The panel fades out when the mouse rests.
- **Interaction**: drag to turn around the Moon (including its far side), scroll or pinch to
  zoom, double-click for full screen; a button brings back the view from the Earth.
- **Place names**: the **Names** button (top left) or **N** shows the names of the main maria,
  craters, mountains, valleys and landing sites (Apollo, Luna, Chang'e, Chandrayaan-3, SLIM…),
  on both sides of the Moon. More names appear as you zoom in, and names that would overlap a
  more important one are left out. A click on a name opens a card (kind, size or landing date,
  coordinates, a short note), outlines the feature on the Moon, and **Go there** turns and zooms
  the view onto it; Esc closes the card. The choice is remembered.
- **URL parameters**:
  - `?phase=7.4`: start at this age, in days (the current phase otherwise);
  - `?speed=2`: play the cycle twice as fast;
  - `?earthshine=2`: twice as much earthshine (`0`: none);
  - `?relief=2`: exaggerate the relief;
  - `?ui=0`: start with the phase control hidden (`?ui=1`: shown);
  - `?labels=1`: start with the place names shown (`?labels=0`: hidden);
  - `?q=0.7`, `?tex=4k`, `?grain=0`: as for the Earth.
- **Credits**: NASA's Scientific Visualization Studio
  ([CGI Moon Kit](https://svs.gsfc.nasa.gov/4720)), LRO / LROC (NASA / GSFC / Arizona State
  University) and LOLA (NASA / GSFC); public domain. The credits are also shown on the page.

As for the Earth, the page has to be served by a web server (not opened as a `file://`).

## Jupiter (`jupiter/opus55/`)

Jupiter's atmosphere simulated on the graphics card and rendered in real time with WebGL2.
Procedural: no textures, a single file.

- **Simulation**: the cloud colors (and cloud height) live on a longitude/latitude grid
  (4096 × 2048, or 2048 × 1024 if the GPU is slower or the screen small) and are carried by the
  winds at every step (semi-Lagrangian advection, Catmull-Rom resampling without overshoot).
  The winds are the zonal jets (alternating, with the strongest at 24°N, as on Jupiter) plus
  the curl of a streamfunction: evolving eddies, stretched along the bands, and the storms. The
  winds are about a hundred times faster than the real ones, so the clouds visibly flow.
- **Storms**: the Great Red Spot and the white ovals are anticyclones sitting in the
  anticyclonic shear of the zones, with a calm core and a fast collar; brown barges and spots
  are cyclones. They drift with the wind at their latitude.
- **Events**: convective plumes on the edge of the North Equatorial Belt, dark "hot spots",
  white outbreaks in the turbulent wake west of the Red Spot, small storms in the zones. The
  shear then stretches them into streaks and festoons.
- **Bands**: zone and belt colors sampled from the Voyager 1 photo (`jupiter/reference.png`),
  towards which the simulation slowly relaxes.
- **Rendering**: oblate planet (6.5 % flattening), Minnaert limb darkening, sun about 30° to the
  right as in the photo, bluish high haze towards the poles and the limb, slight relief from the
  cloud height, ACES tone mapping and photographic grain. Close up, the grid is magnified with a
  sharp filter and finer filaments, carried by the same winds, are added.
- **Interaction**: drag to turn around the planet (including to the night side and the poles),
  scroll or pinch to zoom, double-click for full screen. The planet turns once every
  ~10 minutes (9 h 55 min, an hour per minute).
- **Precision**: the grid is stored as half floats. Many GPUs truncate instead of rounding when
  writing them, which would make the colors fade and drift over the minutes; the page detects
  how the GPU rounds and uses unbiased stochastic rounding.
- **URL parameters**:
  - `?speed=2`: the planet turns twice as fast;
  - `?flow=2`: the atmosphere evolves twice as fast;
  - `?sim=2048`: force the simulation grid width (512 to 4096);
  - `?warm=600`: seconds of atmosphere simulated before the first image;
  - `?q=0.7`: force the render resolution;
  - `?t=120`: start 120 s further into the rotation;
  - `?grain=0`: no grain (`?grain=2`: twice as strong).

## Saturn (`saturn/opus55/`)

Saturn, its rings and five of its moons, rendered in real time with WebGL2. Procedural: no
textures, a single file. Framing and lighting follow the Voyager 2 photo (`saturn/reference.png`).

- **Rings**: built from their measured radial structure: the dark C ring with its plateaus and
  ringlets, the bright, opaque B ring, the Cassini division and its gaps, the A ring with the
  Encke and Keeler gaps and its density waves (~4 km per texel). Light is computed from the
  optical depth: sunlit face (single scattering), or light diffusing through the rings when
  seen from the other side (the B ring then turns dark and the C ring and Cassini division
  glow). Mipmaps average the transmittance, so gaps thinner than a pixel stay see-through.
- **F ring**: narrow, eccentric and clumpy, with fainter strands, its clumps orbiting at their
  own speed; its dust glows when backlit.
- **Spokes**: dusty radial smudges over the B ring, born on the side where the particles leave
  the planet's shadow, then sheared by Keplerian rotation.
- **Shadows**: the rings' shadow on the planet (through each ring's own optical depth), the
  planet's shadow on the rings, the moons' shadows on the planet and on the rings, and moon
  eclipses.
- **Moons**: Mimas, Enceladus, Tethys, Dione and Rhea at their true distances and sizes,
  orbiting at their own periods; Tethys, Dione and Rhea start where they are in the photo.
- **Atmosphere**: the same GPU simulation as Jupiter (advection by zonal jets plus the curl of
  a streamfunction), with Saturn's winds (a very broad, fast equatorial jet), muted bands with
  many fine stripes, a few ovals and short-lived spots, the wavy "ribbon" jet at 47°N and the
  hexagon around the north pole, fixed in the planet's frame.
- **Rendering**: oblate planet (9.8 % flattening), Minnaert limb darkening, thick haze towards
  the limb and the poles, light from the rings on the night side, haze glowing along the limb
  when backlit, ACES tone mapping and photographic grain.
- **Interaction**: drag to turn around the planet (above the rings, below them, or behind the
  planet towards the Sun), scroll or pinch to zoom, double-click for full screen. The view is
  rolled so that the rings follow the screen's diagonal, as in the photo. The planet turns once
  every ~10.5 minutes (10 h 33 min, an hour per minute).
- **URL parameters**: the same as for Jupiter (`?speed`, `?flow`, `?sim`, `?warm`, `?q`, `?t`,
  `?grain`).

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
   https://sebsebseb1982.github.io/space/moon/opus55/
   https://sebsebseb1982.github.io/space/jupiter/opus55/
   https://sebsebseb1982.github.io/space/saturn/opus55/
   ```

The `.nojekyll` file disables Jekyll processing, so the files are served as is.

## Local development

Serve the folder (required for the Earth and Moon pages, which load images):

```bash
python -m http.server 8000
# then http://localhost:8000
```
