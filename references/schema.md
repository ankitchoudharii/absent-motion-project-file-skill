# Absent Motion XML Schema Reference

Every Absent Motion project file is a UTF-8 XML document with `<?xml version='1.0' encoding='UTF-8' ?>` and a root `<scene>` element.

---

## 1. Root `<scene>` Element

```xml
<scene title="Project Name"
       width="1080" height="1920"
       exportWidth="1080" exportHeight="1920"
       precompose="dynamicResolution"
       bgcolor="#ff101018"
       totalTime="3000"
       fps="60"
       depthOrder="true"
       depthSort="piece"
       amver="1002592"
       ffver="106"
       am="app.absentmotion"
       amplatform="android"
       retime="freeze"
       retimeAdaptFPS="false">
  <!-- <media ... /> declarations -->
  <!-- <bookmark ... /> markers -->
  <!-- Layer elements (<shape>, <text>, <drawing>, <embedScene>, <camera>, <audio>, <nullobj>, <model>, <light>) -->
</scene>
```

### `<scene>` Attributes

| Attribute | Type / Values | Default | Description |
|---|---|---|---|
| `title` | string | `""` | Project title. |
| `width`, `height` | int (`1..8192`) | `1080`, `1080` | Canvas dimensions in pixels. |
| `exportWidth`, `exportHeight` | int | `width`, `height` | Export dimensions. |
| `fps` | int | `30` | Frame rate (e.g., `24`, `30`, `60`). |
| `totalTime` | int (ms) | `0` | Total scene duration in milliseconds (typically max `endTime` of all layers). |
| `bgcolor` | `#AARRGGBB` | `#00000000` | Scene background color. |
| `precompose` | `"dynamicResolution"` \| `"fixedResolution"` | `"dynamicResolution"` | Resolution mode for nested `<embedScene>` comps. |
| `depthOrder` | `"true"` \| `"false"` | `"false"` (native `create` sets `"true"`) | Enables 3D Z-depth sorting across layers. |
| `depthSort` | `"piece"` \| omitted | omitted | When `"piece"` (and `depthOrder="true"`), enables per-piece 3D depth sorting. |
| `retime` | `"off"` \| `"freeze"` \| `"stretch"` \| `"loop"` \| `"loop-stretch"` \| `"blank"` | `"off"` (top-level often `"freeze"`) | Retiming behavior (primarily used on nested `<scene>` inside `<embedScene>`). |
| `retimeIn`, `retimeOut` | int (ms) | `0` | Intro/outro protected regions for retiming inside nested `<scene>`. |
| `retimeAdaptFPS` | `"true"` \| `"false"` | `"false"` | Retime FPS adaptation flag. |
| `type` | `"element"` \| omitted | omitted | Marks scene as a reusable element preset. |
| `am` | `"app.absentmotion"` | `"app.absentmotion"` | App identifier. |
| `amver` | `"1002592"` | `"1002592"` | Native Absent Motion format version. |
| `ffver` | `"106"` | `"106"` | File format version. |
| `amplatform` | `"android"` \| `"ios"` \| `"desktop"` | `"android"` | Authoring platform. |
| `modifiedTime` | epoch ms | auto | Last modified timestamp. |

---

## 2. `<media>` Declarations

Placed at the top of `<scene>` before `<bookmark>` and layers:

```xml
<media uri="file:///path/to/image.png"
       filename="image.png"
       title="image.png"
       type="image/png"
       width="1920"
       height="1080"
       orientation="0"
       size="123456"
       duration="0"
       fps="30.00" />
```

- `orientation`: EXIF rotation in degrees (`0`, `90`, `180`, `270`).
- `duration`: Media duration in **microseconds** for audio/video (note: `Layer` `inTime`/`outTime` are in **milliseconds**).
- `audio="none"`: Marks a video media item as having no audio track.
- `missing="true"`: Indicates unresolved media file.

---

## 3. `<bookmark>` Timeline Markers

Placed after `<media>` and before layers:

```xml
<bookmark t="500" />
<bookmark t="1500" name="Drop" color="#ffff6b5e" beat="1" />
```

