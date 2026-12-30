# Procedural Effects (30)

Category ID: `procedural`

All effects use `<effect id="absent.<key>" hidden="false">` with `<property name="<param_id>" type="<xml_type>" value="..." />` (or `<kf>` children).

## Omino Diffusion+ (`absent.ominodiffusion`)

Redraws the layer in a small palette and drags the rounding error along a direction, for a glitchy dithered look that comes alive in motion.

- **XML `id`**: `absent.ominodiffusion`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `angle` | Angle | `float` (angle) | `0` | min `0`, max `3600` | — |
| `strength` | Strength | `float` (float) | `1` | min `0.01`, max `1` | — |
| `steps` | Steps | `float` (float) | `35` | min `1`, max `200` | — |
| `weight` | Error Weight | `float` (float) | `0.75` | min `0`, max `10` | — |
| `falloff` | Weight Falloff | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `palette` | Palette | `float` (choice) | `2` | Options: `0` = Black/White, `1` = RGB Posterize (2 Levels), `2` = RGB Posterize (3 Levels), `3` = RGB Posterize (4 Levels), `4` = Gray (3 Levels), `5` = Gray (4 Levels), `6` = CGA Green/Red/Yellow, `7` = CGA Cyan/Magenta/White, `8` = CGA Blue/Cyan/Magenta/White, `9` = Saturate and Posterize, `10` = Custom 2-Color, `11` = Custom 3-Color, `12` = Custom 4-Color, `13` = Custom 5-Color, `14` = Custom 6-Color | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1` | — |
| `blend` | Blending Mode | `float` (choice) | `0` | Options: `0` = Normal, `1` = Multiply, `2` = Screen | — |
| `color1` | Color 1 | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ff5555ff` | `#AARRGGBB` | — |
| `color3` | Color 3 | `color` (color) | `#ff55ff55` | `#AARRGGBB` | — |
| `color4` | Color 4 | `color` (color) | `#ff55ffff` | `#AARRGGBB` | — |
| `color5` | Color 5 | `color` (color) | `#ffff5555` | `#AARRGGBB` | — |
| `color6` | Color 6 | `color` (color) | `#ffff55ff` | `#AARRGGBB` | — |

## Hexagon Array (`absent.hexgrid`)

Covers the layer with a lattice of hexagons filled with one to three colors, with soft edges and gaps between them.

- **XML `id`**: `absent.hexgrid`
- **Since**: `4.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `cell` | Size | `float` (float) | `80` | min `4`, max `2000` | — |
| `stretch` | Stretch | `float` (float) | `1` | min `0.1`, max `10` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `colors` | Colors | `float` (choice) | `2` | Options: `0` = One, `1` = Two, `2` = Three | — |
| `color1` | Color 1 | `color` (color) | `#ffff3a6e` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ff35d0ff` | `#AARRGGBB` | — |
| `color3` | Color 3 | `color` (color) | `#ffffd23f` | `#AARRGGBB` | — |
| `opacity` | Opacity | `float` (float) | `0.5` | min `0`, max `1` | — |
| `blend` | Blend | `float` (choice) | `0` | Options: `0` = Normal, `1` = Multiply, `2` = Screen, `3` = Overlay, `4` = Soft Light, `5` = Hard Light, `6` = Add, `7` = Darken, `8` = Lighten, `9` = Difference, `10` = Color Dodge, `11` = Color Burn | — |
| `gap` | Gap | `float` (float) | `0.1` | min `0`, max `1` | — |
| `feather` | Feather | `float` (float) | `0.1` | min `0`, max `1` | — |
| `alight` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard, `2` = Picture | shown when `alight` in [3] |

## Contour Strips (`absent.contourstrips`)

Draws stacked paper strips whose height follows the layer's brightness or opacity, like a ridge-line landscape.

- **XML `id`**: `absent.contourstrips`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `10` | min `0.5`, max `200` | — |
| `height` | Height | `float` (float) | `1` | min `0`, max `15` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `thickness` | Thickness | `float` (float) | `0.005` | min `0`, max `1` | — |
| `phase` | Phase | `float` (float) | `0` | min `-1000`, max `1000` | — |
| `invert` | Invert | `bool` (switch) | `false` | — | — |
| `edgeColor` | Edge Color | `color` (color) | `#ff223355` | `#AARRGGBB` | — |
| `color1` | Color 1 | `color` (color) | `#ffff9933` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ffaa3399` | `#AARRGGBB` | — |
| `light` | Light Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `lightAngle` | Light Angle | `float` (angle) | `0` | min `0`, max `3600` | — |
| `map` | Height Map | `float` (choice) | `1` | Options: `0` = Alpha, `1` = Luminance | — |
| `mask` | Mask To Layer | `bool` (switch) | `true` | — | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Stacked | — |
| `alight` | Layout | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## Ribbon (`absent.ribbon`)

Draws a twisting ribbon of changing width across the opaque parts of the layer; animate Phase to make it flow, or punch it out of the layer.

