# Move/Transform Effects (20)

Category ID: `move`

All effects use `<effect id="absent.<key>" hidden="false">` with `<property name="<param_id>" type="<xml_type>" value="..." />` (or `<kf>` children).

## Auto-Shake (`absent.autoshake`)

Moves the layer randomly over time within the set limits.

- **XML `id`**: `absent.autoshake`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `magnitude` | Magnitude | `float` (float) | `50` | min `0`, max `2000` | — |
| `frequency` | Frequency | `float` (float) | `2` | min `0`, max `16`, unit `Hz` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `0`, max `2000` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `angle` | Angle | `float` (angle) | `45` | min `-3600`, max `3600` | — |
| `slack` | Slack | `float` (float) | `0.25` | min `0`, max `1`, percent | — |
| `zshake` | Z Shake | `float` (float) | `0` | min `0`, max `2000` | — |
| `pattern` | Pattern | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [2] |
| `alight` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## Quick Shake (`absent.quickshake`)

Shakes the layer like a handheld camera, with a little turn. Edges are filled by mirroring the picture, so no background shows.

- **XML `id`**: `absent.quickshake`
- **Aliases**: Camera Shake, Handheld
- **Since**: `6.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `speed` | Speed | `float` (float) | `50` | min `0`, max `100` | — |
| `intensity` | Intensity | `float` (float) | `50` | min `0`, max `100` | — |

## Random Displacement (`absent.randomdisplace`)

Automatically moves the layer smoothly but randomly over time. Seed picks a different movement, Speed sets how fast it wanders and Evolution shifts the pattern.

- **XML `id`**: `absent.randomdisplace`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `magnitude` | Magnitude | `float` (float) | `50` | min `0`, max `2000` | — |
| `evolution` | Evolution | `float` (float) | `0` | min `0`, max `2000` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `scatter` | Scatter | `float` (float) | `0.5` | min `0`, max `2`, percent | — |
| `speed` | Speed | `float` (float) | `1` | min `0`, max `50` | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Random Jitter (`absent.randomjitter`)

Makes the layer jump back and forth at random along an angle.

- **XML `id`**: `absent.randomjitter`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `angle` | Angle | `float` (angle) | `45` | min `-3600`, max `3600` | — |
| `frequency` | Frequency | `float` (float) | `30` | min `1`, max `60` | — |
| `magnitude` | Magnitude | `float` (float) | `25` | min `1`, max `2000` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `1` | — |
| `slack` | Slack | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `zjitter` | Z Jitter | `float` (float) | `0` | min `0`, max `2000` | — |

## Oscillate (`absent.oscillate`)

Moves the layer back and forth along an angle, in depth, round in an orbit or around in 3D.

- **XML `id`**: `absent.oscillate`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `direction` | Direction | `float` (choice) | `0` | Options: `0` = Angle, `1` = Depth, `2` = Orbit, `3` = Orbit 3D | — |
| `angle` | Angle | `float` (angle) | `45` | min `-3600`, max `3600` | — |
| `frequency` | Frequency | `float` (float) | `2` | min `0`, max `16`, unit `Hz` | — |
| `magnitude` | Magnitude | `float` (float) | `25` | min `0`, max `4000` | — |
| `wave` | Wave | `float` (choice) | `0` | Options: `0` = Sine, `1` = Triangle | — |
| `phase` | Phase | `float` (float) | `0` | min `0`, max `1000` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |
| `alight` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `alight` in [2] |

## Swing (`absent.swing`)

Turns the layer back and forth between two angles.

- **XML `id`**: `absent.swing`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `freq` | Frequency | `float` (float) | `2` | min `0.1`, max `16`, unit `Hz` | — |
| `angle1` | Angle 1 | `float` (angle) | `-30` | min `-3600`, max `3600` | — |
| `angle2` | Angle 2 | `float` (angle) | `30` | min `-3600`, max `3600` | — |
| `phase` | Phase | `float` (float) | `0` | min `0`, max `2` | — |
| `wave` | Wave | `float` (choice) | `0` | Options: `0` = Sine, `1` = Triangle | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## Spin (`absent.spin`)

Turns the layer round and round at a steady speed; below zero it turns the other way.

- **XML `id`**: `absent.spin`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `rpm` | RPM | `float` (float) | `60` | min `-3600`, max `3600` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## Pulse Size (`absent.pulsesize`)

Grows and shrinks the layer over and over, on a sine or triangle wave.

- **XML `id`**: `absent.pulsesize`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `frequency` | Frequency | `float` (float) | `2` | min `0`, max `16`, unit `Hz` | — |
| `shrink` | Shrink | `float` (float) | `0.9` | min `0`, max `1` | — |
| `grow` | Grow | `float` (float) | `1.1` | min `1`, max `2` | — |
| `phase` | Starting Phase | `float` (float) | `0` | min `0`, max `2` | — |
| `wave` | Wave | `float` (choice) | `0` | Options: `0` = Sine, `1` = Triangle | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard, `2` = Standard | shown when `style` in [1, 2] |

## Stretch Axis (`absent.stretchaxis`)

Stretches the layer in any direction.

- **XML `id`**: `absent.stretchaxis`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `mask` | Mask To Layer | `bool` (switch) | `false` | — | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## Offset (`absent.offset`)

Shifts the layer's picture, wrapping it round at the edges of the layer's box.

- **XML `id`**: `absent.offset`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `seamFeather` | Feather | `float` (float) | `0` | min `0`, max `1` | — |
| `mask` | Mask To Layer | `bool` (switch) | `false` | — | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Raster Transform (`absent.rastertransform`)

Scales, turns and moves the finished picture of the layer, after the effects above it, so their result can be transformed too. Fill keeps some of the original underneath and Mask To Layer keeps the result inside the original shape.

- **XML `id`**: `absent.rastertransform`
- **Since**: `4.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `scale` | Scale | `float` (float) | `1` | min `0.01`, max `50` | — |
| `angle` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `mask` | Mask To Layer | `bool` (switch) | `false` | — | — |
| `alpha` | Alpha | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `fill` | Fill | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `sampling` | Sampling | `float` (choice) | `1` | Options: `0` = Nearest, `1` = Linear | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## Move Along Path (`absent.movealongpath`)

