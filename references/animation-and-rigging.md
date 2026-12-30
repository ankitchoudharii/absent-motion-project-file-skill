# Animation Recipes & Rigging Systems

---

## 1. Keyframe Animation Recipes

### Smooth Entrance (Pop-in with Overshoot)
Animate `scale` from `0,0` to `1,1` with an overshoot cubic-bezier:
```xml
<scale>
  <kf t="0.000000" v="0.000000,0.000000" />
  <kf t="0.250000" v="1.000000,1.000000" e="cubicBezier 0.25 -0.4 0.5 1.35" />
</scale>
```

### Continuous Spin
Remember `<rotation>` is **negated degrees** (`-360` = 1 clockwise turn):
```xml
<rotation loop="repeat">
  <kf t="0.000000" v="0.000000" />
  <kf t="1.000000" v="-360.000000" />
</rotation>
```

### Parenting & Orbiting
Attach a child layer to a rotating `<nullobj>`:
```xml
<nullobj id="100" label="Pivot" startTime="0" endTime="3000">
  <transform>
    <location value="540,960,0" />
    <rotation>
      <kf t="0.0" v="0" />
      <kf t="1.0" v="-360" />
    </rotation>
  </transform>
</nullobj>
<shape id="101" label="Satellite" startTime="0" endTime="3000" fillType="color" s=".circle" parent="100">
  <transform><location value="200,0,0" /></transform>
  <fillColor value="#ff52ccbc" />
  <property name="size" type="vec2" value="40,40" />
</shape>
```

### Clipping Mask
Place the mask shape *below* (earlier in XML) and the masked content *above* (later in XML) with `clippingMask="true"`:
```xml
<shape id="200" label="Mask" startTime="0" endTime="3000" fillType="color" s=".circle">
  <transform><location value="540,960,0" /></transform>
  <fillColor value="#ffffffff" />
  <property name="size" type="vec2" value="200,200" />
</shape>
<shape id="201" label="Masked Content" startTime="0" endTime="3000" fillType="color" s=".rect" clippingMask="true">
  <transform><location value="540,960,0" /></transform>
  <fillColor value="#ffee4767" />
  <property name="size" type="vec2" value="300,100" />
</shape>
```

---

## 2. 2D Bones (`absent.bones`)

Up to **32 joints** (`joint1`..`joint32`) on any visual layer:

```xml
<effect id="absent.bones" hidden="false">
  <property name="joint1" type="vec2" value="0.0,-100.0" />
  <property name="parent1" type="float" value="0" />
  <property name="turn1" type="float" value="0" />
  <property name="stretch1" type="float" value="1" />
  <property name="move1" type="vec2" value="0,0" />

  <property name="joint2" type="vec2" value="0.0,0.0" />
  <property name="parent2" type="float" value="1" />
  <property name="turn2" type="float">
    <kf t="0.0" v="-20" />
    <kf t="0.5" v="20" e="cubicBezier 0.42 0 0.58 1" />
    <kf t="1.0" v="-20" e="cubicBezier 0.42 0 0.58 1" />
  </property>
</effect>
```
- `jointN`: Rest position (`vec2`).
- `parentN`: Parent joint number (`0` = root).
- `turnN`: Joint rotation in degrees (animatable).
- `stretchN`: Bone length multiplier (`0.01..20`).
- `moveN`: Root translation offset (`vec2`).
- `looseN`: `0` or `1` (loose weighting).
- `orderN`: `-1`, `0`, `1` (draw order).

---

## 3. Puppet Pins (`absent.puppet`)

Mesh deformation with up to **32 pins** (`pin1`..`pin32`):

```xml
<effect id="absent.puppet" hidden="false">
  <property name="falloff" type="float" value="1.0" />
  <property name="rest1" type="vec2" value="-100,0" />
  <property name="pin1" type="vec2" value="-100,0" />
  <property name="rest2" type="vec2" value="100,0" />
  <property name="pin2" type="vec2">
    <kf t="0.0" v="100,0" />
    <kf t="0.5" v="100,-80" e="cubicBezier 0.42 0 0.58 1" />
    <kf t="1.0" v="100,0" e="cubicBezier 0.42 0 0.58 1" />
  </property>
</effect>
```
- `pinModeN`: `0` = position, `1` = rotation/scale (`pinRotationN`, `pinScaleN`), `2` = starch/stiff.
- Optional auto-sway: `sway` (`bool`), `swayAmount`, `swaySpeed`, `swaySeed`, `swayAngle`, `swayDirection`, `swayPins`, `swayPinN`.

---

## 4. Text Animation

Use built-in text effects in [references/effects/text.md](effects/text.md):
- `absent.texttransform` — Per-character/word/line position, scale, rotation, opacity, color, and range selectors.
- `absent.textspacing` — Letter spacing, line spacing, and tracking.
- `absent.textpath` — Bend text along a circle, arc, or the layer below (`shape=2` + `pathLayer`).
- `absent.textprogress` — Typewriter / reveal progress.
- `absent.textphysics` — Rigid-body physics simulation on characters/words.

---

## 5. Speed Curves (`<speedMap>`)

Placed inside `<embedScene>`, `<audio>`, or video `<shape>` layers:
- Static speed: `<speedMap value="1.5" />`
- Keyframed speed curve: `<speedMap>` with `<kf t="..." v="speed" e="..." />` (speed in `[0.1, 10.0]`, up to 10 points).

---

## 6. Sprite Controller (`absent.spritecontroller`)

State-machine sprite animation on a layer:

```xml
<effect id="absent.spritecontroller" hidden="false">
  <property name="directions" type="float" value="0" />
  <property name="stopped" type="float" value="1" />
  <property name="moveFrom" type="float" value="20" />
  <property name="pixelArt" type="bool" value="true" />
  <spriteState id="idle" name="Idle" trigger="idle" fps="8" loop="true" flipX="false">
    <spriteFrame uri="file:///path/idle_0.png" crop="0,0,1,1" />
    <spriteFrame uri="file:///path/idle_1.png" crop="0,0,1,1" />
  </spriteState>
</effect>
```