- **XML `id`**: `absent.ribbon`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amplitude` | Magnitude | `float` (float) | `0.2` | min `0`, max `1` | — |
| `waves` | Frequency | `float` (float) | `3` | min `0.1`, max `20` | — |
| `width` | Width | `float` (float) | `0.2` | min `0`, max `5` | — |
| `phase` | Phase | `float` (float) | `0` | min `0`, max `1000` | — |
| `shift` | Offset | `float` (float) | `0` | min `-1`, max `1` | — |
| `color` | Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `punch` | Punch Out | `bool` (switch) | `false` | — | — |
| `soften` | Smoothing | `float` (float) | `0.01` | min `0`, max `1` | — |
| `tint` | Tint | `color` (color) | `#ff88ccff` | `#AARRGGBB` | — |
| `tintAmount` | Tint Color | `float` (float) | `0` | min `0`, max `1` | — |
| `tilt` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `legacy` | Legacy Coordinates | `bool` (switch) | `false` | — | internal/hidden |

## Lens Flare (`absent.lensflare`)

A bright light with a star, a halo and rings of reflections, laid over the picture.

- **XML `id`**: `absent.lensflare`
- **Aliases**: Light Flare

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.75,0.25` | `x,y` | — |
| `radius` | Radius | `float` (float) | `1` | min `0`, max `5` | — |
| `brightness` | Brightness | `float` (float) | `3` | min `0`, max `10` | — |
| `shine` | Shine | `float` (float) | `-0.8` | min `-1`, max `1` | shown when `style` in [1] |
| `color` | Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `points` | Points | `float` (float) | `6` | min `0`, max `24` | shown when `style` in [1] |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | shown when `style` in [1] |
| `blendMode` | Blending Mode | `float` (choice) | `2` | Options: `0` = Normal, `1` = Multiply, `2` = Screen | shown when `style` in [1] |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |
| `importProfile` | Import Profile | `bool` (switch) | `false` | — | shown when `importProfile` in [2] |

## Scanlines (`absent.scanlines`)

Adds horizontal scanlines for a CRT monitor effect with optional vertical rolling.

- **XML `id`**: `absent.scanlines`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `spacing` | Line Spacing | `float` (float) | `6.0` | min `2.0`, max `20.0` | — |
| `darkness` | Darkness | `float` (float) | `0.4` | min `0.0`, max `1.0` | — |
| `roll_speed` | Roll Speed | `float` (float) | `0.3` | min `0.0`, max `2.0` | — |

## Stripes (`absent.stripes`)

Draws a pattern of stripes over the opaque parts of the layer, or punches the stripes out of it.

- **XML `id`**: `absent.stripes`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `10` | min `0.5`, max `200` | — |
| `width` | Width | `float` (float) | `0.5` | min `0`, max `1` | — |
| `angle` | Angle | `float` (angle) | `45` | min `-3600`, max `3600` | — |
| `phase` | Phase | `float` (float) | `0` | min `0`, max `1000` | — |
| `color` | Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `punch` | Punch Out | `bool` (switch) | `false` | — | — |
| `smoothing` | Smoothing | `float` (float) | `0.01` | min `0`, max `0.5` | — |
| `screenSpace` | Screen Space | `bool` (switch) | `false` | — | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Voronoi Cells (`absent.voronoicells`)

Fills the opaque parts of the layer with a pattern of cells around randomly placed points.

- **XML `id`**: `absent.voronoicells`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `cellScale` | Scale | `float` (float) | `1` | min `0.01`, max `100` | — |
| `phase` | Phase | `float` (float) | `0` | min `-99`, max `99` | — |
| `lineWidth` | Line Width | `float` (float) | `0` | min `0`, max `1` | — |
| `color1` | Color 1 | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `lineColor` | Line Color | `color` (color) | `#ff0000ff` | `#AARRGGBB` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |

## Star (`absent.star`)

Draws one glowing star on the layer.

