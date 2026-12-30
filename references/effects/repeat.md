# Repeat Effects (11)

Category ID: `repeat`

All effects use `<effect id="absent.<key>" hidden="false">` with `<property name="<param_id>" type="<xml_type>" value="..." />` (or `<kf>` children).

## Tile (`absent.tile`)

Repeats the picture in a grid.

- **XML `id`**: `absent.tile`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `scale` | Scale | `float` (float) | `0.5` | min `0.02`, max `20` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `mirror` | Mirror | `bool` (switch) | `false` | — | — |

## Repeat (`absent.repeat`)

Dynamically generates multiple copies of the layer.

- **XML `id`**: `absent.repeat`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `10` | min `0`, max `9999` | — |
| `time` | Time | `float` (float) | `0` | min `0`, max `9999` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `scale` | Scale | `float` (float) | `1` | min `0`, max `10` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Video Feedback (`absent.videofeedback`)

Draws the layer inside itself again and again, like a camera pointed at its own screen. With Frame by Frame on, each copy shows the layer from one frame earlier, so movement leaves trails that swirl into the tunnel.

- **XML `id`**: `absent.videofeedback`
- **Since**: `4.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `copies` | Copies | `float` (float) | `24` | min `1`, max `64` | — |
| `zoom` | Zoom | `float` (float) | `0.85` | min `0.1`, max `1.5` | — |
| `rotation` | Rotation | `float` (angle) | `0` | min `-180`, max `180` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `center` | Center | `vec2` (point) | `0,0` | `x,y` | — |
| `useLayerTransform` | Use Layer Transform | `bool` (switch) | `true` | — | — |
| `fade` | Fade | `float` (float) | `0.9` | min `0`, max `1` | — |
| `hueShift` | Hue Shift | `float` (angle) | `0` | min `-180`, max `180` | — |
| `trails` | Frame by Frame | `bool` (switch) | `true` | — | — |
| `delay` | Delay | `float` (float) | `0` | min `0`, max `1`, unit `s` | — |
| `blend` | Blend | `float` (choice) | `0` | Options: `0` = Normal, `1` = Add, `2` = Screen | — |

## Linear Repeat (`absent.linearrepeat`)

Dynamically generates multiple copies of the layer, arranged along a line.

- **XML `id`**: `absent.linearrepeat`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `5` | min `0`, max `150` | — |
| `position` | Position | `vec2` (point) | `500,0` | `x,y` | — |
| `rangePosition` | Range Position | `vec2` (point) | `0,0` | `x,y` | — |
| `rangeScale` | Range Scale | `float` (float) | `1` | min `0`, max `10` | — |
| `rangeRotation` | Range Rotation | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `rangeOpacity` | Range Opacity | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `fillColor` | Fill Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `fillAmount` | Fill Amount | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `rangeStart` | Range Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `rangeEnd` | Range End | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `rangeOffset` | Range Offset | `float` (float) | `0` | min `-10`, max `10`, percent | — |
| `easing` | Easing | `float` (choice) | `0` | Options: `0` = Linear, `1` = Ease In, `2` = Ease Out, `3` = Ease In Out | — |
| `randomOrder` | Random Order | `bool` (switch) | `false` | — | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `9999` | — |
| `copyDelay` | Delay per copy | `float` (float) | `0` | min `-60`, max `60`, unit `s` | — |
| `randomPosition` | Random Position | `vec2` (point) | `0,0` | `x,y` | — |
| `randomRotation` | Random Rotation | `float` (angle) | `0` | min `0`, max `3600` | — |
| `randomScale` | Random Scale | `float` (float) | `0` | min `0`, max `10`, percent | — |
| `randomOpacity` | Random Opacity | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |
| `alight` | Layout | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## Radial Repeat (`absent.radialrepeat`)

Dynamically generates multiple copies of the layer, arranged in a circular pattern.

- **XML `id`**: `absent.radialrepeat`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `8` | min `0`, max `150` | — |
| `radius` | Radius | `float` (float) | `300` | min `0`, max `2000` | — |
| `orientation` | Orientation | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `sweep` | Sweep | `float` (angle) | `360` | min `-3600`, max `3600` | — |
| `scale` | Scale | `float` (float) | `1` | min `0`, max `10` | — |
| `rangePosition` | Range Position | `vec2` (point) | `0,0` | `x,y` | — |
| `rangeScale` | Range Scale | `float` (float) | `1` | min `0`, max `10` | — |
| `rangeRotation` | Range Rotation | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `rangeOpacity` | Range Opacity | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `fillColor` | Fill Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `fillAmount` | Fill Amount | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `rangeStart` | Range Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `rangeEnd` | Range End | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `rangeOffset` | Range Offset | `float` (float) | `0` | min `-10`, max `10`, percent | — |
| `easing` | Easing | `float` (choice) | `0` | Options: `0` = Linear, `1` = Ease In, `2` = Ease Out, `3` = Ease In Out | — |
| `randomOrder` | Random Order | `bool` (switch) | `false` | — | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `9999` | — |
| `copyDelay` | Delay per copy | `float` (float) | `0` | min `-60`, max `60`, unit `s` | — |
| `randomPosition` | Random Position | `vec2` (point) | `0,0` | `x,y` | — |
| `randomRotation` | Random Rotation | `float` (angle) | `0` | min `0`, max `3600` | — |
| `randomScale` | Random Scale | `float` (float) | `0` | min `0`, max `10`, percent | — |
| `randomOpacity` | Random Opacity | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |
| `alight` | Layout | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## Scatter Repeat (`absent.scatterrepeat`)

Makes copies of the layer and scatters them at random inside a circle around it. Evolution moves the copies around; Scatter Seed picks a different pattern.

- **XML `id`**: `absent.scatterrepeat`
- **Since**: `5.1.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `20` | min `0`, max `150` | — |
| `radius` | Radius | `float` (float) | `300` | min `0`, max `2000` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-100`, max `100` | — |
| `scatterSeed` | Scatter Seed | `float` (float) | `0` | min `0`, max `9999` | — |
| `rangePosition` | Range Position | `vec2` (point) | `0,0` | `x,y` | — |
| `rangeScale` | Range Scale | `float` (float) | `1` | min `0`, max `10` | — |
| `rangeRotation` | Range Rotation | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `rangeOpacity` | Range Opacity | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `fillColor` | Fill Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `fillAmount` | Fill Amount | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `rangeStart` | Range Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `rangeEnd` | Range End | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `rangeOffset` | Range Offset | `float` (float) | `0` | min `-10`, max `10`, percent | — |
| `easing` | Easing | `float` (choice) | `0` | Options: `0` = Linear, `1` = Ease In, `2` = Ease Out, `3` = Ease In Out | — |
| `randomOrder` | Random Order | `bool` (switch) | `false` | — | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `9999` | — |
| `copyDelay` | Delay per copy | `float` (float) | `0` | min `-60`, max `60`, unit `s` | — |
| `randomPosition` | Random Position | `vec2` (point) | `0,0` | `x,y` | — |
| `randomRotation` | Random Rotation | `float` (angle) | `0` | min `0`, max `3600` | — |
| `randomScale` | Random Scale | `float` (float) | `0` | min `0`, max `10`, percent | — |
| `randomOpacity` | Random Opacity | `float` (float) | `0` | min `0`, max `1`, percent | — |

## Popcorn (`absent.popcorn`)

Copies of the layer pop up one after another at random places, each with a bouncy grow and a small tilt, until the area is full; then it starts again. Put it on a word, sticker or picture.

- **XML `id`**: `absent.popcorn`
- **Aliases**: Pop Up, Sticker Pop
- **Since**: `6.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `12` | min `1`, max `150` | — |
| `interval` | Time Between Pops | `float` (float) | `0.12` | min `0`, max `5`, unit `s` | — |
| `popTime` | Pop Length | `float` (float) | `0.3` | min `0.01`, max `3`, unit `s` | — |
| `bounce` | Bounce | `float` (float) | `1` | min `0`, max `4` | — |
| `area` | Area | `vec2` (point) | `400,300` | `x,y` | — |
| `tilt` | Tilt | `float` (angle) | `25` | min `0`, max `360` | — |
| `spin` | Spin While Popping | `float` (angle) | `20` | min `-3600`, max `3600` | — |
| `sizeVariance` | Size Variance | `float` (float) | `0.3` | min `0`, max `1`, percent | — |
| `loop` | Loop | `bool` (switch) | `true` | — | — |
| `hold` | Hold Before Loop | `float` (float) | `0.6` | min `0`, max `10`, unit `s` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `9999` | — |

