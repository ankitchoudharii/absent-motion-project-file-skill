# Opacity/Visibility Effects (8)

Category ID: `opacity`

All effects use `<effect id="absent.<key>" hidden="false">` with `<property name="<param_id>" type="<xml_type>" value="..." />` (or `<kf>` children).

## Dissolve (`absent.dissolve`)

Removes random pixels or blocks from the layer. Animate Strength for a dissolve transition; Seed chooses the pattern and Size sets the size of each speck.

- **XML `id`**: `absent.dissolve`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `progress` | Strength | `float` (float) | `0.75` | min `0`, max `1` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `grain` | Size | `float` (float) | `1` | min `1`, max `200` | — |

## Block Dissolve (`absent.blockdissolve`)

Removes random grid-aligned blocks from the layer. Animate Strength to take away more and more blocks.

- **XML `id`**: `absent.blockdissolve`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.75` | min `0`, max `1` | — |
| `blockSize` | Size | `float` (float) | `10` | min `1`, max `500` | — |
| `stretch` | Stretch | `vec2` (point) | `1,1` | `x,y` | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `5` | — |
| `fade` | Fade | `float` (float) | `0` | min `0`, max `0.5` | — |
| `offset` | Offset | `vec2` (point) | `0,0` | `x,y` | — |

## Blink (`absent.blink`)

Switches the layer on and off a number of times per second.

- **XML `id`**: `absent.blink`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `frequency` | Frequency | `float` (float) | `2` | min `0.1`, max `16`, unit `Hz` | — |
| `style` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `style` in [1] |

## Fade In/Out (`absent.fade`)

Fades the layer in at its start and out again at its end, over the times you set.

- **XML `id`**: `absent.fade`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `fadeIn` | In | `float` (float) | `0.5` | min `0`, max `10`, unit `s` | — |
| `fadeOut` | Out | `float` (float) | `0.5` | min `0`, max `10`, unit `s` | — |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Feather (`absent.feather`)

Softens the alpha edges of the layer, fading them in from the outline. More Iterations make a smoother, deeper fade. Classic style: Inward fades into the existing outline; Blur Alpha also spreads the softened edge outside it.

- **XML `id`**: `absent.feather`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `strength` | Strength | `float` (float) | `0.15` | min `0`, max `2` | — |
| `iter` | Iterations | `float` (float) | `3` | min `1`, max `10` | shown when `style` in [1] |
| `mode` | Edges | `float` (choice) | `1` | Options: `0` = Inward, `1` = Blur Alpha | shown when `style` in [0] |
| `style` | Style | `float` (choice) | `1` | Options: `0` = Classic, `1` = Standard | shown when `style` in [0] |

## Flicker (`absent.flicker`)

Flickers the opacity of the layer at random.

- **XML `id`**: `absent.flicker`
- **Since**: `2.5.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `speed` | Frequency | `float` (float) | `7` | min `0.05`, max `10.0`, unit `Hz` | — |
| `intensity` | Strength | `float` (float) | `0.75` | min `0.0`, max `1.0` | — |
| `seed` | Seed | `float` (float) | `0` | min `0.0`, max `10.0` | — |
| `style` | Mode | `float` (choice) | `0` | Options: `0` = Blink, `1` = Steady | — |
| `wave` | Style | `float` (choice) | `0` | Options: `0` = Classic, `1` = Standard | shown when `wave` in [2] |

## Pulse Opacity (`absent.pulseopacity`)

Fades the layer out and in over and over, on a sine or triangle wave.

- **XML `id`**: `absent.pulseopacity`
- **Since**: `3.0.0`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `frequency` | Frequency | `float` (float) | `2` | min `0.1`, max `16`, unit `Hz` | — |
| `strength` | Strength | `float` (float) | `1` | min `0`, max `1`, percent | — |
| `phase` | Starting Phase | `float` (float) | `0` | min `0`, max `2` | — |
| `wave` | Wave | `float` (choice) | `0` | Options: `0` = Sine, `1` = Triangle | — |

## Vaporize (`absent.vaporize`)

Erases the layer from top to bottom in discrete rows and turns the erased silhouette into drifting pixel specks or scattering horizontal streaks that float beyond the layer bounds and fade out.

- **XML `id`**: `absent.vaporize`
- **Since**: `5.6.3`

| Param `name` | Label | XML `type` | Default | Range / Options | Notes |
|---|---|---|---|---|---|
| `style` | Style | `float` (choice) | `0` | Options: `0` = Dust, `1` = Lines | — |
| `progress` | Progress | `float` (float) | `0.4` | min `0`, max `1`, percent | — |
| `pixelSize` | Pixel Size | `float` (float) | `2` | min `1`, max `8`, pixels | — |
| `speckSize` | Speck Size | `float` (float) | `2` | min `1`, max `4` | — |
| `linesPerStep` | Lines per Step | `float` (float) | `4` | min `1`, max `16` | — |
| `driftAngle` | Drift Direction | `float` (angle) | `-90` | min `-180`, max `180` | — |
| `driftDistance` | Drift Distance | `float` (float) | `40` | min `10`, max `200`, pixels | — |
| `speckLife` | Speck Life | `float` (float) | `0.4` | min `0.1`, max `1`, percent | — |
| `density` | Density | `float` (float) | `0.6` | min `0`, max `1`, percent | — |
| `colorMode` | Color Mode | `float` (choice) | `0` | Options: `0` = Dust Color, `1` = Sprite Color | — |
| `dustColor` | Dust Color | `color` (color) | `#ffffffff` | `#AARRGGBB` | shown when `colorMode` in [0] |
| `edgeSoftness` | Edge Softness | `float` (float) | `0.25` | min `0`, max `1`, percent | — |
| `seed` | Seed | `float` (float) | `0` | min `0`, max `1000` | — |