Places the layer partway along the outline of the layer just beneath it.

- **XML `id`**: `absent.movealongpath`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `progress` | Progress | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `orientation` | Orientation | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `rotate` | Rotate Automatically | `bool` (switch) | `true` | — | — |
| `inset` | Inset/Outset | `float` (float) | `0` | min `-500`, max `500` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `legacyCoordinates` | Legacy Coordinates | `bool` (switch) | `false` | — | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Scale Assist (`absent.scaleassist`)

Adds extra scale on top of the layer's own size along X, Y, both, or X with Y the other way. Layers parented to it follow the new size.

- **XML `id`**: `absent.scaleassist`
- **Since**: `5.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `axis` | Axis | `float` (choice) | `3` | Options: `0` = X, `1` = Y, `2` = X,Y, `3` = X,-Y | — |
| `scale` | Scale | `float` (float) | `1` | min `0`, max `999.99`, percent | — |
| `damp` | Damping | `float` (float) | `1` | min `0`, max `999.99`, percent | — |

## Face Tracking (`absent.facetrack`)

Face motion for video layers: the video moves and zooms so the face you pick stays in the same spot of the frame. Tap Pick Face, then tap a face on the preview. The face is followed through the clip once and the result is kept, so the preview and the export use it right away. Zoom sets how big the face is kept (100% is its size when you picked it), Position is where in the frame it stays, and Smoothing makes the movement steadier.

- **XML `id`**: `absent.facetrack`
- **Aliases**: Face Motion
- **Since**: `5.3.2`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `zoom` | Zoom | `float` (float) | `1` | min `0.1`, max `10`, percent | — |
| `position` | Position | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `smoothing` | Smoothing | `float` (float) | `0.3` | min `0`, max `1`, percent | — |

## Object Tracking (`absent.objecttrack`)

Object motion for video layers: the video moves and zooms so the object you pick stays in the same spot of the frame. It works on people, animals, cars, logos and cartoon or anime characters. Tap Pick Object, then drag a box around the object on the preview. The object is followed through the clip once and the result is kept, so the preview and the export use it right away. Zoom sets how big the object is kept (100% is its size when you picked it), Position is where in the frame it stays, and Smoothing makes the movement steadier.

- **XML `id`**: `absent.objecttrack`
- **Aliases**: Object Motion
- **Since**: `5.6.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `zoom` | Zoom | `float` (float) | `1` | min `0.1`, max `10`, percent | — |
| `position` | Position | `vec2` (point) | `0.5,0.5` | `x,y` | — |
| `smoothing` | Smoothing | `float` (float) | `0.3` | min `0`, max `1`, percent | — |

