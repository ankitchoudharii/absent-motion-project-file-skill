# Other Effects (11)

Category ID: `other`

All effects use `<effect id="absent.<key>" hidden="false">` with `<property name="<param_id>" type="<xml_type>" value="..." />` (or `<kf>` children).

## Copy Background (`absent.backdrop`)

Used to be called Adjustment Layer. Copies what is drawn beneath the layer so the effects after it change that copy. Mask To Layer limits the copy to the opaque parts of the layer. Mix brings the layer fill back. Effects Reach Outside lets later effects, such as Stretch, carry the copy past the layer's edges.

- **XML `id`**: `absent.backdrop`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `mix` | Fill | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `mask` | Mask To Layer | `bool` (switch) | `true` | — | — |
| `spill` | Effects Reach Outside | `bool` (switch) | `false` | — | — |

## Channel Remap (RGB) (`absent.channelremap`)

Rebuilds each color channel from another channel of the layer, for false color or for moving luminance into alpha.

- **XML `id`**: `absent.channelremap`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `r` | R | `float` (choice) | `0` | Options: `0` = R, `1` = G, `2` = B, `3` = A, `4` = Y, `5` = 0, `6` = 1 | — |
| `g` | G | `float` (choice) | `1` | Options: `0` = R, `1` = G, `2` = B, `3` = A, `4` = Y, `5` = 0, `6` = 1 | — |
| `b` | B | `float` (choice) | `2` | Options: `0` = R, `1` = G, `2` = B, `3` = A, `4` = Y, `5` = 0, `6` = 1 | — |
| `a` | A | `float` (choice) | `3` | Options: `0` = R, `1` = G, `2` = B, `3` = A, `4` = Y, `5` = 0, `6` = 1 | — |

## Channel Remap (HSV) (`absent.channelremaphsv`)

Rebuilds hue, saturation, value and alpha from other channels of the layer.

- **XML `id`**: `absent.channelremaphsv`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `h` | H | `float` (choice) | `0` | Options: `0` = H, `1` = S, `2` = V, `3` = A, `4` = Y, `5` = 0, `6` = 1 | — |
| `s` | S | `float` (choice) | `1` | Options: `0` = H, `1` = S, `2` = V, `3` = A, `4` = Y, `5` = 0, `6` = 1 | — |
| `v` | V | `float` (choice) | `2` | Options: `0` = H, `1` = S, `2` = V, `3` = A, `4` = Y, `5` = 0, `6` = 1 | — |
| `a` | A | `float` (choice) | `3` | Options: `0` = H, `1` = S, `2` = V, `3` = A, `4` = Y, `5` = 0, `6` = 1 | — |

## Fill Behind (`absent.fillbehind`)

Fills the frame behind the layer with a blurred, zoomed copy of itself, the usual fix for a portrait video in a landscape project.

- **XML `id`**: `absent.fillbehind`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `blur` | Strength | `float` (float) | `60` | min `0`, max `600`, pixels | — |
| `feather` | Feather | `float` (float) | `0.05` | min `0`, max `1` | — |
| `saturation` | Saturation | `float` (float) | `0` | min `-1`, max `1`, percent | — |
| `brightness` | Brightness | `float` (float) | `0` | min `-1`, max `1`, percent | — |
| `gamma` | Gamma | `float` (float) | `1` | min `0.01`, max `9.99` | — |
| `fgAlpha` | Foreground Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `bgAlpha` | Background Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `tintColor` | Tint Color | `color` (color) | `#ff3d7eff` | `#AARRGGBB` | — |
| `tint` | Tint | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `edgeColor` | Edge Color | `color` (color) | `#ff000000` | `#AARRGGBB` | — |
| `edgeStrength` | Edge Strength | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `scanStrength` | Scan Line Strength | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `scanCount` | Scan Line Count | `float` (float) | `720` | min `100`, max `2160` | — |
| `fgOffset` | FG Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `fgScale` | FG Scale | `float` (float) | `1` | min `0.01`, max `100` | — |
| `bgOffset` | BG Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `bgScale` | BG Scale | `float` (float) | `1` | min `0.01`, max `100` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |
| `edgeStyle` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `edgeStyle` in [2] |

## Magnify Background (`absent.magnifybackground`)

Makes the layer a magnifying glass: its shape shows the layers behind it enlarged around its center.

- **XML `id`**: `absent.magnifybackground`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `magnify` | Magnify Layer | `bool` (switch) | `false` | — | — |
| `sampling` | Sampling | `float` (choice) | `1` | Options: `0` = Nearest, `1` = Linear | — |

## Parenting Helper (`absent.parenthelper`)

Changes how a child layer follows its parent: scale and rotation can follow fully, stay locked or follow by a set amount. Auto Rotate turns the layer as it moves, like a rolling wheel.

