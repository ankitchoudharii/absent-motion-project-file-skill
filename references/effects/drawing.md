# Drawing & Edge Effects (24)

Category ID: `drawing`

All effects use `<effect id="absent.<key>" hidden="false">` with `<property name="<param_id>" type="<xml_type>" value="..." />` (or `<kf>` children).

## Cartoon (`absent.cartoon`)

Flattens the colors into a few bands and draws outlines where the picture changes sharply. Strength sets how many edges get an outline.

- **XML `id`**: `absent.cartoon`
- **Since**: `5.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `20` | min `0`, max `100` | — |
| `color` | Outline Color | `color` (color) | `#ff000000` | `#AARRGGBB` | — |

## Glow (`absent.glow`)

A halo in one color around the outside of the layer's shape. Hardness turns it from a soft fade into a solid outline.

- **XML `id`**: `absent.glow`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `radius` | Radius | `float` (float) | `100` | min `0`, max `400` | — |
| `alpha` | Alpha | `float` (float) | `0.75` | min `0`, max `1`, percent | — |
| `hardness` | Hardness | `float` (float) | `0.5` | min `0`, max `1` | — |
| `color` | Color | `color` (color) | `#ffffffaa` | `#AARRGGBB` | — |
| `blendMode` | Blending Mode | `float` (choice) | `2` | Options: `0` = Normal, `1` = Multiply, `2` = Screen | — |
| `spread` | Spread | `float` (choice) | `0` | Options: `0` = Standard, `1` = Full | — |

## Outline (`absent.outline`)

Draws a solid outline of Color around the outside of the layer's shape, Width pixels wide.

- **XML `id`**: `absent.outline`
- **Since**: `5.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `radius` | Width | `float` (float) | `5` | min `0`, max `400`, pixels | — |
| `color` | Color | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Outline, `1` = Fill, `2` = Bands | shown when `style` in [1, 2] |
| `rawRadius` | Raw Radius | `float` (float) | `-1` | min `-1`, max `400` | shown when `style` in [3] |

## Inner Glow (`absent.innerglow`)

Adds a glow along the inside edges of the opaque parts of the layer.

- **XML `id`**: `absent.innerglow`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Size | `float` (float) | `30` | min `0`, max `300` | — |
| `intensity` | Intensity | `float` (float) | `1` | min `0`, max `4` | — |
| `color` | Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `blend` | Blend | `float` (choice) | `0` | Options: `0` = Screen, `1` = Normal | — |
| `opacity` | Opacity | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `corners` | Corners | `float` (choice) | `0` | Options: `0` = Round, `1` = Square | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## Edge Glow (`absent.edgeglow`)

Finds the edges in the layer and makes them glow like neon over a darkened picture.

- **XML `id`**: `absent.edgeglow`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `threshold` | Threshold | `float` (float) | `0.1` | min `0`, max `1` | — |
| `blur` | Blur | `float` (float) | `12` | min `0`, max `300` | shown when `style` in [0] |
| `smoothing` | Smoothing | `float` (float) | `5` | min `0`, max `100` | shown when `style` in [1] |
| `spread` | Spread | `float` (float) | `1.5` | min `0`, max `10` | — |
| `edges` | Edge Strength | `float` (float) | `1.0` | min `0`, max `10` | shown when `style` in [0] |
| `strength` | Strength | `float` (float) | `0.1` | min `0`, max `10` | shown when `style` in [1] |
| `color` | Color | `color` (color) | `#ffff3cf0` | `#AARRGGBB` | — |
| `own` | Picture Color | `float` (float) | `0.0` | min `0`, max `1` | shown when `style` in [0] |
| `blend` | Blend | `float` (float) | `0` | min `0`, max `2`, percent | — |
| `invert` | Invert | `bool` (switch) | `false` | — | — |
| `tint` | Tint | `float` (float) | `0.0` | min `0`, max `1` | — |
| `tintColor` | Tint Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `gamma` | Gamma | `float` (float) | `1.0` | min `0.1`, max `10` | — |
| `brightness` | Brightness | `float` (float) | `0.0` | min `-1`, max `1` | — |
| `mask` | Mask To Layer | `bool` (switch) | `false` | — | shown when `style` in [0] |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |
| `hardEdges` | Hard Edge Mix | `float` (float) | `0` | min `0`, max `1`, percent | shown when `style` in [1] |

