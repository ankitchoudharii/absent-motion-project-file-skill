# Blur Effects (24)

Category ID: `blur`

All effects use `<effect id="absent.<key>" hidden="false">` with `<property name="<param_id>" type="<xml_type>" value="..." />` (or `<kf>` children).

## Blur (`absent.blur`)

A smooth, even blur. Shape Box averages an even square around each point instead.

- **XML `id`**: `absent.blur`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `10` | min `0`, max `300` | — |
| `shape` | Shape | `float` (choice) | `0` | Options: `0` = Smooth, `1` = Box, `2` = Fast Box | — |
| `iterations` | Iterations | `float` (float) | `3` | min `1`, max `20` | shown when `shape` in [2] |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## Box Blur (`absent.boxblur`)

Blurs the layer by averaging an even square of nearby pixels. Strength sets how far the blur reaches; Gaussian Blur is smoother.

- **XML `id`**: `absent.boxblur`
- **Since**: `5.3.2`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.15` | min `0`, max `1` | — |
| `scale` | Scale | `float` (float) | `329` | min `0`, max `1000` | internal/hidden |
| `shape` | Shape | `float` (choice) | `1` | Options: `0` = Smooth, `1` = Box, `2` = Fast Box | internal/hidden |
| `iterations` | Iterations | `float` (float) | `3` | min `1`, max `20` | internal/hidden |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | internal/hidden |

## Gaussian Blur (`absent.gaussianblur`)

A smooth, soft blur. Strength sets how far the blur reaches.

- **XML `id`**: `absent.gaussianblur`
- **Since**: `5.3.2`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.15` | min `0`, max `1` | — |
| `scale` | Scale | `float` (float) | `196` | min `0`, max `1000` | internal/hidden |

## Inner Blur (`absent.innerblur`)

Blurs the picture inside the layer while keeping its outline sharp.

- **XML `id`**: `absent.innerblur`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Strength | `float` (float) | `20` | min `0`, max `300` | — |
| `iterations` | Iterations | `float` (float) | `2` | min `1`, max `20` | internal/hidden |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [2] |

## Directional Blur (`absent.directionalblur`)

Motion blur by averaging samples along a directional angle. Spread Both Sides blurs evenly forward and back.