- `t`: Time in milliseconds.
- `name`: Optional label (up to 40 chars).
- `color`: Optional `#AARRGGBB` color.
- `beat`: `"1"` if auto-detected beat marker.

---

## 4. Layer Elements

Valid layer tags inside `<scene>` (`Scene.LAYER_TAGS`):
1. `<shape>` — Parametric shapes, outline templates, custom vector paths, or media/image/video layers
2. `<text>` — Text layers
3. `<drawing>` — Freehand brush/pen/eraser stroke layers
4. `<embedScene>` — Nested group / precomposition containing a child `<scene>`
5. `<camera>` — 3D/2D camera layer
6. `<light>` — 3D scene light (`ambient`, `directional`, `point`, `photo`)
7. `<model>` — 3D `.glb`/`.gltf` model layer
8. `<nullobj>` — Null / transform-only parent controller
9. `<audio>` — Audio-only layer

### Common Layer Attributes

| Attribute | Type | Default | Description |
|---|---|---|---|
| `id` | long int | required | Unique layer ID within the scene. Referenced by `parent` and `lookAt`. |
| `label` | string | `""` | Display name in layer list. |
| `startTime` | int (ms) | `0` | Layer in-point in milliseconds. |
| `endTime` | int (ms) | `0` | Layer out-point in milliseconds (`>= startTime`). |
| `hidden` | `"true"` \| omitted | omitted | Hides layer from rendering and audio playback. |
| `lock` | `"all"` \| `"timing"` \| omitted | omitted | Editor lock state. |
| `parent` | long int | omitted | `id` of parent layer in the same `<scene>`. |
| `tag` | string | omitted | Layer label color: `+ruby`, `+red`, `+orange`, `+yellow`, `+green`, `+blue`, `+darkblue`, `+purple`, `+magenta`, `+gray`, `+black`. |
| `blending` | string | `"normal"` | Blend mode ID (see `layers-and-styling.md`). |
| `clippingMask` | `"true"` \| omitted | omitted | Clips this layer to the layer immediately below it. |
| `threeD` | `"true"` \| omitted | omitted | Forces 3D rendering for 2D layers. |
| `mixPieces` | `"true"` \| `"false"` | `"true"` | Controls per-piece depth sorting when scene `depthSort="piece"`. |
| `scaleLinked` | `"true"` \| `"false"` | `"true"` | UI uniform scale lock. |
| `pathLayer` | long int | omitted | Pinned target layer ID for path-following effects (`absent.movealongpath`, `absent.repeatalongpath`, `absent.textpath`). |
| `link` | string | omitted | External project/element link metadata. |

---

## 5. `<transform>` Block

Child of any layer (except `<audio>`). Every child property can be static (`value="..."`) or keyframed (`<kf>` children, no `value` attribute).

```xml
<transform>
  <location value="540.000000,960.000000,0.000000" />
  <pivot value="0.000000,0.000000,0.000000" />
  <scale value="1.000000,1.000000" />
  <rotation value="0.000000" />
  <skew value="0.000000,0.000000" />
  <tilt value="0.000000,0.000000" />
  <opacity value="1.000000" />
</transform>
```

| Property | Components | Default | Units & Notes |
|---|---|---|---|
| `<location>` | `x,y,z` | `0,0,0` | Pixels from top-left `(0,0)`. |
| `<pivot>` | `x,y` or `x,y,z` | `0,0,0` | Offset from layer center in local pixels. |
| `<scale>` | `sx,sy` (or `sx,sy,sz` on 3D) | `1,1` | Multiplier (`1.0` = 100%). |
| `<rotation>` | `angle` | `0` | **Negated degrees** (`-90` = 90° clockwise in UI). |
| `<skew>` | `kx,ky` | `0,0` | **Radians** (`radians = degrees * pi / 180`). |
| `<tilt>` | `tx,ty` | `0,0` | **Degrees** (3D X/Y tilt). |
| `<opacity>` | `alpha` | `1` | `0.0` to `1.0`. |

---

## 6. Keyframes (`<kf>`), Easing (`e`), and Looping

Any animated element (`<location>`, `<rotation>`, `<fillColor>`, `<property>`, `<color>`, `<size>`, `<fov>`, `<gain>`, etc.) replaces `value="..."` with sorted `<kf>` children:

