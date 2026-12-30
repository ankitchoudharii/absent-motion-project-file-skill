# Text Effects (11)

Category ID: `text`

All effects use `<effect id="absent.<key>" hidden="false">` with `<property name="<param_id>" type="<xml_type>" value="..." />` (or `<kf>` children).

## Text Progress (`absent.textprogress`)

Shows the text between Start and End, by character, word or line, with optional fades, slides, scaling or blur.

- **XML `id`**: `absent.textprogress`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `start` | Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `progress` | End | `float` (float) | `1` | min `0`, max `1`, percent | after `start` |
| `unit` | Based On | `float` (choice) | `0` | Options: `0` = Character, `1` = Word, `2` = Line | — |
| `direction` | Direction | `float` (choice) | `0` | Options: `0` = From Start, `1` = From End, `2` = From Center, `3` = Random | — |
| `appearance` | Appear As | `float` (choice) | `1` | Options: `0` = Pop, `1` = Fade, `2` = Slide Up, `3` = Slide Down, `4` = Slide Left, `5` = Slide Right, `6` = Grow, `7` = Shrink, `8` = Blur | — |
| `softness` | Softness | `float` (float) | `0` | min `0`, max `50` | — |
| `distance` | Distance | `float` (float) | `40` | min `0`, max `1000` | — |
| `seed` | Seed | `float` (float) | `1` | min `0`, max `1000` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

**Built-in Presets**:
- **Typewriter**: `unit=0`, `appearance=0`, `progress=[[0, 0], [2, 1]]`
- **Fade In by Word**: `unit=1`, `appearance=1`, `softness=1.5`, `progress=[[0, 0], [1.5, 1]]`
- **Slide Up by Letter**: `unit=0`, `appearance=2`, `distance=60`, `softness=4`, `progress=[[0, 0], [1.2, 1]]`
- **Pop In**: `unit=0`, `appearance=6`, `softness=3`, `progress=[[0, 0], [1, 1]]`

## Text Transform (`absent.texttransform`)

Moves, scales, turns, fades and tints letters, words or lines inside a range. Anchor sets whether scaling and rotation use each component or the center of the layer. Move the range with Phase to make the change travel through the text.

- **XML `id`**: `absent.texttransform`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `version` | Range | `float` (choice) | `1` | Options: `0` = Legacy, `1` = Standard | shown when `version` in [0] |
| `start` | Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `end` | End | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `offset` | Phase | `float` (float) | `0` | min `-1`, max `2`, percent | — |
| `unit` | Component | `float` (choice) | `0` | Options: `0` = Character, `1` = Word, `2` = Line, `3` = Contour | — |
| `anchorTo` | Anchor | `float` (choice) | `1` | Options: `0` = Layer, `1` = Component | — |
| `position` | Offset | `vec2` (point) | `0,0` | `x,y` | — |
| `rotation` | Angle | `float` (angle) | `0` | min `-3600`, max `3600` | — |
| `scaleBy` | Scale | `float` (float) | `0` | min `-1`, max `10` | — |
| `stretch` | Stretch | `float` (float) | `0` | min `-1`, max `10` | — |
| `alpha` | Alpha | `float` (float) | `0` | min `-1`, max `1` | — |
| `tint` | Tint | `color` (color) | `#00ffffff` | `#AARRGGBB` | — |
| `easeIn` | Ease In | `float` (float) | `0` | min `-1`, max `1`, percent | shown when `version` in [1] |
| `easeOut` | Ease Out | `float` (float) | `0` | min `-1`, max `1`, percent | shown when `version` in [1] |
| `overlap` | Overlap | `float` (float) | `0` | min `0`, max `10`, percent | shown when `version` in [1] |
| `curve` | Shape | `float` (choice) | `0` | Options: `0` = Square, `1` = Smooth, `2` = Triangle, `3` = Ramp Up, `4` = Ramp Down, `5` = Round | — |
| `smoothness` | Smoothness | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `randomOrder` | Random Order | `bool` (switch) | `false` | — | — |
| `seed` | Seed | `float` (float) | `1` | min `0`, max `1000` | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |
| `fade` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `fade` in [0] |

