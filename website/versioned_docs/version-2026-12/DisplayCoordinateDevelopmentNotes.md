---
title: "Historical display-coordinate development notes"
---


> This is a November 2026 development snapshot. Its findings, priorities and proposed work may be obsolete; use the [current display-coordinate reference](DisplayCoordinates) for model guidance.

## Library and wiki migration

The eight recipes above demonstrate the explicit contract. Existing models
have also been reviewed across the main library, extension models and the
historical `gama.library/recipes` directory. Every existing overlay now has
an explicit placement mode. Top-level layers with a `position:` or `size:`
facet have an explicit mode as well, except for the recipes intentionally
demonstrating omitted facets. Unpositioned declarations use the
world/screen defaults above; their omitted sizes fill the reference extent.

### Dedicated OpenGL/OpenGL4 comparisons

The `Display Coordinates*.gaml` tutorials compare Java2D with OpenGL. OpenGL4
comparisons are grouped separately in `Recipes/Visualization/models`:

| Model | Experiments |
|---|---|
| `OpenGL Comparison - Coordinates.gaml` | World/HUD/mini-map/chart overview; pixels, fractions and world-content fitting; threshold and contextual constants; grid/species/agents screen frames; image/mesh/chart frames; nine text anchors and pointer events; world overlay and omitted frame sizes; full-viewport chart |
| `OpenGL Comparison - Rendering.gaml` | Multiline text and italic bearings; holes, concave polygons, depth and transparency; lighting and textures; the wide-grid regression and moving agents; elevated mesh and image orientation; fixed/relative chart raster quality; separate world extrusion and billboard labels |
| `OpenGL Comparison - Ants.gaml` | Imported Ant Foraging classic, SVG/HUD and textured-terrain/3D-ant experiments, each with an OpenGL4 sibling |

Each comparison experiment launches only an OpenGL/OpenGL4 pair. The OpenGL4
display inherits the OpenGL scene instead of duplicating its layers or data.
The ant comparison imports the existing demo rather than copying its behavior
or assets; the original demo uses OpenGL. The standalone Grid Rendering recipe
remains an OpenGL regression example; its paired counterpart is in the rendering
comparison model.

Experiment-panel text explains the purpose, actions to try, expected results,
minimum viewport size for fixed panels, and known renderer differences.
Use equally sized viewports and matching camera angles before judging parity.
These are shared-simulation visual comparisons, not performance benchmarks.
They do not promise identical font substitution, transparency ordering or
photometric shading, and do not replace visual acceptance.

The only positioned nested species declaration, `prey_in_shelter` in
`Predators, Preys and Shelters.gaml`, intentionally inherits its host's world
context; independent nested modes are unsupported. The placement recipe
demonstrates that default graphics match explicit world graphics and default
overlays match screen graphics, with no third interpretation.

### Decisions for existing models