```xml
<location loop="pingpong" loopPause="0.1">
  <kf t="0.000000" v="200.000000,400.000000,0.000000" />
  <kf t="0.500000" v="880.000000,400.000000,0.000000" e="cubicBezier 0.42 0 0.58 1" />
  <kf t="1.000000" v="200.000000,700.000000,0.000000" e="bounce 0.3 0.8" />
</location>
```

### `<kf>` Attributes
- `t`: Normalized time in `[0.0, 1.0]` relative to layer `[startTime, endTime]`.
- `v`: Value string at this keyframe (same format as `value`).
- `e`: Easing string applied to the segment **from the previous `<kf>` to this `<kf>`**. Omitting `e` means linear interpolation.
- `gen`: Optional generator tag (e.g. `gen="sprite"`).

### Easing String Format (`e="..."`)

Optional space-separated prefixes before the type:
- `reverse` — reverses the curve (`1 - f(1 - u)`).
- `local` — local easing mode.

Supported easing types:
1. **Linear**: omitted or `linear`
2. **Cubic Bezier**: `cubicBezier x1 y1 x2 y2`
   - Ease In: `cubicBezier 0.42 0 1 1`
   - Ease Out: `cubicBezier 0 0 0.58 1`
   - Ease In-Out: `cubicBezier 0.42 0 0.58 1`
   - Overshoot: `cubicBezier 0.25 -0.4 0.75 1.4` (`x1, x2` clamped to `[0, 1]`, `y1, y2` in `[-2, 3]`)
3. **Hold**: `step 1 0`
4. **Step**: `step stepSize offset` (e.g. `step 0.25 0`)
5. **Elastic Step**: `elasticStep stepSize tension` (e.g. `elasticStep 0.2 0.5`)
6. **Bounce**: `bounce length bounciness` (e.g. `bounce 0.3 0.8`)
7. **Elastic**: `elastic half unused decay strength` (e.g. `elastic 0.25 1 0.5 1`)
8. **Cyclic**: `cyclic period sharpness crest floor unused [pause] [alt]` (e.g. `cyclic 0.2857143 0 0.5 0 0`)
9. **Random**: `random a b c [d e f]` (3 or 6 floats, e.g. `random 0.5 0.5 0.5 0.5 0.5 0`)

### Value Looping Attributes (on parent property node)
- `loop="repeat"` | `loop="pingpong"` — loops between first and last `<kf>` time.
- `loopPause="0.0"` to `"0.95"` — normalized pause duration at the end of each cycle.

### Value Interpolation Rules
- **Colors (`#AARRGGBB`)**: Interpolated channel-by-channel (A, R, G, B).
- **Booleans (`true`/`false`)**: Interpolated as `0`/`1` and thresholded at `>= 0.5`.
- **Numbers & Vectors (`float`, `vec2`, `vec3`)**: Component-wise linear interpolation using the eased factor `u`.
- **Strings**: Step switch at `u >= 1.0`.

---

## 7. `<property>` Elements (Layer & Effect Parameters)

Used on `<shape>` (shape params), `<text>` (font axes), `<model>` (model dynamics), and `<effect>` (effect params):

```xml
<property name="size" type="vec2" value="100.000000,100.000000" />
```

Valid `type` values:
- `float` — single number (`"25.000000"`)
- `vec2` — 2 comma-separated floats (`"100.000000,100.000000"`)
- `vec3` — 3 comma-separated floats (`"0.000000,0.500000,0.000000"`)
- `color` — `#AARRGGBB` (`"#ffffffff"`)
- `bool` — `"true"` or `"false"`
- `string` — arbitrary text (e.g. palette strings)

---

## 8. `<valueLink>` (Property Linking)

Note: `Scene.parse` in the editor strips `<valueLink>` on certain imports (`withoutAnyValueLinks`), while the C++ engine supports live `<valueLink>` evaluation:

```xml
<valueLink component="0" layer="1001" kind="transform" property="location"
           effect="-1" sourceComponent="0" multiply="1.0" add="0.0" delay="0.0" fallback="0.0" />
```
