# Matte/Mask/Key Effects (13)

Category ID: `key`

All effects use `<effect id="absent.<key>" hidden="false">` with `<property name="<param_id>" type="<xml_type>" value="..." />` (or `<kf>` children).

## Vignette (`absent.vignette`)

Darkens the layer toward its edges outside a rounded shape: Size sets the shape, Roundness how round it is, Feather how soft its edge is, Strength how dark it gets and Tint how much it takes on Color. Punch Out makes the edges transparent instead.

- **XML `id`**: `absent.vignette`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `extent` | Size | `float` (float) | `0.95` | min `0.001`, max `2`, percent | — |
| `rounding` | Roundness | `float` (float) | `1.5` | min `0`, max `9.9`, percent | — |
| `feather` | Feather | `float` (float) | `0.5` | min `0.001`, max `1` | — |
| `strength` | Strength | `float` (float) | `0.8` | min `0`, max `1` | — |
| `tint` | Tint | `float` (float) | `0.2` | min `0`, max `1`, percent | — |
| `color` | Color | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `punch` | Punch Out | `bool` (switch) | `false` | — | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Rounded, `1` = Soft Oval | — |
| `alight` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## Chroma Key (`absent.chromakey`)

Removes one color, such as a green screen.

- **XML `id`**: `absent.chromakey`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `key` | Key Color | `color` (color) | `#ff00ff00` | `#AARRGGBB` | — |
| `tolerance` | Tolerance | `float` (float) | `0.25` | min `0`, max `1` | — |
| `softness` | Softness | `float` (float) | `0.1` | min `0`, max `1` | — |
| `defringe` | Defringe | `bool` (switch) | `false` | — | — |
| `invert` | Invert | `bool` (switch) | `false` | — | — |
| `luma` | Luma Weight | `float` (float) | `0.25` | min `0`, max `1` | shown when `style` in [1, 2] |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard, `2` = Standard | shown when `style` in [1, 2] |
| `neutralLuma` | Neutral Luminance | `float` (float) | `1` | min `0`, max `1` | shown when `style` in [1, 2] |

## Advanced Chroma Key (`absent.advancedchromakey`)

Removes up to four colors at once. Each color can be removed (Exclude) or protected from the other keys (Include), with its own Threshold, Feather and Luma Sensitivity. Show Mask shows what is kept in red.

- **XML `id`**: `absent.advancedchromakey`
- **Since**: `5.3.2`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `c1active` | Color 1 | `bool` (switch) | `true` | — | — |
| `c1mode` | Mode | `float` (choice) | `0` | Options: `0` = Exclude, `1` = Include | — |
| `c1color` | Color | `color` (color) | `#ff00ff00` | `#AARRGGBB` | — |
| `c1threshold` | Threshold | `float` (float) | `0.1` | min `0`, max `1` | — |
| `c1feather` | Feather | `float` (float) | `0.05` | min `0`, max `1` | — |
| `c1luma` | Luma Sensitivity | `float` (float) | `0.25` | min `0`, max `1` | — |
| `c2active` | Color 2 | `bool` (switch) | `true` | — | — |
| `c2mode` | Mode | `float` (choice) | `0` | Options: `0` = Exclude, `1` = Include | — |
| `c2color` | Color | `color` (color) | `#ff00ff00` | `#AARRGGBB` | — |
| `c2threshold` | Threshold | `float` (float) | `0.1` | min `0`, max `1` | — |
| `c2feather` | Feather | `float` (float) | `0.05` | min `0`, max `1` | — |
| `c2luma` | Luma Sensitivity | `float` (float) | `0.25` | min `0`, max `1` | — |
| `c3active` | Color 3 | `bool` (switch) | `false` | — | — |
| `c3mode` | Mode | `float` (choice) | `0` | Options: `0` = Exclude, `1` = Include | — |
| `c3color` | Color | `color` (color) | `#ff00ff00` | `#AARRGGBB` | — |
| `c3threshold` | Threshold | `float` (float) | `0.1` | min `0`, max `1` | — |
| `c3feather` | Feather | `float` (float) | `0.05` | min `0`, max `1` | — |
| `c3luma` | Luma Sensitivity | `float` (float) | `0.25` | min `0`, max `1` | — |
| `c4active` | Color 4 | `bool` (switch) | `false` | — | — |
| `c4mode` | Mode | `float` (choice) | `0` | Options: `0` = Exclude, `1` = Include | — |
| `c4color` | Color | `color` (color) | `#ff00ff00` | `#AARRGGBB` | — |
| `c4threshold` | Threshold | `float` (float) | `0.1` | min `0`, max `1` | — |
| `c4feather` | Feather | `float` (float) | `0.05` | min `0`, max `1` | — |
| `c4luma` | Luma Sensitivity | `float` (float) | `0.25` | min `0`, max `1` | — |
| `showMask` | Show Mask | `bool` (switch) | `false` | — | — |

## Key Spill Cleaner (`absent.spillclean`)

Removes the green or blue glow a keyed background leaves near the edges of the layer, keeping the brightness of the pixels.

- **XML `id`**: `absent.spillclean`
- **Since**: `4.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.5` | min `0`, max `1` | — |
| `blur` | Edge width | `float` (float) | `50` | min `0`, max `300` | — |
| `channel` | Spill color | `float` (choice) | `0` | Options: `0` = Auto, `1` = Green, `2` = Blue | — |

## Luma Key (`absent.lumakey`)

Removes the dark parts of the layer (or the light ones).

