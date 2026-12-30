# Layers, Shapes, Styling, and Blend Modes

---

## 1. `<shape>` Layer & Built-in Shapes

A `<shape>` layer renders either:
1. **Parametric shape** (`s=".rect"`, `s=".circle"`, etc.)
2. **Outline template** (`outlineShape="heart"` + cached `<path d="..." fillRule="evenodd" />` + `outlineMark="..."`)
3. **Custom vector path** (`<path>` with `<knot>` / `<contour>` or SVG `d="..."`)
4. **Media / Image / Video** (`fillType="media"` with `fillImage="..."` or `fillVideo="..."` on a `.rect` or any shape)

### All 18 Parametric Shapes (`s="..."`)

| `s` | Name | `<property>` Parameters (`name`, `type`, default) |
|---|---|---|
| `.circle` | Circle | `size` (`vec2`, `100,100`) |
| `.rect` | Rectangle | `roundCorners` (`float`, `0`), `size` (`vec2`, `100,100`) |
| `.roundrect` | Rounded Rectangle | `cornerRadius` (`float`, `25`), `size` (`vec2`, `100,100`) |
| `.plus` | Plus | `roundCorners` (`float`, `0`), `size` (`vec2`, `100,100`), `stemSize` (`float`, `50`) |
| `.arc` | Arc | `roundCorners` (`float`, `0`), `startAngle` (`float`, `0`), `endAngle` (`float`, `90`), `radius` (`float`, `100`), `closed` (`bool`, `false`) |
| `.triangle` | Triangle | `roundCorners` (`float`, `0`), `p1` (`vec2`, `-100,100`), `p2` (`vec2`, `0,-100`), `p3` (`vec2`, `100,100`), `closed` (`bool`, `true`) |
| `.callout.roundrect` | Callout | `cornerRadius` (`float`, `25`), `size` (`vec2`, `100,100`), `tail` (`vec2`, `-50,150`), `tailWidth` (`float`, `40`) |
| `.pie` | Pie | `roundCorners` (`float`, `0`), `startAngle` (`float`, `45`), `endAngle` (`float`, `90`), `radius` (`float`, `100`) |
| `.poly` | Polygon | `roundCorners` (`float`, `0`), `sideCount` (`float`, `6`), `radius` (`float`, `100`), `offsetAngle` (`float`, `0`) |
| `.multifoil` | Multifoil | `roundCorners` (`float`, `0`), `pointCount` (`float`, `5`), `outerRadius` (`float`, `100`), `innerRadius` (`float`, `50`), `offsetAngle` (`float`, `0`) |
| `.star` | Star | `roundCorners` (`float`, `0`), `pointCount` (`float`, `5`), `outerRadius` (`float`, `100`), `innerRadius` (`float`, `50`), `offsetAngle` (`float`, `0`) |
| `.arrow` | Arrow | `roundCorners` (`float`, `0`), `start` (`vec2`, `0,0`), `end` (`vec2`, `250,-250`), `lineWidth` (`float`, `40`), `headWidth` (`float`, `120`), `headLength` (`float`, `130`) |
| `.quad` | Quad | `roundCorners` (`float`, `0`), `p1` (`-100,-100`), `p2` (`50,-100`), `p3` (`100,100`), `p4` (`-100,100`), `closed` (`bool`, `true`) |
| `.moon` | Moon | `roundCorners` (`float`, `0`), `radius` (`float`, `100`), `offset` (`float`, `250`) |
| `.line` | Line | `p1` (`vec2`, `-100,100`), `p2` (`vec2`, `100,-100`) |
| `.wideline` | Wide Line | `roundCorners` (`float`, `0`), `start` (`vec2`, `0,0`), `end` (`vec2`, `250,-250`), `lineWidth` (`float`, `40`) |
| `.penta` | Irregular Pentagon | `roundCorners` (`float`, `0`), `p1`..`p5` (`vec2`), `closed` (`bool`, `true`) |
| `.stamp` | Stamp | `cornerRadius` (`float`, `5`), `size` (`vec2`, `150,150`), `perforationSize` (`float`, `40`), `perforationSpacing` (`float`, `20`) |
| `.teardrop` | Teardrop | `roundCorners` (`float`, `0`), `radius` (`float`, `100`), `tail` (`float`, `200`), `squeeze` (`float`, `2.5`), `tailWidth` (`float`, `0`) |

### All 39 Outline Shape Templates (`outlineShape="..."`)