- **XML `id`**: `absent.directionalblur`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blurLength` | Length | `float` (float) | `20` | min `0`, max `2000` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `spread` | Spread | `float` (choice) | `0` | Options: `0` = One Side, `1` = Both Sides | — |

## Motion Blur (`absent.motionblur`)

Blurs the layer along the way it moves, turns and grows, from its keyframes and from motion effects such as Auto-Shake and Oscillate. Tune scales the blur. The preview shows a quicker blur unless Full Blur is on.

- **XML `id`**: `absent.motionblur`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `tune` | Tune | `float` (float) | `1` | min `0`, max `4` | — |
| `position` | Position | `bool` (switch) | `true` | — | — |
| `scale` | Scale | `bool` (switch) | `true` | — | — |
| `rotation` | Angle | `bool` (switch) | `true` | — | — |

## Smear (`absent.smear`)

Smears the layer in one direction by a fixed length, as if it moved fast.

- **XML `id`**: `absent.smear`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `angle` | Direction | `float` (angle) | `0` | min `-360`, max `360` | — |
| `length` | Length | `float` (float) | `40` | min `0`, max `1000` | — |

## Warp Blur (`absent.warpblur`)

Smears the layer along smooth fractal noise, so each spot streaks a different length and way. Direction picks the way the streaks run, Single Axis keeps them to that way only, and Bias pushes every streak the same way.

- **XML `id`**: `absent.warpblur`
- **Since**: `5.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `parallax` | Parallax | `vec2` (point) | `0,0` | `x,y` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `strength` | Strength | `float` (float) | `0.25` | min `0`, max `2` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-50`, max `50` | — |
| `direction` | Direction | `float` (choice) | `4` | Options: `0` = Horizontal, `1` = Vertical, `2` = Both, `3` = Radial, `4` = Spiral, `5` = Twist | — |
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `singleAxis` | Single Axis | `bool` (switch) | `true` | — | — |
| `screenSpace` | Screen Space | `bool` (switch) | `false` | — | — |
| `octaves` | Octaves | `float` (float) | `6` | min `1`, max `9` | — |
| `bias` | Bias | `float` (float) | `0` | min `-1`, max `1` | — |

## Zoom Blur (`absent.radialblur`)

Applies a radial zoom blur by averaging samples along rays from a center point with adjustable strength. Adaptive makes the streaks grow with the distance from the center; turned off, every streak has the same length.

- **XML `id`**: `absent.radialblur`
- **Aliases**: Radial Blur

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `zoom` | Strength | `float` (float) | `0.15` | min `0.0`, max `1.0` | — |
| `adaptive` | Adaptive | `bool` (switch) | `true` | — | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Chromatic Zoom Blur (`absent.chromaticzoomblur`)

A zoom blur from a center point that pulls blue inwards and red outwards, so edges spread into rainbow fringes.

- **XML `id`**: `absent.chromaticzoomblur`
- **Since**: `4.2.1`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `amount` | Strength | `float` (float) | `0.15` | min `0.0`, max `1.9` | — |
| `sampling` | Sampling | `float` (choice) | `0` | Options: `0` = Linear, `1` = Rays | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Zoom Streaks (`absent.zoomstreaks`)

Makes streaks that shoot out from a point by scaling copies of the layer around it and keeping the brightest pixels. Average gives a zoom blur. R, G, B and A choose per channel whether the copies keep the lowest, highest or average value, or leave that channel alone.

- **XML `id`**: `absent.zoomstreaks`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `zoom` | Strength | `float` (float) | `0.15` | min `0`, max `1` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `bias` | Bias | `float` (float) | `0` | min `-1`, max `1`, percent | — |
| `r` | R | `float` (choice) | `1` | Options: `0` = Min, `1` = Max, `2` = Avg, `3` = Off | — |
| `g` | G | `float` (choice) | `1` | Options: `0` = Min, `1` = Max, `2` = Avg, `3` = Off | — |
| `b` | B | `float` (choice) | `1` | Options: `0` = Min, `1` = Max, `2` = Avg, `3` = Off | — |
| `a` | A | `float` (choice) | `1` | Options: `0` = Min, `1` = Max, `2` = Avg, `3` = Off | — |
| `alight` | Layout | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard, `2` = Standard, `3` = Standard | shown when `alight` in [2] |

## Spin Streaks (`absent.spinstreaks`)

Makes arc-shaped streaks by turning copies of the layer around a point and blending where they overlap. R, G, B and A choose per channel whether the copies keep the lowest, highest or average value, or leave that channel alone.

- **XML `id`**: `absent.spinstreaks`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `sweep` | Sweep | `float` (angle) | `5` | min `0`, max `360` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `bias` | Bias | `float` (float) | `0` | min `-1`, max `1`, percent | — |
| `r` | R | `float` (choice) | `1` | Options: `0` = Min, `1` = Max, `2` = Avg, `3` = Off | — |
| `g` | G | `float` (choice) | `1` | Options: `0` = Min, `1` = Max, `2` = Avg, `3` = Off | — |
| `b` | B | `float` (choice) | `1` | Options: `0` = Min, `1` = Max, `2` = Avg, `3` = Off | — |
| `a` | A | `float` (choice) | `1` | Options: `0` = Min, `1` = Max, `2` = Avg, `3` = Off | — |

## Linear Streaks (`absent.linearstreaks`)

Makes straight streaks by sliding copies of the layer along an angle and blending where they overlap. Blending Off leaves the layer as it is. Copies Every Pixel lays one copy on each pixel of Length instead of 48 spread along it.

- **XML `id`**: `absent.linearstreaks`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `reach` | Length | `float` (float) | `100` | min `0`, max `4000` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `bias` | Bias | `float` (float) | `0` | min `-1`, max `1`, percent | — |
| `mode` | Blending | `float` (choice) | `0` | Options: `0` = Lighten, `1` = Average, `2` = Darken, `3` = Off | — |
| `copies` | Copies | `float` (choice) | `0` | Options: `0` = Spaced, `1` = Every Pixel | — |

## Streak Strips (`absent.streakstrips`)

Cuts the layer into parallel strips and stretches one line of the picture across each strip, like a glitchy scan.

- **XML `id`**: `absent.streakstrips`
- **Since**: `5.3.2`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `10` | min `0`, max `500` | — |
| `angle` | Angle | `float` (angle) | `45` | min `-360`, max `360` | — |
| `phase` | Phase | `float` (float) | `0` | min `-1000`, max `1000` | — |
| `maskToLayer` | Mask To Layer | `bool` (switch) | `false` | — | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |

## Spin Blur (`absent.spinblur`)

Blurs the layer in circles around a point, as if it were spinning.

- **XML `id`**: `absent.spinblur`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `sweep` | Angle | `float` (angle) | `5` | min `0`, max `360` | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Vortex Blur (`absent.vortexblur`)

Blurs the layer in a whirl around Center, strongest in the middle and fading out at Radius (a share of the screen). Color Aberration spreads the red, green and blue channels apart around Center Channel.

- **XML `id`**: `absent.vortexblur`
- **Since**: `5.3.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `strength` | Strength | `float` (float) | `0.1` | min `0`, max `1` | — |
| `radius` | Radius | `float` (float) | `0.3` | min `0.01`, max `3` | — |
| `aberration` | Color Aberration | `float` (float) | `0` | min `0`, max `1` | — |
| `centerChannel` | Center Channel | `float` (choice) | `1` | Options: `0` = Red, `1` = Green, `2` = Blue | — |