## Contour Lines (`absent.contourlines`)

Draws outline rings around the opaque parts of the layer, for stacked sticker or neon outlines.

- **XML `id`**: `absent.contourlines`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `color` | Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `blur` | Outset | `float` (float) | `20` | min `1`, max `300` | — |
| `width` | Width | `float` (float) | `3` | min `0`, max `100` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `fill` | Fill | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `count` | Count | `float` (float) | `1` | min `1`, max `10` | — |
| `phase` | Phase | `float` (float) | `0` | min `-999`, max `999` | — |
| `spread` | Spread | `float` (choice) | `0` | Options: `0` = Blur, `1` = Distance | — |
| `offset` | Offset | `float` (float) | `0` | min `0`, max `2000` | shown when `spread` in [1] |

## Contour Gradient (`absent.contourgradient`)

Paints a two-color gradient outwards from the edges of the opaque parts of the layer, like a soft colored halo.

- **XML `id`**: `absent.contourgradient`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `color1` | Color 1 | `color` (color) | `#ffff3c6e` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ff3cc8ff` | `#AARRGGBB` | — |
| `blur` | Width | `float` (float) | `25` | min `1`, max `300` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `fill` | Fill | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `fade` | Fade | `bool` (switch) | `false` | — | — |
| `spread` | Spread | `float` (choice) | `0` | Options: `0` = Blur, `1` = Distance | — |
| `offset` | Offset | `float` (float) | `0` | min `0`, max `2000` | shown when `spread` in [1] |

## Electric Edges (`absent.electricedges`)

Draws a crackling, glowing outline around the layer. Thickness widens it into a glowing band, each Seed value gives a different pattern so an animated Seed crackles on every frame, and Evolution makes it flow. Optional contour lines inside.

- **XML `id`**: `absent.electricedges`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Distance | `float` (float) | `30` | min `0`, max `300`, pixels | — |
| `thickness` | Thickness | `float` (float) | `0.8` | min `0`, max `1` | — |
| `detail` | Detail | `float` (float) | `2` | min `0`, max `20` | — |
| `distortion` | Distortion | `float` (float) | `0.5` | min `-1`, max `1` | — |
| `color` | Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `glowColor` | Glow Color | `color` (color) | `#ff3c8cff` | `#AARRGGBB` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `glow` | Glow | `float` (float) | `0.5` | min `0`, max `1`, percent | — |
| `strength` | Strength | `float` (float) | `0.42` | min `0`, max `3` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-999`, max `999` | — |
| `fill` | Fill | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `maskStrength` | Mask Strength | `float` (float) | `0` | min `0`, max `1` | — |
| `maskEvolution` | Mask Evolution | `float` (float) | `0` | min `-50`, max `50` | — |
| `maskScale` | Mask Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `maskSeed` | Mask Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `maskColor` | Mask Color | `color` (color) | `#ffff3cdc` | `#AARRGGBB` | — |
| `contours` | Render Contours | `bool` (switch) | `false` | — | — |
| `count` | Contour Count | `float` (float) | `20` | min `0`, max `200` | — |
| `phase` | Contour Phase | `float` (float) | `0` | min `-999`, max `999` | — |
| `contourAngle` | Contour Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `contourStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Thin Lines | shown when `contours` in [1] |
| `alight` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## Glow Scan (`absent.glowscan`)

Draws a glowing outline where the picture's brightness crosses the Threshold, like a contour scan.

- **XML `id`**: `absent.glowscan`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `threshold` | Threshold | `float` (float) | `0.5` | min `0`, max `1` | shown when `style` in [1] |
| `radius` | Radius | `float` (float) | `0.1` | min `0`, max `1` | shown when `style` in [1] |
| `feather` | Feather | `float` (float) | `2` | min `0`, max `10` | shown when `style` in [1] |
| `smoothing` | Smoothing | `float` (float) | `0.05` | min `0`, max `1` | shown when `style` in [1] |
| `tint` | Color | `color` (color) | `#ff0088ff` | `#AARRGGBB` | shown when `style` in [1] |
| `blend` | Blend | `float` (float) | `0` | min `0`, max `1`, percent | shown when `style` in [1] |
| `fill` | Fill | `float` (float) | `1` | min `0`, max `1`, percent | shown when `style` in [1] |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | shown when `style` in [1] |
| `blur` | Blur | `float` (float) | `20` | min `0`, max `300`, pixels | shown when `style` in [0] |
| `position` | Position | `float` (float) | `0.5` | min `0`, max `1`, percent | shown when `style` in [0] |
| `width` | Width | `float` (float) | `0.2` | min `0`, max `1`, percent | shown when `style` in [0] |
| `softness` | Softness | `float` (float) | `0.1` | min `0`, max `1`, percent | shown when `style` in [0] |
| `intensity` | Intensity | `float` (float) | `1` | min `0`, max `5` | shown when `style` in [0] |
| `color` | Glow Color | `color` (color) | `#ff7fd4ff` | `#AARRGGBB` | shown when `style` in [0] |
| `show` | Show Band Only | `bool` (switch) | `false` | — | shown when `style` in [0] |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Find Edges (`absent.edgedetect`)

Bright lines where the picture changes, dark elsewhere. Ink draws dark lines on white; Color keeps the picture's own colors on the edges.

- **XML `id`**: `absent.edgedetect`
- **Aliases**: Edge Detect

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `2` | min `0`, max `20` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Ink, `2` = Color | — |
| `spacing` | Smoothing | `float` (float) | `1` | min `0`, max `20` | shown when `style` in [1, 2] |
| `threshold` | Threshold | `float` (float) | `0` | min `0`, max `1` | shown when `style` in [1, 2] |
| `invert` | Invert | `bool` (switch) | `false` | — | shown when `style` in [1, 2] |

## Emboss (`absent.emboss`)

Applies an emboss effect using luminance gradients along a specified light angle.

- **XML `id`**: `absent.emboss`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `angle` | Light Angle | `float` (float) | `45.0` | min `0.0`, max `360.0` | — |
| `strength` | Strength | `float` (float) | `1.0` | min `0.0`, max `4.0` | — |

## Smooth Bevel (`absent.smoothbevel`)

Gives the opaque parts of the layer a smooth, rounded bevel lit from one side.

- **XML `id`**: `absent.smoothbevel`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Radius | `float` (float) | `44` | min `0`, max `300` | — |
| `angle` | Light Angle | `float` (angle) | `135` | min `-3600`, max `3600` | shown when `style` in [0] |
| `depth` | Depth | `float` (float) | `1` | min `0`, max `5` | shown when `style` in [0] |
| `intensity` | Intensity | `float` (float) | `0.6` | min `0`, max `1`, percent | shown when `style` in [0] |
| `highlight` | Highlight | `color` (color) | `#ffffffff` | `#AARRGGBB` | shown when `style` in [0] |
| `shadow` | Shadow | `color` (color) | `#ff000000` | `#AARRGGBB` | shown when `style` in [0] |
| `angle_d` | Diffuse Angle | `float` (angle) | `45` | min `-3600`, max `3600` | shown when `style` in [1] |
| `angle_s` | Specular Angle | `float` (angle) | `45` | min `-3600`, max `3600` | shown when `style` in [1] |
| `color_d` | Diffuse Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | shown when `style` in [1] |
| `color_s` | Specular Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | shown when `style` in [1] |
| `intensity_d` | Diffuse Intensity | `float` (float) | `0.5` | min `0`, max `1` | shown when `style` in [1] |
| `intensity_s` | Specular Intensity | `float` (float) | `1` | min `0`, max `1` | shown when `style` in [1] |
| `elevation_d` | Diffuse Elevation | `float` (float) | `0` | min `0`, max `5` | shown when `style` in [1] |
| `elevation_s` | Specular Elevation | `float` (float) | `2.2` | min `0`, max `5` | shown when `style` in [1] |
| `spec` | Specular Coefficient | `float` (float) | `35` | min `1`, max `50` | shown when `style` in [1] |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Roughen Edges (`absent.roughenedges`)

