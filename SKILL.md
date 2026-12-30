---
name: absent-motion-project-file
description: Complete specification and authoring guide for Absent Motion (.xml) project files — scenes, layers, transforms, keyframes, easing curves, vector paths, styling, 3D/camera/lights/models, audio, rigging, and all 269 built-in effects.
---

# Absent Motion Project File (`.xml`) Skill

Use this skill whenever creating, editing, analyzing, or converting **Absent Motion** `.xml` project files.

## Core Mental Model

An Absent Motion project file is a UTF-8 XML document rooted at `<scene>`:

1. **Top-down or bottom-up layer order**: Layers appear as direct children of `<scene>` in render order (earlier children render behind later children).
2. **Time is in milliseconds (`ms`)**, except keyframes:
   - Scene `totalTime`, `startTime`, `endTime`, `inTime`, `outTime`, `bookmark/@t` are **integer milliseconds**.
   - Keyframe `<kf t="..." />` is **normalized `0.000000` to `1.000000`** relative to the layer's `[startTime, endTime]` span:
     `t = (timeMs - startTime) / (endTime - startTime)`.
3. **Easing lives on the destination keyframe**:
   - `<kf t="1.0" v="..." e="cubicBezier 0.42 0 0.58 1" />` eases the segment *into* that keyframe (from the previous `<kf>` to this `<kf>`).
4. **Coordinate system**:
   - Origin `(0, 0)` is the **top-left** of the canvas; `+X` is right, `+Y` is down, `+Z` is toward/away in 3D space.
   - Center of a `1080×1920` scene is `540,960,0`.
   - `<location>` positions the layer's center (plus `<pivot>` offset).
5. **Critical unit conventions (do not mix up!)**:
   - **`<rotation>` is NEGATED degrees**: XML `-90.0` = `+90°` clockwise in UI; XML `-360.0` = 1 full clockwise turn.
   - **`<skew>` is in RADIANS**: `x,y` in radians (e.g. `0.3,0`), whereas UI displays degrees.
   - **`<tilt>` is in DEGREES**: `x,y` 3D tilt around X and Y axes.
   - **Colors are `#AARRGGBB`**: 8-digit hex with alpha first (e.g. `#ff101018` = opaque dark, `#80ffffff` = 50% white).

## Minimal Valid Project Skeleton

```xml
<?xml version='1.0' encoding='UTF-8' ?>
<scene title="My Animation" width="1080" height="1920" exportWidth="1080" exportHeight="1920"
       precompose="dynamicResolution" bgcolor="#ff101018" totalTime="3000" fps="60"
       depthOrder="true" amver="1002592" ffver="106" am="app.absentmotion"
       amplatform="android" retime="freeze" retimeAdaptFPS="false">
  <shape id="1001" label="Box" startTime="0" endTime="3000" fillType="color" mediaFillMode="fill" s=".roundrect">
    <transform>
      <location>
        <kf t="0.000000" v="240.000000,960.000000,0.000000" />
        <kf t="1.000000" v="840.000000,960.000000,0.000000" e="cubicBezier 0.42 0 0.58 1" />
      </location>
      <rotation>
        <kf t="0.000000" v="0.000000" />
        <kf t="1.000000" v="-180.000000" e="cubicBezier 0 0 0.58 1" />
      </rotation>
    </transform>
    <fillColor value="#ff4f8cff" />
    <property name="size" type="vec2" value="160.000000,160.000000" />
    <property name="cornerRadius" type="float" value="28.000000" />
  </shape>
</scene>
```

## Authoring Checklist & Pitfalls

- **Unique layer IDs**: Every layer (`shape`, `text`, `drawing`, `embedScene`, `camera`, `audio`, `nullobj`, `model`, `light`) must have a unique integer `id`. Duplicate IDs are auto-reassigned on load, breaking `parent="..."` and `lookAt="..."` references.
- **Keep `totalTime` in sync**: Set `<scene totalTime="...">` to the maximum `endTime` across all layers.
- **Animated vs. static properties**: When a property is keyframed (has `<kf>` children), **remove** the `value="..."` attribute from the parent element (`<location>`, `<property>`, `<fillColor>`, etc.).
- **Every effect uses `absent.<key>`**: Built-in effects have `id="absent.<key>"` and `hidden="false"`. Always check the exact parameter `name`, XML `type`, and default/range in [references/effects/README.md](references/effects/README.md).
- **Audio & media declarations**: Any `fillImage`, `fillVideo`, or `src` URI used in layers should have a matching `<media uri="..." ... />` declaration at the top of `<scene>`.
- **Clipping masks & path followers**: A layer with `clippingMask="true"` or `absent.movealongpath` / `absent.repeatalongpath` leans on the layer immediately below it (earlier in XML).

## Detailed Reference Index

- **[references/schema.md](references/schema.md)** — Complete XML schema: `<scene>`, `<media>`, `<bookmark>`, all 9 layer tags, `<transform>`, `<kf>`, all 7 easing families, looping (`repeat`/`pingpong`), and `<valueLink>`.
- **[references/layers-and-styling.md](references/layers-and-styling.md)** — All 9 layer types, all parametric & outline shapes, custom vector `<path>`/`<contour>`/`<knot>`, fills & gradients, `<border>`, `<shadow>`, `<path-stroke>`, all 26 blend modes, `<text>` & variable font axes, `<drawing>`, `<embedScene>` retiming, `<camera>`, `<light>`, `<model>`, and `<audio>`/`<audioEffects>`.
- **[references/animation-and-rigging.md](references/animation-and-rigging.md)** — Animation recipes, 2D Bones (`absent.bones`), Puppet Pins (`absent.puppet`), Text Transform & Text Physics, Camera Rig & 3D Depth, Speed Maps (`<speedMap>`), and Sprite Controller (`absent.spritecontroller`).
- **[references/effects/README.md](references/effects/README.md)** — Complete catalog of all **269** built-in effects across 12 categories, with every parameter, XML type, default, min/max, options, visibility conditions, and built-in presets.
- **[references/alight-compatibility.md](references/alight-compatibility.md)** — Differences between Alight Motion XML and Absent Motion XML (blend aliases, opacity squaring, rotation/pivot handling, effect migration).
- **[examples/](examples/)** — Ready-to-use, valid `.xml` example projects.