Every outline template supports `roundCorners` (`float`) and `size` (`vec2`), plus template-specific params:
- `heart` (`notch`, `point`)
- `cloud` (`bumps`, `flatBottom`)
- `lightning-bolt`
- `check-mark` (`thickness`, `shortArm`)
- `x-mark` (`thickness`)
- `ring` (`thickness`, `startAngle`, `sweep`)
- `speech-bubble` (`tail`, `tailWidth`)
- `shield`
- `house` (`roof`, `door`, `doorHeight`)
- `bookmark` (`notch`)
- `flag` (`wave`)
- `crescent-and-star`
- `sun` (`rays`, `rayLength`, `disc`, `rayWidth`, `offsetAngle`)
- `leaf`
- `seal-burst` (`pointCount`, `innerRadius`, `offsetAngle`)
- `hexagon-outline` (`sideCount`, `thickness`, `offsetAngle`)
- `star-outline` (`pointCount`, `innerRadius`, `thickness`, `offsetAngle`)
- `chevron` (`thickness`)
- `double-arrow` (`shaft`, `headLength`)
- `curved-arrow` (`thickness`, `sweep`, `headSize`)
- `parallelogram` (`slant`)
- `trapezoid` (`topWidth`)
- `ticket` (`notch`, `holes`)
- `tag` (`point`, `hole`)
- `crown` (`pointCount`, `depth`, `balls`, `jewels`)
- `eye` (`iris`, `pupil`)
- `umbrella`, `music-note`, `droplet-pair`, `key`
- `location-pin` (`hole`)
- `rounded-play`
- `pause` (`gap`, `bars`)
- `record` (`ring`, `dot`)
- `gear` (`teeth`, `toothDepth`, `toothWidth`, `hole`, `toothBase`)
- `phone` (`border`, `camera`, `notch`, `buttons`)
- `spiral` (`turns`, `thickness`, `offsetAngle`)
- `panel` (`border`, `header`, `columns`, `rows`)

### Custom Vector `<path>`

A `<shape>` without `s` or `outlineShape` can define custom Bezier contours using `<path>`:

```xml
<path closed="true" fillRule="evenodd">
  <knot p="-100,-100" out="40,0" />
  <knot p="100,-100" in="-40,0" />
  <knot p="0,100" />
  <!-- Additional holes/subpaths via <contour closed="true" exclude="true"> ... </contour> -->
</path>
```
Or via SVG path string: `<path d="M -100 -100 L 100 -100 L 0 100 Z" fillRule="evenodd" />`.
- Knot `p`, `in`, `out` can each be animated with `<kf>` children! (`in` and `out` handles are relative to `p`).

---

## 2. Fills, Media, Gradients, Borders, Shadows, Strokes

### `fillType` on `<shape>` and `<text>`
- `fillType="none"` — No fill (useful for stroke-only arcs/lines).
- `fillType="color"` — Solid color via `<fillColor value="#ffrrggbb" />` (supports `<kf>`).
- `fillType="gradient"` — Gradient via `<gradient>`:
  ```xml
  <gradient type="linear|radial|sweep" startColor="#ffff7a00" endColor="#ff00c2ff" start="0,0" end="1,1" />
  ```
- `fillType="media"` — Image or Video fill:
  ```xml
  <shape id="101" label="Photo" startTime="0" endTime="3000"
         fillType="media" fillImage="file:///path/pic.jpg"
         mediaFillMode="fill" mediaCrop="0.1,0.1,0.9,0.9" s=".rect">
    <property name="size" type="vec2" value="540,540" />
  </shape>
  ```
  - Video attributes: `fillVideo="file:///path/vid.mp4"`, `inTime="0"` (ms), `outTime="5000"` (ms), `speed="1.0"`, `loop="true"`, `keepPitch="true"`, `pitchMethod="music|voice"`.
  - `mediaFillMode`: `"fill"` | `"fit"` | `"stretch"`.
  - `mediaCrop`: `"left,top,right,bottom"` normalized `0..1`.

### `<border>` (Multiple Borders Supported)
```xml
<border direction="inside|outside|centered" enabled="true">
  <color value="#ffffffff" />
  <size value="8.000000" />
</border>
```

### `<shadow>` (Drop Shadow)
```xml
<shadow direction="outside" enabled="true">
  <color value="#ff000000" />
  <opacity value="0.700000" />
  <size value="16.000000" />
  <hardness value="0.000000" />
  <offset value="12.000000,12.000000" />
</shadow>
```

### `<path-stroke>` (Vector Stroke)
```xml
<path-stroke direction="centered" cap="butt|round|square" join="bevel|round|miter"
             start="none|arrow|..." end="none|arrow|..." end-size="1.5" enabled="true">
  <color value="#fffad961" />
  <size value="24.000000" />
</path-stroke>
```

---

## 3. All 26 Blend Modes (`blending="..."`)

Omit `blending` for `"normal"`.