## Directional Echo (`absent.directionalecho`)

Draws fading copies of the layer trailing away in one direction. Fade Out sets how quickly they disappear, Scale Step makes each one bigger or smaller. Copies sit behind the layer or in front of it.

- **XML `id`**: `absent.directionalecho`
- **Aliases**: Trail, Streak Echo
- **Since**: `6.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `8` | min `1`, max `40` | — |
| `spacing` | Distance | `float` (float) | `6` | min `0`, max `50` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-360`, max `360` | — |
| `fade` | Fade Out | `float` (float) | `0.8` | min `0`, max `1` | — |
| `scaleStep` | Scale Step | `float` (float) | `0` | min `-0.3`, max `0.3` | — |
| `place` | Copies | `float` (choice) | `0` | Options: `0` = Behind, `1` = In Front | — |

## Grid Repeat (`absent.gridrepeat`)

Dynamically generates multiple copies of the layer, arranged in a grid.

- **XML `id`**: `absent.gridrepeat`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `5` | min `0`, max `150` | — |
| `position` | Position | `vec2` (point) | `500,500` | `x,y` | — |
| `stagger` | Stagger | `float` (float) | `0` | min `-9999`, max `9999` | — |
| `rangePosition` | Range Position | `vec2` (point) | `0,0` | `x,y` | — |
| `rangeScale` | Range Scale | `float` (float) | `1` | min `0`, max `10` | — |
| `rangeRotation` | Range Rotation | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `rangeOpacity` | Range Opacity | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `fillColor` | Fill Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `fillAmount` | Fill Amount | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `rangeStart` | Range Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `rangeEnd` | Range End | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `rangeOffset` | Range Offset | `float` (float) | `0` | min `-10`, max `10`, percent | — |
| `easing` | Easing | `float` (choice) | `0` | Options: `0` = Linear, `1` = Ease In, `2` = Ease Out, `3` = Ease In Out | — |
| `randomOrder` | Random Order | `bool` (switch) | `false` | — | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `9999` | — |
| `copyDelay` | Delay per copy | `float` (float) | `0` | min `-60`, max `60`, unit `s` | — |
| `randomPosition` | Random Position | `vec2` (point) | `0,0` | `x,y` | — |
| `randomRotation` | Random Rotation | `float` (angle) | `0` | min `0`, max `3600` | — |
| `randomScale` | Random Scale | `float` (float) | `0` | min `0`, max `10`, percent | — |
| `randomOpacity` | Random Opacity | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |
| `alight` | Layout | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## Repeat Along Path (`absent.repeatalongpath`)