| Models | Interpretation and migration |
|---|---|
| Circle, field of vision, Sugarscape, Schelling variants, flood, learning, multi-level demos and physics recipes | Pixel legends become `coordinates: #screen`; numeric frame distances are pixels. Existing `#px` drawing expressions remain valid because the unit is now 1. |
| Traffic and Pollution, Clean Line Network, ABValuation, generalized Lotka-Volterra | Small or zero-size overlay frames deliberately allow text and legends to overflow. Explicit screen placement preserves that choice; there is no new clipping or automatic resizing of the frame to its contents. |
| Evacuation Phuc Xa, Multi-simulation and physics recipes | Bare overlay positions `{5,5}` are clarified as a five-pixel HUD margin, not a five-world-unit displacement. Evacuation's map description remains a separate world drawing. |
| Schelling charts, Vote, Soccer, integration-step comparison, chart recipes, predator-prey and road-traffic tutorials, ODE solver comparison | Split charts use screen fractions. Historical full-width `1`/`1.0` becomes `#display_width`, not one pixel. Chart data and axis coordinates are unchanged. |
| Boids 3D Analysis | Both mini-maps use screen placement and a world referential. Their frame occupies one third of each viewport dimension; drawings use the original XY location rather than `location / 3`. Symbol size compensates for the frame scale. Mini-map symbols are flat plan-view triangles, not extruded 3D objects. |
| Ant Foraging | The inset terrain, trails and ants remain camera-attached world layers. Historical 5-percent offsets and 90-percent sizes are expressed as fractions of `world.shape.width`/`height`; the legend alone is screen-based. |
| Moving3D, MODAVI, graph-from-bug demos | Side-by-side views, spatial displacements and Z ordering remain world-based. The migration does not flatten them into HUDs. |
| Tetris, Pacman, Flappy Bird | Scoreboards and text compositions remain attached to their world layouts. Fractional frame sizes are converted to world extents; Tetris's historical height of `1` is written explicitly as the full world height to preserve its old interpretation. |
| Grid DEM, Building Heatmap, GIF File Loading | Terrain and image/agent depth ordering remain spatial. DEM frame XY sizes are world extents, while existing Z scale factors and offsets are retained. |
| Switch And Match, Color Brewer | Images, result symbols and palette swatches form world-coordinate compositions, not viewport HUDs. The 20-percent image frames are expressed in world units. |
| Clustering extension | The headings are centered in a full-width 50-pixel screen band, replacing the former mixture of a half-world offset, a pixel frame and world-valued text positions. |
| Units And Constants | The HUD demonstrates viewport dimensions and `#px = 1` in screen mode; the separate mouse/camera drawing remains world-based. Its comments no longer describe screen dimensions as zoom-dependent. |

Two details need particular care when adapting other models. First, moving
the `{5,5}` HUD margin into pixels and centering the clustering headings are
intentional clarifications of layout, not numerical equivalences to their
old model-unit expressions. Second, ABValuation's continuously movable
slider indicators can have an absolute X position strictly between 0 and 1.
They use geometry `at_location` with no drawing `at:` facet, retaining
subpixel geometry coordinates without interpreting them as fractions.
Other drawings retain their existing unit expressions and font choices.

Migrate intent, not syntax mechanically:

1. Classify each layer's placement and contents separately.
2. Replace historical full-extent components of `1` with an omitted size or
   explicit contextual display dimensions.
3. Keep world-agent positions in model units; remove pixel-to-world
   conversions only from genuinely screen-space expressions.
4. Review stored `#px` values, negative offsets and intentional overflow.
5. Compare inherited displays independently; do not use the frontmost display
   as the source for viewport dimensions or mouse positions.

For a genuinely pixel-based historical HUD, the migration is:

```gaml
// Historical source only: there is no compatibility mode for the old interpretation.
overlay position: {0.02,0.02} size: {0.96,100#px} {
    draw "Status" at: {12#px,26#px};
}

// After: fractional viewport placement, pixel height and local pixel drawings.
overlay coordinates: #screen position: {0.02,0.02} size: {0.96,100} {
    draw "Status" at: {12,26};
}
```

Do not make the same replacement for a mini-map drawing agent `location`
values: select `referential: #world` instead. Review hand-written factors
such as `location / 3` together with the new frame scale, rather than
scaling twice. Likewise, keep a map and its hover calculations in world
coordinates when moving only its status panel into screen coordinates.
Intentional overflow, world-depth drawings and rounded-frame behavior
need explicit review before migrating an existing overlay.

The display-construction wiki needs coordinated updates to the layer overview,
overlays, charts, graphical aspects, positioning/scaling, display constants,
mouse events, text/fonts and migration examples. This document is the
in-repository reference for that update; publishing the external wiki is a
separate step. Future overlay controls and callback semantics are not included
in this first coordinate-system change.

| Wiki topic | Required change and example |
|---|---|
| Display/layer overview | Separate the viewport, the layer frame and drawing contents; start with the overview and placement recipes |
| Position and size facets | Document layer-type defaults, the breaking removal of hybrid values, the strict screen threshold, negative origins and omitted sizes; use placement and units |
| Overlays and graphics | Present graphics as the world's aspect by default and a screen information layer when requested; explain `referential:`, proportional fit versus per-axis scaling, overflow and the one-overlay limit; use the world/status example above and referentials |
| Spatial layers and charts | Keep agent locations and mesh/grid data in world coordinates while placing their frame on screen; use layers |
| Display constants | Show evaluation-time context and stored-value pitfalls; use constants |
| Mouse events | Document both explicit aliases, source-display lookup, callback snapshots and local subtraction; use mouse |
| Text and graphical aspects | Keep fonts separate from coordinate units and explain drawing anchors; use text |
| Migration guide | Publish the before/after HUD example, full-size replacement rule and mini-map precautions above |

