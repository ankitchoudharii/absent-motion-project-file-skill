# Absent Motion Effects Reference

Complete catalog of all **269** built-in effects in Absent Motion, extracted directly from `shared/assets/effects/*.json`.

## XML Syntax

```xml
<effect id="absent.<key>" hidden="false">
  <property name="<param_id>" type="float|vec2|vec3|color|bool|string" value="..." />
  <!-- Or keyframed: -->
  <property name="<param_id>" type="float">
    <kf t="0.000000" v="0.000000" />
    <kf t="1.000000" v="1.000000" e="cubicBezier 0.42 0 0.58 1" />
  </property>
</effect>
```

Optional `<effect>` attributes:
- `hidden="true"` — disables the effect without removing it.
- `applyToChildren="true"` — applies the effect to child layers (parenting).
- `locallyApplied="true"` — local application flag.
- `noiseId="123"` — seed for deterministic procedural noise effects.

## Categories

| Category | File | Count |
|---|---|---|
| Color & Light | [color.md](./color.md) | 48 |
| Drawing & Edge | [drawing.md](./drawing.md) | 24 |
| Blur | [blur.md](./blur.md) | 24 |
| Distortion/Warp | [distort.md](./distort.md) | 43 |
| Procedural | [procedural.md](./procedural.md) | 30 |
| 3D | [3d.md](./3d.md) | 26 |
| Move/Transform | [move.md](./move.md) | 20 |
| Repeat | [repeat.md](./repeat.md) | 11 |
| Matte/Mask/Key | [key.md](./key.md) | 13 |
| Opacity/Visibility | [opacity.md](./opacity.md) | 8 |
| Text | [text.md](./text.md) | 11 |
| Other | [other.md](./other.md) | 11 |

## Quick Index (All Effects)