## Stabilizer (`absent.stabilizer`)

Steadies a shaky video layer. Pick Low, Medium or High and the clip's camera movement is measured once and kept with the project; the picture is then moved and turned against the shake, with just enough zoom to hide the edges. Higher levels keep the picture steadier.

- **XML `id`**: `absent.stabilizer`
- **Since**: `5.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `stabilization` | Stabilization | `float` (choice) | `0` | Options: `0` = Off, `1` = Low, `2` = Medium, `3` = High | — |

## Audio React (`absent.audioreact`)

Moves the layer with the sound of the project: louder sound makes it bigger, turns, moves, shakes or fades it. Follow the whole sound, only the bass, the voices in the middle or the treble. No beat marks needed.

- **XML `id`**: `absent.audioreact`
- **Aliases**: Audio Reactive, Bass Shake, Sound React
- **Since**: `6.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `audioSource` | Sound | `string` (text) | `''` | — | — |
| `band` | Follow | `float` (choice) | `1` | Options: `0` = Volume, `1` = Bass, `2` = Mids, `3` = Treble | — |
| `scale` | Size | `float` (float) | `0.25` | min `-1`, max `5`, percent | — |
| `rotation` | Turn | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `move` | Move | `vec2` (point) | `0,0` | `x,y` | — |
| `shake` | Shake | `float` (float) | `0` | min `0`, max `2000` | — |
| `fade` | Fade When Quiet | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `threshold` | Ignore Below | `float` (float) | `0.15` | min `0`, max `0.99`, percent | — |
| `attack` | Rise | `float` (float) | `15` | min `0`, max `1000`, unit `ms` | — |
| `release` | Fall | `float` (float) | `150` | min `0`, max `1000`, unit `ms` | — |

## Beat Zoom (`absent.beatzoom`)

Zooms in on every beat and eases back out. Select your music clip, open its menu and tap Mark Beats first; without beat marks it follows the BPM setting.

- **XML `id`**: `absent.beatzoom`
- **Since**: `4.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.15` | min `-0.5`, max `2`, percent | — |
| `decay` | Decay | `float` (float) | `0.4` | min `0.05`, max `2`, unit `s` | — |
| `beats` | Beats | `float` (choice) | `0` | Options: `0` = Every Beat, `1` = Every 2nd Beat, `2` = Every 4th Beat | — |
| `offset` | Offset | `float` (float) | `0` | min `-1`, max `1`, unit `s` | — |
| `bpm` | BPM | `float` (float) | `120` | min `20`, max `300` | — |

## Beat Shake (`absent.beatshake`)

Shakes the layer on every beat, in a new direction each time, and settles before the next one. Select your music clip, open its menu and tap Mark Beats first; without beat marks it follows the BPM setting.

- **XML `id`**: `absent.beatshake`
- **Since**: `4.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.04` | min `0`, max `0.5`, percent | — |
| `frequency` | Frequency | `float` (float) | `14` | min `1`, max `60`, unit `Hz` | — |
| `decay` | Decay | `float` (float) | `0.4` | min `0.05`, max `2`, unit `s` | — |
| `beats` | Beats | `float` (choice) | `0` | Options: `0` = Every Beat, `1` = Every 2nd Beat, `2` = Every 4th Beat | — |
| `offset` | Offset | `float` (float) | `0` | min `-1`, max `1`, unit `s` | — |
| `bpm` | BPM | `float` (float) | `120` | min `20`, max `300` | — |

## Beat Rotate (`absent.beatrotate`)

Tilts the layer on every beat, left and right in turn, and swings back. Select your music clip, open its menu and tap Mark Beats first; without beat marks it follows the BPM setting.

- **XML `id`**: `absent.beatrotate`
- **Since**: `4.4.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (angle) | `6` | min `-90`, max `90` | — |
| `alternate` | Alternate | `bool` (switch) | `true` | — | — |
| `cover` | Fill Frame | `bool` (switch) | `true` | — | — |
| `decay` | Decay | `float` (float) | `0.4` | min `0.05`, max `2`, unit `s` | — |
| `beats` | Beats | `float` (choice) | `0` | Options: `0` = Every Beat, `1` = Every 2nd Beat, `2` = Every 4th Beat | — |
| `offset` | Offset | `float` (float) | `0` | min `-1`, max `1`, unit `s` | — |
| `bpm` | BPM | `float` (float) | `120` | min `20`, max `300` | — |
