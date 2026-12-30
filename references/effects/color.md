# Color & Light Effects (48)

Category ID: `color`

All effects use `<effect id="absent.<key>" hidden="false">` with `<property name="<param_id>" type="<xml_type>" value="..." />` (or `<kf>` children).

## Hue & Saturation (`absent.huesaturation`)

Turns colors around the color wheel and makes them stronger or weaker; vibrance strengthens the duller colors most.

- **XML `id`**: `absent.huesaturation`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `hue` | Hue | `float` (angle) | `60` | min `-360`, max `360` | — |
| `saturation` | Saturation | `float` (float) | `1.4` | min `0`, max `3` | — |
| `vibrance` | Vibrance | `float` (float) | `0` | min `-1`, max `1` | — |
| `lightness` | Lightness | `float` (float) | `0` | min `-1`, max `1` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Keep Brightness, `2` = Video | — |

## Hue Shift (`absent.hueshift`)

Turns every color around the color wheel by the same angle and keeps the brightness.

- **XML `id`**: `absent.hueshift`
- **Since**: `5.3.2`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `hue` | Hue Shift | `float` (angle) | `0` | min `-360`, max `360` | — |

## Saturation / Vibrance (`absent.saturationvibrance`)

Makes colors stronger or weaker. Vibrance is a milder boost for the duller colors that leaves strong colors alone.

- **XML `id`**: `absent.saturationvibrance`
- **Since**: `5.3.2`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `saturation` | Saturation | `float` (float) | `0` | min `-1`, max `1`, percent | — |
| `vibrance` | Vibrance | `float` (float) | `1` | min `1`, max `2` | — |

## HSL (`absent.hsl`)

Changes the hue, saturation and lightness of one color range at a time (reds, oranges, greens and so on) and leaves the other colors alone.

- **XML `id`**: `absent.hsl`
- **Since**: `5.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `range` | Color | `float` (choice) | `0` | Options: `0` = Red, `1` = Orange, `2` = Yellow, `3` = Green, `4` = Cyan, `5` = Blue, `6` = Purple, `7` = Magenta | — |
| `redHue` | Hue | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [0] |
| `redSaturation` | Saturation | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [0] |
| `redLightness` | Lightness | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [0] |
| `orangeHue` | Hue | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [1] |
| `orangeSaturation` | Saturation | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [1] |
| `orangeLightness` | Lightness | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [1] |
| `yellowHue` | Hue | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [2] |
| `yellowSaturation` | Saturation | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [2] |
| `yellowLightness` | Lightness | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [2] |
| `greenHue` | Hue | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [3] |
| `greenSaturation` | Saturation | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [3] |
| `greenLightness` | Lightness | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [3] |
| `cyanHue` | Hue | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [4] |
| `cyanSaturation` | Saturation | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [4] |
| `cyanLightness` | Lightness | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [4] |
| `blueHue` | Hue | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [5] |
| `blueSaturation` | Saturation | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [5] |
| `blueLightness` | Lightness | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [5] |
| `purpleHue` | Hue | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [6] |
| `purpleSaturation` | Saturation | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [6] |
| `purpleLightness` | Lightness | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [6] |
| `magentaHue` | Hue | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [7] |
| `magentaSaturation` | Saturation | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [7] |
| `magentaLightness` | Lightness | `float` (float) | `0` | min `-100`, max `100` | shown when `range` in [7] |
| `brightness` | Brightness | `float` (float) | `1` | min `0`, max `3` | — |
| `opacity` | Opacity | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `blend` | Blend | `float` (choice) | `0` | Options: `0` = Normal, `1` = Multiply, `2` = Screen | — |

## Brightness / Contrast (`absent.brightnesscontrast`)

Adjusts the brightness and contrast of the image.

- **XML `id`**: `absent.brightnesscontrast`
- **Aliases**: Brightness & Contrast

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `brightness` | Brightness | `float` (float) | `0.1` | min `-1.0`, max `1.0` | — |
| `contrast` | Contrast | `float` (float) | `0.3` | min `-1.0`, max `5.0` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Per Channel, `1` = Keep Colour | — |

## Color Adjust (`absent.coloradjust`)

Adjusts brightness, contrast, saturation and vibrance in one step; vibrance strengthens the duller colors most.

- **XML `id`**: `absent.coloradjust`
- **Since**: `5.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `brightness` | Brightness | `float` (float) | `0` | min `-1`, max `1` | — |
| `contrast` | Contrast | `float` (float) | `0` | min `-1`, max `5` | — |
| `saturation` | Saturation | `float` (float) | `1` | min `0`, max `3` | — |
| `vibrance` | Vibrance | `float` (float) | `0` | min `-2`, max `2` | — |

## Solid Color (`absent.solid`)

Lays one color over the layer, keeping its shape, with a choice of blend modes.

- **XML `id`**: `absent.solid`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `color` | Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `amount` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `blend` | Blending Mode | `float` (choice) | `0` | Options: `0` = Normal, `1` = Multiply, `2` = Screen, `3` = Overlay, `4` = Soft Light, `5` = Hard Light, `6` = Add, `7` = Darken, `8` = Lighten, `9` = Difference, `10` = Color Dodge, `11` = Color Burn | — |

## Gradient Overlay (`absent.gradientoverlay`)

Lays a two-color gradient over the layer with a choice of shapes and blend modes.