The deliberately unsupported combinations described in this reference remain
unsupported; the recipes are not a promise of arbitrary nested coordinate
transforms, screen-layer rotation or new interaction widgets.

## Renderer limitations and reduction roadmap

Compilation of a model is not evidence that its layout renders correctly.
The following work separates renderer defects from deliberately unsupported
coordinate combinations. Visual acceptance remains necessary on Java2D,
OpenGL and OpenGL4; a successful Java build does not replace it.

### Immediate corrections

Screen layers restore the incoming OpenGL depth-test state, as well as both
matrix stacks. In particular, a final overlay must not disable depth testing
for the camera's rotation globe and expose all its back-facing wire lines.
The globe is shown only during an unlocked CMD/CTRL + left-button interaction;
mouse release, canvas exit and focus loss clear the interaction, even if a
modifier-key release was delivered outside the display.

Legacy OpenGL screen-layer picking retains the cursor's selection volume
when replacing the world projection. OpenGL4 screen layers keep their normal
screen projection for colour-buffer picking at the cursor. Screen projection
flattens final depth without flattening the objects' transforms, so elevated
agents and extruded drawings are not cut off at Z = -1 or Z = 1.

Frame backgrounds already include layer transparency; the renderers apply
it once, independently of the preceding layer's opacity. Contents retain
their own colour alpha and layer opacity. Java2D applies the same rendering
hints to the world and screen renderers, including image interpolation.
Its text path uses layout-aware shaping and bidirectional ordering while
retaining visual-bound anchors, rotations, empty multiline rows and outlines.

Java2D previously ignored `size:` when drawing a geometry, including a
geometry obtained from an SVG. A large native SVG consequently stayed large
even when an aspect requested `{5,7}`. The geometry draw delegate now fits
the geometry uniformly into the requested XY bounds, before rotation and
translation, without resizing the stored source geometry. This follows the
existing OpenGL geometry-fitting rule. It is not a change to `#px`, nor a
reason to shrink the Ant Foraging model's requested dimensions.

OpenGL4's graph-font path previously updated the general OpenGL matrix stack
instead of the font renderer's own matrices, and calculated a font-size
factor without applying it. Font rendering now uses its own projection,
model-view, translation, scale and glyph-bound anchor offsets. Billboard
labels project their position through the layer and camera before drawing
in screen space; the internal viewport-text entry point keeps its direct
bottom-left pixel coordinates. Extruded faces reuse the already positioned
outer transform instead of applying location and anchor twice. Font-cache
keys also distinguish the screen and world fallback families.

The graph-font path also owns a core-profile vertex-array object. Without
a bound VAO, text could fail with `GL_INVALID_OPERATION`. Graph text now
uses single-pass rendering into the active scene framebuffer, relying on
the display's existing multisampling for edge smoothing. JOGL's two-pass
text mode composites into the context's default framebuffer, which loses
text when a different scene target is active; restoring bindings afterward
does not repair that misplaced draw. Surrounding rendering state is
restored after text drawing, including on failure.

The OpenGL bundle exports `com.jogamp.math.geom` so that OpenGL4 can access
the glyph bounds (`AABBox`) under OSGi. A missing export aborts scene
rendering at the first text object even though standalone classpath probes
can load the same class. Bounded text diagnostics can be enabled with the
VM argument `-Dgama.opengl4.debug.text=true`; they are disabled by default.

The follow-up text pass now renders OpenGL4 extruded caps and sides from
the same AWT outlines, rather than combining graph-font caps with potentially
different AWT sides. GLU replaces the one-outer-ring tessellation, so
disconnected glyphs, dots and holes are no longer treated as holes inside
the largest letter. Side-normal buffers include every contour vertex,
reset at each contour, and correctly handle negative coordinates. The
same path also handles perspective borders, textures and wireframes.