- **Normal**: `normal`
- **Darken**: `multiply`, `darken`, `darker-color`, `color-burn`, `linear-burn`
- **Lighten**: `screen`, `lighten`, `lighter-color`, `color-dodge`, `linear-dodge`
- **Contrast**: `overlay`, `soft-light`, `hard-light`, `soft-overlay`, `vivid-light`, `linear-light`, `pin-light`
- **Difference**: `diff`, `exclusion`, `subtract`, `divide`
- **Color**: `hue`, `saturation`, `color`, `luminance`
- **Mask**: `mask`, `exclude`

---

## 4. `<text>` Layer

```xml
<text id="2001" label="Title" startTime="0" endTime="3000"
      fillType="color" size="30.000000"
      font="googlefonts?name=Roboto&amp;weight=700"
      wrapWidth="1000" align="center">
  <transform><location value="540,960,0" /></transform>
  <fillColor value="#ffffffff" />
  <content>Hello&#10;World</content>
</text>
```
- `align`: `"left"` | `"center"` | `"right"` | `"justify"`
- `wrapWidth`: integer pixel width for line wrapping.
- `size`: float font size (e.g. `14`–`40`).
- `font`: Font URI or `googlefonts?name=Roboto&weight=700&italic=1`.
- Variable font axes: `<property name="fontAxis.wght" type="float" value="700" />` (4-char OpenType axis tags like `wght`, `wdth`, `slnt`).
- Line breaks in `<content>`: encoded as `&#10;`.

---

## 5. `<embedScene>` (Groups / Precomps)

```xml
<embedScene id="4008" label="Group" startTime="0" endTime="3000" inTime="0" speed="1.0">
  <transform><location value="540,960,0" /></transform>
  <scene title="" width="1080" height="1920" exportWidth="1080" exportHeight="1920"
         bgcolor="#00000000" totalTime="3000" fps="60" retime="off">
    <!-- child layers -->
  </scene>
</embedScene>
```
- `retime` on inner `<scene>`: `"off"`, `"freeze"`, `"stretch"`, `"loop"`, `"loop-stretch"`, `"blank"`.
- Optional `<frame>` child on `<embedScene>` for frame-picking / stop-motion retiming.
- Optional `<speedMap>` child for speed curves.

---

## 6. `<camera>`, `<light>`, `<model>`, `<nullobj>`

### `<camera>`
```xml
<camera id="9001" label="Camera" startTime="0" endTime="3000" type="perspective" lookAt="1001">
  <transform><location value="540,960,-1000" /></transform>
  <fov value="60.000000" />
  <focus-blur enabled="false">
    <strength value="0.5" />
    <depth-of-field value="200" />
    <distance value="1000" />
  </focus-blur>
  <fog enabled="false">
    <color value="#ff000000" />
    <near-z value="500" />
    <far-z value="3000" />
  </fog>
  <orbit enabled="true" turn="true">
    <place value="0,0,1000" />
  </orbit>
</camera>
```
- `type`: `"perspective"` (default) or `"orthographic"`.
- `fov`: `0.1` to `179.9` degrees.

### `<light>`
```xml
<light id="9002" label="Key Light" startTime="0" endTime="3000" type="directional" shadows="true">
  <transform><location value="200,-200,-500" /></transform>
</light>
```
- `type`: `"ambient"` | `"directional"` | `"point"` | `"photo"` (environment photo light using `fillImage`).

### `<model>` (3D GLTF/GLB)
```xml
<model id="9003" label="3D Model" startTime="0" endTime="3000" src="file:///path/model.glb" look="real" pose="skin">
  <transform><location value="540,960,0" /><scale value="1,1,1" /></transform>
  <material index="0" picture="file:///path/tex.png" tint="#ffffffff" />
</model>
```

### `<nullobj>`
Transform-only parent layer (`<transform>` only, no fill/effects rendered).

---

## 7. `<drawing>` Layer

Contains `<stroke>` children with `tool` (`pen`, `brush`, `eraser`), color, width, hardness, and `points="x,y,pressure;x,y,pressure;..."`.

---

## 8. `<audio>` Layer & `<audioEffects>`

```xml
<audio id="8001" label="BGM" startTime="0" endTime="10000"
       src="file:///path/music.mp3" inTime="0" outTime="10000"
       speed="1.0" loop="false" keepPitch="true" pitchMethod="music">
  <gain value="1.0" />
  <audioEffects>
    <effect id="reverb" enabled="true">
      <property name="room" value="0.5" />
      <property name="wet" value="0.3" />
    </effect>
  </audioEffects>
</audio>
```
- Supported `<audioEffects>` `id`s: `eq`, `lowpass`, `highpass`, `reverb`, `echo`, `compressor`, `gate`, `highpitch`, `lowpitch`, `voice`.
- `gain`: `0.0` to `5.0` (can be keyframed with `<kf>`).