| Effect Name | XML `id` | Category | Params |
|---|---|---|---|
| [Hue & Saturation](./color.md#hue-&-saturation-absenthuesaturation) | `absent.huesaturation` | `color` | 5 |
| [Hue Shift](./color.md#hue-shift-absenthueshift) | `absent.hueshift` | `color` | 1 |
| [Saturation / Vibrance](./color.md#saturation--vibrance-absentsaturationvibrance) | `absent.saturationvibrance` | `color` | 2 |
| [HSL](./color.md#hsl-absenthsl) | `absent.hsl` | `color` | 28 |
| [Brightness / Contrast](./color.md#brightness--contrast-absentbrightnesscontrast) | `absent.brightnesscontrast` | `color` | 3 |
| [Color Adjust](./color.md#color-adjust-absentcoloradjust) | `absent.coloradjust` | `color` | 4 |
| [Solid Color](./color.md#solid-color-absentsolid) | `absent.solid` | `color` | 3 |
| [Gradient Overlay](./color.md#gradient-overlay-absentgradientoverlay) | `absent.gradientoverlay` | `color` | 10 |
| [Four-color Gradient](./color.md#four-color-gradient-absentfourcolor) | `absent.fourcolor` | `color` | 15 |
| [Color Balance](./color.md#color-balance-absentcolorbalance) | `absent.colorbalance` | `color` | 6 |
| [Color Tune](./color.md#color-tune-absentcolorwheels) | `absent.colorwheels` | `color` | 13 |
| [Hot Color](./color.md#hot-color-absentsplittone) | `absent.splittone` | `color` | 7 |
| [Color Temperature](./color.md#color-temperature-absenttemperature) | `absent.temperature` | `color` | 2 |
| [Duotone](./color.md#duotone-absentduotone) | `absent.duotone` | `color` | 4 |
| [Gradient Map](./color.md#gradient-map-absentgradientmap) | `absent.gradientmap` | `color` | 12 |
| [Spectral Map](./color.md#spectral-map-absentspectralmap) | `absent.spectralmap` | `color` | 10 |
| [Exposure / Gamma](./color.md#exposure--gamma-absentexposure) | `absent.exposure` | `color` | 4 |
| [Invert](./color.md#invert-absentinvert) | `absent.invert` | `color` | 5 |
| [Levels](./color.md#levels-absentlevels) | `absent.levels` | `color` | 5 |
| [Posterize](./color.md#posterize-absentposterize) | `absent.posterize` | `color` | 3 |
| [Sepia](./color.md#sepia-absentsepia) | `absent.sepia` | `color` | 1 |
| [Threshold](./color.md#threshold-absentthreshold) | `absent.threshold` | `color` | 4 |
| [Tint](./color.md#tint-absenttint) | `absent.tint` | `color` | 3 |
| [Colorize](./color.md#colorize-absentcolorize) | `absent.colorize` | `color` | 3 |
| [Palette Map](./color.md#palette-map-absentpalettemap) | `absent.palettemap` | `color` | 14 |
| [Retro Dither](./color.md#retro-dither-absentretrodither) | `absent.retrodither` | `color` | 5 |
| [Spot Color](./color.md#spot-color-absentspotcolor) | `absent.spotcolor` | `color` | 6 |
| [Replace Color](./color.md#replace-color-absentreplacecolor) | `absent.replacecolor` | `color` | 9 |
| [Channel Mixer](./color.md#channel-mixer-absentchannelmixer) | `absent.channelmixer` | `color` | 7 |
| [Difference](./color.md#difference-absentdifference) | `absent.difference` | `color` | 1 |
| [Warm Glow](./color.md#warm-glow-absentwarmglow) | `absent.warmglow` | `color` | 7 |
| [Light Glow](./color.md#light-glow-absentlightglow) | `absent.lightglow` | `color` | 9 |
| [Soft Glow](./color.md#soft-glow-absentsoftglow) | `absent.softglow` | `color` | 11 |
| [Deep Glow](./color.md#deep-glow-absentdeepglow) | `absent.deepglow` | `color` | 19 |
| [Bump Map](./color.md#bump-map-absentbumpmap) | `absent.bumpmap` | `color` | 5 |
| [Bump Map 2](./color.md#bump-map-2-absentbumpmap2) | `absent.bumpmap2` | `color` | 20 |
| [Long Shadow](./color.md#long-shadow-absentlongshadow) | `absent.longshadow` | `color` | 8 |
| [Drop Shadow](./color.md#drop-shadow-absentdropshadow) | `absent.dropshadow` | `color` | 6 |
| [Radial Shadow](./color.md#radial-shadow-absentradialshadow) | `absent.radialshadow` | `color` | 7 |
| [RGB Split](./color.md#rgb-split-absentrgbsplit) | `absent.rgbsplit` | `color` | 5 |
| [Rays](./color.md#rays-absentrays) | `absent.rays` | `color` | 10 |
| [Highlights and Shadows](./color.md#highlights-and-shadows-absenthighlightshadow) | `absent.highlightshadow` | `color` | 3 |
| [Dark Glow](./color.md#dark-glow-absentdarkglow) | `absent.darkglow` | `color` | 6 |
| [Beat Flash](./color.md#beat-flash-absentbeatflash) | `absent.beatflash` | `color` | 6 |
| [Beat Glow](./color.md#beat-glow-absentbeatglow) | `absent.beatglow` | `color` | 8 |
| [Beat RGB Split](./color.md#beat-rgb-split-absentbeatrgbsplit) | `absent.beatrgbsplit` | `color` | 6 |
| [Beat Pulse](./color.md#beat-pulse-absentbeatpulse) | `absent.beatpulse` | `color` | 5 |
| [Light & Shadow](./color.md#light-&-shadow-absentlightshadow) | `absent.lightshadow` | `color` | 19 |
| [Cartoon](./drawing.md#cartoon-absentcartoon) | `absent.cartoon` | `drawing` | 2 |
| [Glow](./drawing.md#glow-absentglow) | `absent.glow` | `drawing` | 6 |
| [Outline](./drawing.md#outline-absentoutline) | `absent.outline` | `drawing` | 4 |
| [Inner Glow](./drawing.md#inner-glow-absentinnerglow) | `absent.innerglow` | `drawing` | 7 |
| [Edge Glow](./drawing.md#edge-glow-absentedgeglow) | `absent.edgeglow` | `drawing` | 17 |
| [Contour Lines](./drawing.md#contour-lines-absentcontourlines) | `absent.contourlines` | `drawing` | 9 |
| [Contour Gradient](./drawing.md#contour-gradient-absentcontourgradient) | `absent.contourgradient` | `drawing` | 8 |
| [Electric Edges](./drawing.md#electric-edges-absentelectricedges) | `absent.electricedges` | `drawing` | 23 |
| [Glow Scan](./drawing.md#glow-scan-absentglowscan) | `absent.glowscan` | `drawing` | 16 |
| [Find Edges](./drawing.md#find-edges-absentedgedetect) | `absent.edgedetect` | `drawing` | 5 |
| [Emboss](./drawing.md#emboss-absentemboss) | `absent.emboss` | `drawing` | 2 |
| [Smooth Bevel](./drawing.md#smooth-bevel-absentsmoothbevel) | `absent.smoothbevel` | `drawing` | 16 |
| [Roughen Edges](./drawing.md#roughen-edges-absentroughenedges) | `absent.roughenedges` | `drawing` | 7 |
| [Halftone Dots](./drawing.md#halftone-dots-absenthalftone) | `absent.halftone` | `drawing` | 9 |
| [Newsprint](./drawing.md#newsprint-absentnewsprint) | `absent.newsprint` | `drawing` | 7 |
| [Halftone Lines](./drawing.md#halftone-lines-absenthalftonelines) | `absent.halftonelines` | `drawing` | 8 |
| [CMYK Halftone Dots](./drawing.md#cmyk-halftone-dots-absentcmykhalftone) | `absent.cmykhalftone` | `drawing` | 7 |
| [ASCII](./drawing.md#ascii-absentascii) | `absent.ascii` | `drawing` | 11 |
| [Pixel Tiles](./drawing.md#pixel-tiles-absentpixeltiles) | `absent.pixeltiles` | `drawing` | 20 |
| [Smooth Edges](./drawing.md#smooth-edges-absentsmoothedges) | `absent.smoothedges` | `drawing` | 2 |
| [Drawing Progress](./drawing.md#drawing-progress-absentdrawingprogress) | `absent.drawingprogress` | `drawing` | 3 |
| [Stroke Taper](./drawing.md#stroke-taper-absentstroketaper) | `absent.stroketaper` | `drawing` | 4 |
| [Stroke Color](./drawing.md#stroke-color-absentstrokecolor) | `absent.strokecolor` | `drawing` | 1 |
| [Light Sweep](./drawing.md#light-sweep-absentlightsweep) | `absent.lightsweep` | `drawing` | 6 |
| [Blur](./blur.md#blur-absentblur) | `absent.blur` | `blur` | 4 |
| [Box Blur](./blur.md#box-blur-absentboxblur) | `absent.boxblur` | `blur` | 5 |
| [Gaussian Blur](./blur.md#gaussian-blur-absentgaussianblur) | `absent.gaussianblur` | `blur` | 2 |
| [Inner Blur](./blur.md#inner-blur-absentinnerblur) | `absent.innerblur` | `blur` | 3 |
| [Directional Blur](./blur.md#directional-blur-absentdirectionalblur) | `absent.directionalblur` | `blur` | 3 |
| [Motion Blur](./blur.md#motion-blur-absentmotionblur) | `absent.motionblur` | `blur` | 4 |
| [Smear](./blur.md#smear-absentsmear) | `absent.smear` | `blur` | 2 |
| [Warp Blur](./blur.md#warp-blur-absentwarpblur) | `absent.warpblur` | `blur` | 12 |
| [Zoom Blur](./blur.md#zoom-blur-absentradialblur) | `absent.radialblur` | `blur` | 4 |
| [Chromatic Zoom Blur](./blur.md#chromatic-zoom-blur-absentchromaticzoomblur) | `absent.chromaticzoomblur` | `blur` | 4 |
| [Zoom Streaks](./blur.md#zoom-streaks-absentzoomstreaks) | `absent.zoomstreaks` | `blur` | 9 |
| [Spin Streaks](./blur.md#spin-streaks-absentspinstreaks) | `absent.spinstreaks` | `blur` | 8 |
| [Linear Streaks](./blur.md#linear-streaks-absentlinearstreaks) | `absent.linearstreaks` | `blur` | 6 |
| [Streak Strips](./blur.md#streak-strips-absentstreakstrips) | `absent.streakstrips` | `blur` | 5 |
| [Spin Blur](./blur.md#spin-blur-absentspinblur) | `absent.spinblur` | `blur` | 3 |
| [Vortex Blur](./blur.md#vortex-blur-absentvortexblur) | `absent.vortexblur` | `blur` | 5 |
| [Lens Blur](./blur.md#lens-blur-absentlensblur) | `absent.lensblur` | `blur` | 6 |
| [Mask Blur](./blur.md#mask-blur-absentmaskblur) | `absent.maskblur` | `blur` | 2 |
| [Mosaic](./blur.md#mosaic-absentmosaic) | `absent.mosaic` | `blur` | 5 |
| [Sharpen](./blur.md#sharpen-absentsharpen) | `absent.sharpen` | `blur` | 3 |
| [Unsharp Mask](./blur.md#unsharp-mask-absentunsharpmask) | `absent.unsharpmask` | `blur` | 6 |
| [Denoise](./blur.md#denoise-absentdenoise) | `absent.denoise` | `blur` | 3 |
| [True Motion Blur](./blur.md#true-motion-blur-absentshutterblur) | `absent.shutterblur` | `blur` | 2 |
| [Beat Blur](./blur.md#beat-blur-absentbeatblur) | `absent.beatblur` | `blur` | 5 |
| [Swirl](./distort.md#swirl-absenttwirl) | `absent.twirl` | `distort` | 5 |
| [Pinch/Bulge](./distort.md#pinchbulge-absentbulge) | `absent.bulge` | `distort` | 5 |
| [Fisheye](./distort.md#fisheye-absentfisheye) | `absent.fisheye` | `distort` | 3 |
| [Puppet Pin](./distort.md#puppet-pin-absentpuppet) | `absent.puppet` | `distort` | 10 |
| [2D Bones](./distort.md#2d-bones-absentbones) | `absent.bones` | `distort` | 10 |
| [Inner Pinch/Bulge](./distort.md#inner-pinchbulge-absentinnerbulge) | `absent.innerbulge` | `distort` | 6 |
| [Glitch](./distort.md#glitch-absentglitch) | `absent.glitch` | `distort` | 3 |
| [Noise Displace](./distort.md#noise-displace-absentnoisedisplace) | `absent.noisedisplace` | `distort` | 3 |
| [Ripple](./distort.md#ripple-absentripple) | `absent.ripple` | `distort` | 4 |
| [Circular Ripple](./distort.md#circular-ripple-absentcircularripple) | `absent.circularripple` | `distort` | 8 |
| [Wave Warp](./distort.md#wave-warp-absentwavewarp) | `absent.wavewarp` | `distort` | 15 |
| [Flag Wave](./distort.md#flag-wave-absentflagwave) | `absent.flagwave` | `distort` | 6 |
| [Turbulent Displace](./distort.md#turbulent-displace-absentturbulentdisplace) | `absent.turbulentdisplace` | `distort` | 15 |
| [Fractal Warp](./distort.md#fractal-warp-absentfractalwarp) | `absent.fractalwarp` | `distort` | 10 |
| [Tiles](./distort.md#tiles-absenttiles) | `absent.tiles` | `distort` | 8 |
| [Hexagon Tiling](./distort.md#hexagon-tiling-absenthexagontiling) | `absent.hexagontiling` | `distort` | 14 |
| [Tile Rotate](./distort.md#tile-rotate-absenttilerotate) | `absent.tilerotate` | `distort` | 11 |
| [Tile Shift](./distort.md#tile-shift-absenttileshift) | `absent.tileshift` | `distort` | 10 |
| [Hexagon Tile Rotate](./distort.md#hexagon-tile-rotate-absenthexagontilerotate) | `absent.hexagontilerotate` | `distort` | 10 |
| [Hexagon Tile Shift](./distort.md#hexagon-tile-shift-absenthexagontileshift) | `absent.hexagontileshift` | `distort` | 5 |
| [Squeeze](./distort.md#squeeze-absentsqueeze) | `absent.squeeze` | `distort` | 2 |
| [Polar Coordinates](./distort.md#polar-coordinates-absentpolar) | `absent.polar` | `distort` | 9 |
| [360º Viewer](./distort.md#360º-viewer-absentviewer360) | `absent.viewer360` | `distort` | 10 |
| [360º Reorient Sphere](./distort.md#360º-reorient-sphere-absentreorient360) | `absent.reorient360` | `distort` | 4 |
| [Stretch Segment](./distort.md#stretch-segment-absentstretch) | `absent.stretch` | `distort` | 7 |
| [Bend](./distort.md#bend-absentbend) | `absent.bend` | `distort` | 7 |
| [Curl](./distort.md#curl-absentcurl) | `absent.curl` | `distort` | 6 |
| [Glass](./distort.md#glass-absentglass) | `absent.glass` | `distort` | 9 |
| [Broken Glass](./distort.md#broken-glass-absentbrokenglass) | `absent.brokenglass` | `distort` | 14 |
| [Displacement Map](./distort.md#displacement-map-absentdisplacementmap) | `absent.displacementmap` | `distort` | 8 |
| [Polar Displacement Map](./distort.md#polar-displacement-map-absentpolardisplacement) | `absent.polardisplacement` | `distort` | 8 |
| [Omino Glass](./distort.md#omino-glass-absentominoglass) | `absent.ominoglass` | `distort` | 21 |
| [Liquid Glass](./distort.md#liquid-glass-absentliquidglass) | `absent.liquidglass` | `distort` | 8 |
| [Pixelate](./distort.md#pixelate-absentpixelate) | `absent.pixelate` | `distort` | 12 |
| [Kaleidoscope](./distort.md#kaleidoscope-absentkaleidoscope) | `absent.kaleidoscope` | `distort` | 6 |
| [Mirror](./distort.md#mirror-absentmirror) | `absent.mirror` | `distort` | 7 |
| [Beat Glitch](./distort.md#beat-glitch-absentbeatglitch) | `absent.beatglitch` | `distort` | 6 |
| [VHS](./distort.md#vhs-absentvhs) | `absent.vhs` | `distort` | 9 |
| [Datamosh](./distort.md#datamosh-absentdatamosh) | `absent.datamosh` | `distort` | 7 |
| [Sprite Corruption](./distort.md#sprite-corruption-absentspritecorruption) | `absent.spritecorruption` | `distort` | 12 |
| [Code Disintegration](./distort.md#code-disintegration-absentcodedisintegration) | `absent.codedisintegration` | `distort` | 12 |
| [Pixel Sort](./distort.md#pixel-sort-absentpixelsort) | `absent.pixelsort` | `distort` | 12 |
| [Bitwise Corruption](./distort.md#bitwise-corruption-absentbitwisecorruption) | `absent.bitwisecorruption` | `distort` | 9 |
| [Omino Diffusion+](./procedural.md#omino-diffusion+-absentominodiffusion) | `absent.ominodiffusion` | `procedural` | 14 |
| [Hexagon Array](./procedural.md#hexagon-array-absenthexgrid) | `absent.hexgrid` | `procedural` | 13 |
| [Contour Strips](./procedural.md#contour-strips-absentcontourstrips) | `absent.contourstrips` | `procedural` | 15 |
| [Ribbon](./procedural.md#ribbon-absentribbon) | `absent.ribbon` | `procedural` | 12 |
| [Lens Flare](./procedural.md#lens-flare-absentlensflare) | `absent.lensflare` | `procedural` | 10 |
| [Scanlines](./procedural.md#scanlines-absentscanlines) | `absent.scanlines` | `procedural` | 3 |
| [Stripes](./procedural.md#stripes-absentstripes) | `absent.stripes` | `procedural` | 9 |
| [Voronoi Cells](./procedural.md#voronoi-cells-absentvoronoicells) | `absent.voronoicells` | `procedural` | 7 |
| [Star](./procedural.md#star-absentstar) | `absent.star` | `procedural` | 9 |
| [Checker](./procedural.md#checker-absentchecker) | `absent.checker` | `procedural` | 7 |
| [Grid](./procedural.md#grid-absentgrid) | `absent.grid` | `procedural` | 11 |
| [Dots](./procedural.md#dots-absentdots) | `absent.dots` | `procedural` | 14 |
| [Radial Rays](./procedural.md#radial-rays-absentradialrays) | `absent.radialrays` | `procedural` | 7 |
| [Lightning](./procedural.md#lightning-absentlightning) | `absent.lightning` | `procedural` | 8 |
| [Energy Beam](./procedural.md#energy-beam-absentenergybeam) | `absent.energybeam` | `procedural` | 17 |
| [Iridescence](./procedural.md#iridescence-absentiridescence) | `absent.iridescence` | `procedural` | 7 |
| [Starfield](./procedural.md#starfield-absentstarfield) | `absent.starfield` | `procedural` | 4 |
| [Simple Starfield](./procedural.md#simple-starfield-absentsimplestarfield) | `absent.simplestarfield` | `procedural` | 11 |
| [Particles](./procedural.md#particles-absentparticles) | `absent.particles` | `procedural` | 46 |
| [Film Grain](./procedural.md#film-grain-absentfilmgrain) | `absent.filmgrain` | `procedural` | 3 |
| [Grunge](./procedural.md#grunge-absentgrunge) | `absent.grunge` | `procedural` | 27 |
| [Turbulence](./procedural.md#turbulence-absentturbulence) | `absent.turbulence` | `procedural` | 15 |
| [Clouds](./procedural.md#clouds-absentclouds) | `absent.clouds` | `procedural` | 12 |
| [Fractal Ridges](./procedural.md#fractal-ridges-absentfractalridges) | `absent.fractalridges` | `procedural` | 12 |
| [Block Noise](./procedural.md#block-noise-absentblocknoise) | `absent.blocknoise` | `procedural` | 10 |
| [Noise](./procedural.md#noise-absentnoise) | `absent.noise` | `procedural` | 6 |
| [Static](./procedural.md#static-absentstatic) | `absent.static` | `procedural` | 2 |
| [Audio Spectrum](./procedural.md#audio-spectrum-absentaudiospectrum) | `absent.audiospectrum` | `procedural` | 14 |
| [Metaballs](./procedural.md#metaballs-absentmetaballs) | `absent.metaballs` | `procedural` | 8 |
| [Volumetric Clouds](./procedural.md#volumetric-clouds-absentvolumetricclouds) | `absent.volumetricclouds` | `procedural` | 22 |
| [Page Curl](./3d.md#page-curl-absentpagecurl) | `absent.pagecurl` | `3d` | 13 |
| [3D Scatter](./3d.md#3d-scatter-absentscatter3d) | `absent.scatter3d` | `3d` | 18 |
| [3D Fracture](./3d.md#3d-fracture-absentfracture3d) | `absent.fracture3d` | `3d` | 14 |
| [Cube](./3d.md#cube-absentcube) | `absent.cube` | `3d` | 38 |
| [Box](./3d.md#box-absentbox) | `absent.box` | `3d` | 37 |
| [Hollow Box](./3d.md#hollow-box-absenthollowbox) | `absent.hollowbox` | `3d` | 58 |
| [Cylinder](./3d.md#cylinder-absentcylinder) | `absent.cylinder` | `3d` | 34 |
| [Ellipsoid](./3d.md#ellipsoid-absentellipsoid) | `absent.ellipsoid` | `3d` | 34 |
| [Torus](./3d.md#torus-absenttorus) | `absent.torus` | `3d` | 33 |
| [Ring](./3d.md#ring-absentring) | `absent.ring` | `3d` | 25 |
| [Pyramid](./3d.md#pyramid-absentpyramid) | `absent.pyramid` | `3d` | 33 |
| [Octahedron](./3d.md#octahedron-absentoctahedron) | `absent.octahedron` | `3d` | 33 |
| [Hexagonal Prism](./3d.md#hexagonal-prism-absenthexprism) | `absent.hexprism` | `3d` | 34 |
| [Star Prism](./3d.md#star-prism-absentstarprism) | `absent.starprism` | `3d` | 39 |
| [Star Polyhedron](./3d.md#star-polyhedron-absentstarpolyhedron) | `absent.starpolyhedron` | `3d` | 49 |
| [Heart](./3d.md#heart-absentheart) | `absent.heart` | `3d` | 35 |
| [Three-axis Cross](./3d.md#three-axis-cross-absentcross) | `absent.cross` | `3d` | 36 |
| [Raster Extrude](./3d.md#raster-extrude-absentrasterextrude) | `absent.rasterextrude` | `3d` | 27 |
| [Flip Layer](./3d.md#flip-layer-absentflip) | `absent.flip` | `3d` | 32 |
| [Spherize](./3d.md#spherize-absentspherize) | `absent.spherize` | `3d` | 34 |
| [Tunnel](./3d.md#tunnel-absenttunnel) | `absent.tunnel` | `3d` | 14 |
| [3D Book](./3d.md#3d-book-absentbook3d) | `absent.book3d` | `3d` | 24 |
| [3D Phone](./3d.md#3d-phone-absentphone3d) | `absent.phone3d` | `3d` | 20 |
| [3D Tablet](./3d.md#3d-tablet-absenttablet3d) | `absent.tablet3d` | `3d` | 20 |
| [3D Monitor](./3d.md#3d-monitor-absentmonitor3d) | `absent.monitor3d` | `3d` | 20 |
| [3D Copies](./3d.md#3d-copies-absentcopies3d) | `absent.copies3d` | `3d` | 12 |
| [Auto-Shake](./move.md#auto-shake-absentautoshake) | `absent.autoshake` | `move` | 10 |
| [Quick Shake](./move.md#quick-shake-absentquickshake) | `absent.quickshake` | `move` | 2 |
| [Random Displacement](./move.md#random-displacement-absentrandomdisplace) | `absent.randomdisplace` | `move` | 6 |
| [Random Jitter](./move.md#random-jitter-absentrandomjitter) | `absent.randomjitter` | `move` | 6 |
| [Oscillate](./move.md#oscillate-absentoscillate) | `absent.oscillate` | `move` | 8 |
| [Swing](./move.md#swing-absentswing) | `absent.swing` | `move` | 6 |
| [Spin](./move.md#spin-absentspin) | `absent.spin` | `move` | 2 |
| [Pulse Size](./move.md#pulse-size-absentpulsesize) | `absent.pulsesize` | `move` | 6 |
| [Stretch Axis](./move.md#stretch-axis-absentstretchaxis) | `absent.stretchaxis` | `move` | 4 |
| [Offset](./move.md#offset-absentoffset) | `absent.offset` | `move` | 4 |
| [Raster Transform](./move.md#raster-transform-absentrastertransform) | `absent.rastertransform` | `move` | 8 |
| [Move Along Path](./move.md#move-along-path-absentmovealongpath) | `absent.movealongpath` | `move` | 7 |
| [Scale Assist](./move.md#scale-assist-absentscaleassist) | `absent.scaleassist` | `move` | 3 |
| [Face Tracking](./move.md#face-tracking-absentfacetrack) | `absent.facetrack` | `move` | 3 |
| [Object Tracking](./move.md#object-tracking-absentobjecttrack) | `absent.objecttrack` | `move` | 3 |
| [Stabilizer](./move.md#stabilizer-absentstabilizer) | `absent.stabilizer` | `move` | 1 |
| [Audio React](./move.md#audio-react-absentaudioreact) | `absent.audioreact` | `move` | 10 |
| [Beat Zoom](./move.md#beat-zoom-absentbeatzoom) | `absent.beatzoom` | `move` | 5 |
| [Beat Shake](./move.md#beat-shake-absentbeatshake) | `absent.beatshake` | `move` | 6 |
| [Beat Rotate](./move.md#beat-rotate-absentbeatrotate) | `absent.beatrotate` | `move` | 7 |
| [Tile](./repeat.md#tile-absenttile) | `absent.tile` | `repeat` | 3 |
| [Repeat](./repeat.md#repeat-absentrepeat) | `absent.repeat` | `repeat` | 7 |
| [Video Feedback](./repeat.md#video-feedback-absentvideofeedback) | `absent.videofeedback` | `repeat` | 11 |
| [Linear Repeat](./repeat.md#linear-repeat-absentlinearrepeat) | `absent.linearrepeat` | `repeat` | 21 |
| [Radial Repeat](./repeat.md#radial-repeat-absentradialrepeat) | `absent.radialrepeat` | `repeat` | 25 |
| [Scatter Repeat](./repeat.md#scatter-repeat-absentscatterrepeat) | `absent.scatterrepeat` | `repeat` | 21 |
| [Popcorn](./repeat.md#popcorn-absentpopcorn) | `absent.popcorn` | `repeat` | 11 |
| [Directional Echo](./repeat.md#directional-echo-absentdirectionalecho) | `absent.directionalecho` | `repeat` | 6 |
| [Grid Repeat](./repeat.md#grid-repeat-absentgridrepeat) | `absent.gridrepeat` | `repeat` | 22 |
| [Repeat Along Path](./repeat.md#repeat-along-path-absentrepeatalongpath) | `absent.repeatalongpath` | `repeat` | 23 |
| [Scatter Field](./repeat.md#scatter-field-absentscatterfield) | `absent.scatterfield` | `repeat` | 22 |
| [Vignette](./key.md#vignette-absentvignette) | `absent.vignette` | `key` | 9 |
| [Chroma Key](./key.md#chroma-key-absentchromakey) | `absent.chromakey` | `key` | 8 |
| [Advanced Chroma Key](./key.md#advanced-chroma-key-absentadvancedchromakey) | `absent.advancedchromakey` | `key` | 25 |
| [Key Spill Cleaner](./key.md#key-spill-cleaner-absentspillclean) | `absent.spillclean` | `key` | 3 |
| [Luma Key](./key.md#luma-key-absentlumakey) | `absent.lumakey` | `key` | 7 |
| [Difference Matte](./key.md#difference-matte-absentdifferencematte) | `absent.differencematte` | `key` | 2 |
| [Luma Stamper](./key.md#luma-stamper-absentlumastamp) | `absent.lumastamp` | `key` | 6 |
| [Solid Matte](./key.md#solid-matte-absentsolidmatte) | `absent.solidmatte` | `key` | 4 |
| [Crop](./key.md#crop-absentcrop) | `absent.crop` | `key` | 6 |
| [Wipe](./key.md#wipe-absentwipe) | `absent.wipe` | `key` | 6 |
| [Radial Wipe](./key.md#radial-wipe-absentradialwipe) | `absent.radialwipe` | `key` | 8 |
| [Matte Choker](./key.md#matte-choker-absentmattechoker) | `absent.mattechoker` | `key` | 5 |
| [Matte Fringe](./key.md#matte-fringe-absentfringeclean) | `absent.fringeclean` | `key` | 9 |
| [Dissolve](./opacity.md#dissolve-absentdissolve) | `absent.dissolve` | `opacity` | 3 |
| [Block Dissolve](./opacity.md#block-dissolve-absentblockdissolve) | `absent.blockdissolve` | `opacity` | 6 |
| [Blink](./opacity.md#blink-absentblink) | `absent.blink` | `opacity` | 2 |
| [Fade In/Out](./opacity.md#fade-inout-absentfade) | `absent.fade` | `opacity` | 3 |
| [Feather](./opacity.md#feather-absentfeather) | `absent.feather` | `opacity` | 4 |
| [Flicker](./opacity.md#flicker-absentflicker) | `absent.flicker` | `opacity` | 5 |
| [Pulse Opacity](./opacity.md#pulse-opacity-absentpulseopacity) | `absent.pulseopacity` | `opacity` | 4 |
| [Vaporize](./opacity.md#vaporize-absentvaporize) | `absent.vaporize` | `opacity` | 13 |
| [Text Progress](./text.md#text-progress-absenttextprogress) | `absent.textprogress` | `text` | 9 |
| [Text Transform](./text.md#text-transform-absenttexttransform) | `absent.texttransform` | `text` | 21 |
| [Text Randomizer](./text.md#text-randomizer-absenttextrandomizer) | `absent.textrandomizer` | `text` | 11 |
| [Text Shake](./text.md#text-shake-absenttextshake) | `absent.textshake` | `text` | 13 |
| [Font Weight](./text.md#font-weight-absentfontweight) | `absent.fontweight` | `text` | 1 |
| [Text Spacing](./text.md#text-spacing-absenttextspacing) | `absent.textspacing` | `text` | 2 |
| [Text Blips](./text.md#text-blips-absenttextblips) | `absent.textblips` | `text` | 10 |
| [Text Physics](./text.md#text-physics-absenttextphysics) | `absent.textphysics` | `text` | 15 |
| [Count Up/Down](./text.md#count-updown-absentcountupdown) | `absent.countupdown` | `text` | 4 |
| [Timecode](./text.md#timecode-absenttimecode) | `absent.timecode` | `text` | 4 |
| [Text Along Path](./text.md#text-along-path-absenttextpath) | `absent.textpath` | `text` | 12 |
| [Copy Background](./other.md#copy-background-absentbackdrop) | `absent.backdrop` | `other` | 3 |
| [Channel Remap (RGB)](./other.md#channel-remap-rgb-absentchannelremap) | `absent.channelremap` | `other` | 4 |
| [Channel Remap (HSV)](./other.md#channel-remap-hsv-absentchannelremaphsv) | `absent.channelremaphsv` | `other` | 4 |
| [Fill Behind](./other.md#fill-behind-absentfillbehind) | `absent.fillbehind` | `other` | 19 |
| [Magnify Background](./other.md#magnify-background-absentmagnifybackground) | `absent.magnifybackground` | `other` | 3 |
| [Parenting Helper](./other.md#parenting-helper-absentparenthelper) | `absent.parenthelper` | `other` | 6 |
| [Echo Keyframes](./other.md#echo-keyframes-absentecho) | `absent.echo` | `other` | 5 |
| [Time Quantization](./other.md#time-quantization-absenttimequant) | `absent.timequant` | `other` | 2 |
| [Time Slice](./other.md#time-slice-absenttimeslice) | `absent.timeslice` | `other` | 6 |
| [2D Sprite Controller](./other.md#2d-sprite-controller-absentspritecontroller) | `absent.spritecontroller` | `other` | 10 |
| [2D Collider](./other.md#2d-collider-absentcollider2d) | `absent.collider2d` | `other` | 4 |