**Built-in Presets**:
- **Wave**: `start=0`, `end=0.35`, `position=[0, -40]`, `offset=[[0, 0.35], [1.5, -1]]`, `curve=1`
- **Spin Cascade**: `start=0`, `end=0.3`, `rotation=-180`, `offset=[[0, 0.3], [1.5, -1]]`, `curve=3`, `scaleBy=-1`, `alpha=-1`

## Text Randomizer (`absent.textrandomizer`)

Randomly replaces Amount of the characters between Start and End. Animate Evolution or raise Speed to change the replacements; Reveal settles them back into the original text.

- **XML `id`**: `absent.textrandomizer`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `amount` | Amount | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `evolution` | Evolution | `float` (float) | `0` | min `-50`, max `50` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `1000` | — |
| `start` | Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `end` | End | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `charset` | Character Set | `float` (choice) | `1` | Options: `0` = Letters, `1` = Upper Case, `2` = Lower Case, `3` = Numbers, `4` = Letters and Numbers, `5` = Symbols, `6` = Custom | — |
| `keepSpaces` | Preserve Space | `bool` (switch) | `true` | — | — |
| `characters` | Custom | `string` (text) | `'01'` | — | — |
| `progress` | Reveal | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `direction` | Direction | `float` (choice) | `0` | Options: `0` = From Start, `1` = From End, `2` = From Center, `3` = Random | — |
| `speed` | Speed | `float` (float) | `0` | min `0`, max `60` | — |

**Built-in Presets**:
- **Scramble**: `charset=4`, `speed=20`, `progress=[[0, 0], [1.5, 1]]`, `amount=1`

## Text Shake (`absent.textshake`)

Shakes each letter on its own, like nervous dialogue in a game. Shake drifts between spots, Jitter jumps to a new spot at each step, Wave bobs the letters up and down, Circle moves them in small loops and Wobble tilts them back and forth. Lower Letters Shaking to shake only some letters, picked at random again every few moments.

- **XML `id`**: `absent.textshake`
- **Since**: `5.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `style` | Style | `float` (choice) | `1` | Options: `0` = Shake, `1` = Jitter, `2` = Wave, `3` = Circle, `4` = Wobble | — |
| `amount` | Amount | `float` (float) | `4` | min `0`, max `200`, pixels | shown when `style` in [0, 1, 2, 3] |
| `speed` | Speed | `float` (float) | `24` | min `0`, max `120`, unit `/s` | shown when `style` in [0, 1] |
| `cycles` | Speed | `float` (float) | `1` | min `0`, max `20`, unit `Hz` | shown when `style` in [2, 3, 4] |
| `spread` | Spread | `float` (angle) | `30` | min `-360`, max `360` | shown when `style` in [2, 3, 4] |
| `rotation` | Rotation | `float` (angle) | `0` | min `-180`, max `180` | shown when `style` in [0, 1] |
| `tilt` | Tilt | `float` (angle) | `15` | min `-180`, max `180` | shown when `style` in [4] |
| `letters` | Letters Shaking | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `every` | New Letters Every | `float` (float) | `0.6` | min `0.05`, max `10`, unit `s` | — |
| `unit` | Based On | `float` (choice) | `0` | Options: `0` = Character, `1` = Word, `2` = Line | — |
| `start` | Start | `float` (float) | `0` | min `0`, max `1`, percent | — |
| `end` | End | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `seed` | Seed | `float` (float) | `1` | min `0`, max `1000` | — |

**Built-in Presets**:
- **Nervous**: `style=1`, `amount=3`, `speed=20`
- **Scared**: `style=1`, `amount=8`, `speed=30`, `rotation=8`
- **Uneasy**: `style=1`, `amount=2.5`, `speed=30`, `letters=0.2`, `every=0.5`
- **Floaty**: `style=0`, `amount=6`, `speed=3`
- **Wavy**: `style=2`, `amount=10`, `cycles=1.2`, `spread=35`
- **Dizzy**: `style=3`, `amount=5`, `cycles=1.5`, `spread=45`
- **Wobbly**: `style=4`, `tilt=15`, `cycles=2`, `spread=40`

## Font Weight (`absent.fontweight`)

Sets how thick the letters are, from thin to heavy, and can be animated with keyframes. Works with variable fonts, which hold every weight in one file: Roboto, Raleway, Quicksand, Comfortaa, Lora, Bitter, Orbitron, Playfair Display and Dancing Script in the font list, or a variable font you import. Fonts with fixed weights keep their own look.

- **XML `id`**: `absent.fontweight`
- **Since**: `5.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `weight` | Weight | `float` (float) | `400` | min `1`, max `1000` | — |

