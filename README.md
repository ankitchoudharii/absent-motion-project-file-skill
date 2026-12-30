# Absent Motion Project File Skill

A complete, machine- and human-readable specification of the **Absent Motion (`.xml`)** project file format, built so AI coding agents and tooling can accurately read, generate, and animate Absent Motion projects—covering every layer type, transform, easing curve, vector path, styling rule, rigging system, and all **269 built-in effects**.

## Using This Repository as an Agent Skill

Point your agent at this repository (or `SKILL.md`):

- **[SKILL.md](SKILL.md)** — Primary agent entrypoint with core rules, coordinate/unit conventions, authoring checklist, and routing.
- **[references/schema.md](references/schema.md)** — Root `<scene>`, `<media>`, `<bookmark>`, layer tags, `<transform>`, `<kf>`, easing functions, looping, `<valueLink>`.
- **[references/layers-and-styling.md](references/layers-and-styling.md)** — Shapes (all parametric & outline templates), `<text>`, `<drawing>`, `<embedScene>`, `<camera>`, `<light>`, `<model>`, `<audio>` & `<audioEffects>`, `<nullobj>`, fills, gradients, borders, shadows, strokes, blend modes, vector paths.
- **[references/animation-and-rigging.md](references/animation-and-rigging.md)** — Animation recipes, 2D Bones, Puppet Pins, Text Animation & Physics, Camera Rig, Speed Maps, Sprite Controller.
- **[references/effects/README.md](references/effects/README.md)** — Exhaustive reference of all **269** effects across 12 categories (`color`, `drawing`, `blur`, `distort`, `procedural`, `3d`, `move`, `repeat`, `key`, `opacity`, `text`, `other`).
- **[references/alight-compatibility.md](references/alight-compatibility.md)** — Alight Motion XML import & migration rules.
- **[examples/](examples/)** — Complete, valid `.xml` sample projects.