Eats into the edges of the opaque parts with noise, for a torn, worn or burnt outline.

- **XML `id`**: `absent.roughenedges`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.2` | min `0`, max `2.5` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-50`, max `50` | — |
| `detail` | Detail | `float` (float) | `1` | min `0.01`, max `50` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `octaves` | Octaves | `float` (float) | `6` | min `1`, max `9` | — |
| `blur` | Border | `float` (float) | `12` | min `0`, max `300` | — |
| `inside` | Keep the inside | `float` (float) | `1` | min `0`, max `1` | — |

## Halftone Dots (`absent.halftone`)

Printed dots that grow where the picture is dark.

- **XML `id`**: `absent.halftone`
- **Aliases**: Halftone

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `cell` | Size | `float` (float) | `10` | min `2`, max `200` | — |
| `angle` | Angle | `float` (angle) | `45` | min `-360`, max `360` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Two Color, `2` = Standard | — |
| `colored` | Color Dots | `bool` (switch) | `true` | — | shown when `style` in [0] |
| `ink` | Dot Color | `color` (color) | `#ff103152` | `#AARRGGBB` | shown when `style` in [1, 2] |
| `paper` | Paper Color | `color` (color) | `#fffcecda` | `#AARRGGBB` | shown when `style` in [1, 2] |
| `strength` | Strength | `float` (float) | `0.5` | min `0`, max `1`, percent | shown when `style` in [1, 2] |
| `phase` | Phase | `float` (float) | `0.5` | min `-1000`, max `1000` | shown when `style` in [1, 2] |
| `edgeStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `edgeStyle` in [2] |

## Newsprint (`absent.newsprint`)

Prints the picture like an old newspaper: ink dots on paper, bigger where it is dark. Switch to CMYK for four-colour print. Bleed makes the ink edges uneven, Grain adds paper fibres.

- **XML `id`**: `absent.newsprint`
- **Aliases**: Newspaper, Old Print
- **Since**: `6.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `cell` | Dot Size | `float` (float) | `8` | min `3`, max `60` | — |
| `angle` | Angle | `float` (angle) | `45` | min `-360`, max `360` | — |
| `mode` | Ink | `float` (choice) | `0` | Options: `0` = Black and White, `1` = CMYK | — |
| `contrast` | Contrast | `float` (float) | `1.2` | min `0.2`, max `3` | — |
| `paper` | Paper Color | `color` (color) | `#fff0e6cc` | `#AARRGGBB` | — |
| `bleed` | Ink Bleed | `float` (float) | `0.35` | min `0`, max `1` | — |
| `grain` | Paper Grain | `float` (float) | `0.4` | min `0`, max `1` | — |

## Halftone Lines (`absent.halftonelines`)

Redraws the layer as printed lines that get thicker in dark areas and thinner in light ones.