- **XML `id`**: `absent.lumakey`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `threshold` | Threshold | `float` (float) | `0.3` | min `0`, max `1` | — |
| `softness` | Softness | `float` (float) | `0.1` | min `0`, max `1` | — |
| `invert` | Invert | `bool` (switch) | `false` | — | — |
| `high` | High Threshold | `float` (float) | `1` | min `0`, max `1` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |
| `weighting` | Mode | `float` (choice) | `0` | Options: `0` = Classic, `1` = Luma, `2` = RGB | shown when `weighting` in [3] |
| `alight` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## Difference Matte (`absent.differencematte`)

Hides the parts of the layer that look like the layers behind it, so only what differs stays. Threshold sets how different a spot must be to stay and Feather softens the edge.

- **XML `id`**: `absent.differencematte`
- **Since**: `5.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `threshold` | Threshold | `float` (float) | `0.1` | min `0`, max `1` | — |
| `feather` | Feather | `float` (float) | `0.05` | min `0`, max `1` | — |

## Luma Stamper (`absent.lumastamp`)

Turns the layer into a flat color whose opacity follows how bright each pixel is, like a stamp or stencil.

- **XML `id`**: `absent.lumastamp`
- **Since**: `4.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `color` | Color | `color` (color) | `#ffff5566` | `#AARRGGBB` | — |
| `low` | Black point | `float` (float) | `0.1` | min `0`, max `1` | — |
| `high` | White point | `float` (float) | `0.6` | min `0`, max `1` | — |
| `gamma` | Gamma | `float` (float) | `1` | min `0.1`, max `10` | — |
| `invert` | Invert | `bool` (switch) | `false` | — | — |
| `compositing` | Compositing | `float` (choice) | `0` | Options: `0` = Stamp, `1` = Tint | — |

## Solid Matte (`absent.solidmatte`)

Puts a solid color behind the layer, filling its transparent parts. Punch Out shows only the color with the layer's shape cut out of it, and Screen Space fills the whole screen instead of the layer's box.

- **XML `id`**: `absent.solidmatte`
- **Since**: `4.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `color` | Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `punch` | Punch Out | `bool` (switch) | `false` | — | — |
| `screenSpace` | Screen Space | `bool` (switch) | `false` | — | — |

## Crop (`absent.crop`)

Cuts the edges off the layer: Left, Top, Right and Bottom say how much of the layer's own width or height goes on each side, Roundness rounds the corners and Feather softens the edges. The layer stays where it is.

- **XML `id`**: `absent.crop`
- **Since**: `4.2.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `left` | Left | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `top` | Top | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `right` | Right | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `bottom` | Bottom | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `radius` | Roundness | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `feather` | Feather | `float` (float) | `0` | min `0`, max `100` | — |

## Wipe (`absent.wipe`)

Hides the layer from two opposite sides. Animate Start or End for a wipe transition.

- **XML `id`**: `absent.wipe`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `start` | Start | `float` (float) | `0` | min `-0.5`, max `1.5`, percent | — |
| `end` | End | `float` (float) | `1` | min `-0.5`, max `1.5`, percent | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `softness` | Feather | `float` (float) | `0` | min `0`, max `100` | — |
| `feather` | Softness | `float` (float) | `0` | min `0`, max `100` | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Radial Wipe (`absent.radialwipe`)

Hides a wedge of the layer swept round Center from Start Angle, like a clock hand. Progress is the angle swept, Count repeats the wedge round the circle and Both sweeps both ways. Animate Progress for a transition. Wedges Exact keeps a fractional Count, so the last wedge is narrower, and Feather softens both sides of each wedge.

- **XML `id`**: `absent.radialwipe`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `progress` | Progress | `float` (angle) | `45` | min `0`, max `360` | — |
| `start` | Start Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `feather` | Feather | `float` (float) | `0` | min `0`, max `100` | — |
| `direction` | Direction | `float` (choice) | `0` | Options: `0` = CW, `1` = CCW, `2` = Both | — |
| `count` | Count | `float` (float) | `1` | min `1`, max `16` | — |
| `wedges` | Wedges | `float` (choice) | `0` | Options: `0` = Whole, `1` = Exact | — |
| `symmetricFeather` | Symmetric Feather | `bool` (switch) | `false` | — | shown when `direction` in [2] |

## Matte Choker (`absent.mattechoker`)

Shrinks the opaque parts of the layer by eating into their edges.

- **XML `id`**: `absent.mattechoker`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Size | `float` (float) | `10` | min `0`, max `300` | — |
| `amount` | Choke | `float` (float) | `0.75` | min `0.5`, max `1`, percent | — |
| `softness` | Softness | `float` (float) | `0.1` | min `0.001`, max `0.5` | — |
| `invert` | Invert | `bool` (switch) | `false` | — | — |
| `method` | Method | `float` (choice) | `0` | Options: `0` = Threshold, `1` = Erode | — |

## Matte Fringe (`absent.fringeclean`)

Drains the color from the pixels along the edge of the layer's matte, so colored halos left by a key fade to grey, while up to three protected colors stay as they are.

- **XML `id`**: `absent.fringeclean`
- **Since**: `4.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Thickness | `float` (float) | `20` | min `0`, max `300` | — |
| `feather` | Feather | `float` (float) | `0.5` | min `0`, max `1` | — |
| `color1` | Keep color 1 | `color` (color) | `#ff3366cc` | `#AARRGGBB` | — |
| `threshold1` | Range 1 | `float` (float) | `0` | min `0`, max `1` | — |
| `color2` | Keep color 2 | `color` (color) | `#ff3366cc` | `#AARRGGBB` | — |
| `threshold2` | Range 2 | `float` (float) | `0` | min `0`, max `1` | — |
| `color3` | Keep color 3 | `color` (color) | `#ff3366cc` | `#AARRGGBB` | — |
| `threshold3` | Range 3 | `float` (float) | `0` | min `0`, max `1` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |
