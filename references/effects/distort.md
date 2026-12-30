# Distortion/Warp Effects (43)

Category ID: `distort`

All effects use `<effect id="absent.<key>" hidden="false">` with `<property name="<param_id>" type="<xml_type>" value="..." />` (or `<kf>` children).

## Swirl (`absent.twirl`)

Twists the layer around Center like a whirlpool, strongest in the middle and fading out at Radius (a share of the layer size). Negative Strength twists the other way. Measure On Screen takes Radius as a share of the screen and eases the twist out smoothly.

- **XML `id`**: `absent.twirl`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `strength` | Strength | `float` (float) | `0.1` | min `-0.5`, max `0.5` | — |
| `radius` | Radius | `float` (float) | `0.3` | min `0`, max `3` | — |
| `reach` | Measure On | `float` (choice) | `0` | Options: `0` = Layer, `1` = Screen | — |
| `edgeStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `edgeStyle` in [2] |

## Pinch/Bulge (`absent.bulge`)

Bulges the layer out like a lens (positive Strength) or pinches it in toward Center (negative) inside a circle of Radius, a share of the layer size. Measure On Screen takes Radius as a share of the screen. Falloff Smooth blends the lens more gently into the rest of the layer.

- **XML `id`**: `absent.bulge`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `amount` | Strength | `float` (float) | `-0.9` | min `-1`, max `1` | — |
| `radius` | Radius | `float` (float) | `0.3` | min `0`, max `2.5` | — |
| `reach` | Measure On | `float` (choice) | `0` | Options: `0` = Layer, `1` = Screen | — |
| `curve` | Falloff | `float` (choice) | `0` | Options: `0` = Classic, `1` = Smooth | — |

## Fisheye (`absent.fisheye`)

One slider from pinch (negative) to bulge (positive) across the whole layer. Zoom To Fill keeps the edges full when pinching.

- **XML `id`**: `absent.fisheye`
- **Aliases**: Barrel, Wide Angle
- **Since**: `6.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Amount | `float` (float) | `50` | min `-100`, max `100` | — |
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `zoom` | Zoom To Fill | `bool` (switch) | `true` | — | — |

## Puppet Pin (`absent.puppet`)

Bends the layer like a puppet: put pins on it, then drag or animate the pins and the picture follows them smoothly.

- **XML `id`**: `absent.puppet`
- **Since**: `4.2.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `falloff` | Falloff | `float` (float) | `1` | min `0.1`, max `4` | — |
| `density` | Triangle Density | `float` (float) | `24` | min `8`, max `48` | — |
| `expansion` | Mesh Expansion | `float` (float) | `0` | min `0`, max `500`, pixels | — |
| `sway` | Sway | `bool` (switch) | `false` | — | — |
| `swayAmount` | Sway Amount | `float` (float) | `15` | min `0`, max `500`, pixels | — |
| `swaySpeed` | Sway Speed | `float` (float) | `1` | min `0`, max `10`, unit `Hz` | — |
| `swayDirection` | Sway Direction | `float` (choice) | `0` | Options: `0` = Angle, `1` = Random | — |
| `swayAngle` | Sway Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `swaySeed` | Sway Seed | `float` (float) | `0` | min `0`, max `1000` | — |
| `swayPins` | Sway Pins | `float` (choice) | `0` | Options: `0` = All, `1` = Selected | — |

## 2D Bones (`absent.bones`)

Puts a skeleton inside a picture, drawing or group: draw bones on it, then turn them and the picture bends with them. Bones follow the bone they hang on, a hand can pull the whole arm, and hair, ears or tails can swing on their own.

- **XML `id`**: `absent.bones`
- **Aliases**: Bones, Rig, Skeleton, Character Rig, Puppet Bones
- **Since**: `6.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `softness` | Softness | `float` (float) | `0.4` | min `0`, max `1`, percent | — |
| `reach` | Reach | `float` (float) | `1` | min `0.1`, max `4`, percent | — |
| `detail` | Detail | `float` (float) | `48` | min `8`, max `96` | — |
| `physics` | Swing | `float` (choice) | `0` | Options: `0` = Off, `1` = Chosen Bones, `2` = All Bones | — |
| `stiffness` | Stiffness | `float` (float) | `120` | min `0`, max `1000` | shown when `physics` in [1, 2] |
| `damping` | Damping | `float` (float) | `6` | min `0`, max `60` | shown when `physics` in [1, 2] |
| `gravity` | Gravity | `float` (float) | `0` | min `-1000`, max `1000` | shown when `physics` in [1, 2] |
| `drag` | Air Drag | `float` (float) | `1` | min `0`, max `60` | shown when `physics` in [1, 2] |
| `wind` | Wind | `float` (float) | `0` | min `-1000`, max `1000` | shown when `physics` in [1, 2] |
| `limit` | Most Swing | `float` (angle) | `120` | min `0`, max `180` | shown when `physics` in [1, 2] |

## Inner Pinch/Bulge (`absent.innerbulge`)

Bulges the layer out or pinches it in inside a circle of Radius around Center, while the edges of the layer stay where they are. Feather is how far in from the edges the layer starts to move; Gaussian keeps the middle evenly magnified with a shorter falloff.

- **XML `id`**: `absent.innerbulge`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | shown when `style` in [1] |
| `strength` | Strength | `float` (float) | `0.5` | min `-1`, max `1` | — |
| `radius` | Radius | `float` (float) | `0.3` | min `0`, max `2.5` | shown when `style` in [1] |
| `feather` | Feather | `float` (float) | `0.1` | min `0`, max `1` | shown when `style` in [1] |
| `gaussian` | Gaussian | `bool` (switch) | `false` | — | shown when `style` in [1] |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Glitch (`absent.glitch`)

Random horizontal block displacement and color channel offsets, changing a few times per second.

- **XML `id`**: `absent.glitch`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `intensity` | Intensity | `float` (float) | `0.5` | min `0.0`, max `1.0` | — |
| `blockHeight` | Block Height | `float` (float) | `20.0` | min `4.0`, max `80.0` | — |
| `seed` | Seed | `float` (float) | `0.0` | min `0.0`, max `1000.0` | — |

## Noise Displace (`absent.noisedisplace`)

Displaces pixels using smooth value noise that animates over time.

- **XML `id`**: `absent.noisedisplace`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Amount | `float` (float) | `30` | min `0`, max `100` | — |
| `scale` | Noise Scale | `float` (float) | `100` | min `5`, max `400` | — |
| `speed` | Animation Speed | `float` (float) | `1` | min `0`, max `5` | — |

## Ripple (`absent.ripple`)

Concentric ripples radiating from a center point with configurable amplitude, wavelength, and speed.

- **XML `id`**: `absent.ripple`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `amplitude` | Amplitude | `float` (float) | `20.0` | min `0.0`, max `100.0` | — |
| `wavelength` | Wavelength | `float` (float) | `30.0` | min `1.0`, max `200.0` | — |
| `speed` | Speed | `float` (float) | `2.0` | min `0.0`, max `10.0` | — |

## Circular Ripple (`absent.circularripple`)

Makes circular ripples spread out from a point, like a drop falling into water. Measure On Screen measures Frequency, Strength and Radius on the screen instead of the layer.

- **XML `id`**: `absent.circularripple`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `frequency` | Frequency | `float` (float) | `20` | min `0`, max `100` | — |
| `strength` | Strength | `float` (float) | `0.03` | min `-1`, max `1` | — |
| `phase` | Phase | `float` (float) | `0` | min `-1000`, max `1000` | — |
| `radius` | Radius | `float` (float) | `0.3` | min `0`, max `0.8` | — |
| `feather` | Feather | `float` (float) | `0.1` | min `0`, max `1` | — |
| `reach` | Measure On | `float` (choice) | `0` | Options: `0` = Layer, `1` = Screen | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Wave Warp (`absent.wavewarp`)

Bends the layer with a sine wave: Spacing sets how many waves cross it, Magnitude how far they push, Angle the direction the waves run and Warp Angle the direction they push. Screen Space sizes the waves to the screen instead of the layer. Cross Magnitude adds a second wave, sized by Cross Spacing, that runs along Warp Angle and pushes along Angle. Origin Screen Bottom Left measures the waves from that corner of the screen on its short side, and Phase then slides them along. Damping fades the waves out toward Damping Anchor, a spot across the layer from 0 to 1 along Angle; Damping Spacing stretches the waves near the anchor above 0 and away from it below 0.

- **XML `id`**: `absent.wavewarp`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `phase` | Phase | `float` (float) | `0` | min `0`, max `500` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `spacing` | Spacing | `float` (float) | `20` | min `0`, max `500` | — |
| `magnitude` | Magnitude | `float` (float) | `4` | min `0`, max `30` | — |
| `warp` | Warp Angle | `float` (angle) | `90` | min `-3600`, max `3600` | — |
| `damping` | Damping | `float` (float) | `0` | min `0`, max `1` | — |
| `dampingSpace` | Damping Spacing | `float` (float) | `0` | min `-1`, max `1` | — |
| `dampingOrigin` | Damping Anchor | `float` (float) | `0.5` | min `0`, max `1` | — |
| `speed` | Speed | `float` (float) | `0` | min `0`, max `10` | — |
| `screenSpace` | Screen Space | `bool` (switch) | `false` | — | — |
| `crossSpacing` | Cross Spacing | `float` (float) | `20` | min `0`, max `500` | — |
| `crossMagnitude` | Cross Magnitude | `float` (float) | `0` | min `0`, max `30` | — |
| `origin` | Origin | `float` (choice) | `0` | Options: `0` = Layer Corner, `1` = Screen Bottom Left | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |
| `axes` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `axes` in [1] |

## Flag Wave (`absent.flagwave`)

Waves the layer like cloth in the wind, with soft light and shade on the folds. Angle sets the direction the flag flies, Pinned Side holds the edge it hangs from.

- **XML `id`**: `absent.flagwave`
- **Aliases**: Cloth, Waving Flag
- **Since**: `6.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Amount | `float` (float) | `6` | min `0`, max `40` | — |
| `waves` | Waves | `float` (float) | `2.5` | min `0.2`, max `12` | — |
| `speed` | Speed | `float` (float) | `0.6` | min `-4`, max `4` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-360`, max `360` | — |
| `pin` | Pinned Side | `float` (float) | `0.8` | min `0`, max `1` | — |
| `shading` | Shading | `float` (float) | `0.6` | min `0`, max `1` | — |

## Turbulent Displace (`absent.turbulentdisplace`)

Pushes the layer around with smooth fractal noise, for fire, water, heat haze or rough natural edges.

- **XML `id`**: `absent.turbulentdisplace`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `parallax` | Parallax | `vec2` (point) | `0,0` | `x,y` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `strength` | Strength | `float` (float) | `0.25` | min `0`, max `2.5` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-50`, max `50` | — |
| `direction` | Direction | `float` (choice) | `0` | Options: `0` = Both, `1` = Horizontal, `2` = Vertical, `3` = Radial, `4` = Twist | — |
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `screenSpace` | Screen Space | `bool` (switch) | `false` | — | — |
| `octaves` | Octaves | `float` (float) | `6` | min `1`, max `9` | — |
| `bias` | Bias | `float` (float) | `0` | min `-1`, max `1` | — |
| `singleAxis` | Single Axis | `bool` (switch) | `true` | — | internal/hidden |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |
| `legacy` | Legacy Coordinates | `float` (float) | `0` | min `0`, max `2` | internal/hidden |
| `axes` | Style | `float` (float) | `0` | min `0`, max `2` | internal/hidden |

## Fractal Warp (`absent.fractalwarp`)

Warps the layer with folded fractal noise, for fire, water and heat shimmer.

- **XML `id`**: `absent.fractalwarp`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.15` | min `0`, max `2` | — |
| `intensity` | Intensity | `float` (float) | `1.0` | min `0`, max `2` | — |
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-50`, max `50` | — |
| `complexity` | Complexity | `float` (float) | `4` | min `1`, max `9` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `parallax` | Parallax | `vec2` (point) | `0,0` | `x,y` | — |
| `screenSpace` | Screen Space | `bool` (switch) | `false` | — | — |
| `screenSize` | Size From | `float` (choice) | `0` | Options: `0` = Layer, `1` = Screen | shown when `screenSpace` in [1] |

## Tiles (`absent.tiles`)

Repeats the layer to fill the screen. Raise Crop to make smaller tiles, with optional mirroring, row offset and rotation. Legacy Scale preserves older projects. Inside Tiles keeps every tile the size of the layer and zooms and turns the picture inside it.

- **XML `id`**: `absent.tiles`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `zoom` | Crop | `float` (float) | `1` | min `0.005`, max `20` | — |
| `offset` | Offset | `float` (float) | `0` | min `-100`, max `100` | — |
| `mirror` | Mirror | `bool` (switch) | `false` | — | — |
| `vertical` | Offset Vertically | `bool` (switch) | `false` | — | — |
| `angle` | Angle | `float` (angle) | `0` | min `-1800`, max `1800` | — |
| `sizing` | Sizing | `float` (choice) | `0` | Options: `0` = Crop, `1` = Legacy Scale, `2` = Inside Tiles | — |
| `sampleInset` | Sampling Inset | `float` (float) | `0` | min `0`, max `2`, pixels | shown when `sizing` in [2] |
| `growth` | Sampling Inset | `vec2` (point) | `0,0` | `x,y` | internal/hidden |

## Hexagon Tiling (`absent.hexagontiling`)

Repeats the middle of the layer in hexagonal tiles that fill the screen.

- **XML `id`**: `absent.hexagontiling`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `scale` | Scale | `float` (float) | `1` | min `0`, max `10` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `mirror` | Mirror | `bool` (switch) | `false` | — | — |
| `lineWidth` | Line Width | `float` (float) | `0` | min `0`, max `1` | — |
| `feather` | Feather | `float` (float) | `0.05` | min `0`, max `1` | — |
| `fit` | Picture | `float` (choice) | `0` | Options: `0` = Full Size, `1` = In Each Tile | — |
| `crop` | Crop | `float` (float) | `1` | min `0.1`, max `10` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `screenSpace` | Screen Space | `bool` (switch) | `false` | — | — |
| `mask` | Mask To Layer | `bool` (switch) | `false` | — | — |
| `edgeStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `edgeStyle` in [2] |
| `twirl` | Rotation | `float` (angle) | `0` | min `-3600`, max `3600` | internal/hidden |
| `alight` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [3] |

## Tile Rotate (`absent.tilerotate`)

Divides the layer into a grid of tiles and turns the picture inside every tile on its own.

- **XML `id`**: `absent.tilerotate`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `rotation` | Rotation | `float` (angle) | `45` | min `-3600`, max `3600` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `count` | Count | `float` (float) | `10` | min `0.5`, max `200` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `random` | Randomize | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `screenSpace` | Screen Space | `bool` (switch) | `false` | — | — |
| `edges` | Edges | `float` (choice) | `0` | Options: `0` = Mirror, `1` = Clear | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |
| `edgeStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `edgeStyle` in [2] |

## Tile Shift (`absent.tileshift`)

Divides the layer into a grid of tiles and slides the picture inside every tile in a random direction.

- **XML `id`**: `absent.tileshift`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.1` | min `0`, max `1` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `count` | Count | `float` (float) | `10` | min `0.5`, max `200` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `screenSpace` | Screen Space | `bool` (switch) | `false` | — | — |
| `edges` | Edges | `float` (choice) | `0` | Options: `0` = Mirror, `1` = Clear | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |
| `edgeStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `edgeStyle` in [2] |

## Hexagon Tile Rotate (`absent.hexagontilerotate`)

Divides the layer into hexagonal tiles and turns the picture inside every tile on its own.

- **XML `id`**: `absent.hexagontilerotate`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `rotation` | Rotation | `float` (angle) | `60` | min `-3600`, max `3600` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `count` | Count | `float` (float) | `10` | min `0.5`, max `200` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `random` | Randomize | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `edgeStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `edgeStyle` in [2] |
| `cellSize` | Cell Size | `float` (float) | `-1` | min `-1`, max `1000` | shown when `edgeStyle` in [2] |
| `warpAngle` | Warp Angle | `float` (angle) | `0` | min `-3600`, max `3600` | shown when `edgeStyle` in [2] |
| `twirl` | Twirl | `float` (float) | `0` | min `-10`, max `10` | shown when `edgeStyle` in [2] |

## Hexagon Tile Shift (`absent.hexagontileshift`)

Divides the layer into hexagonal tiles and slides the picture inside every tile in a random direction.

- **XML `id`**: `absent.hexagontileshift`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.1` | min `0`, max `1` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `count` | Count | `float` (float) | `10` | min `0.5`, max `200` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |

## Squeeze (`absent.squeeze`)

Pinches the middle of the layer inward with positive Strength and bulges it outward with negative Strength. Legacy preserves the shape of older projects. Hourglass also pushes the top and bottom edges out in the middle.

- **XML `id`**: `absent.squeeze`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Strength | `float` (float) | `0` | min `-2`, max `2` | — |
| `shape` | Shape | `float` (choice) | `2` | Options: `0` = Pinch/Bulge, `1` = Legacy, `2` = Hourglass | shown when `shape` in [0, 1] |

## Polar Coordinates (`absent.polar`)

Bends the layer around its center, turning straight lines into circles, or unrolls circles into straight lines. Layout picks which edge of the layer meets in the middle.

- **XML `id`**: `absent.polar`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Interpolation | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `direction` | Type | `float` (choice) | `0` | Options: `0` = Rectangular to Polar, `1` = Polar to Rectangular | — |
| `middle` | Layout | `float` (choice) | `0` | Options: `0` = Top In The Middle, `1` = Bottom In The Middle | — |
| `radius` | Radius | `float` (float) | `0` | min `0`, max `4` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | shown when `style` in [1] |
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `10` | shown when `style` in [1] |
| `repeat` | Repeat | `float` (float) | `1` | min `0`, max `100` | shown when `style` in [1] |
| `mirror` | Mirror | `bool` (switch) | `false` | — | shown when `style` in [1] |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## 360º Viewer (`absent.viewer360`)

Shows a 360° panorama layer through a virtual camera that you can turn and zoom.

- **XML `id`**: `absent.viewer360`
- **Aliases**: 360° Viewer
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `yaw` | Yaw | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `pitch` | Pitch | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `roll` | Roll | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `fov` | Field of View | `float` (float) | `90` | min `1`, max `179` | — |
| `projection` | Output | `float` (choice) | `0` | Options: `0` = View, `1` = Panorama | — |
| `eyeDistance` | Distance | `float` (float) | `0` | min `0`, max `10` | shown when `projection` in [0] |
| `frame` | Frame Aspect | `float` (float) | `0` | min `0`, max `10` | shown when `projection` in [0] |
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `100` | shown when `alight` in [1] |
| `mirror` | Mirror | `bool` (switch) | `false` | — | shown when `alight` in [1] |
| `alight` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [1] |

## 360º Reorient Sphere (`absent.reorient360`)

Turns a 360° panorama layer around inside its sphere, to level the horizon or change where the front is.

- **XML `id`**: `absent.reorient360`
- **Aliases**: 360° Reorient Sphere
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `yaw` | Yaw | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `pitch` | Pitch | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `roll` | Roll | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [2] |

## Stretch Segment (`absent.stretch`)

Cuts the layer along a line and pulls the two halves apart, stretching the pixels on the line into the gap.

- **XML `id`**: `absent.stretch`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `cutAngle` | Angle | `float` (angle) | `0` | min `-360`, max `360` | — |
| `span` | Stretch | `float` (float) | `10` | min `0`, max `900` | — |
| `shift` | Offset | `float` (float) | `0` | min `-2000`, max `2000` | — |
| `spread` | Spread | `float` (float) | `0` | min `0`, max `500` | — |
| `relative` | Measure In Layer Size | `bool` (switch) | `false` | — | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |
| `soften` | Smoothness | `float` (float) | `0` | min `0`, max `1` | — |

## Bend (`absent.bend`)

Bends the layer along a circular arc; the Origin side stays put and the far side turns to the angle you set, a positive angle to the left. Best on long, thin layers.

- **XML `id`**: `absent.bend`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `origin` | Origin | `float` (choice) | `3` | Options: `0` = Left, `1` = Right, `2` = Top, `3` = Bottom | — |
| `amount` | Angle | `float` (angle) | `0` | min `-360`, max `360` | — |
| `start` | Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `before` | Before Start | `float` (choice) | `0` | Options: `0` = Freeze, `1` = Bend to Same Side, `2` = Bend to Opposite Side | — |
| `tuneHead` | Tune Head | `float` (float) | `0.75` | min `0`, max `1`, percent | — |
| `tuneTail` | Tune Tail | `float` (float) | `0.25` | min `0`, max `1`, percent | — |
| `pivot` | Start at Pivot Point | `bool` (switch) | `true` | — | — |

## Curl (`absent.curl`)

Rolls one end of the layer around a circle while the other end stays flat; animate Offset to roll or unroll it. Best on wide, thin layers.

- **XML `id`**: `absent.curl`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `offset` | Offset | `float` (float) | `0.5` | min `-0.5`, max `1.5` | — |
| `radius` | Radius | `float` (float) | `1` | min `0`, max `50` | — |
| `curlFrom` | Curl From | `float` (choice) | `1` | Options: `0` = Left, `1` = Right | — |
| `direction` | Direction | `float` (choice) | `0` | Options: `0` = Up, `1` = Down | — |
| `stretch` | Stretch | `float` (float) | `1` | min `0.01`, max `50` | — |
| `edgeStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `edgeStyle` in [2] |

## Glass (`absent.glass`)

Turns the layer's shape into beveled glass that bends the layers behind it, with a highlight along the rim. Light Soft shows the layer at Fill and lights the glass with Color, brightest along the inner edge of the bevel that faces the light.

- **XML `id`**: `absent.glass`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Bevel | `float` (float) | `24` | min `0`, max `300`, pixels | — |
| `refraction` | Refraction | `float` (float) | `30` | min `-300`, max `300`, pixels | — |
| `angle` | Light Angle | `float` (angle) | `135` | min `-3600`, max `3600` | — |
| `highlight` | Highlight | `float` (float) | `0.6` | min `0`, max `1`, percent | — |
| `color` | Color | `color` (color) | `#ffbfe6ff` | `#AARRGGBB` | — |
| `tint` | Tint | `float` (float) | `0.15` | min `0`, max `1`, percent | — |
| `light` | Light | `float` (choice) | `0` | Options: `0` = Rim, `1` = Soft | — |
| `fill` | Fill | `float` (float) | `0` | min `0`, max `1`, percent | shown when `light` in [1] |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard, `2` = Standard | shown when `style` in [2] |

## Broken Glass (`absent.brokenglass`)

Shatters the picture like a pane of glass hit at the impact point: cracks run out from it, then the shards break loose and fly apart, turning in 3D and falling. Animate Progress from 0 to 100% to go from whole glass to flying pieces. Saved projects keep the Classic look.

- **XML `id`**: `absent.brokenglass`
- **Since**: `5.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `debris` | Debris | `float` (float) | `15` | min `1`, max `30` | shown when `style` in [0] |
| `progress` | Progress | `float` (float) | `0.2` | min `0`, max `1`, percent | shown when `style` in [1] |
| `impact` | Impact Point | `vec2` (point) | `0.5,0.5` | `x,y` | shown when `style` in [1] |
| `pieces` | Pieces | `float` (float) | `14` | min `4`, max `40` | shown when `style` in [1] |
| `force` | Force | `float` (float) | `1` | min `0`, max `4`, percent | shown when `style` in [1] |
| `spin` | Spin | `float` (float) | `180` | min `0`, max `1440`, unit `°` | shown when `style` in [1] |
| `tilt` | 3D Tilt | `float` (float) | `0.6` | min `0`, max `1`, percent | shown when `style` in [1] |
| `gravity` | Gravity | `float` (float) | `0.5` | min `-2`, max `2`, percent | shown when `style` in [1] |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Shatter | — |
| `cracks` | Crack Lines | `float` (float) | `1` | min `0`, max `1`, percent | shown when `style` in [1] |
| `crackWidth` | Crack Width | `float` (float) | `1.5` | min `0`, max `5` | shown when `style` in [1] |
| `crackBright` | Crack Brightness | `float` (float) | `0.85` | min `0`, max `1`, percent | shown when `style` in [1] |
| `edges` | Edge Highlight | `float` (float) | `0.5` | min `0`, max `1`, percent | shown when `style` in [1] |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `1000` | shown when `style` in [1] |

## Displacement Map (`absent.displacementmap`)

Uses the layer's colors to push the layers behind it around, then hides itself; or, with Map set to Layer Below, pushes this layer by the layer beneath.

- **XML `id`**: `absent.displacementmap`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `xchannel` | X | `float` (choice) | `0` | Options: `0` = R, `1` = G, `2` = B, `3` = Luminance | — |
| `ychannel` | Y | `float` (choice) | `1` | Options: `0` = R, `1` = G, `2` = B, `3` = Luminance | — |
| `edges` | Edges | `float` (choice) | `1` | Options: `0` = Repeat, `1` = Mirror, `2` = Clear, `3` = Tile | — |
| `fromCenter` | From Center | `bool` (switch) | `false` | — | — |
| `invert` | Invert | `bool` (switch) | `false` | — | — |
| `map` | Map | `float` (choice) | `0` | Options: `0` = This Layer, `1` = Layer Below | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## Polar Displacement Map (`absent.polardisplacement`)

Turns and pulls the layers behind this one around a center point by the layer's colors, then hides the layer.

- **XML `id`**: `absent.polardisplacement`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `reach` | Inset/Outset | `float` (float) | `0` | min `-1000`, max `1000`, pixels | — |
| `phi` | φ | `float` (choice) | `0` | Options: `0` = Lum, `1` = R, `2` = G, `3` = B, `4` = Alpha | — |
| `rho` | ρ | `float` (choice) | `0` | Options: `0` = Lum, `1` = R, `2` = G, `3` = B, `4` = Alpha | — |
| `edges` | Edges | `float` (choice) | `1` | Options: `0` = Repeat, `1` = Mirror, `2` = Clear, `3` = Tile | — |
| `center` | Center | `vec2` (point) | `0,0` | `x,y` | — |
| `fromCenter` | From Center | `bool` (switch) | `false` | — | — |
| `invert` | Invert | `bool` (switch) | `false` | — | — |

## Omino Glass (`absent.ominoglass`)

Glass made from the layer's brightness: refracts what is behind it with rainbow fringes and lights the surface like a lens.

- **XML `id`**: `absent.ominoglass`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `bevel` | Bevel | `float` (float) | `0.1` | min `0`, max `3` | — |
| `refraction` | Refraction | `float` (float) | `5` | min `-100`, max `100`, pixels | — |
| `aberration` | Chromatic Aberration | `float` (float) | `5` | min `-100`, max `100`, pixels | — |
| `feature` | Feature Size | `float` (float) | `100` | min `5`, max `500` | — |
| `samples` | Smoothing Samples | `float` (float) | `2` | min `1`, max `20` | — |
| `color` | Color | `color` (color) | `#ffff5566` | `#AARRGGBB` | — |
| `blend` | Blend | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `shading` | Shading | `float` (choice) | `1` | Options: `0` = None, `1` = Point Light, `2` = Directional Light | — |
| `intensity` | Intensity | `float` (float) | `1` | min `0`, max `2`, percent | — |
| `shine` | Shine | `float` (float) | `0.8` | min `0`, max `1` | — |
| `specularity` | Specularity | `float` (float) | `30` | min `1`, max `250` | — |
| `ambient` | Ambient | `float` (float) | `0.1` | min `0`, max `1` | — |
| `light` | Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `direction` | Direction | `vec2` (point) | `75,-75` | `x,y` | — |
| `elevation` | Elevation | `float` (float) | `100` | min `-100`, max `800` | — |
| `useLuma` | Use Layer Luminance | `bool` (switch) | `true` | — | — |
| `amount` | Amount | `float` (float) | `0` | min `-1`, max `1`, percent | — |
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-50`, max `50` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [2] |

## Liquid Glass (`absent.liquidglass`)

Turns the layer's shape into clear, rounded glass like a phone button: the layers behind bend most near the rim, with a bright edge on the lit side and a softer one opposite. Frost blurs what is behind it and Rainbow Edge splits the colors at the rim.

- **XML `id`**: `absent.liquidglass`
- **Since**: `4.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Edge | `float` (float) | `40` | min `0`, max `300`, pixels | — |
| `refraction` | Bend | `float` (float) | `45` | min `-300`, max `300`, pixels | — |
| `frost` | Frost | `float` (float) | `3` | min `0`, max `40`, pixels | — |
| `dispersion` | Rainbow Edge | `float` (float) | `0.3` | min `0`, max `1`, percent | — |
| `angle` | Light Angle | `float` (angle) | `135` | min `-3600`, max `3600` | — |
| `highlight` | Highlight | `float` (float) | `0.8` | min `0`, max `1`, percent | — |
| `color` | Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | — |
| `tint` | Tint | `float` (float) | `0.08` | min `0`, max `1`, percent | — |

## Pixelate (`absent.pixelate`)

Turns the layer into blocks of one color each, taken from the middle of the block, on a grid centered on the layer (or on the frame with Screen Space). Stretch, Offset and Angle shape the grid and Vignette darkens each block toward its edges.

- **XML `id`**: `absent.pixelate`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blockSize` | Size | `float` (float) | `20` | min `1`, max `500` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `vignette` | Vignette | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `screenSpace` | Screen Space | `bool` (switch) | `false` | — | — |
| `centerCell` | Center Cell | `bool` (switch) | `false` | — | shown when `screenSpace` in [1] |
| `threshold` | Threshold | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `saturation` | Saturation | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `edges` | Edges | `float` (choice) | `0` | Options: `0` = Mirror, `1` = Clear | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |
| `edgeStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `edgeStyle` in [2] |

## Kaleidoscope (`absent.kaleidoscope`)

Mirrored slices around a point.

- **XML `id`**: `absent.kaleidoscope`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `segments` | Segments | `float` (float) | `6` | min `1`, max `64` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-360`, max `360` | — |
| `mirror` | Mirror | `bool` (switch) | `true` | — | — |
| `direction` | Direction | `float` (choice) | `0` | Options: `0` = Clockwise, `1` = Counterclockwise | — |
| `edgeStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `edgeStyle` in [2] |

## Mirror (`absent.mirror`)

Reflects one half of the image across a mirror line defined by an angle and a center point.

- **XML `id`**: `absent.mirror`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `angle` | Angle | `float` (angle) | `90` | min `0`, max `360` | — |
| `center` | Center | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Fold, `1` = Flip | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | shown when `style` in [1] |
| `offset` | Offset | `float` (float) | `0` | min `-2`, max `2` | shown when `style` in [1] |
| `blend` | Blend | `float` (choice) | `0` | Options: `0` = Normal, `1` = Multiply, `2` = Screen | shown when `style` in [1] |
| `cover` | Copy | `float` (choice) | `0` | Options: `0` = Over, `1` = Replace, `2` = Under | shown when `style` in [1], `blend` in [0] |

## Beat Glitch (`absent.beatglitch`)

Breaks the layer into shifted slices with split colors on every beat. Select your music clip, open its menu and tap Mark Beats first; without beat marks it follows the BPM setting.

- **XML `id`**: `absent.beatglitch`
- **Since**: `4.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.5` | min `0`, max `1`, percent | — |
| `slices` | Slices | `float` (float) | `14` | min `1`, max `100` | — |
| `decay` | Decay | `float` (float) | `0.4` | min `0.05`, max `2`, unit `s` | — |
| `beats` | Beats | `float` (choice) | `0` | Options: `0` = Every Beat, `1` = Every 2nd Beat, `2` = Every 4th Beat | — |
| `offset` | Offset | `float` (float) | `0` | min `-1`, max `1`, unit `s` | — |
| `bpm` | BPM | `float` (float) | `120` | min `20`, max `300` | — |

## VHS (`absent.vhs`)

Looks like an old video tape: color bleed, smeared lines, scanlines, tape noise and rolling tracking bands.

- **XML `id`**: `absent.vhs`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `chroma` | Color Bleed | `float` (float) | `4` | min `0`, max `40` | — |
| `smear` | Smear | `float` (float) | `2` | min `0`, max `20` | — |
| `scanlines` | Scanlines | `float` (float) | `0.3` | min `0`, max `1` | — |
| `noise` | Noise | `float` (float) | `0.3` | min `0`, max `1` | — |
| `tracking` | Tracking | `float` (float) | `0.5` | min `0`, max `1` | — |
| `wobble` | Wobble | `float` (float) | `1.5` | min `0`, max `20` | — |
| `saturation` | Saturation | `float` (float) | `0.7` | min `0`, max `2` | — |
| `headSwitch` | Head Switching | `bool` (switch) | `true` | — | — |
| `seed` | Seed | `float` (float) | `1` | min `0`, max `1000` | — |

## Datamosh (`absent.datamosh`)

Between the start and end times, in seconds from the beginning of the layer, the picture stops refreshing and is dragged around by the motion that follows, as if a key frame were missing. Video layers are smeared by their real motion, other layers by moving blocks.

- **XML `id`**: `absent.datamosh`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `start` | Start | `float` (float) | `0` | min `0`, max `3600`, clamped to layer duration (s), unit `s` | — |
| `end` | End | `float` (float) | `2` | min `0`, max `3600`, clamped to layer duration (s), unit `s` | after `start` |
| `intensity` | Intensity | `float` (float) | `1` | min `0`, max `4`, percent | — |
| `block` | Block Size | `float` (float) | `16` | min `1`, max `128` | — |
| `decay` | Decay | `float` (float) | `0.05` | min `0`, max `1`, percent | — |
| `glitch` | Glitch | `float` (float) | `0.1` | min `0`, max `1`, percent | — |
| `bloom` | Bloom | `float` (float) | `0.3` | min `0`, max `0.95`, percent | — |

## Sprite Corruption (`absent.spritecorruption`)

Tears a character or layer into flickering horizontal slices with RGB channel splitting, swapped or inverted blocks, mirrored bands and static noise in abrupt bursts.

- **XML `id`**: `absent.spritecorruption`
- **Since**: `5.6.3`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `slices` | Slices | `float` (float) | `12` | min `3`, max `40` | — |
| `offsetMin` | Offset Min | `float` (float) | `-16` | min `-200`, max `200`, pixels | — |
| `offsetMax` | Offset Max | `float` (float) | `32` | min `-200`, max `200`, pixels | — |
| `density` | Density | `float` (float) | `0.5` | min `0`, max `1`, percent | — |
| `channelSplit` | Channel Split | `float` (float) | `6` | min `0`, max `20`, pixels | — |
| `blockSize` | Block Size | `float` (float) | `16` | min `4`, max `48`, pixels | — |
| `blocks` | Blocks | `float` (float) | `0.35` | min `0`, max `1`, percent | — |
| `staticAmount` | Static | `float` (float) | `0.3` | min `0`, max `1`, percent | — |
| `rate` | Rate | `float` (float) | `12` | min `2`, max `30`, unit `Hz` | — |
| `burst` | Burst | `float` (float) | `0.6` | min `0`, max `1`, percent | — |
| `pixelSnap` | Pixel Snap | `bool` (switch) | `false` | — | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `1000` | — |

## Code Disintegration (`absent.codedisintegration`)

Sweeps a disintegration front across the layer, decoding pixels into falling digital code columns with glowing heads and fading trails.

- **XML `id`**: `absent.codedisintegration`
- **Since**: `5.6.3`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `progress` | Progress | `float` (float) | `0.5` | min `0`, max `1`, percent | — |
| `direction` | Direction | `float` (choice) | `0` | Options: `0` = Top to Bottom, `1` = Bottom to Top, `2` = Left to Right, `3` = Dissolve, `4` = Brightness | — |
| `bandWidth` | Band Width | `float` (float) | `0.3` | min `0.05`, max `1`, percent | — |
| `cellSize` | Cell Size | `float` (float) | `16` | min `8`, max `40`, pixels | — |
| `fallSpeed` | Fall Speed | `float` (float) | `1.2` | min `0`, max `5` | — |
| `trailLength` | Trail Length | `float` (float) | `12` | min `3`, max `40` | — |
| `changeRate` | Glyph Rate | `float` (float) | `8` | min `0`, max `30`, unit `Hz` | — |
| `codeColor` | Code Color | `color` (color) | `#ff3cff6b` | `#AARRGGBB` | — |
| `keepColor` | Keep Image Color | `float` (float) | `0.65` | min `0`, max `1`, percent | — |
| `headGlow` | Head Glow | `float` (float) | `0.85` | min `0`, max `1`, percent | — |
| `background` | Background | `float` (choice) | `0` | Options: `0` = Transparent, `1` = Dark | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `1000` | — |

## Pixel Sort (`absent.pixelsort`)

Finds runs of pixels matching a threshold mask along rows, columns or an angle and sorts each span in place by brightness, hue, saturation or RGB channel.

- **XML `id`**: `absent.pixelsort`
- **Since**: `5.6.3`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `direction` | Direction | `float` (choice) | `0` | Options: `0` = Horizontal, `1` = Vertical, `2` = Angle | — |
| `angle` | Angle | `float` (angle) | `0` | min `-180`, max `180` | shown when `direction` in [2] |
| `sortBy` | Sort By | `float` (choice) | `0` | Options: `0` = Brightness, `1` = Hue, `2` = Saturation, `3` = Red, `4` = Green, `5` = Blue | — |
| `order` | Order | `float` (choice) | `0` | Options: `0` = Ascending, `1` = Descending | — |
| `lower` | Lower Threshold | `float` (float) | `0.25` | min `0`, max `1`, percent | — |
| `upper` | Upper Threshold | `float` (float) | `0.8` | min `0`, max `1`, percent | — |
| `maskMode` | Mask Mode | `float` (choice) | `0` | Options: `0` = Inside, `1` = Outside | — |
| `maxSpan` | Max Span | `float` (float) | `256` | min `4`, max `2048`, pixels | — |
| `jitter` | Row Jitter | `float` (float) | `0` | min `0`, max `0.5`, percent | — |
| `amount` | Amount | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `showMask` | Show Mask | `bool` (switch) | `false` | — | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `1000` | — |

## Bitwise Corruption (`absent.bitwisecorruption`)

Applies databending artifacts using bitwise byte operations, coordinate XOR pixel swaps, wrapped block row shifts, macroblock quantization and YCbCr chroma corruption.

- **XML `id`**: `absent.bitwisecorruption`
- **Since**: `5.6.3`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `operation` | Operation | `float` (choice) | `0` | Options: `0` = XOR, `1` = AND, `2` = OR, `3` = Shift | — |
| `blockSize` | Block Size | `float` (float) | `16` | min `4`, max `64`, pixels | — |
| `amount` | Amount | `float` (float) | `0.3` | min `0`, max `1`, percent | — |
| `bits` | Bits | `float` (float) | `3` | min `0`, max `8` | — |
| `coordXor` | Coordinate XOR | `float` (float) | `2` | min `0`, max `6` | — |
| `quantize` | Quantize Levels | `float` (float) | `32` | min `2`, max `64` | — |
| `chromaShift` | Chroma Shift | `float` (float) | `0.35` | min `0`, max `1`, percent | — |
| `rate` | Rate | `float` (float) | `8` | min `0`, max `30`, unit `Hz` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `1000` | — |