These are shared rendering fixes, not per-model compensations. Visual-bound
anchors and Java2D outline decorations now apply to both written and default
coordinate modes. Their visual acceptance is still pending.

### Simplification after removing hybrid coordinates

The shared frame resolver now has two paths only. Neither construction nor
rendering inspects whether an expression happens to contain `#px`. Overlay
data no longer captures a pre-evaluation pixel ratio or stores per-axis pixel
flags. OpenGL consumes the already evaluated layer position and size instead
of evaluating position and size expressions again while preparing a frame.
This also prevents side-effecting or random facet expressions from producing
a different placement during rendering.

Unrotated world layers skip the two pivot translations and rotation matrix
operation. Undecorated world frames skip matrix setup entirely; decorated
frames evaluate background color once. Unrotated Java2D text skips transform
copies and transformed-shape allocation. These are reductions in work and
allocation, not a measured frame-rate claim; no timing-sensitive cache is
introduced, so resizing, zoom and dynamic facets remain live.

### Ordered follow-up work

| Priority / dependency | Scope | Acceptance criterion and compatibility boundary |
|---|---|---|
| 1. Immediate acceptance | Check Ant Foraging in Java2D and the text, placement and referential recipes in all three backends. Include text before and after textured objects, screen HUDs with nonzero origins, world labels and extruded text. | Ant SVGs fit the requested bounds before rotation; text is visible, correctly oriented and anchored; subsequent objects render normally. Also resize, zoom and pan. Do not mark visual defects closed on compilation alone. |
| 2. After priority 1 | Establish a renderer parity table for geometry/SVG, raster images, text and exports. Exercise rotations, anchors, `size:` and inherited non-square frames. | Document intentional differences: geometry fitting is proportional, whereas image dimensions can specify an exact rectangle. Do not silently change either contract to obtain identical pictures. Measure resulting bounds, not only expression values. Preserve source assets between repeated draws. |
| 3. After the parity table | Align text metrics and HiDPI handling. Cover font substitution, multiline baselines, spaces, accents, nine anchors, extrusion and perspective versus billboard text. | Distinguish nominal font size, glyph bounds, logical pixels and framebuffer pixels. Keep placement stable across display scales and exports; document fallback fonts and tolerances rather than promising pixel-identical rasterization. Match extruded face and side outlines before claiming complete extrusion parity. |
| 4. After frame parity | Consolidate forward and inverse frame transforms for drawing and mouse interaction. Cover screen/world overlays, uniform mini-map fit, per-axis spatial-layer scaling and independent displays. | A known layer-local point mapped to the display and back must round-trip within a stated numeric tolerance, including after resize, zoom and pan. Events must use the originating display, never whichever display is frontmost. Existing world-mouse aliases retain their meaning. |
| 5. After shared inverse transforms | Evaluate screen-layer rotation, independent nested-species frames and world-placed/screen-content combinations separately. | Specify the pivot, inheritance, pixel sizing and picking semantics before enabling each combination. Retain the current validation errors until both rendering and inverse interaction agree. No broad removal of validation restrictions. |
| 6. Independent design, implementation after frame parity | Consider opt-in frame clipping and multiple overlays. | Preserve today's intentional overflow and single-overlay models. Clipping must affect rendering and interaction consistently, including rounded frames and exports; explicit stacking must not change existing depth order. These features require separate API decisions, not a coordinate-mode workaround. |
| 7. After priorities 1-4 | Introduce the first overlay controls and finish the display-construction wiki migration. | Buttons, sliders and switches use the same local screen coordinates, font rules and inverse mouse transform as drawings. Define callbacks and variable binding separately. Publish the reference and backend limitations together with the recipes; do not make controls depend on every optional feature in priorities 5-6. |

Priorities 2-4 should reduce inconsistencies before adding new coordinate
combinations. Priorities 5-6 are possible extensions, not commitments or
prerequisites for a useful first set of overlay controls.