- **XML `id`**: `absent.halftonelines`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Amount | `float` (float) | `100` | min `0`, max `500` | — |
| `strength` | Strength | `float` (float) | `0.5` | min `0`, max `1` | — |
| `angle` | Angle | `float` (angle) | `45` | min `0`, max `3600` | — |
| `phase` | Phase | `float` (float) | `0` | min `-1000`, max `1000` | — |
| `color1` | Color 1 | `color` (color) | `#ff113355` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ffffeedd` | `#AARRGGBB` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |
| `edgeStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `edgeStyle` in [2] |

## CMYK Halftone Dots (`absent.cmykhalftone`)

Redraws the layer like a magazine print: cyan, magenta, yellow and black dots on four rotated screens.

- **XML `id`**: `absent.cmykhalftone`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Amount | `float` (float) | `100` | min `0`, max `500` | — |
| `strength` | Strength | `float` (float) | `0.5` | min `0`, max `1` | — |
| `black` | Black | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `angle` | Angle | `float` (angle) | `45` | min `0`, max `3600` | — |
| `phase` | Phase | `float` (float) | `0.5` | min `-1000`, max `1000` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Hard | — |
| `alight` | Layout | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## ASCII (`absent.ascii`)

Turns the layer into text art made of letters and symbols: brighter parts get fuller characters. Size sets how wide each character is on the layer, so the characters move, turn and scale with it. Color keeps the picture's own colors or uses one color, and Edge Lines draws outlines with | - / and \ characters.

- **XML `id`**: `absent.ascii`
- **Since**: `5.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `cell` | Size | `float` (float) | `12` | min `4`, max `200`, pixels | — |
| `charset` | Characters | `float` (choice) | `0` | Options: `0` = Detailed, `1` = Simple, `2` = Blocks, `3` = Binary, `4` = Custom | — |
| `characters` | Custom | `string` (text) | `' .:-=+*#%@'` | — | shown when `charset` in [4] |
| `colorMode` | Color | `float` (choice) | `0` | Options: `0` = Original, `1` = Single Color | — |
| `textColor` | Text Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | shown when `colorMode` in [1] |
| `backgroundMode` | Background | `float` (choice) | `1` | Options: `0` = None, `1` = Color | — |
| `background` | Background Color | `color` (color) | `#ff000000` | `#AARRGGBB` | shown when `backgroundMode` in [1] |
| `contrast` | Contrast | `float` (float) | `1.2` | min `0`, max `4` | — |
| `brightness` | Brightness | `float` (float) | `0` | min `-1`, max `1`, percent | — |
| `invert` | Invert | `bool` (switch) | `false` | — | — |
| `edges` | Edge Lines | `float` (float) | `0` | min `0`, max `1`, percent | — |

**Built-in Presets**:
- **Terminal**: `charset=1`, `colorMode=1`, `textColor=#3dff7a`, `background=#000000`
- **Binary Rain**: `charset=3`, `colorMode=1`, `textColor=#3dff7a`, `background=#000000`, `cell=10`
- **Amber Monitor**: `colorMode=1`, `textColor=#ffb000`, `background=#140b00`
- **Newspaper**: `charset=1`, `colorMode=1`, `textColor=#161616`, `background=#f3efe4`, `invert=True`
- **Blocks**: `charset=2`, `cell=10`
- **Line Art**: `charset=1`, `colorMode=1`, `textColor=#ffffff`, `edges=0.6`

## Pixel Tiles (`absent.pixeltiles`)

Rebuilds the layer from a grid of small pixel-pattern tiles. Each tile picks how much of its pattern to draw from the brightness under it, like a mix of ASCII art and mosaic. Chaos breaks the grid up with random tiles.