- **XML `id`**: `absent.star`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `position` | Position | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `radius` | Radius | `float` (float) | `0.3` | min `0`, max `2.5` | — |
| `brightness` | Brightness | `float` (float) | `3` | min `0`, max `5` | — |
| `shine` | Shine | `float` (float) | `-0.1` | min `-1`, max `1` | — |
| `color` | Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `points` | Points | `float` (float) | `5` | min `2`, max `16` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `blend` | Blending Mode | `float` (choice) | `2` | Options: `0` = Normal, `1` = Multiply, `2` = Screen, `3` = Overlay, `4` = Soft Light, `5` = Hard Light, `6` = Add, `7` = Darken, `8` = Lighten, `9` = Difference, `10` = Color Dodge, `11` = Color Burn | — |
| `edgeStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `edgeStyle` in [2] |

## Checker (`absent.checker`)

Draws a checkerboard over the opaque parts of the layer, or punches the checkers out of it.

- **XML `id`**: `absent.checker`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `cells` | Count | `float` (float) | `10` | min `0.5`, max `200` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `color` | Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `punch` | Punch Out | `bool` (switch) | `false` | — | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `screenSpace` | Screen Space | `bool` (switch) | `false` | — | — |

## Grid (`absent.grid`)

Draws grid lines over the opaque parts of the layer, or cuts them out of it.

- **XML `id`**: `absent.grid`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `count` | Count | `float` (float) | `10` | min `0.5`, max `200` | shown when `style` in [0] |
| `spacing` | Spacing | `float` (float) | `0.1` | min `0`, max `1` | shown when `style` in [1] |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `width` | Width | `float` (float) | `0.1` | min `0`, max `1` | — |
| `color` | Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `punch` | Punch Out | `bool` (switch) | `false` | — | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `origin` | Origin | `float` (choice) | `0` | Options: `0` = Center, `1` = Layer Corner, `2` = Screen Corner | — |
| `smoothing` | Smoothing | `float` (float) | `0.05` | min `0`, max `0.5` | shown when `style` in [1] |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## Dots (`absent.dots`)

Draws a random but even pattern of soft dots over the layer, or uses the layer only as a mask for the dots.

- **XML `id`**: `absent.dots`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `zoom` | Scale | `float` (float) | `1` | min `0.01`, max `100` | — |
| `phase` | Phase | `float` (float) | `0` | min `-99`, max `99` | — |
| `dotRadius` | Radius | `float` (float) | `0.2` | min `0`, max `2` | — |
| `feather` | Feather | `float` (float) | `0.1` | min `0`, max `1` | — |
| `color1` | Color 1 | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `density` | Density | `float` (float) | `12` | min `1`, max `13` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `fill` | Fill | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `blend` | Blending Mode | `float` (choice) | `0` | Options: `0` = Normal, `1` = Multiply, `2` = Screen | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `slack` | Slack | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## Radial Rays (`absent.radialrays`)

Paints solid sunburst rays from a point over the opaque parts of the layer.

- **XML `id`**: `absent.radialrays`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Position | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `count` | Count | `float` (float) | `5` | min `1`, max `200` | — |
| `width` | Width | `float` (float) | `0.5` | min `0`, max `1` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `color` | Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `alight` | Layout | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## Lightning (`absent.lightning`)

Draws a forked bolt of lightning between two points on the layer.

- **XML `id`**: `absent.lightning`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `from` | Start | `vec2` (point) | `0.5,0.05` | `x,y` | — |
| `to` | End | `vec2` (point) | `0.5,0.95` | `x,y` | — |
| `width` | Width | `float` (float) | `4` | min `0.5`, max `50` | — |
| `jag` | Detail | `float` (float) | `0.15` | min `0`, max `1` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-1000`, max `1000` | — |
| `glow` | Glow | `float` (float) | `1` | min `0`, max `4` | — |
| `color` | Color | `color` (color) | `#ff80a0ff` | `#AARRGGBB` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |

## Energy Beam (`absent.energybeam`)

Draws a glowing beam of light with a bright core and a soft halo between two points, and can wiggle and grow along its length.

- **XML `id`**: `absent.energybeam`
- **Since**: `4.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `from` | Start | `vec2` (point) | `-150,100` | `x,y` | — |
| `to` | End | `vec2` (point) | `150,-100` | `x,y` | — |
| `color` | Glow color | `color` (color) | `#ff4da6ff` | `#AARRGGBB` | — |
| `haloColor` | Halo color | `color` (color) | `#ff2b5cff` | `#AARRGGBB` | — |
| `width` | Width | `float` (float) | `6` | min `0.5`, max `100` | — |
| `glow` | Glow | `float` (float) | `1.2` | min `0`, max `4` | — |
| `halo` | Halo | `float` (float) | `0.5` | min `0`, max `4` | — |
| `haloWidth` | Halo width | `float` (float) | `40` | min `1`, max `400` | — |
| `progress` | Progress | `float` (float) | `1` | min `0`, max `1` | — |
| `span` | Length | `float` (float) | `1` | min `0`, max `1` | — |
| `wiggle` | Wiggle | `float` (float) | `0.3` | min `0`, max `2` | — |
| `frequency` | Frequency | `float` (float) | `6` | min `0.1`, max `100` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-1000`, max `1000` | — |
| `opacity` | Opacity | `float` (float) | `1` | min `0`, max `1` | — |
| `dim` | Dim background | `float` (float) | `0.4` | min `0`, max `1` | — |
| `blend` | Blend | `float` (choice) | `0` | Options: `0` = Add, `1` = Screen, `2` = Normal | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [2] |

## Iridescence (`absent.iridescence`)

Covers the opaque parts of the layer with a flowing rainbow sheen, like oil on water or a soap bubble.

- **XML `id`**: `absent.iridescence`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-50`, max `50` | — |
| `shift` | Hue Shift | `float` (float) | `0` | min `-10`, max `10` | — |
| `saturation` | Saturation | `float` (float) | `0.6` | min `0`, max `1`, percent | — |
| `alpha` | Alpha | `float` (float) | `0.8` | min `0`, max `1`, percent | — |
| `blend` | Blending Mode | `float` (choice) | `0` | Options: `0` = Normal, `1` = Multiply, `2` = Screen, `3` = Overlay, `4` = Soft Light, `5` = Hard Light, `6` = Add, `7` = Darken, `8` = Lighten, `9` = Difference, `10` = Color Dodge, `11` = Color Burn | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |

## Starfield (`absent.starfield`)

Fills the opaque parts of the layer with a deep field of stars. Offset moves through the field, with nearby stars moving farther than distant stars.

- **XML `id`**: `absent.starfield`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `scale` | Scale | `float` (float) | `0.3` | min `0.01`, max `9` | — |
| `brightness` | Brightness | `float` (float) | `0.015` | min `0.001`, max `3` | — |
| `darkMatter` | Dark Matter | `float` (float) | `0.3` | min `0.001`, max `2` | — |

## Simple Starfield (`absent.simplestarfield`)

Scatters small stars in layers of depth over the opaque parts of the layer. Position moves the field with parallax, Depth flies through it, Scale zooms it, Size and Feather shape each star and Amount sets how many there are.

- **XML `id`**: `absent.simplestarfield`
- **Since**: `4.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `position` | Position | `vec2` (point) | `0,0` | `x,y` | — |
| `depth` | Depth | `float` (float) | `0` | min `-100000`, max `100000` | — |
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `starSize` | Size | `float` (float) | `0.5` | min `0`, max `5` | — |
| `feather` | Feather | `float` (float) | `0` | min `0`, max `20` | — |
| `color` | Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `amount` | Amount | `float` (float) | `25` | min `0`, max `100` | — |
| `brightness` | Brightness | `float` (float) | `1` | min `0`, max `5` | — |
| `blend` | Blending Mode | `float` (choice) | `2` | Options: `0` = Normal, `1` = Add, `2` = Screen, `3` = Multiply | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Blocky, `2` = Round | — |

## Particles (`absent.particles`)

Sends particles flying out of the layer: snow, sparks, confetti, bubbles, dust, hearts, stars, petals or small copies of the layer itself, moved by gravity, wind and swirl. Start from a preset, then change the emitter, the amount and the forces. On Beats sends a burst on every beat: select your music, open its menu and tap Mark Beats first.

- **XML `id`**: `absent.particles`
- **Since**: `4.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `kind` | Particle | `float` (choice) | `0` | Options: `0` = Snow, `1` = Sparks, `2` = Confetti, `3` = Bubbles, `4` = Dust, `5` = Hearts, `6` = Stars, `7` = Petals, `8` = Layer | — |
| `emitter` | Emitter | `float` (choice) | `1` | Options: `0` = Point, `1` = Line, `2` = Area, `3` = Outline | — |
| `emission` | Emission | `float` (choice) | `0` | Options: `0` = Continuous, `1` = Burst, `2` = On Beats | — |
| `rate` | Rate | `float` (float) | `40` | min `0`, max `500`, unit `/s` | shown when `emission` in [0] |
| `count` | Count | `float` (float) | `100` | min `0`, max `1000` | shown when `emission` in [1, 2] |
| `start` | Burst Time | `float` (float) | `0` | min `0`, max `3600`, clamped to layer duration (s), unit `s` | shown when `emission` in [1] |
| `every` | Repeat Every | `float` (float) | `0` | min `0`, max `60`, unit `s` | shown when `emission` in [1] |
| `beats` | Beats | `float` (choice) | `0` | Options: `0` = Every Beat, `1` = Every 2nd Beat, `2` = Every 4th Beat | shown when `emission` in [2] |
| `bpm` | BPM | `float` (float) | `120` | min `20`, max `300` | shown when `emission` in [2] |
| `lifetime` | Lifetime | `float` (float) | `10` | min `0.1`, max `30`, unit `s` | — |
| `speed` | Speed | `float` (float) | `30` | min `0`, max `5000` | — |
| `direction` | Direction | `float` (angle) | `90` | min `-3600`, max `3600` | — |
| `spread` | Spread | `float` (angle) | `40` | min `0`, max `360` | — |
| `gravity` | Gravity | `float` (float) | `300` | min `-5000`, max `5000` | — |
| `wind` | Wind | `float` (float) | `0` | min `-5000`, max `5000` | — |
| `swirl` | Swirl | `float` (float) | `18` | min `0`, max `500` | — |
| `size` | Size | `float` (float) | `1` | min `0`, max `10`, percent | — |
| `color` | Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ff8fd3ff` | `#AARRGGBB` | shown when `colorMode` in [1, 2] |
| `tint` | Tint | `float` (float) | `0` | min `0`, max `1`, percent | shown when `kind` in [8] |
| `layer` | Layer | `float` (choice) | `0` | Options: `0` = Under Particles, `1` = Over Particles, `2` = Hidden | — |
| `depth` | Depth | `bool` (switch) | `false` | — | — |
| `zSpeed` | Z Speed | `float` (float) | `0` | min `-5000`, max `5000` | shown when `depth` in [1] |
| `zSpread` | Z Spread | `float` (float) | `0` | min `0`, max `5000` | shown when `depth` in [1] |
| `perspective` | Perspective | `float` (float) | `1` | min `0`, max `10` | shown when `depth` in [1] |
| `more` | More Settings | `bool` (switch) | `false` | — | — |
| `emitterSize` | Emitter Size | `float` (float) | `1` | min `0`, max `10`, percent | shown when `more` in [1] |
| `position` | Emitter Position | `vec2` (point) | `0,0` | `x,y` | shown when `more` in [1] |
| `prewarm` | Start Full | `bool` (switch) | `true` | — | shown when `more` in [1] |
| `lifeVariation` | Lifetime Variation | `float` (float) | `0.2` | min `0`, max `1`, percent | shown when `more` in [1] |
| `speedVariation` | Speed Variation | `float` (float) | `0.5` | min `0`, max `1`, percent | shown when `more` in [1] |
| `drag` | Air Resistance | `float` (float) | `1.2` | min `0`, max `20` | shown when `more` in [1] |
| `swirlSpeed` | Swirl Speed | `float` (float) | `0.25` | min `0`, max `10` | shown when `more` in [1] |
| `sizeVariation` | Size Variation | `float` (float) | `0.6` | min `0`, max `1`, percent | shown when `more` in [1] |
| `endSize` | End Size | `float` (float) | `1` | min `0`, max `10`, percent | shown when `more` in [1] |
| `orientation` | Orientation | `float` (choice) | `0` | Options: `0` = Free, `1` = Follow Motion | shown when `more` in [1] |
| `randomRotation` | Random Rotation | `float` (float) | `1` | min `0`, max `1`, percent | shown when `more` in [1] |
| `spin` | Spin | `float` (float) | `0` | min `-3600`, max `3600`, unit `°/s` | shown when `more` in [1] |
| `spinVariation` | Spin Variation | `float` (float) | `0.5` | min `0`, max `1`, percent | shown when `more` in [1] |
| `fadeIn` | Fade In | `float` (float) | `0.05` | min `0`, max `1`, percent | shown when `more` in [1] |
| `fadeOut` | Fade Out | `float` (float) | `0.15` | min `0`, max `1`, percent | shown when `more` in [1] |
| `twinkle` | Twinkle | `float` (float) | `0` | min `0`, max `1`, percent | shown when `more` in [1] |
| `colorMode` | Color Mode | `float` (choice) | `0` | Options: `0` = Single Color, `1` = Random Mix, `2` = Over Lifetime | shown when `more` in [1] |
| `colorVariation` | Color Variation | `float` (float) | `0` | min `0`, max `1`, percent | shown when `more` in [1] |
| `blend` | Blending | `float` (choice) | `0` | Options: `0` = Normal, `1` = Add, `2` = Screen | shown when `more` in [1] |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `9999` | shown when `more` in [1] |