## Lens Blur (`absent.lensblur`)

A spinning blur that leaves a sharp area around the center and grows towards the edges. Blur Zoom smears outward from the center instead, past the layer's edges.

- **XML `id`**: `absent.lensblur`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `sweep` | Angle | `float` (angle) | `10` | min `0`, max `360` | — |
| `radius` | Radius | `float` (float) | `0.25` | min `0`, max `2` | — |
| `feather` | Feather | `float` (float) | `0.25` | min `0`, max `2` | — |
| `blur` | Blur | `float` (choice) | `0` | Options: `0` = Spin, `1` = Zoom | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Mask Blur (`absent.maskblur`)

Blurs the layers behind this one inside its shape; brighter parts of the layer blur more, so a gradient makes a tilt-shift.

- **XML `id`**: `absent.maskblur`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `30` | min `0`, max `300`, pixels | — |
| `invert` | Invert | `bool` (switch) | `false` | — | — |

## Mosaic (`absent.mosaic`)

Divides the layer into squares and fills each one with its average color.

- **XML `id`**: `absent.mosaic`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `20` | min `1`, max `500` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `average` | Average | `float` (choice) | `0` | Options: `0` = Cell, `1` = Corner | — |
| `cellSize` | Size | `float` (float) | `-1` | min `-1`, max `2000` | shown when `average` in [2] |

## Sharpen (`absent.sharpen`)

Applies an unsharp mask using a 3x3 neighborhood to enhance fine details.

- **XML `id`**: `absent.sharpen`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `sharpness` | Strength | `float` (float) | `1` | min `0`, max `20` | — |
| `radius` | Radius | `float` (float) | `1.0` | min `1.0`, max `10` | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Unsharp Mask (`absent.unsharpmask`)

Sharpens by adding back the difference between the layer and a blurred copy of it. Strength sets how wide the blur is, Amount how much is added back, and Threshold above 50% leaves small differences alone. Mask Color Red shows the mask in red where the brightness differs from the blurred copy by more than Threshold above 50%.

- **XML `id`**: `absent.unsharpmask`
- **Since**: `2.5.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blurRadius` | Strength | `float` (float) | `0.02` | min `0.0`, max `2.0` | — |
| `amount` | Amount | `float` (float) | `0.5` | min `0.0`, max `2`, percent | — |
| `threshold` | Threshold | `float` (float) | `0.5` | min `-0.5`, max `1`, percent | — |
| `showMask` | Show Mask | `bool` (switch) | `false` | — | — |
| `maskColor` | Mask Color | `float` (choice) | `0` | Options: `0` = Gray, `1` = Red | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [2] |

## Denoise (`absent.denoise`)

Removes image noise with an edge-preserving bilateral filter that averages nearby pixels only when their colors are similar.

- **XML `id`**: `absent.denoise`
- **Since**: `2.5.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.5` | min `0.0`, max `1.0` | — |
| `radius` | Radius | `float` (float) | `2.0` | min `1.0`, max `6.0` | — |
| `detail` | Detail | `float` (float) | `0.5` | min `0.0`, max `1.0` | — |

## True Motion Blur (`absent.shutterblur`)

Blurs the layer along the way it really moves, turns and grows, like a camera shutter. A wider shutter angle gives longer trails and more samples give smoother ones. The preview shows a quicker blur unless Full Blur is on.

- **XML `id`**: `absent.shutterblur`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `shutter` | Shutter Angle | `float` (angle) | `180` | min `0`, max `360` | — |
| `samples` | Samples | `float` (float) | `8` | min `2`, max `32` | — |

## Beat Blur (`absent.beatblur`)

Hits every beat with a zoom blur that clears as the beat fades. Select your music clip, open its menu and tap Mark Beats first; without beat marks it follows the BPM setting.

- **XML `id`**: `absent.beatblur`
- **Since**: `4.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.12` | min `0`, max `1`, percent | — |
| `decay` | Decay | `float` (float) | `0.4` | min `0.05`, max `2`, unit `s` | — |
| `beats` | Beats | `float` (choice) | `0` | Options: `0` = Every Beat, `1` = Every 2nd Beat, `2` = Every 4th Beat | — |
| `offset` | Offset | `float` (float) | `0` | min `-1`, max `1`, unit `s` | — |
| `bpm` | BPM | `float` (float) | `120` | min `20`, max `300` | — |