## Text Spacing (`absent.textspacing`)

Changes the space between the letters and between the lines of a text layer. Letter Spacing spreads the letters apart, or pulls them closer together below 0%. Line Spacing sets how far apart the lines are: 100% is normal and 200% doubles it. Keyframe either one to animate the spacing.

- **XML `id`**: `absent.textspacing`
- **Since**: `5.3.2`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `letterspacing` | Letter Spacing | `float` (float) | `0` | min `-10`, max `10`, percent | — |
| `linespacing` | Line Spacing | `float` (float) | `1` | min `0`, max `9.999`, percent | — |

## Text Blips (`absent.textblips`)

Types the text out letter by letter with a short blip for each letter, like a character talking in a game. Pick a Voice, then set its Pitch, how fast the letters type and how long to pause after punctuation. Spaces and punctuation stay silent.

- **XML `id`**: `absent.textblips`
- **Since**: `5.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `voice` | Voice | `float` (choice) | `0` | Options: `0` = Classic, `1` = Soft, `2` = Deep, `3` = High, `4` = Robot, `5` = Squeak, `6` = Typewriter, `7` = Chiptune, `8` = Skeleton, `9` = Custom Sound | — |
| `volume` | Volume | `float` (float) | `0.6` | min `0`, max `1`, percent | — |
| `pitch` | Pitch | `float` (float) | `0` | min `-24`, max `24`, unit `st` | — |
| `variation` | Pitch Variation | `float` (float) | `1` | min `0`, max `12`, unit `st` | — |
| `speed` | Speed | `float` (float) | `30` | min `1`, max `120`, unit `/s` | — |
| `every` | Blip Every | `float` (float) | `1` | min `1`, max `8` | — |
| `pause` | Punctuation Pause | `float` (float) | `0.25` | min `0`, max `3`, unit `s` | — |
| `delay` | Delay | `float` (float) | `0` | min `0`, max `3600`, clamped to layer duration (s), unit `s` | — |
| `reveal` | Type Out | `bool` (switch) | `true` | — | — |
| `seed` | Seed | `float` (float) | `1` | min `0`, max `1000` | — |

**Built-in Presets**:
- **Hero**: `voice=0`
- **Monster**: `voice=2`, `pitch=-5`, `speed=18`, `pause=0.4`
- **Robot**: `voice=4`, `variation=0`
- **Fast Talker**: `voice=3`, `speed=55`, `every=2`, `pause=0.12`
- **Typewriter**: `voice=6`, `speed=14`, `variation=0.5`

## Text Physics (`absent.textphysics`)

Drops letters under gravity and shatters them when they hit the screen edges, a floor or another layer. Uses Screen Edges by default; pick Floor to adjust the floor height, or Layer to collide with another layer in the project.

- **XML `id`**: `absent.textphysics`
- **Since**: `5.7.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `startTime` | Start Time | `float` (float) | `0.3` | min `0`, max `3600`, clamped to layer duration (s), unit `s` | — |
| `gravity` | Gravity | `float` (float) | `9.8` | min `0`, max `50` | — |
| `gravityAngle` | Direction | `float` (angle) | `90` | min `-180`, max `180` | — |
| `colliderMode` | Collider | `float` (choice) | `2` | Options: `0` = Floor, `1` = Layer, `2` = Screen Edges | — |
| `floorY` | Floor Y | `float` (float) | `0.85` | min `0`, max `1.5`, percent | shown when `colliderMode` in [0] |
| `colliderLayer` | Layer | `string` (text) | `''` | — | shown when `colliderMode` in [1] |
| `solidUntilImpact` | Solid Until Impact | `bool` (switch) | `true` | — | — |
| `shatterForce` | Scatter Force | `float` (float) | `2.5` | min `0`, max `30` | — |
| `bounce` | Bounce | `float` (float) | `0.45` | min `0`, max `1`, percent | — |
| `spin` | Rotation | `float` (float) | `1` | min `0`, max `5` | — |
| `friction` | Friction | `float` (float) | `0.5` | min `0`, max `2` | — |
| `fadeAfterImpact` | Fade Out | `bool` (switch) | `false` | — | — |
| `fadeDelay` | Fade Delay | `float` (float) | `0.3` | min `0`, max `30`, unit `s` | shown when `fadeAfterImpact` in [1] |
| `fadeDuration` | Fade Duration | `float` (float) | `0.6` | min `0.05`, max `30`, unit `s` | shown when `fadeAfterImpact` in [1] |
| `seed` | Seed | `float` (float) | `1` | min `0`, max `1000` | — |