- **XML `id`**: `absent.gradientoverlay`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `color1` | Color 1 | `color` (color) | `#ff3a1c71` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ffffaf7b` | `#AARRGGBB` | — |
| `shape` | Shape | `float` (choice) | `0` | Options: `0` = Linear, `1` = Radial, `2` = Reflected, `3` = Angle | — |
| `angle` | Angle | `float` (angle) | `90` | min `-360`, max `360` | — |
| `scale` | Scale | `float` (float) | `1` | min `0.05`, max `10` | — |
| `opacity` | Opacity | `float` (float) | `0.6` | min `0`, max `1` | — |
| `blend` | Blend | `float` (choice) | `0` | Options: `0` = Normal, `1` = Multiply, `2` = Screen, `3` = Overlay, `4` = Soft Light, `5` = Hard Light, `6` = Add, `7` = Darken, `8` = Lighten, `9` = Difference, `10` = Color Dodge, `11` = Color Burn | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `style` | Length | `float` (choice) | `0` | Options: `0` = Box, `1` = Oval | — |
| `look` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `look` in [1] |

## Four-color Gradient (`absent.fourcolor`)

Blends four colors placed at four points (in pixels from the layer's center) over the layer.

- **XML `id`**: `absent.fourcolor`
- **Aliases**: Four-Color Gradient

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `color1` | Color 1 | `color` (color) | `#ffff3c6e` | `#AARRGGBB` | — |
| `point1` | Point 1 | `vec2` (point) | `-400,-400` | `x,y` | — |
| `color2` | Color 2 | `color` (color) | `#ffffc83c` | `#AARRGGBB` | — |
| `point2` | Point 2 | `vec2` (point) | `400,-400` | `x,y` | — |
| `color3` | Color 3 | `color` (color) | `#ff3cc8ff` | `#AARRGGBB` | — |
| `point3` | Point 3 | `vec2` (point) | `400,400` | `x,y` | — |
| `color4` | Color 4 | `color` (color) | `#ff6e3cff` | `#AARRGGBB` | — |
| `point4` | Point 4 | `vec2` (point) | `-400,400` | `x,y` | — |
| `softness` | Softness | `float` (float) | `1` | min `0`, max `1` | — |
| `opacity` | Opacity | `float` (float) | `0.7` | min `0`, max `1` | — |
| `blend` | Blend | `float` (choice) | `0` | Options: `0` = Normal, `1` = Multiply, `2` = Screen, `3` = Overlay, `4` = Soft Light, `5` = Hard Light, `6` = Add, `7` = Darken, `8` = Lighten, `9` = Difference, `10` = Color Dodge, `11` = Color Burn | — |
| `corner` | Corner Offsets | `bool` (switch) | `false` | — | — |
| `falloff` | Falloff | `float` (choice) | `0` | Options: `0` = Distance, `1` = Smooth | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |
| `wideBlend` | Wide Blend | `bool` (switch) | `false` | — | shown when `style` in [1] |

## Color Balance (`absent.colorbalance`)

Pushes the shadows, midtones and highlights towards their own colors (gray leaves a range unchanged). Keep Brightness holds each pixel's brightness while the colors change.

- **XML `id`**: `absent.colorbalance`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `shadows` | Shadows | `color` (color) | `#ff3060a0` | `#AARRGGBB` | — |
| `midtones` | Midtones | `color` (color) | `#ff808080` | `#AARRGGBB` | — |
| `highlights` | Highlights | `color` (color) | `#ffffb070` | `#AARRGGBB` | — |
| `amount` | Amount | `float` (float) | `0.5` | min `0.0`, max `1.0` | — |
| `preserve` | Keep Brightness | `bool` (switch) | `true` | — | shown when `style` in [1] |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Color Tune (`absent.colorwheels`)

Color wheels for the shadows (lift), midtones (gamma) and highlights (gain): a hue, how far to push it, and a level. Offset shifts every tone. The By Brightness style weights each wheel by the pixel's brightness.

- **XML `id`**: `absent.colorwheels`
- **Aliases**: Lift Gamma Gain

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `liftHue` | Lift Hue | `float` (angle) | `210` | min `0`, max `360` | — |
| `liftAmount` | Lift Amount | `float` (float) | `0.3` | min `0`, max `1` | — |
| `liftLevel` | Lift Level | `float` (float) | `0` | min `-1`, max `1` | — |
| `gammaHue` | Gamma Hue | `float` (angle) | `0` | min `0`, max `360` | — |
| `gammaAmount` | Gamma Amount | `float` (float) | `0` | min `0`, max `1` | — |
| `gammaLevel` | Gamma Level | `float` (float) | `0` | min `-1`, max `1` | — |
| `gainHue` | Gain Hue | `float` (angle) | `35` | min `0`, max `360` | — |
| `gainAmount` | Gain Amount | `float` (float) | `0.3` | min `0`, max `1` | — |
| `gainLevel` | Gain Level | `float` (float) | `0` | min `-1`, max `1` | — |
| `offsetHue` | Offset Hue | `float` (angle) | `0` | — | — |
| `offsetAmount` | Offset Amount | `float` (float) | `0` | min `0`, max `1` | — |
| `offsetLevel` | Offset Level | `float` (float) | `0` | min `-1`, max `1` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = By Brightness, `2` = Standard | — |

## Hot Color (`absent.splittone`)

Tints the shadows towards one hue and the highlights towards another, keeping black, white and brightness. Shadow Level bends the brightness curve and Highlight Level moves where the highlight colour starts. The Gradient Map style gives each pixel a colour from its brightness alone.

- **XML `id`**: `absent.splittone`
- **Aliases**: Split Tone

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `shadowHue` | Shadow Hue | `float` (angle) | `200` | min `-360`, max `360` | — |
| `shadowAmount` | Shadow Amount | `float` (float) | `0.6` | min `0`, max `1` | — |
| `highlightHue` | Highlight Hue | `float` (angle) | `35` | min `-360`, max `360` | — |
| `highlightAmount` | Highlight Amount | `float` (float) | `0.6` | min `0`, max `1` | — |
| `shadowLevel` | Shadow Level | `float` (float) | `0` | min `-0.9`, max `1` | — |
| `highlightLevel` | Highlight Level | `float` (float) | `0` | min `-1`, max `0.9` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Tint, `1` = Gradient Map | — |

## Color Temperature (`absent.temperature`)

Warms or cools the picture like light of a color temperature in kelvin; 6500 K leaves it unchanged.

- **XML `id`**: `absent.temperature`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `kelvin` | Temperature | `float` (float) | `3200` | min `1000`, max `40000` | — |
| `strength` | Strength | `float` (float) | `1` | min `0`, max `1` | — |

## Duotone (`absent.duotone`)

Applies a two-color gradient map based on luminance with contrast and amount controls.

- **XML `id`**: `absent.duotone`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `contrast` | Contrast | `float` (float) | `1.0` | min `0.0`, max `2.0` | — |
| `amount` | Amount | `float` (float) | `1.0` | min `0.0`, max `1.0` | — |
| `color1` | Shadow Color | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `color2` | Highlight Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |

## Gradient Map (`absent.gradientmap`)

Recolors the picture by brightness through three colors, with repeats and a phase. Scale Brightness multiplies the result by the picture's own brightness.

- **XML `id`**: `absent.gradientmap`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `color1` | Shadows | `color` (color) | `#ff1b1464` | `#AARRGGBB` | — |
| `color2` | Midtones | `color` (color) | `#ffd4145a` | `#AARRGGBB` | — |
| `color3` | Highlights | `color` (color) | `#fffbb03b` | `#AARRGGBB` | — |
| `repeat` | Repeat | `float` (float) | `1` | min `0.1`, max `10` | — |
| `phase` | Phase | `float` (float) | `0` | min `0`, max `1` | — |
| `reverse` | Reverse | `bool` (switch) | `false` | — | — |
| `scaleBrightness` | Scale Brightness | `bool` (switch) | `false` | — | — |
| `saturation` | Saturation | `float` (float) | `1.0` | min `0`, max `2` | — |
| `opacity` | Opacity | `float` (float) | `1` | min `0`, max `1` | — |
| `squeeze` | Squeeze | `float` (float) | `0` | min `0`, max `1` | shown when `style` in [1] |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Gradient, `1` = Spectrum | — |
| `useStopAlpha` | Use Stop Alpha | `bool` (switch) | `true` | — | — |

## Spectral Map (`absent.spectralmap`)

Recolors the picture by brightness through a spectrum of three colors. Repeat runs through it more times, Phase shifts it and Squeeze widens each band.

- **XML `id`**: `absent.spectralmap`
- **Since**: `5.3.2`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `phase` | Phase | `float` (float) | `0` | min `-99`, max `99` | — |
| `repeat` | Repeat | `float` (float) | `1` | min `0.1`, max `10` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1` | — |
| `squeeze` | Squeeze | `float` (float) | `0` | min `0`, max `1` | — |
| `saturation` | Saturation | `float` (float) | `0` | min `-1`, max `1` | — |
| `redColor` | Color 1 | `color` (color) | `#ffff0000` | `#AARRGGBB` | — |
| `greenColor` | Color 2 | `color` (color) | `#ff00ff00` | `#AARRGGBB` | — |
| `blueColor` | Color 3 | `color` (color) | `#ff0000ff` | `#AARRGGBB` | — |
| `reverse` | Reverse | `bool` (switch) | `false` | — | — |
| `scaleBrightness` | Scale Brightness | `bool` (switch) | `false` | — | — |

## Exposure / Gamma (`absent.exposure`)

Simulates photographic exposure with stops, offset, and gamma correction. Brighten See-Through Parts lets partly transparent pixels, such as a blurred edge, brighten past white.

- **XML `id`**: `absent.exposure`
- **Aliases**: Exposure

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `stops` | Stops | `float` (float) | `0.7` | min `-4.0`, max `4.0` | — |
| `offset` | Offset | `float` (float) | `0.0` | min `-0.5`, max `0.5` | — |
| `gamma` | Gamma | `float` (float) | `1.0` | min `0.1`, max `10.0` | — |
| `soft` | Brighten See-Through Parts | `bool` (switch) | `false` | — | — |

## Invert (`absent.invert`)

Inverts the color channels of the image with a blend amount and optional alpha inversion.

- **XML `id`**: `absent.invert`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Amount | `float` (float) | `1.0` | min `0.0`, max `1.0` | — |
| `invert_alpha` | Invert Alpha | `bool` (switch) | `false` | — | — |
| `red` | Red | `float` (float) | `1.0` | min `0.0`, max `1.0` | internal/hidden |
| `green` | Green | `float` (float) | `1.0` | min `0.0`, max `1.0` | internal/hidden |
| `blue` | Blue | `float` (float) | `1.0` | min `0.0`, max `1.0` | internal/hidden |

## Levels (`absent.levels`)

Adjusts the levels of the image with input black/white points, gamma, and output black/white points.

- **XML `id`**: `absent.levels`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `inBlack` | Input Black | `float` (float) | `0.1` | min `0.0`, max `1.0` | — |
| `inWhite` | Input White | `float` (float) | `0.85` | min `0.0`, max `1.0` | — |
| `gamma` | Gamma | `float` (float) | `1.0` | min `0.2`, max `5.0` | — |
| `outBlack` | Output Black | `float` (float) | `0.0` | min `0.0`, max `1.0` | — |
| `outWhite` | Output White | `float` (float) | `1.0` | min `0.0`, max `1.0` | — |

## Posterize (`absent.posterize`)

Cuts each color channel into a number of flat Steps, so smooth gradients turn into bands. Offset moves where the band edges fall.

- **XML `id`**: `absent.posterize`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `levels` | Steps | `float` (float) | `10` | min `2`, max `255` | — |
| `offset` | Offset | `float` (float) | `0` | min `-1`, max `1` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## Sepia (`absent.sepia`)

Warm brown tones, like an old photograph.

- **XML `id`**: `absent.sepia`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Amount | `float` (float) | `1` | min `0`, max `1` | — |

## Threshold (`absent.threshold`)

Pure black and white, split at a brightness.

- **XML `id`**: `absent.threshold`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `level` | Threshold | `float` (float) | `0.4` | min `0`, max `1` | — |
| `feather` | Feather | `float` (float) | `0` | min `0`, max `1` | — |
| `invert` | Invert | `bool` (switch) | `false` | — | — |
| `blend` | Blending Mode | `float` (choice) | `0` | Options: `0` = Normal, `1` = Multiply, `2` = Screen, `3` = Overlay, `4` = Soft Light, `5` = Hard Light, `6` = Add, `7` = Darken, `8` = Lighten, `9` = Difference, `10` = Color Dodge, `11` = Color Burn | — |

## Tint (`absent.tint`)

Maps the picture's luminance between a shadow color and a highlight color with a blend amount.

- **XML `id`**: `absent.tint`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Amount | `float` (float) | `1.0` | min `0.0`, max `1.0` | — |
| `shadowColor` | Shadow Color | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `highlightColor` | Highlight Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |

## Colorize (`absent.colorize`)

Tints the whole layer with one hue. Light and Shade maps the layer's brightness onto the hue; Keep Brightness keeps each pixel's brightness and swaps in the hue's colour.

- **XML `id`**: `absent.colorize`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `hue` | Hue | `float` (angle) | `0` | min `-360`, max `360` | — |
| `amount` | Amount | `float` (float) | `0.5` | min `0`, max `1`, percent | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Light and Shade, `1` = Keep Brightness | — |

## Palette Map (`absent.palettemap`)

Maps each pixel to the nearest color in a palette: up to eight colors you pick, or a palette of up to 512 colors from a preset or an imported file. Dither patterns mix neighbouring palette colors to show more shades. Alpha blends the mapped colors with the original layer.

- **XML `id`**: `absent.palettemap`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `source` | Colors From | `float` (choice) | `0` | Options: `0` = Colors, `1` = Palette | — |
| `colors` | Colors | `float` (float) | `5` | min `2`, max `8` | shown when `source` in [0] |
| `color1` | Color 1 | `color` (color) | `#ff1d2b53` | `#AARRGGBB` | shown when `source` in [0] |
| `color2` | Color 2 | `color` (color) | `#ff7e2553` | `#AARRGGBB` | shown when `source` in [0] |
| `color3` | Color 3 | `color` (color) | `#ffff004d` | `#AARRGGBB` | shown when `source` in [0] |
| `color4` | Color 4 | `color` (color) | `#ffffa300` | `#AARRGGBB` | shown when `source` in [0] |
| `color5` | Color 5 | `color` (color) | `#fffff1e8` | `#AARRGGBB` | shown when `source` in [0] |
| `color6` | Color 6 | `color` (color) | `#ffff55ff` | `#AARRGGBB` | shown when `source` in [0] |
| `color7` | Color 7 | `color` (color) | `#ffffff55` | `#AARRGGBB` | shown when `source` in [0] |
| `color8` | Color 8 | `color` (color) | `#ffffffff` | `#AARRGGBB` | shown when `source` in [0] |
| `palette` | Palette | `string` (text) | `'000000 1d2b53 7e2553 008751 ab5236 5f574f c2c3c7 fff1e8 ff004d ffa300 ffec27 00e436 29adff 83769c ff77a8 ffccaa'` | — | palette string, shown when `source` in [1] |
| `pattern` | Dither Pattern | `float` (choice) | `0` | Options: `0` = None, `1` = Noise, `2` = Checker, `3` = Bayer 2x2, `4` = Bayer 3x3, `5` = Bayer 4x4, `6` = Bayer 8x8, `7` = Cluster Dot 4x4, `8` = Cluster Dot 8x8, `9` = Horizontal Lines, `10` = Vertical Lines, `11` = Diagonal Lines, `12` = Floyd-Steinberg, `13` = False Floyd-Steinberg, `14` = Sierra Lite, `15` = Fan, `16` = Shiau-Fan, `17` = Jarvis-Judice-Ninke, `18` = Stucki, `19` = Burkes, `20` = Sierra, `21` = Two-Row Sierra, `22` = Atkinson | — |
| `dither` | Dither | `float` (float) | `1` | min `0`, max `1`, percent | shown when `pattern` in [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22] |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |

## Retro Dither (`absent.retrodither`)

Turns the layer into retro pixel graphics: every pixel block takes a color from a palette, such as an old console or computer palette or one you import, and a dither pattern mixes palette colors to fake more shades.

- **XML `id`**: `absent.retrodither`
- **Since**: `4.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `palette` | Palette | `string` (text) | `'000000 1d2b53 7e2553 008751 ab5236 5f574f c2c3c7 fff1e8 ff004d ffa300 ffec27 00e436 29adff 83769c ff77a8 ffccaa'` | — | palette string |
| `pattern` | Dither | `float` (choice) | `5` | Options: `0` = None, `1` = Noise, `2` = Checker, `3` = Bayer 2x2, `4` = Bayer 3x3, `5` = Bayer 4x4, `6` = Bayer 8x8, `7` = Cluster Dot 4x4, `8` = Cluster Dot 8x8, `9` = Horizontal Lines, `10` = Vertical Lines, `11` = Diagonal Lines, `12` = Floyd-Steinberg, `13` = False Floyd-Steinberg, `14` = Sierra Lite, `15` = Fan, `16` = Shiau-Fan, `17` = Jarvis-Judice-Ninke, `18` = Stucki, `19` = Burkes, `20` = Sierra, `21` = Two-Row Sierra, `22` = Atkinson | — |
| `dither` | Strength | `float` (float) | `1` | min `0`, max `2`, percent | shown when `pattern` in [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22] |
| `pixel` | Pixel Size | `float` (float) | `2` | min `1`, max `64` | — |
| `alpha` | Mix | `float` (float) | `1` | min `0`, max `1`, percent | — |

## Spot Color (`absent.spotcolor`)

Keeps one color and takes the saturation out of every other color in the layer.

- **XML `id`**: `absent.spotcolor`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `color` | Color | `color` (color) | `#ffff0000` | `#AARRGGBB` | — |
| `threshold` | Threshold | `float` (float) | `0.35` | min `0`, max `2`, percent | — |
| `feather` | Feather | `float` (float) | `0.25` | min `0`, max `2`, percent | — |
| `sat` | Saturation | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `choke` | Choke | `float` (float) | `5` | min `0.5`, max `20` | — |
| `grey` | Grey | `float` (choice) | `0` | Options: `0` = HD, `1` = SD | — |

## Replace Color (`absent.replacecolor`)

Replaces one color with another. Alpha controls the replacement strength; Lock Luminance keeps the light and shade of the original.

- **XML `id`**: `absent.replacecolor`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `source` | Replace Color | `color` (color) | `#ffff0000` | `#AARRGGBB` | — |
| `target` | New Color | `color` (color) | `#ff0000ff` | `#AARRGGBB` | — |
| `tolerance` | Threshold | `float` (float) | `0.25` | min `0`, max `4`, percent | — |
| `softness` | Feather | `float` (float) | `0.25` | min `0`, max `2`, percent | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `lockLuminance` | Lock Luminance | `bool` (switch) | `false` | — | — |
| `choke` | Choke | `float` (float) | `2` | min `0.5`, max `20` | — |
| `match` | Match | `float` (choice) | `0` | Options: `0` = RGB, `1` = Chroma | — |
| `alight` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## Channel Mixer (`absent.channelmixer`)

Rebuilds the picture from its red, green and blue channels: each channel adds its own Color, then Gamma bends each channel and Offset lifts or lowers all of them.

- **XML `id`**: `absent.channelmixer`
- **Since**: `5.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `red` | Red | `color` (color) | `#ffff0000` | `#AARRGGBB` | — |
| `green` | Green | `color` (color) | `#ff00ff00` | `#AARRGGBB` | — |
| `blue` | Blue | `color` (color) | `#ff0000ff` | `#AARRGGBB` | — |
| `gammaRed` | Red Gamma | `float` (float) | `1` | min `0.01`, max `10` | — |
| `gammaGreen` | Green Gamma | `float` (float) | `1` | min `0.01`, max `10` | — |
| `gammaBlue` | Blue Gamma | `float` (float) | `1` | min `0.01`, max `10` | — |
| `offset` | Offset | `float` (float) | `0` | min `-1`, max `1` | — |

## Difference (`absent.difference`)

Shows how the layer differs from what is behind it, like the Difference blending mode but at this point in the effect list.

- **XML `id`**: `absent.difference`
- **Since**: `5.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Amount | `float` (float) | `1` | min `0`, max `1`, percent | — |

## Warm Glow (`absent.warmglow`)

Blurs the layer and keeps the darker of the blur and the picture in each color, so shadows spread softly into the bright parts. Mask limits the effect to a rectangle, an ellipse or a polygon.

- **XML `id`**: `absent.warmglow`
- **Since**: `5.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Level | `float` (float) | `50` | min `1`, max `100` | — |
| `mask` | Mask | `float` (choice) | `0` | Options: `0` = None, `1` = Rectangle, `2` = Ellipse, `3` = Polygon | — |
| `maskCenter` | Mask Position | `vec2` (point) | `0.5,0.5` | `x,y` | shown when `mask` in [1, 2, 3] |
| `maskWidth` | Mask Width | `float` (float) | `0.5` | min `0`, max `2`, percent | shown when `mask` in [1, 2, 3] |
| `maskHeight` | Mask Height | `float` (float) | `0.5` | min `0`, max `2`, percent | shown when `mask` in [1, 2, 3] |
| `sides` | Sides | `float` (float) | `6` | min `3`, max `12` | shown when `mask` in [3] |
| `feather` | Feather | `float` (float) | `0.1` | min `0`, max `1`, percent | shown when `mask` in [1, 2, 3] |

## Light Glow (`absent.lightglow`)

Adds a colored glow around the parts of the picture brighter than a threshold.

- **XML `id`**: `absent.lightglow`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Size | `float` (float) | `90` | min `0`, max `300` | — |
| `threshold` | Threshold | `float` (float) | `0.6` | min `0`, max `1` | — |
| `intensity` | Intensity | `float` (float) | `1.0` | min `0`, max `10` | — |
| `color` | Color | `color` (color) | `#ffffe0a0` | `#AARRGGBB` | — |
| `blend` | Blend | `float` (float) | `1.0` | min `0`, max `1` | — |
| `opacity` | Opacity | `float` (float) | `1` | min `0`, max `1` | — |
| `soften` | Soften | `float` (float) | `0` | min `0`, max `2` | — |
| `mask` | Mask To Layer | `bool` (switch) | `false` | — | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Soft Glow (`absent.softglow`)

Screens a soft, blurred copy of the picture over it for a dreamy glow, mostly from the highlights.

- **XML `id`**: `absent.softglow`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `diffusion` | Diffusion | `float` (float) | `0.1` | min `0`, max `2` | — |
| `brightness` | Brightness | `float` (float) | `1` | min `0`, max `2`, percent | — |
| `contrast` | Contrast | `float` (float) | `0.2` | min `0`, max `1`, percent | — |
| `highlights` | Highlights | `float` (float) | `0.5` | min `0`, max `1`, percent | — |
| `color` | Color | `color` (color) | `#ffff5566` | `#AARRGGBB` | — |
| `blend` | Blend | `float` (float) | `0.25` | min `0`, max `1`, percent | — |
| `opacity` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `outside` | Outer Glow | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `falloff` | Falloff | `float` (choice) | `0` | Options: `0` = Even, `1` = Layer | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |
| `highlightRolloff` | Highlight Rolloff | `bool` (switch) | `false` | — | shown when `style` in [1] |

## Deep Glow (`absent.deepglow`)

A rich, bright glow that spreads far: a hot core near the layer that fades smoothly into a wide, soft haze.

- **XML `id`**: `absent.deepglow`
- **Since**: `5.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Radius | `float` (float) | `60` | min `0`, max `500` | — |
| `exposure` | Exposure | `float` (float) | `0` | min `-6`, max `6` | shown when `style` in [1] |
| `intensity` | Intensity | `float` (float) | `1` | min `0`, max `10` | shown when `style` in [0] |
| `falloff` | Falloff | `float` (float) | `0.5` | min `0`, max `1` | — |
| `threshold` | Threshold | `float` (float) | `0.4` | min `0`, max `1` | shown when `style` in [1] |
| `knee` | Threshold Softness | `float` (float) | `0.3` | min `0`, max `1` | shown when `style` in [1] |
| `opacity` | Glow Opacity | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `original` | Original Opacity | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `outside` | Outside Glow | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `saturation` | Saturation | `float` (float) | `0` | min `-1`, max `1` | — |
| `vibrance` | Vibrance | `float` (float) | `0` | min `-1`, max `1` | — |
| `hue` | Hue Shift | `float` (angle) | `0` | min `-360`, max `360` | — |
| `tint` | Tint Color | `color` (color) | `#ffff8a3d` | `#AARRGGBB` | — |
| `tintAmount` | Tint | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `limit` | Threshold | `bool` (switch) | `false` | — | shown when `style` in [0] |
| `low` | Threshold Low | `float` (float) | `0.5` | min `0`, max `1` | shown when `limit` in [1] |
| `high` | Threshold High | `float` (float) | `1` | min `0`, max `1` | shown when `limit` in [1] |
| `softness` | Threshold Softness | `float` (float) | `0.1` | min `0`, max `1` | shown when `limit` in [1] |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Bump Map (`absent.bumpmap`)

Lights the layer as if its brightness were a raised surface, for an embossed, textured look that keeps the colors.

- **XML `id`**: `absent.bumpmap`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `angle` | Light Angle | `float` (angle) | `135` | min `-3600`, max `3600` | — |
| `height` | Height | `float` (float) | `4` | min `0`, max `30` | — |
| `ambient` | Ambient | `float` (float) | `0.4` | min `0`, max `1` | — |
| `shine` | Shine | `float` (float) | `0.3` | min `0`, max `1` | — |
| `light` | Light Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |

## Bump Map 2 (`absent.bumpmap2`)

Lights the layer with a movable highlight and a choice of six surface textures.

- **XML `id`**: `absent.bumpmap2`
- **Since**: `5.5.4`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `texture` | Texture | `float` (choice) | `1` | Options: `0` = None, `1` = Canvas Weave, `2` = Crumpled Leather, `3` = Cracked Earth, `4` = Rough Plaster, `5` = Wood Planks, `6` = Paneled Stucco, `7` = Layer Brightness | — |
| `textureScale` | Texture Scale | `float` (float) | `1` | min `0`, max `20` | — |
| `textureStretch` | Texture Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `textureAngle` | Texture Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `textureCrop` | Texture Crop | `float` (float) | `1` | min `0.01`, max `20` | — |
| `mirror` | Mirror | `bool` (switch) | `false` | — | — |
| `coloring` | Coloring | `float` (choice) | `1` | Options: `0` = Black, `1` = Layer Color, `2` = Texture Color | — |
| `textureColor` | Texture Color | `color` (color) | `#ff88ccee` | `#AARRGGBB` | shown when `coloring` in [2] |
| `shadingType` | Shading Type | `float` (choice) | `1` | Options: `0` = Diffuse, `1` = Diffuse and Specular | — |
| `lightIntensity` | Light Intensity | `float` (float) | `1` | min `0`, max `4` | — |
| `shine` | Shine | `float` (float) | `0.8` | min `0`, max `1` | — |
| `spec` | Specular | `float` (float) | `30` | min `0.01`, max `250` | — |
| `ambient` | Ambient | `float` (float) | `0.6` | min `0`, max `2` | — |
| `lightColor` | Light Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `shineColor` | Shine Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `lightDirection` | Light Direction | `vec2` (point) | `75,-75` | `x,y` | — |
| `lightDepth` | Light Depth | `float` (float) | `600` | min `0`, max `4000` | — |
| `height` | Height | `float` (float) | `0.1` | min `-2`, max `2` | — |
| `smoothing` | Smoothing | `float` (float) | `1` | min `0`, max `20` | — |
| `legacy` | Legacy Coordinates | `bool` (switch) | `false` | — | internal/hidden |

## Long Shadow (`absent.longshadow`)

Casts long, parallel shadows from the opaque parts of the layer.

- **XML `id`**: `absent.longshadow`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `angle` | Angle | `float` (angle) | `45` | min `-3600`, max `3600` | — |
| `reach` | Length | `float` (float) | `300` | min `0`, max `4000` | — |
| `color` | Color | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `alpha` | Alpha | `float` (float) | `0.6` | min `0`, max `1`, percent | — |
| `fade` | Fade | `float` (float) | `0.5` | min `0`, max `1`, percent | — |
| `solidity` | Solidity | `float` (float) | `1.0` | min `0`, max `1` | — |
| `fill` | Fill | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `samples` | Samples | `float` (float) | `64` | min `8`, max `512` | — |

## Drop Shadow (`absent.dropshadow`)

Draws a soft shadow of the layer's shape behind it, moved by Offset X and Offset Y. Spread grows the shadow before it fades out.

- **XML `id`**: `absent.dropshadow`
- **Since**: `5.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `color` | Color | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `opacity` | Opacity | `float` (float) | `0.6` | min `0`, max `1`, percent | — |
| `blur` | Softness | `float` (float) | `12` | min `0`, max `300` | — |
| `x` | Offset X | `float` (float) | `12` | min `-2000`, max `2000` | — |
| `y` | Offset Y | `float` (float) | `12` | min `-2000`, max `2000` | — |
| `spread` | Spread | `float` (float) | `0` | min `0`, max `0.95`, percent | — |

## Radial Shadow (`absent.radialshadow`)

Casts long shadows from the opaque parts of the layer, spreading out away from a light point.

- **XML `id`**: `absent.radialshadow`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `light` | Light | `vec2` (point) | `0.3,0.2` | `x,y` | — |
| `reach` | Size | `float` (float) | `0.25` | min `0`, max `1` | — |
| `color` | Color | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `alpha` | Alpha | `float` (float) | `0.1` | min `0`, max `1`, percent | — |
| `fill` | Fill | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `fade` | Fade | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## RGB Split (`absent.rgbsplit`)

Splits the red, green and blue channels: the Center channel stays put and the other two shift in opposite directions along Angle. Light adds the shifted colors, Dark keeps them solid, Mask keeps only where all three overlap and Luma makes the fringes as opaque as they are bright. Average makes each spot as opaque as the share of channels that cover it.

- **XML `id`**: `absent.rgbsplit`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.15` | min `-8`, max `8` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `center` | Center | `float` (choice) | `1` | Options: `0` = R, `1` = G, `2` = B | — |
| `split` | Mode | `float` (choice) | `0` | Options: `0` = Light, `1` = Dark, `2` = Mask, `3` = Luma, `4` = Luma Alpha | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Rays (`absent.rays`)

Shines rays of light out from the bright parts of the layer, away from a center point.

- **XML `id`**: `absent.rays`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `reach` | Length | `float` (float) | `0.15` | min `0`, max `4` | — |
| `intensity` | Intensity | `float` (float) | `1` | min `0`, max `5` | — |
| `threshold` | Threshold | `float` (float) | `0.6` | min `0`, max `1` | — |
| `thresholdAdd` | Threshold Add | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `color` | Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `blend` | Blend | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | — |
| `look` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `look` in [1] |
| `grown` | Scale | `float` (float) | `1` | min `0.001`, max `1000` | internal/hidden |

## Highlights and Shadows (`absent.highlightshadow`)

Recovers or boosts bright highlights and lifts or deepens dark shadows, going by the brightness of each pixel.

- **XML `id`**: `absent.highlightshadow`
- **Aliases**: Highlights & Shadows
- **Since**: `2.5.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `highlights` | Highlights | `float` (float) | `1.0` | min `-1.0`, max `2.0` | — |
| `shadows` | Shadows | `float` (float) | `1.0` | min `-1.0`, max `2.0` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Keep Colour | — |

## Dark Glow (`absent.darkglow`)

Spreads the dark parts of the layer out over the bright ones, like a glow made of shadow.

- **XML `id`**: `absent.darkglow`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Diffusion | `float` (float) | `40` | min `0`, max `300` | — |
| `threshold` | Threshold | `float` (float) | `0.3` | min `0`, max `1` | — |
| `color` | Color | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `blend` | Blend | `float` (float) | `0.25` | min `0`, max `1`, percent | — |
| `alpha` | Alpha | `float` (float) | `0.75` | min `0`, max `1`, percent | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [2] |

## Beat Flash (`absent.beatflash`)

Flashes the layer with a color on every beat. Select your music clip, open its menu and tap Mark Beats first; without beat marks it follows the BPM setting.

- **XML `id`**: `absent.beatflash`
- **Since**: `4.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.8` | min `0`, max `1`, percent | — |
| `color` | Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `decay` | Decay | `float` (float) | `0.4` | min `0.05`, max `2`, unit `s` | — |
| `beats` | Beats | `float` (choice) | `0` | Options: `0` = Every Beat, `1` = Every 2nd Beat, `2` = Every 4th Beat | — |
| `offset` | Offset | `float` (float) | `0` | min `-1`, max `1`, unit `s` | — |
| `bpm` | BPM | `float` (float) | `120` | min `20`, max `300` | — |

## Beat Glow (`absent.beatglow`)

Makes the bright parts of the layer glow on every beat. Select your music clip, open its menu and tap Mark Beats first; without beat marks it follows the BPM setting.

- **XML `id`**: `absent.beatglow`
- **Since**: `4.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `1.5` | min `0`, max `5` | — |
| `threshold` | Threshold | `float` (float) | `0.4` | min `0`, max `1`, percent | — |
| `blur` | Radius | `float` (float) | `24` | min `0`, max `200` | — |
| `color` | Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `decay` | Decay | `float` (float) | `0.4` | min `0.05`, max `2`, unit `s` | — |
| `beats` | Beats | `float` (choice) | `0` | Options: `0` = Every Beat, `1` = Every 2nd Beat, `2` = Every 4th Beat | — |
| `offset` | Offset | `float` (float) | `0` | min `-1`, max `1`, unit `s` | — |
| `bpm` | BPM | `float` (float) | `120` | min `20`, max `300` | — |

## Beat RGB Split (`absent.beatrgbsplit`)

Pulls the red and blue channels apart on every beat. Select your music clip, open its menu and tap Mark Beats first; without beat marks it follows the BPM setting.

- **XML `id`**: `absent.beatrgbsplit`
- **Since**: `4.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.03` | min `0`, max `0.3`, percent | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `decay` | Decay | `float` (float) | `0.4` | min `0.05`, max `2`, unit `s` | — |
| `beats` | Beats | `float` (choice) | `0` | Options: `0` = Every Beat, `1` = Every 2nd Beat, `2` = Every 4th Beat | — |
| `offset` | Offset | `float` (float) | `0` | min `-1`, max `1`, unit `s` | — |
| `bpm` | BPM | `float` (float) | `120` | min `20`, max `300` | — |

## Beat Pulse (`absent.beatpulse`)

Brightens the layer on every beat like a flash of exposure; a negative strength darkens it. Select your music clip, open its menu and tap Mark Beats first; without beat marks it follows the BPM setting.

- **XML `id`**: `absent.beatpulse`
- **Since**: `4.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `1` | min `-4`, max `4` | — |
| `decay` | Decay | `float` (float) | `0.4` | min `0.05`, max `2`, unit `s` | — |
| `beats` | Beats | `float` (choice) | `0` | Options: `0` = Every Beat, `1` = Every 2nd Beat, `2` = Every 4th Beat | — |
| `offset` | Offset | `float` (float) | `0` | min `-1`, max `1`, unit `s` | — |
| `bpm` | BPM | `float` (float) | `120` | min `20`, max `300` | — |

## Light & Shadow (`absent.lightshadow`)

Adds a lamp you can drag around the picture. The cut-out gets a soft glow, light on its edges and a shadow on the floor or wall that turns away from the lamp and grows longer when the lamp is low.

- **XML `id`**: `absent.lightshadow`
- **Aliases**: Lamp, Relight, Cast Shadow
- **Since**: `6.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `light` | Light | `vec2` (point) | `0.15,0.12` | `x,y` | — |
| `color` | Color | `color` (color) | `#ffffc27a` | `#AARRGGBB` | — |
| `brightness` | Brightness | `float` (float) | `1` | min `0`, max `5` | — |
| `glow` | Glow Size | `float` (float) | `1` | min `0`, max `5` | — |
| `behind` | Behind Subject | `bool` (switch) | `false` | — | — |
| `shadow` | Shadow | `float` (choice) | `0` | Options: `0` = Floor, `1` = Wall, `2` = None | — |
| `opacity` | Shadow Strength | `float` (float) | `0.6` | min `0`, max `1`, percent | shown when `shadow` in [0, 1] |
| `softness` | Shadow Softness | `float` (float) | `0.25` | min `0`, max `1`, percent | shown when `shadow` in [0, 1] |
| `flicker` | Flicker | `float` (choice) | `0` | Options: `0` = Off, `1` = Fire, `2` = Bulb, `3` = Neon | — |
| `flickerAmount` | Flicker Amount | `float` (float) | `0.5` | min `0`, max `1`, percent | shown when `flicker` in [1, 2, 3] |
| `subject` | Light on Subject | `float` (float) | `0.6` | min `0`, max `1`, percent | — |
| `distance` | Light Distance | `float` (float) | `1` | min `0.2`, max `5` | — |
| `fade` | Shadow Fade | `float` (float) | `0.4` | min `0`, max `1`, percent | shown when `shadow` in [0] |
| `tilt` | Floor Tilt | `float` (float) | `0.35` | min `0.05`, max `1` | shown when `shadow` in [0] |
| `floor` | Floor | `float` (choice) | `0` | Options: `0` = Auto, `1` = By Hand | shown when `shadow` in [0] |
| `floorAt` | Floor Position | `float` (float) | `1` | min `-2`, max `3`, percent | shown when `shadow` in [0], `floor` in [1] |
| `wall` | Wall Distance | `float` (float) | `0.4` | min `0`, max `3` | shown when `shadow` in [1] |
| `flickerSpeed` | Flicker Speed | `float` (float) | `1` | min `0`, max `5` | shown when `flicker` in [1, 2, 3] |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `100` | shown when `flicker` in [1, 2, 3] |

**Built-in Presets**:
- **Warm Lamp**: `color=#ffb35c`, `light=[0.12, 0.2]`, `brightness=1.1`, `softness=0.3`, `flicker=2`, `flickerAmount=0.2`
- **Sunset**: `color=#ff8442`, `light=[0.92, 0.3]`, `behind=True`, `glow=1.5`, `brightness=1.1`, `softness=0.15`, `fade=0.2`, `distance=1.5`
- **Neon**: `color=#ff2fd0`, `light=[0.94, 0.2]`, `brightness=1.3`, `glow=0.8`, `shadow=1`, `opacity=0.5`, `softness=0.2`, `wall=0.3`, `distance=0.8`, `flicker=3`, `flickerAmount=0.6`