**Built-in Presets**:
- **Snow**: `kind=0`
- **Sparks**: `kind=1`, `emitter=0`, `rate=150`, `lifetime=1`, `lifeVariation=0.5`, `speed=950`, `speedVariation=0.6`, `direction=-90`, `spread=80`, `gravity=1400`, `size=1.2`, `drag=0.8`, `swirl=0`, `sizeVariation=0.5`, `endSize=0.2`, `orientation=1`, `colorMode=2`, `color=#fff6c8`, `color2=#ff5a14`, `blend=1`, `fadeIn=0`, `fadeOut=0.3`, `twinkle=0.25`
- **Confetti**: `kind=2`, `emission=1`, `count=220`, `lifetime=5`, `lifeVariation=0.3`, `speed=3000`, `size=1.3`, `speedVariation=0.45`, `direction=-90`, `spread=50`, `gravity=900`, `drag=2.4`, `swirl=30`, `swirlSpeed=1.2`, `sizeVariation=0.4`, `spin=400`, `spinVariation=1`, `color=#ff4f7b`, `colorVariation=1`, `fadeIn=0`, `emitterSize=0.8`
- **Bubbles**: `kind=3`, `rate=6`, `lifetime=11`, `speed=80`, `speedVariation=0.4`, `direction=-90`, `spread=20`, `gravity=-120`, `drag=0.6`, `swirl=30`, `swirlSpeed=0.3`, `color=#cfefff`, `randomRotation=0`, `fadeOut=0.1`
- **Dust**: `kind=4`, `emitter=2`, `rate=40`, `size=1.2`, `lifetime=5`, `lifeVariation=0.4`, `speed=12`, `speedVariation=1`, `direction=-90`, `spread=360`, `gravity=-8`, `drag=0.5`, `swirl=40`, `swirlSpeed=0.12`, `sizeVariation=0.7`, `color=#ffe6b0`, `fadeIn=0.3`, `fadeOut=0.35`, `twinkle=0.5`, `blend=1`
- **Hearts**: `kind=5`, `rate=4`, `lifetime=6`, `speed=150`, `speedVariation=0.3`, `direction=-90`, `spread=25`, `gravity=-60`, `drag=0.4`, `swirl=30`, `swirlSpeed=0.4`, `size=1.2`, `sizeVariation=0.5`, `randomRotation=0.15`, `color=#ff4d8b`, `colorVariation=0.06`, `fadeOut=0.35`
- **Twinkle**: `kind=6`, `emitter=2`, `rate=8`, `lifetime=3`, `lifeVariation=0.4`, `speed=10`, `spread=360`, `gravity=0`, `drag=0`, `swirl=0`, `size=0.8`, `spin=40`, `spinVariation=1`, `color=#ffe27a`, `fadeIn=0.3`, `fadeOut=0.4`, `twinkle=0.7`, `blend=1`
- **Petals**: `kind=7`, `rate=10`, `lifetime=11`, `speed=40`, `direction=100`, `spread=30`, `gravity=250`, `wind=80`, `drag=1.2`, `swirl=40`, `swirlSpeed=0.35`, `sizeVariation=0.4`, `spin=90`, `spinVariation=1`, `color=#ffb7c9`, `colorVariation=0.04`, `emitterSize=2`
- **Layer Fountain**: `kind=8`, `emitter=0`, `rate=10`, `lifetime=2.5`, `lifeVariation=0.3`, `speed=650`, `speedVariation=0.35`, `direction=-90`, `spread=50`, `gravity=900`, `drag=0.3`, `swirl=0`, `size=0.3`, `sizeVariation=0.4`, `spin=160`, `spinVariation=1`, `randomRotation=0.25`, `fadeIn=0`, `fadeOut=0.3`
- **Beat Confetti**: `kind=2`, `emission=2`, `count=50`, `lifetime=3`, `speed=2600`, `size=1.3`, `speedVariation=0.45`, `direction=-90`, `spread=40`, `gravity=900`, `drag=2.4`, `swirl=30`, `swirlSpeed=1.2`, `spin=400`, `spinVariation=1`, `color=#ff4f7b`, `colorVariation=1`, `fadeIn=0`, `fadeOut=0.2`, `prewarm=False`

## Film Grain (`absent.filmgrain`)

Animated monochrome film grain with adjustable amount, grain size, and animation speed.

- **XML `id`**: `absent.filmgrain`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Amount | `float` (float) | `0.5` | min `0.0`, max `1.0` | — |
| `grainSize` | Grain Size | `float` (float) | `4.0` | min `1.0`, max `8.0` | — |
| `speed` | Speed | `float` (float) | `1.0` | min `0.0`, max `5.0` | — |

## Grunge (`absent.grunge`)

Distresses the layer with grain, dirt blotches, burnt edges and a dusty color tint.

- **XML `id`**: `absent.grunge`
- **Since**: `4.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `1` | min `0`, max `1` | — |
| `grain` | Grain | `float` (float) | `0.6` | min `0`, max `1` | — |
| `blotches` | Dirt | `float` (float) | `0.6` | min `0`, max `1` | — |
| `scale` | Dirt size | `float` (float) | `60` | min `4`, max `1000` | — |
| `burn` | Burnt edges | `float` (float) | `0.6` | min `0`, max `1` | — |
| `color` | Tint color | `color` (color) | `#ffa8683a` | `#AARRGGBB` | — |
| `tint` | Tint | `float` (float) | `0.15` | min `0`, max `1` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `100` | — |
| `legacy` | Legacy Coordinates | `bool` (switch) | `false` | — | internal/hidden |
| `t1active` | Texture | `bool` (switch) | `false` | — | internal/hidden |
| `t1region` | Edges | `float` (float) | `3` | min `0`, max `3` | internal/hidden |
| `t1grain` | Grain | `float` (float) | `1` | min `0`, max `12` | internal/hidden |
| `t1scale` | Texture Scale | `float` (float) | `1` | min `0.01`, max `100` | internal/hidden |
| `t1angle` | Texture Angle | `float` (angle) | `0` | min `-3600`, max `3600` | internal/hidden |
| `t1alpha` | Opacity | `float` (float) | `1` | min `0`, max `1` | internal/hidden |
| `t1color` | Texture Color | `color` (color) | `#ff000000` | `#AARRGGBB` | internal/hidden |
| `t1burn` | Burnt edges | `float` (float) | `0` | min `-1`, max `1` | internal/hidden |
| `t1blendMode` | Blending Mode | `float` (float) | `0` | min `0`, max `2` | internal/hidden |
| `t2active` | Texture | `bool` (switch) | `false` | — | internal/hidden |
| `t2region` | Edges | `float` (float) | `3` | min `0`, max `3` | internal/hidden |
| `t2grain` | Grain | `float` (float) | `1` | min `0`, max `12` | internal/hidden |
| `t2scale` | Texture Scale | `float` (float) | `1` | min `0.01`, max `100` | internal/hidden |
| `t2angle` | Texture Angle | `float` (angle) | `0` | min `-3600`, max `3600` | internal/hidden |
| `t2alpha` | Opacity | `float` (float) | `1` | min `0`, max `1` | internal/hidden |
| `t2color` | Texture Color | `color` (color) | `#ff000000` | `#AARRGGBB` | internal/hidden |
| `t2burn` | Burnt edges | `float` (float) | `0` | min `-1`, max `1` | internal/hidden |
| `t2blendMode` | Blending Mode | `float` (float) | `0` | min `0`, max `2` | internal/hidden |

## Turbulence (`absent.turbulence`)

Fills the opaque parts of the layer with smooth fractal noise, for clouds, smoke or a brightness map.

- **XML `id`**: `absent.turbulence`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `parallax` | Parallax | `vec2` (point) | `0,0` | `x,y` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-50`, max `50` | — |
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `intensity` | Intensity | `float` (float) | `1` | min `0.1`, max `1.5` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `color1` | Color 1 | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `blend` | Blending Mode | `float` (choice) | `0` | Options: `0` = Normal, `1` = Multiply, `2` = Screen, `3` = Overlay, `4` = Soft Light, `5` = Hard Light, `6` = Add, `7` = Darken, `8` = Lighten, `9` = Difference, `10` = Color Dodge, `11` = Color Burn | — |
| `bias` | Bias | `float` (float) | `0` | min `-1`, max `1` | — |
| `octaves` | Octaves | `float` (float) | `6` | min `1`, max `9` | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |
| `alight` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## Clouds (`absent.clouds`)

Covers the opaque parts of the layer with a soft cloud pattern, also handy as a noise source.

- **XML `id`**: `absent.clouds`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `parallax` | Parallax | `vec2` (point) | `0,0` | `x,y` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `intensity` | Intensity | `float` (float) | `0.5` | min `0.25`, max `0.75` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `color1` | Color 1 | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `octaves` | Octaves | `float` (float) | `6` | min `1`, max `9` | — |
| `contrast` | Contrast | `float` (float) | `2.6` | min `0.1`, max `10` | — |
| `gain` | Intensity | `float` (float) | `0.5` | min `0`, max `2` | internal/hidden |
| `legacy` | Legacy Coordinates | `bool` (switch) | `false` | — | internal/hidden |

## Fractal Ridges (`absent.fractalridges`)

Fills the opaque parts of the layer with sharp, turbulent ridges of fractal noise.

- **XML `id`**: `absent.fractalridges`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `parallax` | Parallax | `vec2` (point) | `0,0` | `x,y` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-50`, max `50` | — |
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `intensity` | Intensity | `float` (float) | `1` | min `0.1`, max `3` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `color1` | Color 1 | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `octaves` | Octaves | `float` (float) | `6` | min `1`, max `9` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## Block Noise (`absent.blocknoise`)

Flickers random blocks of noise over the layer. Multiply modulates the existing colors; Add adds noise to them. Freeze holds the pattern still.

- **XML `id`**: `absent.blocknoise`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blockSize` | Size | `float` (float) | `20` | min `1`, max `999` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `strength` | Strength | `float` (float) | `0.25` | min `0`, max `1` | — |
| `mono` | Monochrome | `bool` (switch) | `false` | — | — |
| `freeze` | Freeze | `bool` (switch) | `false` | — | — |
| `extremes` | Extremes | `bool` (switch) | `false` | — | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `overshoot` | Overshoot | `float` (float) | `2` | min `0.5`, max `2` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `blending` | Blending Mode | `float` (choice) | `1` | Options: `0` = Add, `1` = Multiply | — |

## Noise (`absent.noise`)

Covers the layer with fine grain, one grain per pixel, that changes every frame. Monochrome makes the grain grey, Extremes makes every grain fully light or dark, and Freeze holds the pattern still.

- **XML `id`**: `absent.noise`
- **Since**: `4.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Strength | `float` (float) | `0.25` | min `0`, max `1` | — |
| `mono` | Monochrome | `bool` (switch) | `false` | — | — |
| `freeze` | Freeze | `bool` (switch) | `false` | — | — |
| `extremes` | Extremes | `bool` (switch) | `false` | — | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `overshoot` | Overshoot | `float` (float) | `2` | min `0.5`, max `2` | — |

## Static (`absent.static`)

Flickering gray noise, like a television with no signal.

- **XML `id`**: `absent.static`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Amount | `float` (float) | `0.4` | min `0`, max `1` | — |
| `grain` | Size | `float` (float) | `2` | min `0.5`, max `50` | — |