- **XML `id`**: `absent.parenthelper`
- **Since**: `5.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `scaleMode` | Scale | `float` (choice) | `0` | Options: `0` = Normal, `1` = Locked, `2` = Weighted | — |
| `rotateMode` | Rotation | `float` (choice) | `0` | Options: `0` = Normal, `1` = Locked, `2` = Weighted | — |
| `scaleWeight` | Scale Weight | `float` (float) | `1` | min `-10`, max `10`, percent | — |
| `rotateWeight` | Rotation Weight | `float` (float) | `1` | min `-10`, max `10`, percent | — |
| `autoRotate` | Auto Rotate | `float` (choice) | `0` | Options: `0` = Off, `1` = X Axis, `2` = Y Axis | — |
| `radiusAdjust` | Radius Adjust | `float` (float) | `0` | min `-1000`, max `1000`, pixels | — |

## Echo Keyframes (`absent.echo`)

Draws copies of the layer as it was a moment ago, following its animation.

- **XML `id`**: `absent.echo`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `seconds` | Seconds | `float` (float) | `0.5` | min `-60`, max `60` | — |
| `count` | Count | `float` (float) | `1` | min `0`, max `20` | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1` | — |
| `mode` | Composite | `float` (choice) | `1` | Options: `0` = Atop, `1` = Behind | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Time Quantization (`absent.timequant`)

Makes this layer move at a lower frame rate, like choppy or stop-motion footage.

- **XML `id`**: `absent.timequant`
- **Aliases**: Frame Rate
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `fps` | Steps/sec | `float` (float) | `5` | min `0.1`, max `120` | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Time Slice (`absent.timeslice`)

Cuts the frame into strips or rings and shows the layer at a different moment in each one, so movement staggers and smears across the slices. Angle turns the strips, Frame Offset moves every slice in time, and Feather blends neighbouring slices. Works on videos, pictures, text and shapes.

- **XML `id`**: `absent.timeslice`
- **Aliases**: Slit Scan, Time Displacement
- **Since**: `5.6.5`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `direction` | Direction | `float` (choice) | `0` | Options: `0` = Left to Right, `1` = Right to Left, `2` = Top to Bottom, `3` = Bottom to Top, `4` = Center Out, `5` = Edges In | — |
| `slices` | Slices | `float` (float) | `12` | min `1`, max `64` | — |
| `frames` | Frames per Slice | `float` (float) | `-2` | min `-30`, max `30` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `offset` | Frame Offset | `float` (float) | `0` | min `-300`, max `300` | — |
| `feather` | Feather | `float` (float) | `0` | min `0`, max `1`, percent | — |

## 2D Sprite Controller (`absent.spritecontroller`)

Turns a picture layer into a 2D game character. Tap Open Controller to give it sprites for standing still and for walking up, down, left and right, then press Record and steer it with the joystick (arrow keys or WASD on a computer, Shift to run). The character walks at its own speed in pixels per second and the path is kept as position keyframes, so it plays back and exports like any other movement. The right sprite plays on its own as it moves. Run and Sprint add faster speeds, and 2D Collider walls stop it.

- **XML `id`**: `absent.spritecontroller`
- **Aliases**: Sprite Controller, Joystick, Game Character
- **Since**: `5.6.2`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `walkSpeed` | Walk Speed | `float` (float) | `300` | min `10`, max `5000`, unit `/s` | — |
| `run` | Run | `bool` (switch) | `false` | — | — |
| `runSpeed` | Run Speed | `float` (float) | `500` | min `10`, max `5000`, unit `/s` | shown when `run` in [1] |
| `sprint` | Sprint | `bool` (switch) | `false` | — | — |
| `sprintSpeed` | Sprint Speed | `float` (float) | `750` | min `10`, max `5000`, unit `/s` | shown when `sprint` in [1] |
| `directions` | Directions | `float` (choice) | `0` | Options: `0` = Up, Down, Left, Right, `1` = Left and Right, `2` = Keyframes Only | — |
| `stopped` | When Stopped | `float` (choice) | `0` | Options: `0` = Face Last Way, `1` = Idle | — |
| `hitSize` | Hit Size | `float` (float) | `0.8` | min `0.05`, max `2`, percent | — |
| `moveFrom` | Moving From | `float` (float) | `20` | min `0`, max `2000`, unit `/s` | — |
| `pixelArt` | Crisp Pixels | `bool` (switch) | `true` | — | — |

## 2D Collider (`absent.collider2d`)

An invisible wall for the Sprite Controller and Text Physics. Add it to any layer, a null layer works well, and pick a square, triangle or circle with its own width and height; drag the dots on its outline to size it, or turn on Fit to Layer to follow the shape of the layer or the solid part of its picture. It also moves, turns and scales with the layer. The outline shows only while the layer is selected or the controller is open, and the collider never changes how the layer looks or exports.

- **XML `id`**: `absent.collider2d`
- **Aliases**: Collider, Wall, Hitbox
- **Since**: `5.6.2`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `shape` | Shape | `float` (choice) | `0` | Options: `0` = Square, `1` = Triangle, `2` = Circle | — |
| `width` | Width | `float` (float) | `200` | min `1`, max `20000` | — |
| `height` | Height | `float` (float) | `200` | min `1`, max `20000` | — |
| `fit` | Fit to Layer | `bool` (switch) | `false` | — | — |
