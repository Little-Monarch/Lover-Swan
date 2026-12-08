# SWAN · JIN2

An interactive generative 3D ASCII/glyph art animation in Python (`NumPy`, `SciPy`, `Pygame`) featuring two articulated swans gliding on a pond over a 26-second loop, complete with neck/wing/head kinematics, a rippled reflection, expanding water rings and wakes, sun flecks, motion trails, bloom/glow, and multi-core frame pre-rendering.

## Repository Layout

Keep `swan_shape.npz` in the **same directory** as `Swan.py`:

.
├── Swan.py
└── swan_shape.npz

## How It Works

### 1. Shape Archive & Articulated Neck Rig (`load_shape`, `pose`, `swan`)
- Loads half of a swan point cloud from `swan_shape.npz` (`x`, `y`, `z`, normals `n`, surface brightness `tex`, nearest neck sample `j`, offsets `along`/`across`, neck weight `w`, wing weight `ww`, center line `C`, tangents `T`, and bone indices `bone`) and mirrors it across `z` to form both sides.
- Deforms the neck bone-by-bone (`pose`) using `STRAIGHT`, `DIP`, and `sway` curves, blending rigid head rotation past `HEAD_FROM = 4.6`, applying wing lift and feather ripples (`ww`), and turning the head (`look_at`).

### 2. Two-Swan Choreography, Water & Reflection (`SWANS`, `position`, `place`, `frame`)
- Moves two swans (`SWANS`) along smooth `PchipInterpolator` paths (`way`) with `pulse` and `smooth` motion curves (neck stretch/dip, head turns, wing lifts, paddling speed modulation, body bobbing, and shared `HEART` / `NUZZLE` moments).
- Clips geometry above the waterline (`y > -0.005`), generates a rippled reflection (`REFL`), and builds a water surface (`WATER`) featuring V-wakes, periodic breast ripples, an expanding ring where the beaks meet around `t = 8.5s`, and twinkling sun flecks (`SPARK`).

### 3. Software Rasterizer, Trails, Glow & Multi-Core Playback (`raster`, `Canvas`, `blur`, `Frames`, `main`)
- Projects 3D points through a slowly advancing camera (`camera`) into a `1080x960` logical grid divided into `9x14` cells (`CELL`), using back-to-front depth sorting, directional outline glyphs (`outline_letter`), and `FILL` shading pools (`CHARS` / `POOLS`).
- Composites frames with motion trails (`TRAIL = 0.35`), two additive blurred bloom passes (`blur` + `glow_layer`), and a minimal HUD (`swans`, `letters`, and timestamp `t`) at `30 FPS` over a `26.0s` loop, pre-rendering frames ahead via `multiprocessing.Pool` (`Frames`).

## Controls

- **`Space`**: Pause / resume animation
- **`R`**: Restart the loop and clear motion trails
- **`S`**: Save the current frame as `swan_<timestamp>.png` next to `Swan.py`
- **`Esc`** or **Close window**: Exit cleanly

## Requirements

- Python 3.x
- `numpy`
- `scipy`
- `pygame`
- `swan_shape.npz` placed in the same directory as `Swan.py`

pip install numpy scipy pygame

## Usage

python3 Swan.py