## Audio Spectrum (`absent.audiospectrum`)

Draws bars, a line or a ring that move with the sound of the project, from bass on the left to treble on the right. Choose which sound it follows, how many bars there are and how fast they fall. Without sound the bars rest.

- **XML `id`**: `absent.audiospectrum`
- **Aliases**: Visualizer, Audio Visualizer, Equalizer Bars, Music Bars
- **Since**: `6.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `audioSource` | Sound | `string` (text) | `''` | — | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Bars, `1` = Mirrored Bars, `2` = Line, `3` = Ring | — |
| `count` | Bars | `float` (float) | `32` | min `4`, max `96` | — |
| `height` | Height | `float` (float) | `0.8` | min `0`, max `3`, percent | — |
| `rest` | Resting Height | `float` (float) | `0.02` | min `0`, max `1`, percent | — |
| `gap` | Gap | `float` (float) | `0.3` | min `0`, max `0.95`, percent | — |
| `roundness` | Roundness | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `radius` | Ring Size | `float` (float) | `0.5` | min `0.05`, max `1`, percent | shown when `style` in [3] |
| `sensitivity` | Sensitivity | `float` (float) | `1` | min `0`, max `5`, percent | — |
| `smoothing` | Smoothing | `float` (float) | `80` | min `0`, max `1000`, unit `ms` | — |
| `color1` | Color | `color` (color) | `#ff4dd2ff` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ffff4dd2` | `#AARRGGBB` | — |
| `across` | Color Across | `bool` (switch) | `false` | — | — |
| `keep` | Show Layer | `bool` (switch) | `false` | — | — |

## Metaballs (`absent.metaballs`)

Soft blobs float around and melt into each other. They use two colours with soft light, or show the layer itself inside the blobs. Everything outside the blobs is transparent.

- **XML `id`**: `absent.metaballs`
- **Aliases**: Blobs, Lava Lamp, Gooey
- **Since**: `6.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `6` | min `1`, max `16` | — |
| `radius` | Size | `float` (float) | `0.16` | min `0.03`, max `0.5` | — |
| `speed` | Speed | `float` (float) | `1` | min `0`, max `5` | — |
| `goo` | Smoothness | `float` (float) | `0.5` | min `0`, max `1` | — |
| `color1` | Color 1 | `color` (color) | `#ffff4f8b` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ff4f7bff` | `#AARRGGBB` | — |
| `useLayer` | Use Layer As Color | `bool` (switch) | `false` | — | — |
| `light` | Light | `float` (float) | `0.6` | min `0`, max `1` | — |

## Volumetric Clouds (`absent.volumetricclouds`)

Renders 3D raymarched volumetric clouds with directional sunlight, sky scattering, wind motion and adjustable quality and resolution for smooth real-time playback.

- **XML `id`**: `absent.volumetricclouds`
- **Since**: `5.6.3`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `coverage` | Coverage | `float` (float) | `0.55` | min `0`, max `1`, percent | — |
| `density` | Density | `float` (float) | `1.2` | min `0`, max `4` | — |
| `height` | Cloud Height | `float` (float) | `1.2` | min `0.3`, max `6` | — |
| `thickness` | Thickness | `float` (float) | `1.6` | min `0.2`, max `5` | — |
| `scale` | Scale | `float` (float) | `1` | min `0.1`, max `10` | — |
| `wind` | Wind | `vec2` (point) | `0.25,0.08` | `x,y` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-1000`, max `1000` | — |
| `camera` | Camera XY | `vec2` (point) | `0,0` | `x,y` | — |
| `cameraZ` | Camera Depth | `float` (float) | `0` | min `-10000`, max `10000` | — |
| `cameraTilt` | Camera Tilt | `float` (angle) | `30` | min `-80`, max `80` | — |
| `cameraYaw` | Camera Yaw | `float` (angle) | `0` | min `-180`, max `180` | — |
| `sunAngle` | Sun Angle | `float` (angle) | `30` | min `-180`, max `180` | — |
| `sunElevation` | Sun Elevation | `float` (angle) | `28` | min `2`, max `85` | — |
| `sunColor` | Sun Color | `color` (color) | `#fffff3d6` | `#AARRGGBB` | — |
| `lightColor` | Light Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `shadowColor` | Shadow Color | `color` (color) | `#ff556b8c` | `#AARRGGBB` | — |
| `skyTop` | Sky Top | `color` (color) | `#ff2457a6` | `#AARRGGBB` | — |
| `skyHorizon` | Sky Horizon | `color` (color) | `#ffa8cdf0` | `#AARRGGBB` | — |
| `sky` | Show Sky | `bool` (switch) | `true` | — | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `1000` | — |
| `quality` | Quality | `float` (choice) | `1` | Options: `0` = Low, `1` = Medium, `2` = High, `3` = Ultra | — |
| `resolution` | Resolution | `float` (choice) | `1` | Options: `0` = Full, `1` = Half, `2` = Quarter | — |