## Count Up/Down (`absent.countupdown`)

Changes every number in a text layer: multiplies it and adds to it, so keyframing Multiply from 0% to 100% counts up to the number you typed. Words around the numbers stay as they are.

- **XML `id`**: `absent.countupdown`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `add` | Add | `float` (float) | `0` | min `-100000`, max `100000` | — |
| `multiply` | Multiply | `float` (float) | `1` | min `-2`, max `2` | — |
| `decimals` | Decimal Places | `float` (choice) | `0` | Options: `0` = As Typed, `1` = 0, `2` = 1, `3` = 2, `4` = 3 | — |
| `separator` | Thousands | `float` (choice) | `0` | Options: `0` = 1000.5, `1` = 1,000.5, `2` = 1.000,5, `3` = 1 000.5 | — |

**Built-in Presets**:
- **Count Up**: `multiply=[[0, 0], [2, 1, 'cubicBezier 0 0 0.58 1']]`

## Timecode (`absent.timecode`)

Replaces the text of a layer with a running clock of the layer or project time. Start At and a negative Speed make a countdown.

- **XML `id`**: `absent.timecode`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `format` | Format | `float` (choice) | `0` | Options: `0` = HH:MM:SS:FF, `1` = HH:MM:SS, `2` = MM:SS, `3` = MM:SS.hh, `4` = SS.hh, `5` = Frames, `6` = MM:SS:FF | — |
| `source` | Time | `float` (choice) | `0` | Options: `0` = Layer, `1` = Project | — |
| `offset` | Start At | `float` (float) | `0` | min `-360000`, max `360000`, unit `s` | — |
| `speed` | Speed | `float` (float) | `1` | min `-100`, max `100` | — |

## Text Along Path (`absent.textpath`)

Sets the text along an arc, a circle or the outline of the layer just beneath it, letter by letter, with the shaping, fonts and emoji of the text kept.

- **XML `id`**: `absent.textpath`
- **Since**: `4.2.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `shape` | Path | `float` (choice) | `0` | Options: `0` = Arc, `1` = Circle, `2` = Layer Below | — |
| `position` | Position | `float` (float) | `0.5` | min `-5`, max `5`, percent | — |
| `align` | Align | `float` (choice) | `1` | Options: `0` = Left, `1` = Center, `2` = Right | — |
| `baseline` | Baseline Shift | `float` (float) | `0` | min `-2000`, max `2000` | — |
| `rotate` | Rotate Letters | `bool` (switch) | `true` | — | — |
| `reverse` | Reverse Path | `bool` (switch) | `false` | — | — |
| `start` | Start | `vec2` (point) | `-300,80` | `x,y` | shown when `shape` in [0] |
| `control1` | Control 1 | `vec2` (point) | `-200,-120` | `x,y` | shown when `shape` in [0] |
| `control2` | Control 2 | `vec2` (point) | `200,-120` | `x,y` | shown when `shape` in [0] |
| `end` | End | `vec2` (point) | `300,80` | `x,y` | shown when `shape` in [0] |
| `center` | Center | `vec2` (point) | `0,0` | `x,y` | shown when `shape` in [1] |
| `radius` | Radius | `float` (float) | `220` | min `1`, max `20000` | shown when `shape` in [1] |
