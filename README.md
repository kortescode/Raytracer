# Raytracer

![Language: C](https://img.shields.io/badge/language-C-555555)
![Platform: Linux / X11](https://img.shields.io/badge/platform-Linux%20%2F%20X11-informational)
![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)

Raytracer is a ray tracing renderer written in C. It reads a plain-text scene description, renders the image pixel by pixel in an X11 window using the MiniLibX graphics library, and can save the result as a BMP file.

| | |
|:---:|:---:|
| <img src="img/scene_n6_preview.png" width="400" alt="Red sphere pierced by a white cone above a white plane, lit by a single blue spot with hard shadows"> | <img src="img/scene_n4_preview.png" width="400" alt="Tilted reflective aqua cone above an orange plane, lit by lime and yellow spots"> |
| [`scenes/scene_n6`](scenes/scene_n6) | [`scenes/scene_n4`](scenes/scene_n4) |
| <img src="img/scene_transparency_preview.png" width="400" alt="Red sphere behind a transparent green cone, with a reflective floor and back wall, lit by blue, red and yellow spots"> | <img src="img/scene_42_preview.png" width="400" alt="The number 42 and the word POV'RAY built from cylinders inside a room of coloured planes, one of them reflective"> |
| [`scenes/scene_transparency`](scenes/scene_transparency) | [`scenes/scene_42`](scenes/scene_42) |

## Features

- **Six primitives**: plane, sphere, cylinder, cone, paraboloid and one-sheet hyperboloid, each with its own position and rotation.
- **Limits**: any object can be clipped along its local X, Y and Z axes, which turns infinite shapes into finite ones (half spheres, cylinder segments, rectangular plane tiles).
- **Multiple coloured lights** ("spots"), with diffuse shading and hard shadows computed for every light.
- **Gloss**: controls how much the light colour tints the lit surface.
- **Reflection**: blends in the colour seen along the mirrored ray.
- **Transparency with refraction**: blends in the colour seen through the object, bending the ray according to a refractive index (numeric, or a named material such as `WATER`, `GLASS` or `DIAMOND`).
- **Named colours** or hexadecimal `0xRRGGBB` values.
- **Live progress bar** drawn in the window while the image renders.
- **BMP export**: press <kbd>S</kbd> in the window and type a file name to save a 32-bit BMP image.
- **Input validation**: unknown types or options, malformed numbers and out-of-range values stop the program with an explicit error message.

## How it works

For each pixel, a primary ray is cast from the eye through a virtual screen placed 100 units in front of it, along the X axis. For every object, the ray is moved into the object's local frame (inverse translation then inverse rotation), and the intersection distance is found by solving the object's equation, a second-degree equation for every primitive except the plane. Limits are checked in that local frame. The nearest visible hit is kept.

The colour of the hit point is then computed:

1. **Lighting** (`effects/luminosity.c`): for each spot, the cosine between the surface normal and the direction to the light scales a mix of the object colour and the spot colour (weighted by `gloss`). A shadow ray towards the spot turns the contribution black if another object is in the way (`effects/shadows.c`). Contributions of all spots are averaged.
2. **Transparency** (`effects/transparency.c`): a refracted ray is computed from the refractive index and the colour it hits is blended in, weighted by `transparency`.
3. **Reflection** (`effects/reflection.c`): a mirrored ray is cast from the hit point and the colour it hits is blended in, weighted by `reflection`.

Pixels that hit nothing are black.

## Requirements

- Linux (x86-64) with an X11 display
- `gcc` and `make`
- Xlib and the X11 extension library development files, needed to link MiniLibX. On Debian or Ubuntu:

  ```bash
  sudo apt-get install build-essential libx11-dev libxext-dev
  ```

MiniLibX does not need to be installed: its header and a prebuilt static library are included in [`lib/mlx/`](lib/mlx/). The small helper library `libmy` in [`lib/my/`](lib/my/) is built by the Makefile.

## Build

```bash
make all
```

This builds `lib/my/libmy.a`, then the `rt` executable. Other targets: `make clean` (remove object files), `make fclean` (also remove `rt`), `make re` (rebuild from scratch).

## Usage

```bash
./rt <scene-file>
```

For example:

```bash
./rt scenes/scene_42
```

The window opens and the image is drawn while a progress bar is displayed. Once rendering is finished:

| Key | Action |
|-----|--------|
| <kbd>S</kbd> | Save the image: the program asks for a file name in the terminal and writes a 32-bit BMP file |
| <kbd>Esc</kbd> | Close the window and quit |

### Example scenes

The [`scenes/`](scenes/) folder contains ready-to-render scenes:

| Scene | Content |
|-------|---------|
| [`scene_n1`](scenes/scene_n1) | Glossy red sphere lit by two red spots |
| [`scene_n2`](scenes/scene_n2) | Tilted lime plane |
| [`scene_n3`](scenes/scene_n3) | Yellow sphere crossed by a fuchsia cylinder |
| [`scene_n4`](scenes/scene_n4) | Reflective cone above a plane |
| [`scene_n5`](scenes/scene_n5) | Sphere on a plane lit by four green spots |
| [`scene_n6`](scenes/scene_n6) | Sphere and cone with hard shadows |
| [`scene_n7`](scenes/scene_n7) | Cylinders and spheres between two planes |
| [`scene_42`](scenes/scene_42) | "42" and "POV'RAY" built from clipped cylinders in a room of planes |
| [`scene_compo`](scenes/scene_compo) | Transparent glass sphere in a box of clipped planes, with mirrors |
| [`scene_hyperboloid`](scenes/scene_hyperboloid) | Transparent, reflective hyperboloid |
| [`scene_ice`](scenes/scene_ice) | Ice sphere, reflective cylinder and transparent plane |
| [`scene_paraboloid`](scenes/scene_paraboloid) | Upside-down crystal paraboloid |
| [`scene_pokeball`](scenes/scene_pokeball) | Poke Ball made of nested transparent spheres on a mirror |
| [`scene_rtv21`](scenes/scene_rtv21) | Clipped sphere, cylinder and cone with reflection and transparency |
| [`scene_transparency`](scenes/scene_transparency) | Transparent cone in front of a sphere and two mirrors |

## Scene file reference

A scene is a text file with one element per line:

```text
TYPE | option=value | option=value | ...
```

- Each line is split on spaces and `|` characters, so an option must not contain spaces (`color=RED`, not `color = RED`).
- Type keywords are upper case: `WINDOW`, `EYE`, `SPOT`, `PLAN`, `SPHERE`, `CYLINDER`, `CONE`, `PARABOLOID`, `HYPERBOLOID`.
- Empty lines are ignored, and a line whose first word starts with `#` is a comment.
- Lines can appear in any order. A scene must contain at least one object.
- Vectors are written `x,y,z`. Angles are in degrees.

### Coordinate system

The camera looks along the **+X** axis. On screen, **+Y** points to the left and **+Z** points up. Distances are in arbitrary units; the virtual screen is 100 units in front of the eye and one pixel is one unit, so the window size also sets the field of view.

### `WINDOW`

| Option | Value | Default |
|--------|-------|---------|
| `size` | `width,height` in pixels (positive numbers) | `800,600` |

### `EYE`

The camera. Only one is used; if several `EYE` lines are given, the last one wins.

| Option | Value | Default |
|--------|-------|---------|
| `position` | `x,y,z` | `-300,0,50` |
| `rotation` | `x,y,z` angles in degrees, applied to the eye position around the scene origin (the viewing direction stays along +X) | `0,0,0` |

### `SPOT`

A point light. Any number of spots can be declared. Without any spot, objects are drawn in their flat colour with no shading.

| Option | Value | Default |
|--------|-------|---------|
| `position` | `x,y,z` | (required) |
| `color` | colour name or `0xRRGGBB` | `WHITE` |

### Objects

Object types: `PLAN`, `SPHERE`, `CYLINDER`, `CONE`, `PARABOLOID`, `HYPERBOLOID`.

Each object is defined in its own local frame, then rotated about its origin and moved to `position`. The local shapes are:

| Type | Local shape | Size option |
|------|-------------|-------------|
| `PLAN` | The plane `z = 0` | none |
| `SPHERE` | Sphere centred on the origin | `radius` |
| `CYLINDER` | Infinite cylinder around the Z axis | `radius` |
| `CONE` | Double cone around the Z axis: `x² + y² = constant × z²` | `constant` (square of the tangent of the half-angle) |
| `PARABOLOID` | Paraboloid opening towards +Z: `x² + y² = constant × z` | `constant` |
| `HYPERBOLOID` | One-sheet hyperboloid around the Z axis: `x² + y² - constant × z² = 1` | `constant` |

Options:

| Option | Value | Default |
|--------|-------|---------|
| `position` | `x,y,z` | `0,0,0` |
| `rotation` | `x,y,z` angles in degrees, applied in X, Y, Z order | `0,0,0` |
| `color` | colour name or `0xRRGGBB` | `WHITE` |
| `radius` | positive number (`SPHERE`, `CYLINDER`) | `0` |
| `constant` | positive number (`CONE`, `PARABOLOID`, `HYPERBOLOID`) | `0` |
| `gloss` | `0` to `1`: share of the spot colour in the lit colour | `0` |
| `reflection` | `0` to `1`: share of the reflected colour | `0` |
| `transparency` | `0` to `1`: share of the colour seen through the object | `0` |
| `index` | refractive index used with `transparency`: positive number or material name | `1` |
| `limit_min_x`, `limit_max_x` | clip the object along its local X axis | none |
| `limit_min_y`, `limit_max_y` | clip the object along its local Y axis | none |
| `limit_min_z`, `limit_max_z` | clip the object along its local Z axis | none |

Limits are applied in the object's local frame, before rotation and translation. For example, `SPHERE | radius=120 | limit_max_z=0` gives the lower half of a sphere, and a `PLAN` with X and Y limits becomes a rectangle.

### Colours

Colours can be written in hexadecimal as `0xRRGGBB` (exactly six digits), or with one of these names (case insensitive):

| Name | Value | Name | Value | Name | Value |
|------|-------|------|-------|------|-------|
| `BLACK` | `0x000000` | `RED` | `0xFF0000` | `NAVY` | `0x000080` |
| `GREY` | `0x808080` | `MAROON` | `0x800000` | `BLUE` | `0x0000FF` |
| `SILVER` | `0xC0C0C0` | `ORANGE` | `0xFF8000` | `TEAL` | `0x008080` |
| `WHITE` | `0xFFFFFF` | `YELLOW` | `0xFFFF00` | `AQUA` | `0x00FFFF` |
| `PURPLE` | `0x800080` | `OLIVE` | `0x808000` | `GREEN` | `0x008000` |
| `FUCHSIA` | `0xFF00FF` | `PINK` | `0xFF00FF` | `LIME` | `0x00FF00` |

### Refractive indices

`index` accepts a positive number or one of these material names (case insensitive):

| Name | Index | Name | Index | Name | Index |
|------|-------|------|-------|------|-------|
| `EMPTY` | 1.0 | `PYREX` | 1.47 | `EMERALD` | 1.576 |
| `ICE` | 1.309 | `GLASS` | 1.5 | `RUBY` | 1.76 |
| `ALCOHOL` | 1.329 | `AGATE` | 1.544 | `SAPPHIRE` | 1.76 |
| `CRYSTAL` | 1.329 | `QUARTZ` | 1.544 | `DIAMOND` | 2.417 |
| `WATER` | 1.33 | | | | |

### Example

```text
# Window and camera
WINDOW | size=800,600
EYE | position=-200,0,80

# Objects
PLAN | color=YELLOW | position=0,0,-150 | reflection=0.3
SPHERE | color=RED | position=0,0,10 | rotation=55,-50,0 | radius=120 | limit_max_z=0 | reflection=0.4
CYLINDER | color=LIME | position=15,-180,0 | rotation=15,0,0 | limit_max_z=100 | radius=45 | transparency=0.7 | index=ice
CONE | color=BLUE | position=0,200,40 | rotation=15,0,0 | constant=0.09 | limit_min_z=0 | reflection=0.6

# Lights
SPOT | position=-200,109,150 | color=0x0000FF
SPOT | position=-150,-200,100 | color=0xFF0000
SPOT | position=-250,-500,90 | color=0xFFFF00
```

This is [`scenes/scene_rtv21`](scenes/scene_rtv21) with comments added. A condensed version of this reference is also available in the [`CONF`](CONF) file.

## Project structure

```text
.
├── main/        Entry point, per-pixel render loop, colour of the nearest hit
├── parser/      Scene file parsing and validation
├── inter/       Ray and object intersection, hit point and surface normal
├── k/           Intersection distance for each primitive (quadratic solver)
├── limits/      Object clipping along local axes
├── effects/     Lighting, shadows, reflection and transparency
├── movements/   Translation and rotation helpers
├── mlx/         Window, image buffer and keyboard handling
├── loader/      Progress bar drawn during rendering
├── save/        BMP export
├── include/     Headers
├── lib/my/      Helper library (strings, I/O, checked system calls)
├── lib/mlx/     MiniLibX header and prebuilt static library
├── scenes/      Example scenes
├── img/         Preview images
├── CONF         Scene grammar summary
└── Makefile
```

## License

Distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0). See [`LICENSE`](LICENSE) for more information.