Dynamically generates multiple copies of the layer along the outline path of the layer immediately beneath.

- **XML `id`**: `absent.repeatalongpath`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `count` | Count | `float` (float) | `25` | min `0`, max `150` | — |
| `start` | Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `end` | End | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `phase` | Phase | `float` (float) | `0` | min `-999`, max `999`, percent | — |
| `tangent` | Tangent | `bool` (switch) | `false` | — | — |
| `rangePosition` | Range Position | `vec2` (point) | `0,0` | `x,y` | — |
| `rangeScale` | Range Scale | `float` (float) | `1` | min `0`, max `10` | — |
| `rangeRotation` | Range Rotation | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `rangeOpacity` | Range Opacity | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `fillColor` | Fill Color | `color` (color) | `#ff2d1ef6` | `#AARRGGBB` | — |
| `fillAmount` | Fill Amount | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `rangeStart` | Range Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `rangeEnd` | Range End | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `rangeOffset` | Range Offset | `float` (float) | `0` | min `-10`, max `10`, percent | — |
| `easing` | Easing | `float` (choice) | `0` | Options: `0` = Linear, `1` = Ease In, `2` = Ease Out, `3` = Ease In Out | — |
| `randomOrder` | Random Order | `bool` (switch) | `false` | — | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `9999` | — |
| `copyDelay` | Delay per copy | `float` (float) | `0` | min `-60`, max `60`, unit `s` | — |
| `randomPosition` | Random Position | `vec2` (point) | `0,0` | `x,y` | — |
| `randomRotation` | Random Rotation | `float` (angle) | `0` | min `0`, max `3600` | — |
| `randomScale` | Random Scale | `float` (float) | `0` | min `0`, max `10`, percent | — |
| `randomOpacity` | Random Opacity | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Scatter Field (`absent.scatterfield`)

Scatters copies of the layer within an infinite 3D field while hiding the original layer, and allows simulated motion within the field in three dimensions through keyframe animation.

- **XML `id`**: `absent.scatterfield`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `position` | Position | `vec2` (point) | `0,0` | `x,y` | — |
| `z` | Position Z | `float` (float) | `0` | min `-99999`, max `99999` | — |
| `density` | Density | `float` (float) | `0.3` | min `0`, max `1` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-9999`, max `9999` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `9999` | — |
| `scale` | Scale | `float` (float) | `1` | min `0.05`, max `20` | — |
| `size` | Size | `float` (float) | `0.5` | min `0`, max `10` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `sizeVariance` | Size Variance | `float` (float) | `0.5` | min `0`, max `1`, percent | — |
| `angleVariance` | Angle Variance | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `amount` | Amount | `float` (float) | `15` | min `0`, max `40` | — |
| `fade` | Fade | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `slack` | Slack | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `blending` | Blending Mode | `float` (choice) | `0` | Options: `0` = Normal, `1` = Add, `2` = Screen, `3` = Multiply, `4` = Lighten, `5` = Darken, `6` = Overlay, `7` = Difference | — |
| `coloring` | Coloring | `float` (choice) | `0` | Options: `0` = None, `1` = Random, `2` = Depth | — |
| `color1` | Color 1 | `color` (color) | `#ffff55aa` | `#AARRGGBB` | — |
| `color2` | Color 2 | `color` (color) | `#ff55aaff` | `#AARRGGBB` | — |
| `color3` | Color 3 | `color` (color) | `#ffffaa55` | `#AARRGGBB` | — |
| `lockLuminance` | Lock Luminance | `bool` (switch) | `true` | — | — |
| `lockSaturation` | Lock Saturation | `bool` (switch) | `false` | — | — |
| `interpolateHue` | Interpolate Hue | `bool` (switch) | `false` | — | — |