- **XML `id`**: `absent.pixeltiles`
- **Since**: `4.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `pattern` | Pattern | `float` (choice) | `3` | Options: `0` = High Detail, `1` = Numbers & Letters, `2` = Horizontal Lines, `3` = Dots, `4` = Vertical Lines, `5` = Grunge, `6` = Rings, `7` = Solid, `8` = Diagonal Left, `9` = Diagonal Right | — |
| `tone` | Tone From | `float` (choice) | `0` | Options: `0` = Luminance, `1` = Average, `2` = Red, `3` = Green, `4` = Blue | — |
| `tile` | Tile Size | `float` (float) | `16` | min `2`, max `256` | — |
| `detail` | Detail | `float` (float) | `8` | min `2`, max `16` | — |
| `levels` | Shades | `float` (float) | `8` | min `2`, max `16` | — |
| `brightness` | Brightness | `float` (float) | `0` | min `-1`, max `1`, percent | — |
| `contrast` | Contrast | `float` (float) | `1` | min `0`, max `4`, percent | — |
| `foreground` | Foreground | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `background` | Background | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `original` | Use Original Color | `bool` (switch) | `false` | — | — |
| `transparent` | Transparent Background | `bool` (switch) | `false` | — | — |
| `offset` | Pattern Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `chaos` | Chaos | `bool` (switch) | `false` | — | — |
| `chaosAmount` | Chaos Amount | `float` (float) | `0.25` | min `0`, max `1`, percent | shown when `chaos` in [1] |
| `seed` | Random Seed | `float` (float) | `1` | min `0`, max `9999` | shown when `chaos` in [1] |
| `chaosSpeed` | Chaos Speed | `float` (float) | `0` | min `0`, max `30` | shown when `chaos` in [1] |
| `randomPattern` | Random Patterns | `bool` (switch) | `true` | — | shown when `chaos` in [1] |
| `flip` | Flip Pixels | `bool` (switch) | `true` | — | shown when `chaos` in [1] |
| `scramble` | Scramble Tiles | `bool` (switch) | `false` | — | shown when `chaos` in [1] |
| `alpha` | Mix | `float` (float) | `1` | min `0`, max `1`, percent | — |

## Smooth Edges (`absent.smoothedges`)

Rounds and smooths the edges of the opaque parts of the layer without changing the colors inside. Mask To Layer only lets the edges move inward.

- **XML `id`**: `absent.smoothedges`
- **Since**: `4.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Strength | `float` (float) | `12` | min `0`, max `300`, pixels | — |
| `mask` | Mask To Layer | `bool` (switch) | `false` | — | — |

## Drawing Progress (`absent.drawingprogress`)

Draws a freehand drawing stroke by stroke, or the outline of a shape, from Start to End. Keyframe End from 0% to 100% to watch it being drawn. Works best on shapes with Fill off and a Stroke.

- **XML `id`**: `absent.drawingprogress`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `start` | Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `end` | End | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Stroke Taper (`absent.stroketaper`)

Thins strokes to a point: the pen and brush strokes of a freehand drawing, and the Stroke of lines and shapes (Frame & Shadow > Stroke). From nothing up to Start, and from End down to nothing. Squeeze makes the taper sharper.

- **XML `id`**: `absent.stroketaper`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `start` | Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `end` | End | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `squeeze` | Squeeze | `float` (float) | `0` | min `0`, max `100` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [2] |

## Stroke Color (`absent.strokecolor`)

Paints the layer's strokes in one color: the outline of a shape or text, and every pen and brush stroke of a drawing.

- **XML `id`**: `absent.strokecolor`
- **Since**: `5.3.2`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `color` | Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |

## Light Sweep (`absent.lightsweep`)

Sweeps a soft band of light across the layer.

- **XML `id`**: `absent.lightsweep`
- **Since**: `5.5.4`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `angle` | Angle | `float` (angle) | `25` | min `-3600`, max `3600` | — |
| `width` | Width | `float` (float) | `120` | min `1`, max `1000` | — |
| `softness` | Softness | `float` (float) | `90` | min `0.1`, max `600` | — |
| `intensity` | Intensity | `float` (float) | `1` | min `0`, max `4`, percent | — |
| `speed` | Speed | `float` (float) | `1` | min `0`, max `10`, percent | — |
| `position` | Position | `float` (float) | `0` | min `-10`, max `10`, percent | — |
