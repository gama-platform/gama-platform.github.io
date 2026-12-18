---
title: "Migrating from GAMA 2025-06 to 2026-12"
---


This guide explains how to update models written for the stable
[GAMA 2025-06 release (`2025.06.4`)](https://github.com/gama-platform/gama/releases/tag/2025.06.4)
to GAMA 2026-12. Examples distinguish required fixes, deprecated syntax that is still accepted and
optional modernization.

Java plugin developers should also read [Migrating Java plugins from GAMA 2025-06](Migrating-plugins-from-2025-06).
The [Changelog](Changelog) lists every change, including additions that require no migration.

## Before you start

1. **Back up your models** or commit them to version control. The converter modifies files in place.
2. **Convert the models automatically** with **Convert to GAMA 2026 syntax...**
   (see [Converting models automatically](#converting-models-automatically)).
3. **Review** each `TODO GAMA 2026` comment added by the converter, using the sections of this guide
   that apply to your models, then validate the models and run their experiments.

## At a glance

| Change | Impact |
|---|---|
| New **`class`** and **`object`** keywords | New OOP constructs available in models |
| Rewritten Xtext parser & AST | Faster compilation; some syntax constructs changed |
| Arrow braces removed | `-> { ... }` becomes `-> ...` |
| Action calls with legacy `with:` arguments | `do move with: [distance::2]` becomes `do move(distance: 2)` |
| `image` layer renamed to `picture` | Update display blocks |
| Displays/experiments can separate identifiers and titles | Use `title:` when the UI label differs; quoted names remain accepted |
| `overlay` position/size unified in 2D and 3D | Contents drawn in model units may need `#px` |
| Display dimensions always mean logical viewport pixels | Review former zoom-dependent world-extent calculations; prefer explicit mouse-coordinate aliases |
| Optional OpenGL map ordering | Add `map_order: true` to suitable flat displays or enable the rendering preference |
| OBJ geometry buffers contain one polygon per face | Review models that relied on the former incomplete intermediate polygons |
| Chart bodies re-evaluated at every step | Dynamic legends create new series; duplicate legends no longer merge |
| Explicit `nil` for lists and maps is preserved | Use `[]` or `map([])` when an empty container is intended |
| Grid `collect` preserves spatial structure | Use `list(cell) collect expression` when a flat list is required |
| Grid attribute brackets are typed matrix reads and writes | Replace `matrix_with(cell, "attribute")` with `cell[attribute]` and `set_values` with `cell[attribute] <- matrix;` |
| Attribute brackets also support ordinary species | `species[attribute]` reads a typed list; assigning a list requires exactly one element per current agent |
| Built-in action arguments check container content/key types | Declare spatial networks as `graph<geometry, geometry>` rather than bare `graph`; review list/map argument types too |
| Explicit output owners and persistent presentation locals | Keep model/controller state as attributes; move output-only styling into `output` instead of relying on implicit experiment lookup |
| Explicit experiment/simulation contexts | Select a simulation before accessing its populations; review command owners and batch facet name resolution |
| Global variables in batch experiment `init` | Use a parameter with `init:` and `explore: false` for a fixed starting value; no simulation is automatically created before batch `init` |
| Explicit `action` signatures use parentheses; `arg` and `set ... value:` removed | `action move(float d <- 1.0) { ... }`, `n <- 5;` |
| [`type:` selector facets deprecated](#replacing-type-facets) | `mode:`, `renderer:`, `kind:` or `device:`, depending on the statement |
| Simulation `pause` / `resume` deprecated, `paused` read-only | `ask experiment { do pause(); }`, `experiment.is_paused` |
| Scheduling, spatial-index and path preferences removed | [Review removed keys](#removed-preferences-spatial-index-synchronization-and-parallel-simulations); use model-level controls where appropriate |
| Preference defaults changed | [Decide which saved values to keep](#preferences-and-defaults); upgrading does not necessarily apply new defaults |
| `ceil` returns `int`; geometry `envelope` attribute deprecated | Cast where a float is needed; use `envelope(geom)` |
| SQL skill renamed to `sql`; `select` returns a dataframe | Update `SQLSKILL`, result indexing and `insert` calls |
| XML contents, Unicode indices, matrix append and sampling changed | [Review data and reproducibility](#operator-and-data-semantics) |
| Playable packages use `.gamx`; macOS camera modifier is CMD | Rename former playable `.gamp` packages |
| Python client 2.0: `GamaBaseClient` → `GamaAsyncClient` | Use `_async` / `_awaitable` methods |
| TypeScript client 3.0 | Use `closeConnection()` and consume structured command answers |

## Preferences and defaults

Preferences are platform settings, not part of an individual model. On first startup after this
update, GAMA runs a one-time, versioned migration before stored values are loaded into preferences.
For each changed default it removes a stored value only when it exactly matches the 2025 default;
customized values are kept. Because GAMA 2025 could save displayed defaults even when the user had
not changed them, an intentionally selected value identical to the old default cannot be distinguished
from an untouched one and will also adopt the new default. JVM `-D` properties remain higher priority.
Removed preference keys are cleaned up. The hidden migration-version marker is internal and is not
available in the preferences dialog or GAML.

The [complete preference comparison](Preference-changes-2025-06-to-2026) lists added and deleted keys,
changed names and defaults, UI and GAML visibility, and source-use evidence. It compares `2025.06.4`
with `2026.11.1` and a dated later `main` snapshot.

### Choose which settings to keep

1. **Record the existing values.** Before changing settings, **Export to preferences** in the
   preferences view writes the stored values to a `.prefs` file for reference. Do not rely on that
   file as a directly re-importable backup: the export is a properties file, while import uses a
   different backend-specific format. **Export to GAML** covers only visible, GAML-exposed preferences,
   and its assignments are temporary during the generated experiment. See [Preferences](Preferences).
2. **Keep a value** if its existing behavior is important. A saved value normally remains in effect;
   check the comparison for changed defaults, removed keys and settings whose UI visibility changed.
3. **Adopt a new default selectively.** For a visible preference, find its current name in the
   preferences view and use its revert control, then **Save**. If the value was edited in this dialog,
   the first revert restores the original value; the next can restore the built-in default. Some
   preferences are hidden, conditionally available or require a restart.
4. **Reset everything only intentionally.** **Revert to defaults** clears the preference store and
   restarts GAMA; it is not limited to the preferences whose defaults changed.

For registered preferences exposed to GAML, the `gama` agent can inspect a value and its declared
default or reset it explicitly. For example, inside an experiment:

```gaml
write gama.preferences(name: "pref_chart_quality");
gama.reset_preference(name: "pref_chart_quality", persist: true);
```

`persist: true` writes the reset value to the shared preference store. Experiment changes are
restored in memory when the experiment closes; the persisted value applies on a later launch unless
overridden, for example by a JVM property. Without `persist: true`, the reset is temporary. Do not
embed a persistent reset in a model unless changing the user's platform setting is intended.

### Changes worth reviewing

| Setting | Default change | Possible action |
|---|---|---|
| Display colors and lighting | Background `#FFFFFF` → `#F8F6F0`; default agent color `yellow` → `#28516A`; highlight `#00C8C8` → `#C75D36`; OpenGL light intensity `160` → `180` | Keep old preferences or set explicit model colors and lighting when an established appearance matters. |
| Simulation colors | `Diverging (11 colors)` → `Swiss` | Keep or select the diverging palette if existing simulation colors matter. |
| Chart raster scale | `0.8` → `1.5` | Review raster-backed chart quality and resource use; `quality:` can override the preference for an individual chart. Native Java2D charts draw directly. |
| Date formatter | `yyyy-MM-dd HH:mm:ss` → `uuuu-MM-dd HH:mm:ss` | Review parsing or output that relies on year-of-era versus proleptic-year formatting, especially around year zero or BCE dates. |
| Desktop server | `pref_enable_server`: `true` → `false` | Enable **Network → Server mode → Enable GAMA server mode** if desktop clients need it. An existing saved value or JVM override still takes precedence. |
| Parameters view | Categories expand by default: `false` → `true` | Keep the old value if a collapsed initial view is preferred. |

### Preserve or change syntax colors

The migration checks saved 2025 syntax colors independently for light and dark themes. If any saved
color differs from its 2025 default, GAMA preserves all saved colors for that theme and switches off
its hidden `pref_syntax_use_default_colors_light` or
`pref_syntax_use_default_colors_dark` setting so the customized palette remains visible. If the
saved values all match the old defaults and no explicit switch was already stored, those values are
removed so the GAMA 2026 built-in palette applies. An existing switch is left unchanged, so an
explicit `false` continues to use the saved colors.

After startup, use **Editors → Syntax highlighting configurations** and **Save as...** to keep a
named copy before further edits. Selecting the **GAMA 2025** preset restores the built-in 2025
palette, not a user's previous custom colors, and saving a selected configuration writes its styles
for both themes.

## Converting models automatically

The bundled translator applies common syntax changes, not every possible legacy spelling. Commit or
back up your models, select projects, folders or files in the navigator, and choose **Convert to GAMA 2026
syntax...**. It rewrites `.gaml` and `.experiment` files **in place** (editor Undo cannot revert it).
Besides syntax, the translator replaces `permanent` with `output of: experiment` and adds
`of: experiment` when it can identify an unambiguous experiment parameter. Quoted experiment and
display names are retained rather than renamed automatically, so references and distinct names cannot
silently change.

The converter adds a general `TODO GAMA 2026` migration reminder to every processed GAML file and
additional reminders for constructs that may need manual work. These are review prompts, not proof
that a particular change is necessary or that every affected expression was found. Review the diff
and each reminder against this guide, remove the comments when finished, validate the models and run
their experiments. While comments remain, rerunning does not duplicate them; after removal, running
the converter again will add applicable reminders again. The menu is available for files requiring
either conversion or review, including mixed selections.

The converter only edits `.gaml` and `.experiment` files. Java plugins, Python and TypeScript clients, saved
simulations, OBJ data and packaged models must be reviewed separately; the general reminder points
to this guide but does not inspect or convert those artifacts.

### What the converter changes and flags

The [selector table](#replacing-type-facets) lists `type:` replacements. **Convert to GAMA 2026
syntax...** also updates these constructs in `.gaml` and `.experiment` files:

| Declaration | Before | After |
|---|---|---|
| Graphics or overlay layer | `content_coordinates:` | `referential:` |
| Experiment-owned output | `permanent { ... }` | `output of: experiment { ... }` |
| Experiment attribute parameter | `parameter "Setting" var: setting;` | `parameter "Setting" var: setting of: experiment;` |

Genuine typing facets are not renamed. The converter inserts `TODO GAMA 2026` comments beside
duplicate or conflicting facets, unresolved parameter owners and parameter callbacks, explaining
why they need review. Search for these comments, decide how each construct should behave and remove
the comments when finished. Re-running the converter does not duplicate them. If parsing fails
after the earlier rewrites, a file-level comment asks the modeller to fix the syntax and rerun;
the converter removes that comment once the file parses.

Parameter ownership is inferred only from unambiguous attribute declarations in the same experiment
or its same-file parent experiments. Where a simulation attribute has the same name, the converter
preserves the former simulation-first resolution rather than guessing; imported models and
standalone experiments require review because their simulation declarations are not in the file.
Global skills or architectures also require review because they can contribute simulation attributes.
Explicit owners are never overridden. `permanent` blocks retain their facets, contents and
experiment-wide lifetime when rewritten.
The converter also adds file-level reminders for ownership, display coordinates, container and grid
semantics, charts, controls, removed preferences, SQL, XML, string indices, matrix concatenation,
reproducibility and operators when relevant constructs are present. It marks each overlay and each
statement using `#display_width` or `#display_height` for
coordinate review. On simulation-owned outputs and commands, it also flags unqualified names that
match experiment attributes or actions declared in the file, as well as common experiment control
names. It also flags names matching same-file global attributes, actions or populations in
experiment-owned code and experiment facets. Such matches are candidates, not proven errors: local
shadowing and nested `ask` contexts can change their meaning. Choose between output locals,
`experiment.` and an experiment owner based on the intended lifetime and behavior; use an explicit
simulation reference where experiment-owned code needs simulation state.

The converter does not link imported models or resolve extension-contributed declarations. It adds
an additional output/command reminder when imports, a standalone experiment or an unresolved parent
could hide declarations, and an experiment-level reminder when imports, inheritance or global skills
and architectures may hide owner declarations. Validate compiler diagnostics and review contexts even
when no specific reference is marked; the reminders cannot identify every affected expression or
external dependency.

## Syntax changes

### Action declarations, calls and legacy statements

Explicit `action` declarations require parentheses, even when empty. Older typed actions without
parentheses can still be accepted with a warning; body-level `arg` declarations are compilation
errors. Parenthesized signatures already existed in GAMA 2025-06.

```gaml
// Before
action move {
    arg target type: point;
    arg distance type: float default: 1.0;
    location <- location + (target - location) * distance;
}
int compute { return 1; }

// After
action move(point target, float distance <- 1.0) {
    location <- location + (target - location) * distance;
}
int compute() { return 1; }
```

These examples show required changes alongside optional modernization:

```gaml
// Before
do move with: [target::{0, 0}];           // legacy action arguments
do action: move with: [target::{0, 0}];
do move with: [target::{0, 0}, distance::2.0];
set n value: 5;                   // removed: compilation error
let n type: int value: 5;         // still supported
list values of: int;              // still supported
create people number: 10 with: [age::20];   // deprecated, still accepted

// After
do move(target: {0, 0});
do move(target: {0, 0});
do move(target: {0, 0}, distance: 2.0);
n <- 5;
int n <- 5;                        // optional modernization
list<int> values;                  // optional modernization
create people(age: 20) number: 10; // preferred; review before changing
```

`do move;` still parses with a warning; `do move();` is preferred. Direct argument facets such as
`do move distance: 2;` also warn: use `do move(distance: 2);`. Facets after a parenthesized `do` or
`invoke` call, such as `do move() distance: 2;`, now cause a compilation error because they were
ignored. Move action arguments inside the parentheses, separating them with commas. The converter
marks remaining facet-based calls for review rather than rewriting `with:` automatically. The
functional call and generic list forms were already available in 2025-06. Arguments now evaluate in
the caller's scope; do not rely on an evaluation order between argument expressions with side effects.

Some explicit default facets accepted by the 2025-06 grammar are no longer accepted in those
positions. The converter flags these for manual correction when found:

```gaml
// Before                         // After
if condition: ready { ... }       // if ready { ... }
return value: result;             // return result;
solve equation: growth;           // solve growth;
experiment name: main type: gui { ... } // experiment main mode: gui { ... }
```

Likewise, remove the leading `name:` from species, grid, experiment, display and action headers.
Other constructs, including reflexes and `let`, can still use `name:` as a facet; it is not
globally removed.

### Action `with:` arguments and map-valued facets

For action calls, move legacy `with:` arguments into the call itself:

```gaml
// Before
do my_action with: [agents::ag, values::[1, 2, 3]];

// After
do my_action(agents: ag, values: [1, 2, 3]);
```

The converter leaves action `with:` facets intact and adds a review comment: without resolving the
action's signature, it cannot distinguish a 2025-06 argument list from an actual argument named
`with`. In the latter case use `do my_action(with: [key::value]);` instead. Review computed keys,
extra facets and positional arguments as well. Parenthesized calls already existed in 2025-06.

Older block-style calls also need their `arg` values moved into the parentheses:

```gaml
// Before
do move { arg distance value: 2; }

// After
do move(distance: 2);
```

The converter flags these calls for review rather than rewriting the block.

The former `returns:` facet no longer captures a `do` result. Assign the action call instead,
using the action's return type and the appropriate receiver:

```gaml
// Before
do count returns: n;

// After
int n <- self.count();
```

The converter preserves and flags `returns:` for review.

Older action-operator forms also need an explicit receiver and functional arguments:

```gaml
// Before
int n <- self calculate [factor::2];
int m <- calculate(self, [factor::2]);

// After
int n <- self.calculate(factor: 2);
int m <- self.calculate(factor: 2);
```

The converter flags possible legacy calls involving `self` or `myself`; check other receivers too.

This is **not** a global `with:` replacement. `user_command ... with: [arg::value]` still takes
a map, and exploration `with:` can contain lists of parameter maps. `create ... with:` also
accepts a map, although it is deprecated in favor of functional creation. Leave these maps and
their `::` pairs intact unless you deliberately migrate the enclosing statement.

### Replacing `type:` facets

The replacement depends on **what `type:` means**. These selector facets are accepted for
compatibility but produce deprecation warnings. The [converter](#converting-models-automatically)
renames them when the file parses and marks duplicate or conflicting selectors for review.

| Declaration | GAMA 2025-06 | GAMA 2026 |
|---|---|---|
| Experiment mode | `experiment main type: gui { ... }` | `experiment main mode: gui { ... }` |
| Display renderer | `display scene type: opengl { ... }` | `display scene renderer: opengl { ... }` |
| Chart kind | `chart "Population" type: series { ... }` | `chart "Population" kind: series { ... }` |
| Light kind | `light "Sun" type: #direction;` | `light "Sun" kind: #direction;` |
| Event device | `event #mouse_click type: "default" { ... }` | `event #mouse_click device: "default" { ... }` |
| Agent inspector | `inspect "People" value: people type: agent;` | `inspect "People" value: people;` |
| Table browser | `inspect "People" value: people type: table;` | `browse "People" value: people;` |

`browse ... type: agent` and `browse ... type: table` follow the same rule: select `inspect`
or `browse` according to the value, then remove `type:`. Unknown selector values require manual review.

Other `type:` facets describe a **value's actual type**, not a selector:

| Use | Migration |
|---|---|
| Action return type | `action count type: int { ... }` → `int count() { ... }`; review container `of:` / `index:` as well |
| Body-level action argument | `arg distance type: float default: 1.0;` → `float distance <- 1.0` in the action signature |
| Local variable | `let n type: int value: 5;` remains supported; `int n <- 5;` is an optional shorter form |
| Parameter or user input | Keep the genuine typing facet, e.g. `parameter "Size" var: size type: int;` or `user_input "Size" returns: size type: int <- 10;` |

The converter handles common body-level `arg` and simple local declarations; it preserves and flags
legacy action return types and argument facets it cannot safely convert. Complex legacy `let`
declarations remain valid and are left unchanged when their types or facets are ambiguous.
It adds parentheses to explicit `action` declarations but leaves typed headers without parentheses
alone, since they can resemble non-action blocks.
For example, `arg values type: list of: int;`
becomes `list<int> values` in the signature; `arg weights type: map index: string of: float;`
can be written `map<string, float> weights`. Review `optional:` and defaults separately rather
than discarding them. Do not globally replace every occurrence of `type:`.

### Arrow (`->`) expressions - braces removed

The outer curly braces around the expression of a `->` (computed attribute) are no longer valid.
This concerns only the expression wrapper, not statement blocks or point literals. The unbraced
form already worked in 2025-06.

```gaml
// Before
float doubled -> {value * 2};

// After
float doubled -> value * 2;
```

### `diffuse var:` and `transition to:` remain valid

No migration is needed for either facet. `diffuse var: heat ...;` remains valid (`var:` may also
be omitted), and an FSM transition still requires `transition to: idle ...;`. The converter leaves
both unchanged.

### `image` display layer → `picture`

The `image` keyword inside `display` blocks has been renamed to `picture` to better reflect its purpose and avoid confusion with the `image` type.

```gaml
// Before
display my_disp {
    image "background.jpg";
}

// After
display my_disp {
    picture "background.jpg";
}
```

### Display and experiment identifiers and titles

Displays and experiments can use a **programmatic identifier** and a separate **UI label**.
Quoted names remain accepted; renaming them is optional.

```gaml
// Before
display "3 Simulations" { ... }

// After
display _3_Simulations title: "3 Simulations" { ... }
```

> **Rule of thumb:** Prefer a valid identifier (no spaces, no special characters) immediately after `display` or `experiment`, and use `title:` for the human-readable label. Quoted names remain accepted, and a `title:` is only needed when the label differs from the identifier. The converter keeps quoted names and adds a review comment. If you rename one manually, check for collisions and update references, including in headless scripts and GAMA Server clients.

## Experiment and simulation ownership

In GAMA 2026, **`experiment` and `simulation`
have strictly separated compile-time and runtime contexts**:

- **`simulation` (`global` / `world`)** is an individual simulation instance with its own environment
  (`shape`), clock (`cycle`, `step`, `time`), random generator (`seed`, `rng`), global attributes,
  actions, and species populations.
- **`experiment`** is the controller agent managing one or more simulations (`simulation`,
  `simulations`), execution lifecycle (`play`, `pause`, `step_once`, `step_back`, `reload`,
  `update_outputs`), and experiment-wide parameters or state.

Previously, GAML allowed implicit fallbacks in both directions: experiment code could silently read
or mutate `global` variables and species populations of the current simulation, while simulation
outputs (`output`) could silently read attributes or call actions declared on `experiment`. These
implicit cross-context lookups have been removed. Every block and facet now has a well-defined
owner (`simulation` or `experiment`), and crossing the boundary requires explicit qualification
(`simulation.x`, `experiment.y`, `myself.z`, or `ask simulation` / `ask experiment`).

### Quick reference: default context by construct

| Construct inside `experiment` | Default context (`self`) | How to switch or qualify |
|---|---|---|
| `experiment` attributes (`init:`, `->`, `update:`), `init`, `reflex` | `experiment` | Use `simulation.attr`, `ask simulation { ... }`, or `ask simulations { ... }` when a simulation exists; batch `init` runs before automatic simulation creation |
| `action` declared in `experiment` | `experiment` (unless `actions_context: simulation` is set on the experiment) | Add `actions_context: simulation` to the `experiment` header, or use `ask simulation` inside the action |
| `parameter` | `simulation` (`of: simulation`) | Add `of: experiment` when `var:` targets an `experiment` attribute; inside `on_change:` / `{ ... }`, qualify experiment members with `experiment.` |
| `user_command` | `simulation` (`of: simulation`) | Add `of: experiment` when the command targets the experiment or iterates over `simulations` |
| `output` (displays, layers, `event`, `overlay`, `ui_*`, `monitor`, `chart`) | `simulation` (`of: simulation`) | Move display-only styling into `output`, qualify shared controller state with `experiment.`, or use `output of: experiment` (`permanent`) for experiment-level dashboards |
| `test` / `setup` inside `experiment mode: test` | `experiment` | Move `test` and `setup` blocks into `global` (recommended), or wrap body in `ask simulation { ... }` |
| Batch `until:`, `record:`, and method `minimize:` / `maximize:` | `simulation` (evaluated on each simulation) | Qualify experiment attributes with `experiment.`; other batch `method` configuration facets remain in `experiment` context |

### Cookbook: the most frequent fixes in a few lines

The minimal model below is used by every recipe. Each recipe shows what used to compile, the
diagnostic you now get, and the smallest correct replacement. The detailed cases that follow give
more context and real examples from the model library.

```gaml
model cookbook

global {
    int nb_people <- 100;
    float infection_rate <- 0.05;
    action reset() { ask people { do die(); } create people number: nb_people; }
}

species people {}
```

**Recipe 1 — A simulation (global) variable is accessed directly in the experiment.**
These references no longer compile, because `self` is the experiment there and global attributes
are not looked up implicitly anymore.

```gaml
// Before
experiment main mode: gui {
    int initial_size <- nb_people;                 // read
    init { infection_rate <- 0.1; }                // write
    reflex log { write "Rate: " + infection_rate; }
}

// After — qualify with simulation. (the current simulation of the experiment)
experiment main mode: gui {
    int initial_size <- simulation.nb_people;
    init { simulation.infection_rate <- 0.1; }
    reflex log { write "Rate: " + simulation.infection_rate; }
}

// After — or, for several statements, run them in the simulation
experiment main mode: gui {
    init {
        ask simulation {
            infection_rate <- 0.1;
            nb_people <- 200;
        }
    }
}

// With several simulations, choose explicitly which ones are concerned
experiment main mode: gui {
    reflex sync { ask simulations { infection_rate <- 0.1; } }
}
```

**Recipe 2 — A parameter targets an experiment attribute but does not say so.**
The [translator](#converting-models-automatically) fixes this for unambiguous attributes declared
in the same file; imported or ambiguous built-in targets must be reviewed by hand.
Parameters target `global` attributes by default (`of: simulation`). For an attribute declared in the
experiment, compilation reports `No simulation attribute named speed. Use of: experiment to target the
experiment attribute`.

```gaml
// Before
experiment main mode: gui {
    float speed <- 0.1;
    parameter "Speed" var: speed min: 0.0 max: 1.0;
    parameter "Delay" var: minimum_cycle_duration;   // built-in experiment attribute
}

// After
experiment main mode: gui {
    float speed <- 0.1;
    parameter "Speed" of: experiment var: speed min: 0.0 max: 1.0;
    parameter "Delay" of: experiment var: minimum_cycle_duration;
}
```

The reverse also matters: a parameter **without** `of:` must name a `global` attribute, and its
`on_change:` / `{ ... }` block runs in the simulation. In an `of: experiment` parameter, the block runs
in the experiment, so simulation members must be qualified:

```gaml
experiment main mode: gui {
    float speed <- 0.1;
    parameter "Population" var: nb_people { do reset(); }                        // simulation context
    parameter "Speed" of: experiment var: speed { ask simulations { do reset(); } } // experiment context
}
```

**Recipe 3 — A species population is created or queried in the experiment.**
Compilation reports `The population of people belongs to a simulation. Access it in an explicit
simulation context, for example ask simulation { ... }.`

```gaml
// Before
experiment main mode: gui {
    init { create people number: 10; }
    reflex count { write length(people); }
}

// After
experiment main mode: gui {
    init { ask simulation { create people number: 10; } }
    reflex count { write length(simulation.people); }
}
```

**Recipe 4 — A display uses a variable declared in the experiment.**
Outputs run in the simulation by default. Choose depending on what the variable is for:

```gaml
// Before
experiment main mode: gui {
    rgb background_color <- #black;          // only used to draw
    float zoom <- 1.0;                       // controlled by an experiment parameter
    parameter "Zoom" var: zoom;
    output {
        display map background: background_color { camera #default distance: 100 / zoom; }
    }
}

// After
experiment main mode: gui {
    float zoom <- 1.0;
    parameter "Zoom" of: experiment var: zoom;
    output {
        rgb background_color <- #black;      // presentation-only: becomes an output local
        display map background: background_color { camera #default distance: 100 / experiment.zoom; }
    }
}
```

**Recipe 5 — A command or event controls the experiment.**
`user_command` defaults to `of: simulation`; display events and `ui_*` controls run on the output's owner
(the simulation by default).

```gaml
// Before
experiment main mode: gui {
    user_command "Reset" { ask world { do reset(); } }
    user_command "Pause all" { do pause(); }
    output { display map { event #mouse_down { do pause(); } } }
}

// After
experiment main mode: gui {
    user_command "Reset" { do reset(); }                  // already in the simulation
    user_command "Pause all" of: experiment { do pause(); }
    output { display map { event #mouse_down { experiment.pause(); } } }
}
```

**Recipe 6 — An experiment action manipulates the simulation.**
Move the action to `global` when it only concerns the model, or keep it in the experiment and add
`actions_context: simulation` when the experiment is an adapter whose actions all concern its simulation:

```gaml
// Before
experiment main mode: gui {
    action double_rate() { infection_rate <- infection_rate * 2; }
}

// After — preferred: the action belongs to the model
global {
    action double_rate() { infection_rate <- infection_rate * 2; }
}

// After — alternative: experiment actions execute in its current simulation
experiment main mode: gui actions_context: simulation {
    action double_rate() { infection_rate <- infection_rate * 2; }
}
```

Below are the concrete migration cases encountered across the GAMA model library, with before/after
examples taken directly from migrated models.

---

### Case 1: Reading or initializing `simulation` globals from `experiment` (`init`, reflexes, attributes)

Code directly inside an `experiment` (`init`, `reflex`, or attribute initializers) runs with
`self = experiment`. It can no longer read or write `global` attributes unqualified, even for
homonymous built-in attributes such as `step` or `seed`.

**Rule:** Prefix simulation globals with `simulation.` (or wrap multiple statements in
`ask simulation { ... }`) **only when a simulation exists**. In particular, batch experiment
`init` runs before exploration automatically creates simulations. A direct reference to
`simulation` in that block now produces a warning; qualification alone does not fix it.

*Example — `Flappy Bird.gaml` (reading `step` in an experiment attribute initializer):*
```gaml
// Before
experiment main {
    float minimum_cycle_duration <- step;
}

// After
experiment main {
    float minimum_cycle_duration <- simulation.step;
}
```

*Example — `Exploration.gaml` and `TCP Teleportation.gaml` (initializing simulation globals in `experiment init`):*
```gaml
// Before (Exploration.gaml)
experiment batch_abstract mode: batch virtual: true until: (time > end_cycle) {
    init { is_batch <- true; }
}

// After
experiment batch_abstract mode: batch virtual: true until: (time > end_cycle) {
    parameter "Batch mode" var: is_batch init: true explore: false;
}

// Before (TCP Teleportation.gaml)
experiment start {
    init {
        int nb_simul <- 3;
        simulation_id <- 0;
        seed <- 1.0;
        loop i from: 1 to: nb_simul - 1 {
            create simulation(simulation_id: i, seed: 1 + i, numberOfSimulation: nb_simul);
        }
    }
}

// After
experiment start {
    init {
        int nb_simul <- 3;
        simulation.simulation_id <- 0;
        simulation.seed <- 1.0;
        loop i from: 1 to: nb_simul - 1 {
            create simulation(simulation_id: i, seed: 1 + i, numberOfSimulation: nb_simul);
        }
    }
}
```

For an ordinary global attribute, the parameter supplies the starting value to each simulation
before its `global init` runs. `explore: false` is important for booleans: without it, boolean
parameters are automatically explored. For other types, omitting `explore:` retains the
existing inference based on `among:` or both `min:` and `max:`. `explore: true` explicitly
requests exploration and requires one of those domains for non-boolean parameters. The facet
must be a constant boolean. Explicit exploration plans using `with:` or `from:` can still
override this starting value.

This replaces a fixed initialization value, not arbitrary behavior executed by the experiment.
If the original `init` performs per-simulation setup or depends on simulation state, move the
appropriate logic to `global init` or another per-simulation behavior and review its timing.
Do not automatically convert experiment-level side effects or assume `simulation` is available.

---

### Case 2: Creating agents or querying model species populations in `experiment`

Ordinary model species belong to a `simulation`, not to the `experiment`. Direct `create my_species`
or population queries (`length(my_species)`, `first(my_species)`, `list(my_species)`,
`loop x over: my_species`, `ask my_species`, `my_species[i]`) in experiment context are rejected by
the compiler.

**Rule:** Enter the target simulation with `ask simulation { ... }` (or qualify the population as
`simulation.my_species`). Inside `ask simulation`, `self` is the simulation and `myself` (or
`experiment`) is the enclosing experiment.

*Example — `Soccer Experiments.gaml` and `Ant Foraging (Charts examples).gaml` (`experiment init` populating the model):*
```gaml
// Before (Ant Foraging (Charts examples).gaml)
experiment "Experiment" mode: gui {
    list<list<int>> nbants;
    list<string> statesnames;

    init {
        nbants <- list<list<int>>([]);
        statesnames <- list<string>([]);
        loop x over: (world.ant) {
            if !(statesnames contains (x.state)) {
                add [(ant count (each.state = x.state and !each.hasFood)),
                     (ant count (each.state = x.state and each.hasFood))] to: nbants;
                add (x.state) to: statesnames;
            }
        }
    }
}

// After: ask simulation for population queries; use myself (or experiment) for experiment lists
experiment "Experiment" mode: gui {
    list<list<int>> nbants;
    list<string> statesnames;

    init {
        nbants <- list<list<int>>([]);
        statesnames <- list<string>([]);
        ask simulation {
            loop x over: (ant) {
                if !(myself.statesnames contains (x.state)) {
                    add [(ant count (each.state = x.state and !each.hasFood)),
                         (ant count (each.state = x.state and each.hasFood))] to: myself.nbants;
                    add (x.state) to: myself.statesnames;
                }
            }
        }
    }
}
```

*Example — `Classes and Objects Showcase.gaml` and `Camera Definitions.gaml` (reflexes and dynamic experiment attributes):*
```gaml
// Before
experiment "Object diagnostics" mode: gui {
    point p -> first(objects).location;
    reflex diagnose when: (cycle mod 10) = 0 and cycle > 0 {
        ask painter { write name; }
    }
}

// After
experiment "Object diagnostics" mode: gui {
    point p -> first(simulation.objects).location;
    reflex diagnose when: (cycle mod 10) = 0 and cycle > 0 {
        ask simulation.painter { write name; }
    }
}
```

---

### Case 3: `parameter` declarations (`of: simulation` by default vs `of: experiment`)

Parameters declared in an experiment now default to `of: simulation` with **no implicit fallback**
to `experiment`.
The syntax converter adds `of: experiment` when `var:` names an unambiguous attribute declared
directly in that experiment, or inherited from a parent experiment in the same model and file.
It preserves explicit `of:` facets. Where an imported model, a simulation attribute or a built-in
such as `seed` makes ownership uncertain, it leaves the parameter unchanged and inserts a
`TODO GAMA 2026` comment explaining what to check. It also marks parameter callbacks for review:
their cross-owner references depend on model behavior and cannot be rewritten reliably.
- If a `parameter` targets an attribute declared in `experiment` (including built-in experiment
  attributes like `minimum_cycle_duration` or the experiment's own `seed`), you must add
  `of: experiment`.
- For a standard simulation parameter (`of: simulation`), its `on_change:` facet or `{ ... }`
  callback block already runs in the `simulation` context: `ask simulation` is no longer needed
  there, whereas calling an experiment action like `update_outputs()` requires `experiment.`.
- Parameter defaults cannot call actions, including when a default is inherited from the targeted
  variable. Supply a simulation-independent expression explicitly in the parameter declaration,
  or redesign initialization if the action needs a simulation.

```gaml
// Before: the parameter inherits an action call as its default
global {
    int herd_size <- initial_herd_size();
    int initial_herd_size() { return 50; }
}
experiment herd mode: gui {
    parameter "Herd size" var: herd_size;
}

// After: use an equivalent simulation-independent parameter default
experiment herd mode: gui {
    parameter "Herd size" var: herd_size <- 50;
}
```

*Example — `Snake.gaml`, `Declaration of Parameters.gaml`, and `Parameters and Commands.gaml` (targeting experiment attributes):*
```gaml
// Before (Snake.gaml)
experiment snake_game mode: gui autorun: true {
    float minimum_cycle_duration <- 0.3;
    parameter "Size of the environment" var: environment_size <- 30 min: 10 max: 100;
    parameter "Game speed (0.0: fast; 1.0: slow)" var: minimum_cycle_duration <- 0.2 min: 0.0 max: 1.0;
}

// After: minimum_cycle_duration belongs to experiment
experiment snake_game mode: gui autorun: true {
    float minimum_cycle_duration <- 0.3;
    parameter "Size of the environment" var: environment_size <- 30 min: 10 max: 100;
    parameter "Game speed (0.0: fast; 1.0: slow)" of: experiment var: minimum_cycle_duration <- 0.2 min: 0.0 max: 1.0;
}
```

*Example — `Spatial Queries.gaml`, `Simplification and Buffer.gaml`, and `Circle.gaml` (parameter change callbacks):*
```gaml
// Before (Spatial Queries.gaml & Simplification and Buffer.gaml)
experiment Spatialqueries mode: gui {
    parameter "Query" var: type_query on_change: {
        ask simulation { do apply_query(); }
        do update_outputs();
    };
    parameter "Buffer value" var: buffer {
        do update_outputs();
    }
}

// After: the callback is already in simulation context; qualify experiment.update_outputs()
experiment Spatialqueries mode: gui {
    parameter "Query" var: type_query on_change: {
        do apply_query();
        experiment.update_outputs();
    };
    parameter "Buffer value" var: buffer {
        experiment.update_outputs();
    }
}
```

*Example — `Testing Restitution.gaml` (experiment parameter broadcasting to multiple simulations):*
```gaml
experiment "Test Restitution !" mode: gui {
    float wall_restitution <- 1.0 min: 0.0 max: 1.0;

    parameter "Restitution of the walls" of: experiment var: wall_restitution {
        ask simulations {
            ask wall {
                restitution <- myself.wall_restitution;
            }
        }
    }
}
```

---

### Case 4: `user_command` and actions moved between `experiment` and `global`

Like `parameter`, `user_command` directly inside an `experiment` now defaults to `of: simulation`.
1. **Commands calling simulation actions (`global`)** no longer need `ask world { ... }` or
   `ask simulation { ... }` — call the action directly.
2. **Actions that were placed in `experiment` only to be triggered by `user_command`** while
   manipulating `global` variables (e.g. `Particle Life.gaml`, `DEM Generator.gaml`) should be moved
   to `global`.
3. **Commands that control the experiment or all `simulations`** (calling `pause`, `play`,
   `step_once`, or `ask simulations { ... }`) must declare `of: experiment`.

*Example — `Graph.gaml`, `Parameters and Commands.gaml`, and `Bullet Cone-Twist Tentacle.gaml` (removing redundant `ask world`):*
```gaml
// Before
user_command "Layout graph" {
    ask world {
        do layout_graph();
    }
}

// After: user_command runs on the simulation by default
user_command "Layout graph" {
    do layout_graph();
}
```

*Example — `Particle Life.gaml` and `DEM Generator.gaml` (moving simulation-manipulating actions from `experiment` to `global`):*
```gaml
// Before: action declared in experiment but mutating global variables
experiment ParticleLife mode: gui {
    action randomize_matrix() {
        A_0_0 <- rnd(-1.0, 1.0);
        do sync_matrix_from_vars();
    }
    user_command "Random matrix" action: randomize_matrix;
}

// After: action lives in global; user_command invokes it directly on the simulation
global {
    action randomize_matrix() {
        A_0_0 <- rnd(-1.0, 1.0);
        do sync_matrix_from_vars();
    }
}

experiment ParticleLife mode: gui {
    user_command "Random matrix" { do randomize_matrix(); }
}
```

*Example — `Testing Restitution.gaml` and the [experiment guide](ExperimentAgent) (commands that belong to the experiment):*
```gaml
experiment "Test Restitution !" mode: gui {
    user_command "  Move balls" color: rgb(133, 177, 205) of: experiment {
        ask simulations {
            ask ball { do apply(impulse: ball_impulse); }
        }
    }
    user_command "Pause" of: experiment {
        do pause;
    }
}
```

---

### Case 5: Display `event` layers and `overlay` UI controls (`ui_button`, `ui_slider`, ...)

A standard `output { ... }` block is owned by `simulation` (`output of: simulation`). Therefore,
every `display`, `event` handler, `overlay` control (`ui_button`, `ui_slider`, `ui_switch`,
`ui_radio`), and `monitor` inside it executes directly with **`self = simulation`**:

1. **Remove redundant `ask simulation { ... }`** in `event` and `ui_*` blocks when calling `global`
   actions or modifying `global` variables.
2. **Use `experiment.` (or `ask experiment`)** when calling controller actions (`experiment.play()`,
   `experiment.pause()`, `experiment.update_outputs()`) from an event or UI control.
3. **In `monitor` or `snapshot`**, `self` is already the simulation (`value: self`,
   `snapshot(self, "My Display")`).

*Example — `Boids.gaml`, `Snake.gaml`, `Event Layer.gaml`, `Mouse Drag.gaml`, and `Display UI Controls - Interactions.gaml`:*
```gaml
// Before: redundant ask simulation inside simulation-owned display events and UI buttons
display map renderer: 2d {
    species boids;
    event #mouse_move { ask simulation { do move_goal(); } }
    overlay position: {16, 16} size: {360, 400} {
        ui_button "Scatter agents" at: {16, 48} size: {328, 30} {
            ask simulation { do scatter(); }
        }
    }
}

// After: event and ui_button blocks already execute on the simulation
display map renderer: 2d {
    species boids;
    event #mouse_move { do move_goal(); }
    overlay position: {16, 16} size: {360, 400} {
        ui_button "Scatter agents" at: {16, 48} size: {328, 30} {
            do scatter();
        }
    }
}
```

*Example — `Flappy Bird.gaml`, `Building Elevation.gaml`, `Mouse Exit and Enter.gaml`, and `Display Constants.gaml` (calling experiment actions from events):*
```gaml
// Before: unqualified experiment actions inside display events
event #mouse_down {
    do play();
}
event #mouse_exit {
    closed <- true;
    do update_outputs();
}

// After: qualify controller actions with experiment.
event #mouse_down {
    experiment.play();
}
event #mouse_exit {
    closed <- true;
    experiment.update_outputs();
}
```

---

### Case 6: Experiment variables used in `output` / `display` - three migration patterns

Because `output { ... }` runs in the `simulation` context, it no longer sees attributes declared in
`experiment` unqualified. Depending on the role of those variables, use one of three patterns:

1. **Pattern A — Move pure presentation variables into `output { ... }` (Output Locals):**
   Fonts, palettes, colors, and UI-only flags (`has_started`) that are only used inside `output`
   should be declared directly at the top of `output { ... }` (see the dedicated
   [Presentation variables](#presentation-variables-in-experiments-migrate-to-output-locals) section
   below).
   *Models migrated this way:* `SIR with FSM Architecture.gaml`, `Accessing Fields.gaml`,
   `DEM Generator.gaml`, `Moving Agents.gaml`, `Units And Constants.gaml`, `Eroding Vulcano.gaml`,
   `Flappy Bird.gaml`, `Ant Foraging (Charts examples).gaml`.

2. **Pattern B — Keep experiment-level state in `experiment` and qualify with `experiment.` in `output`:**
   When an attribute is controlled by an `of: experiment` parameter, shared across multiple
   simulations (e.g. a shared camera zoom or light position), or initialized in `experiment init`,
   keep it in `experiment` and reference it as `experiment.attr` in displays, cameras, lights,
   graphics, and `ui_slider var: experiment.attr`.
   *Models migrated this way:* `Flow on Terrain.gaml`, `Camera Definitions.gaml`,
   `Camera Shared Zoom.gaml`, `Quadratic Linear and Constant attenuation.gaml`,
   `Traffic and Pollution.gaml`, `Corridor.gaml`, `Testing Restitution.gaml`, `Testing Steps.gaml`.

3. **Pattern C — Declare `output of: experiment { ... }` for experiment-owned displays:**
   When an entire output block is a controller-level UI (such as a custom simulation toolbar or
   standalone text/control showcase that manipulates experiment attributes and actions), add
   `of: experiment` to `output`. If such a display also needs to draw a simulation species, use an
   `agents` layer with an explicit value (`agents "Agents" value: simulation.particle;`).
   *Models migrated this way:* `Display UI Controls.gaml`,
   `Display UI Controls - Simulation Toolbar.gaml`, `Text Display.gaml`.

*Example of Pattern B — `Flow on Terrain.gaml` and `Camera Shared Zoom.gaml` (shared camera parameters across simulations):*
```gaml
experiment "Four different scales" mode: gui {
    point camera_loc <- #from_up_front;
    int distance <- 500;
    init {
        create simulation(z_scale: 0.5);
        create simulation(z_scale: 1.0);
    }
    parameter "Location of the camera" of: experiment var: camera_loc among: [#from_up_front, #from_above];
    parameter "Distance of the camera" of: experiment var: distance min: 1 max: 1000 slider: true;

    output {
        layout #split;
        display "Flow" renderer: 3d {
            camera #default location: experiment.camera_loc distance: experiment.distance dynamic: true;
            mesh cell;
        }
    }
}
```

*Example of Pattern C — `Display UI Controls - Simulation Toolbar.gaml`:*
```gaml
experiment "Simulation toolbar in the display" mode: gui {
    bool autohide <- true;
    bool show <- true;
    point location_of_controls <- {12, 12};
    point size_of_controls <- {264, 56};

    output of: experiment {
        display "Native experiment controls" renderer: opengl background: #white axes: false {
            agents "Agents" value: simulation.particle;
            event #mouse_move {
                show <- autohide ? (#mouse_location_in_display > location_of_controls)
                    and #mouse_location_in_display < location_of_controls + size_of_controls : true;
            }
        }
    }
}
```

---

### Case 7: Comodeling - adapter experiments (`actions_context: simulation`) and coupling models

In comodeling, an adapter `experiment` imported from another model is instantiated as an experiment
agent, while the coupled model's species and globals live inside that experiment's `simulation`. Two
complementing adjustments apply:

1. **In the adapter experiment (`*_comodel.gaml` / `* Adapter.gaml`):**
   Add `actions_context: simulation` to the `experiment` header so all user actions declared in the
   adapter execute directly in the context of its current `simulation` (giving direct access to
   species like `Host`, `Building`, `road`, `prey` and model globals). Inside those actions, `self`
   is the simulation; qualify any attribute or sibling action belonging to the adapter experiment
   itself with `experiment.` (e.g. `experiment.centroid`, `experiment.set_num_S(numS)`).
2. **In the coupling model (`create` / `ask` on a comodel experiment):**
   When configuring or querying a comodel experiment instance (`create ANT.antcomodel { ... }` or
   `ask Evacuation.movecomodel { ... }`), `self` is the comodel **experiment** and `myself` is the
   coupling model's simulation. Prefix the comodel's global variables and species with `simulation.`
   (e.g. `simulation.gridsize <- 100;`, `list(simulation.building)`), and prefix the coupling
   model's own attributes with `myself.`. When stepping a comodel's simulation with
   `ask ANT.antcomodel[0].simulation { ... }`, `self` is that simulation and `myself` is the
   coupling model.

*Example — Adapter experiments (`SIR_abm_comodel.gaml` and `move_comodel.gaml`):*
```gaml
// Before (SIR_abm_comodel.gaml)
experiment ABMcomodel model: '../Legacy_models/SIR_ABM.gaml' mode: gui {
    int get_num_S() {
        return length(Host where (each.state = 0));
    }
    action set_num_S_I_R(int numS, int numI, int numR) {
        self.set_num_S(numS);
        self.set_num_I(numI);
        self.set_num_R(numR);
    }
    action set_num_S(int num) { ... }
}

// After: actions_context: simulation lets actions access Host directly;
// sibling experiment actions are called on experiment
experiment ABMcomodel model: '../Legacy_models/SIR_ABM.gaml' mode: gui actions_context: simulation {
    int get_num_S() {
        return length(Host where (each.state = 0));
    }
    action set_num_S_I_R(int numS, int numI, int numR) {
        experiment.set_num_S(numS);
        experiment.set_num_I(numI);
        experiment.set_num_R(numR);
    }
    action set_num_S(int num) { ... }
}

// Before (move_comodel.gaml)
experiment movecomodel model: '../../../Evacuation/models/Continuous Move.gaml' mode: gui {
    point centroid <- {200, 580};
    action transform_environment() {
        loop t over: list(building) {
            t.shape <- t.shape * 20;
            t.location <- (t.location * 10) + centroid;
        }
    }
}

// After: building is resolved in simulation; centroid is qualified with experiment.
experiment movecomodel model: '../../../Evacuation/models/Continuous Move.gaml' mode: gui actions_context: simulation {
    point centroid <- {200, 580};
    action transform_environment() {
        loop t over: list(building) {
            t.shape <- t.shape * 20;
            t.location <- (t.location * 10) + experiment.centroid;
        }
    }
}
```

*Example — Coupling models (`Comodel Example (Mixed Behaviors).gaml` and `Flood Evacuation Comodel.gaml`):*
```gaml
// Before (Comodel Example (Mixed Behaviors).gaml)
global {
    int number_of_ants <- 100;
    list<agent> theAnts <- [];

    init {
        create ANT.antcomodel {
            gridsize <- 100;
            ants_number <- number_of_ants;
            theAnts <- list(ant);
        }
    }
    reflex simulate_step {
        ask ANT.antcomodel[0].simulation {
            do _step_();
            theAnts <- list(ant);
        }
    }
}

// After: inside create ANT.antcomodel, self is the comodel experiment,
// simulation is its simulation, and myself is the coupling model
global {
    int number_of_ants <- 100;
    list<agent> theAnts <- [];

    init {
        create ANT.antcomodel {
            simulation.gridsize <- 100;
            simulation.ants_number <- myself.number_of_ants;
            myself.theAnts <- list(simulation.ant);
        }
    }
    reflex simulate_step {
        ask ANT.antcomodel[0].simulation {
            do _step_();
            myself.theAnts <- list(ant);
        }
    }
}
```

---

### Case 8: Unit tests (`experiment mode: test`)

A `test` or `setup` block placed inside `experiment ... mode: test` runs in the `experiment`
context and can no longer directly create model species, access their populations, or read/write
`global` attributes without qualification. You have two migration options:

1. **Recommended — Move `setup` and `test` blocks into `global` and leave an empty test experiment
   (`experiment MyTest mode: test;`):**
   In `global`, tests run directly in the simulation context (`create my_species`, `my_species[0]`,
   `do _step_()`, and global attributes/actions work without qualification).
   *Models migrated this way:* `Ant Foraging Tests.gaml`, `TestBDI.gaml`, `BDIAdvancedTest.gaml`,
   `BDIReasoningTest.gaml`, `ActionAdvancedTest.gaml`, `PhysicsAdvancedTest.gaml`,
   `Network Interaction Tests.gaml`, `SerializeAdvancedTest.gaml`, `TrafficAdvancedTest.gaml`.
2. **Alternative — Keep `test` inside `experiment` and qualify with `ask simulation` or `simulation.`:**
   Useful when a test specifically inspects experiment parameters, creates multiple simulations, or
   tests experiment-level features.
   *Models migrated this way:* `NestingTest.gaml`, `Slicing.gaml`, `CommandContextTest.gaml`,
   `Consistency Test.gaml`, `ODE Solver Test.gaml`, `RDS Tests.gaml`.

*Example — Option 1: Moving tests to `global` (`Ant Foraging Tests.gaml` / `TestBDI.gaml`):*
```gaml
// Before
species bdi_agent control: simple_bdi;

experiment testBDI mode: test autorun: true {
    setup {
        create bdi_agent {
            do add_belief(new_predicate("test1"));
        }
    }
    test "add_beliefTest" {
        assert first(bdi_agent).has_belief(new_predicate("test1"));
    }
}

// After: tests in global run directly in the simulation context
global {
    setup {
        create bdi_agent {
            do add_belief(new_predicate("test1"));
        }
    }
    test "add_beliefTest" {
        assert first(bdi_agent).has_belief(new_predicate("test1"));
    }
}

species bdi_agent control: simple_bdi;
experiment testBDI mode: test autorun: true;
```

*Example — Option 2: Keeping tests in `experiment` with `ask simulation` or `simulation.` (`NestingTest.gaml` / `Consistency Test.gaml`):*
```gaml
// Using ask simulation for agent creation and population queries (NestingTest.gaml)
experiment NestingTest mode: test autorun: true {
    test "Micro Species Creation" {
        ask simulation {
            create macro_agent number: 1 returns: macros;
            macro_agent ma <- macros[0];
            ask ma { do create_children(); }
            assert length(ma.micro_agent) = 3;
        }
    }
}

// Qualifying global variables with simulation. (Consistency Test.gaml)
experiment consistency_test mode: test {
    test "consistency" {
        simulation.with_viz <- false;
        assert simulation.diff1 < 0.6;
        assert simulation.diff2 < 10^-3;
    }
}
```

---

### Case 9: Batch experiments and exploration/optimization methods

In batch experiments, facet expressions are compiled and evaluated according to what they configure:
- **`until:`**, **`record:`**, and batch method **`minimize:` / `maximize:`** are compiled in the
  **model (`simulation`) context** and evaluated on each simulation as it runs or finishes. They
  access model globals directly (`cycle`, `time`, `loss`), whereas experiment attributes must be
  qualified (`experiment.offset`).
- **Exploration `outputs:`** takes simulation attribute **names** (bare identifiers or strings), not
  arbitrary expressions.
- **Other batch `method` facets** (`iter_max:`, `pop_dim:`, `tabu_list_size:`, ...) are compiled in
  the **`experiment` context**.

The [experiment guide](ExperimentAgent#experiment-and-simulation-contexts) gives complete
examples, behavior before a simulation exists, multi-simulation semantics and compatibility
details. Plugin authors should also read [facet compilation contexts](Migrating-plugins-from-2025-06#facet-compilation-contexts-for-plugin-developers).

## Presentation variables in experiments: migrate to output locals

Experiment attributes often exist only to configure displays: fonts, colors, text positions,
line widths, palettes or other presentation settings. Such definitions can now be placed
directly inside `output` and `permanent`. They become **persistent lexical
locals**, not attributes of the experiment or simulation.

Declarations directly inside `display` are not supported. Put even single-display
presentation variables in the enclosing output. Display bodies contain layers and display
configuration; `image name;` always denotes a layer there, not a declaration.
Ordinary temporary declarations inside graphics blocks and event handlers remain supported.

This also provides a migration path for the stricter experiment/simulation boundaries:
plain `output { ... }` means `output of: simulation { ... }`; it no longer implicitly reads
experiment-only attributes. Do not move styling into `global` merely to satisfy that lookup
if it is only used by outputs.

Parameter declarations use the same owner selector: omitted `of:` means simulation;
`parameter "Controller setting" of: experiment var: setting;` explicitly targets an
experiment attribute. The two owners keep separate parameter namespaces, including
homonymous built-ins such as `seed`.

### Before and after

The following historical pattern relied on experiment attributes being implicitly visible
inside simulation-facing output code:

```gaml
global {}

experiment styled mode: gui {
    font label_font <- font("Helvetica", 14);
    rgb accent <- #teal;

    output {
        display main background: accent {
            graphics labels {
                draw "Hello" font: label_font color: accent;
            }
        }
    }
}
```

When these values are presentation-only, move both the font and the color into the output:

```gaml
global {}

experiment styled mode: gui {
    output {
        font label_font <- font("Helvetica", 14);
        rgb accent <- #teal;

        display main background: accent {
            graphics labels {
                draw "Hello" font: label_font color: accent;
            }
        }
        display summary {
            graphics labels {
                draw "Summary" font: label_font;
            }
        }
    }
}
```

Both locals are available to both displays, including their header facets, layers and
inline handlers. Neither declaration creates
`experiment.label_font`, `simulation.label_font` or `self.accent`.

### Choose storage and ownership deliberately

| Definition | Visibility and storage |
|---|---|
| Experiment attribute | Controller/model state owned by the experiment; use explicit qualification from simulation outputs |
| Output local | Visible to that output block's child displays, monitors, inspectors, browse outputs and other child declarations |
| Local inside a layer, action or handler | Ordinary temporary variable with its existing execution lifetime, not a persistent presentation local |

The enclosing output selects the initialization and execution owner:

| Output spelling | Owner and lifetime |
|---|---|
| `output { ... }` or `output of: simulation { ... }` | Independent output/local instances for each simulation |
| `output of: experiment { ... }` | The declaring experiment instance, shared across its simulations |
| `permanent { ... }` | Legacy spelling of experiment-owned output, with the same local-variable rules |

Choose the owner based on what the output does, not just on where its fonts used to be
declared. A simulation visualization should normally remain simulation-owned after moving
its styling. An experiment-wide dashboard may use `of: experiment`.
`of:` does not select a particular simulation instance. Experiment-owned species layers
cannot implicitly borrow a simulation's population; keep those layers in
`output of: simulation` unless the population is genuinely owned by the experiment.

If a value is also used by experiment actions, model behavior, parameter declarations or
external consumers, keep it as an attribute. For example, a parameter controlling a font
size still needs an attribute target; a parameter declared outside the output cannot
bind an output local:

```gaml
experiment adjustable mode: gui {
    int label_size <- 14;
    parameter "Label size" of: experiment var: label_size min: 8 max: 40;

    output {
        display main {
            graphics labels {
                draw "Hello" font: font("Helvetica", experiment.label_size);
            }
        }
    }
}
```

Likewise, keeping an experiment-owned font attribute and using
`font: experiment.label_font` is valid. Moving an attribute is optional, not an automatic
rename or a blanket requirement to remove all experiment presentation attributes.

### Initialization, mutation and refresh

Direct declarations are initialized **once per output instance**, in declaration
order and in the selected owner's context, before evaluating its facets and child outputs.
This makes output locals available in display header facets such as `background: accent`.
An initializer may use an earlier local from the same output block.
Do not rely on forward references or dependency sorting.

Experiment-owned output locals are prepared before early layout-facet evaluation.
Consequently, they are initialized after experiment attributes but **before the
experiment's GAML `init` behavior**, rather than waiting for the first rendered frame.
Do not initialize such locals from state that is only established by that behavior.
Display refreshes and reopenings do not rerun the enclosing output's declarations.
Recreating the owner or output instance creates new local storage and reevaluates
the initializers. In particular, experiment-owned locals are not reset just because
another simulation is created.

An initializer is not a dynamic getter. A local computed from `cycle`, a random draw,
an attribute or a parameter retains its initial value until explicitly assigned.
Declarations support ordinary typed initialization and assignment, not attribute facets
such as `update:` or `function:`. Keep changing expressions in drawing/refresh facets,
or update the persistent local from code inside its lexical scope.

Inline overlay controls may bind persistent locals through `var:` and modify them from
their handlers. Ordinary transient locals remain invalid control bindings. Assignments
are visible to the other child outputs sharing that output local.

Typed defaults and nil semantics are unchanged:

```gaml
output {
    list<int> numbers;          // a new empty list, retained by this output
    map<string,int> scores;     // a new empty map, retained by this output
    list<int> missing <- nil;   // nil, not an empty list
    display main {
        graphics labels { draw string(length(numbers)); }
    }
}
```

Independent storage does not imply a deep copy of every initializer result. An initializer
that explicitly reads a shared mutable object can still introduce an alias.

### Remote layers and callbacks

Persistent locals remain available through nested `remote_context` statements, including
`ask`, remote inline drawing code and event/control callbacks. Entering a remote context
changes `self` to the target agent, not the lexical binding of a presentation local.
The closest lexical declaration wins over an unqualified target attribute with the same
name; use `self.attribute` to explicitly access the target's attribute.

```gaml
// With particle declared in the model:
output {
    int selected_count <- 0;
    display main {
        event 'a' {
            selected_count <- 0;
            ask particle {
                selected_count <- selected_count + 1;
            }
        }
    }
}
```

Separately declared species actions/aspects, global reflexes and experiment actions do not
gain access to the caller's output locals. Move inline presentation code with its
declarations, or retain explicitly accessible attributes for code outside the output tree.
Sharing storage also does not make a parallel read-modify-write expression an atomic
reduction.

### Experiment inheritance and overrides

Experiment inheritance copies output **declarations**, not a running parent's
local values. Each child initializes its own storage in its selected owner context.
Inherited expressions are rebound to the copied lexical declarations, rather than keeping
references to the parent's live output scope.

If the child defines its own output block, the existing merge rules apply: its same-name
local declaration replaces the inherited declaration; missing parent declarations and
outputs are copied into the child. A duplicate declaration within one block remains an
error. For example, a child can override the size used by an inherited font and display:

```gaml
experiment base mode: gui {
    output of: experiment {
        int label_size <- 14;
        font label_font <- font("Helvetica", label_size);
        display main {
            graphics labels { draw "Hello" font: label_font; }
        }
    }
}

experiment larger parent: base mode: gui {
    output of: experiment {
        int label_size <- 20;
    }
}
```

The inherited font initializer in `larger` uses its local size `20`; the parent's
declarations are unchanged. The two owner contexts are inherited/merged separately:
simulation output and experiment output are not one shared namespace.

The merge keeps the child's declarations first and appends missing inherited declarations.
There is no dependency-based reordering: a new child initializer cannot assume that a
later appended inherited local is already available. Redeclare required prerequisites
before dependent child declarations. Keep override types compatible with the inherited
expressions that use them; a different type can invalidate those expressions.

Explicit **display inheritance** (`display child parent: base`) is distinct from experiment
inheritance. It inherits display facets and layers, without creating display-local storage.
Displays in the same output share its locals; inherited layers keep their declaration-site
bindings.

### Migration checklist

1. Find experiment attributes used only by output declarations, layers and inline callbacks.
2. Move presentation-only values into their output block, including values used by only
   one display. Move any existing direct display declarations there too.
3. Keep parameters, controller/model state and values used by separately declared
   actions/aspects as attributes, with explicit owner/receiver access where needed.
4. Review initializer order, one-time versus dynamic evaluation, and early experiment layout
   preparation before `init`.
5. Review inherited overrides, local name collisions and qualified accesses that still
   assume an agent attribute.

See the [changelog entry](Changelog#persistent-output-presentation-locals)
for the complete change.

## Execution controls: `pause`, `resume` and `paused`

**GAMA 2026-12:** execution control now belongs to the experiment agent. Simulation/model-species `pause` and `resume` remain compatible but are deprecated delegates; both keep their legacy `nil` return.

| Before | Replacement |
|---|---|
| `do pause();` in `global` or on a simulation | `ask experiment { do pause(); }` |
| `do resume();` in `global` or on a simulation | `ask experiment { do play(); }` |
| Reading simulation `paused` for scheduler pause | `experiment.is_paused` |
| Reading simulation `paused` for user hold | `simulation.is_on_user_hold` |
| `paused <- true;` (formerly ineffective) | `ask experiment { do pause(); }` |
| `paused <- false;` (formerly ineffective) | `ask experiment { do play(); }` |

Simulation `paused` is now **read-only and deprecated**. Its getter keeps the combined controller-pause/user-hold meaning. With an active controller, use
`experiment.is_paused or simulation.is_on_user_hold` to retain that meaning.
Assignments now fail validation instead of silently doing nothing. Both new attributes are read-only; `is_on_user_hold` is not a new independent simulation pause switch.

`experiment.status` returns the same strings as the server status query:
`RUNNING`, `PAUSED`, `NONE`. `is_paused` is equivalent to `status = "PAUSED"`;
`false` does not imply an active/running experiment when status is `NONE`.
A user panel can hold a simulation within its current cycle while the controller still reports `RUNNING`. `play` does not dismiss the panel; release its user control separately.

The experiment also exposes `step_once`, `step_back`, `synchronize`,
`desynchronize` and `reload`. Stepping, rewind and reload are asynchronous and deferred until the current experiment cycle finishes. `step_back` requires recording and an available recorder. Reload replaces agents: reacquire
`experiment` and `simulation` afterwards. Synchronization affects the shared platform-wide display-rendering flag, not synchronization between simulations or clients. Non-interactive headless controllers reject unsupported execution commands; headless server controllers support interactive control.

See [ExperimentAgent](ExperimentAgent) for complete signatures, examples, return values, controller limitations and existing maintenance commands. The syntax translator is not a substitute for choosing whether an old
`paused` read meant scheduler pause or user hold.

For example:

```gaml
// Before (in global or a species)
reflex stop when: cycle = 100 { do pause; }
reflex restart when: ready { do resume; }
paused <- true;

// After
reflex stop when: cycle = 100 { ask experiment { do pause(); } }
reflex restart when: ready { ask experiment { do play(); } }

// Reading the state
bool scheduler_paused <- experiment.is_paused;        // same as experiment.status = "PAUSED"
bool held_by_user <- simulation.is_on_user_hold;      // user-interaction hold only
```

### Removed preferences: spatial-index synchronization and parallel simulations

These preferences no longer exist; remove reads, assignments and save/restore code that use them,
then select model-level behavior where needed.

| Removed | Replacement |
|---|---|
| `gama.pref_synchronize_quadtree` | None: synchronization is now decided automatically for each simulation |
| `gama.pref_parallel_simulations` | Experiment facet `parallel:` (`false`, `true` or a maximum number of concurrent simulations) |
| `gama.pref_parallel_simulations_all` | Batch facet `group_parameter_sets:` (now `true` by default in GUI and headless) |
| `gama.pref_parallel_species`, `gama.pref_parallel_grids` | No global switch: if parallel scheduling was enabled, add `parallel: true` to the relevant species or grids |
| `gama.pref_parallel_threshold` | Use an integer `parallel:` on the relevant species, grids or `ask` statements when a specific population splitting threshold is needed |
| `gama.pref_optimize_path_computation` | No direct replacement: review path attachment and movement where the model depended on the old optimization |

The hidden `pref_error_text_color` and `pref_warning_text_color` preferences were used by the 2025
error view but have been removed after their current consumers disappeared; the view now uses its
normal theme styling.

```gaml
// Before
global {
    init {
        gama.pref_synchronize_quadtree <- true;
        gama.pref_parallel_simulations <- false;
    }
}

// After: nothing for the spatial index; scheduling is set on the experiment
experiment explore mode: batch parallel: false group_parameter_sets: false { ... }
```

Experiments without `parallel:` now use the configured thread count (four by default), except headless
non-batch experiments. GUI batches that relied on the former default of `pref_parallel_simulations_all`
(`false`) should add `group_parameter_sets: false` to keep evaluating one parameter set at a time.

Species and grids without a `parallel:` facet now run sequentially. For species, grids and parallel
`ask`, `parallel: true` uses the thread-count preference as its splitting threshold; an integer such
as `parallel: 20` sets the population threshold instead. This is not the experiment's concurrency
limit. Parallel execution can change scheduling order and reproducibility.

## Containers, species and grids

### Explicit container types for built-in action arguments

**Breaking change for model authors:** built-in actions now check the content and key types
declared for their container arguments. A bare `graph` declaration is no longer sufficient
when passing a network to an action expecting `graph<geometry, geometry>`, such as
`wander`'s `on` argument, driving's `compute_path`/`drive_random` graph arguments, or
pedestrian network actions.

```gaml
// Before
graph road_network;

// After
graph<geometry, geometry> road_network;
```

The first parameter is the vertex type; the second is the edge type. Use geometry types
for these spatial networks even when vertices and edges are intersection and road agents:
agents are compatible with geometry types. Graph construction is unchanged, for example:

```gaml
graph<geometry, geometry> road_network;
init {
    road_network <- as_driving_graph(road, intersection);
}
```

Update every declaration that carries the network, including globals, species attributes,
local variables and your own action parameters or return types. A later assignment of a
spatial graph does not refine a variable declared only as `graph`. An argument-type error
at a call site should therefore be fixed at the relevant declaration, not just by changing
the graph-building expression.

This is not a blanket change to all graphs: non-spatial graphs should retain their actual
vertex and edge types. The same stricter checking applies to other annotated container
arguments; declare compatible list element and map key/value types where required.

### Lists and maps: absence is not emptiness (#765)

An omitted initializer creates a new empty list or map. An explicit `nil` initializer, later assignment,
or cast preserves `nil`. These rules apply equally to locals, globals and species attributes, including
parameterized types.
Explicit nil values passed through `create ... with:` or object constructor arguments follow the same rule.

```gaml
list<int> numbers;               // a new empty list<int>
map<string,int> scores;          // a new empty map<string,int>
list<int> missing <- nil;        // nil, not []
numbers <- nil;                 // now nil
numbers <- [];                  // explicitly restore an empty list
scores <- map([]);              // explicitly create an empty map
// list(nil), map(nil), and to_list(nil) all return nil
```

An empty container is never equal to `nil`. Test `value = nil` for absence before using operations
that require a container; indexing a nil container reports a runtime error. Each omitted initializer

### Species attribute brackets and grid matrices

Attribute brackets work on any statically known species. Ordinary species produce typed lists:

```gaml
list<float> energies <- animal[energy];
animal[energy] <- energies collect (each * 0.95);
```

The list follows the species' current population order, just like `animal collect each.energy`;
it is not indexed by agent identifiers. Assignment requires a non-nil list of compatible elements
with exactly one element per current agent. Length and content type are checked before any write.
An empty population reads as an empty typed list and accepts an empty list.
Agents and values are captured before invoking setters, so setter side effects do not reorder the assignment.
The population is resolved in the caller's host context, as with ordinary species iteration.
Inherited attributes and species aliases are supported when their species type is statically known.
Grids retain the spatial matrix behavior described below.

```gaml
// Before
matrix<float> roads <- matrix_with(cell, "road");
cell set_values ("road", roads);
list<float> flat_roads <- cell collect each.road;

// After
matrix<float> roads <- cell[road];
cell[road] <- roads;
list<float> flat_roads <- list(cell) collect each.road;
// Alternatively, flatten the spatial snapshot explicitly:
list<float> flattened <- list(cell collect each.road);
```

`collect` on a statically known grid species returns a matrix with the grid's column and row
counts. `each` is a cell agent, and `result[col, row]` contains the expression's value for
the cell at `grid_x = col`, `grid_y = row`. These are zero-based grid indices, not world
coordinates. Expressions are evaluated in row-major order, once per existing cell; missing
cells receive the result content type's default value. The matrix is a snapshot, not a live
view, and container-valued attributes are not deep-copied.

The matrix element type is inferred from the expression: integer, float, boolean, color,
string and container-valued expressions retain their types. Direct accesses such as
`cell collect each.road` (including named iterators, `cell collect (c: c.road)`) use optimized
attribute extraction, as does the equivalent `cell[road]`. Arbitrary expressions use normal
per-cell evaluation, for example `cell collect (each.road * each.capacity)`.

Float attribute snapshots are backed internally by a field while retaining the inferred
`matrix<float>` type. Thus `field r <- field(cell[road]);` reuses the extracted field without
copying its values. The equivalent direct-attribute `collect` uses the same representation.
Extraction still creates a snapshot, not a live view of the grid. Field spatial accesses use
the usual field world-coordinate conventions; `[col, row]` continues to use grid indices.

In `species[attribute]`, a bare identifier naming an attribute resolves against the statically
known species, even if a caller variable has the same name. The result is a
`list<attribute_type>`, or `matrix<attribute_type>` for grids. Unknown names are compiled as ordinary index expressions and
reported as errors if they are not valid caller variables either. Numeric and coordinate
indexing are unchanged: `cell[0]` and `cell[col, row]` still select cells.
To index when names collide, qualify the caller's attribute (for example, `road[self.linked]`
inside a road agent), parenthesize the index (`road[(linked)]`), or copy it to an intermediate
variable whose name is not an attribute of the indexed species (`int road_index <- linked;`
followed by `road[road_index]`). Brackets on lists, maps and matrices keep their existing meaning.

Lists of cells, filtered grids (`cell where ...`), ordinary species, and species expressions
without a statically known grid type still produce lists. Cast the source to a list to
preserve the old flat behavior, especially before list-only operators such as
`remove_duplicates` or functions taking lists. On an existing matrix, `collect` also preserves
dimensions; it does not flatten the matrix.

Assignments to species attribute brackets check that the attribute is writable and accepts the
supplied list or matrix element type. The right-hand expression is evaluated once in the caller's context
before writing. Use separate assignments for separate attributes:

```gaml
cell[road] <- roads;
cell[color] <- colors;
```

Every matrix must have exactly the grid's dimensions; nil matrices and mismatched dimensions
raise an error before any attribute is changed. Matrix positions map directly to grid indices.
Missing cells are skipped. Writes use normal attribute setters, preserving type conversion,
constraints and change notifications, with cells visited in row-major order. Each assignment
is checked independently; errors from an individual setter do not roll back earlier writes.
Reads are snapshots: modifying a separately stored list or matrix does not update the agents until it
is assigned back. Container-valued attributes are shallowly copied, not deep-copied.

The string-based grid `matrix_with` and `set_values` operators are removed. The dimensions-based iterator
`{columns, rows} matrix_with expression` is unchanged: its `each` denotes a coordinate point,
not a cell agent.

## Displays and charts

### `overlay` layers - consistent position, size and contents

The `position` and `size` facets of `overlay` are now interpreted identically by 2D (java2D) and 3D (opengl) displays, and follow their documentation (issues [#354](https://github.com/gama-platform/gama/issues/354), [#589](https://github.com/gama-platform/gama/issues/589), [#656](https://github.com/gama-platform/gama/issues/656), [#997](https://github.com/gama-platform/gama/issues/997)):

- Each coordinate is interpreted independently: a coordinate written with `#px` is a number of pixels of the view, a value in [0,1] (in [-1,1] for the position) is a fraction of the view, and a larger value is in model units. For instance, in `size: {2000, 32#px}`, only the height is in pixels.
- Negative positions are counted from the right (resp. bottom) border of the view.
- Small pixel sizes (e.g. `{5#px, 5#px}`) are no longer turned into a fraction of the view in 3D displays, and 3D overlays are no longer shrunk by 10%.
- Overlays are recomputed when the view is resized (e.g. after switching to full screen).
- Inside the overlay, `#px` is always one pixel of the view, whatever the size of the overlay, and model units are scaled as in the view (previously, in 2D displays, they were scaled according to the width of the overlay).
- Pixels here are logical window pixels, not physical backing pixels. OpenGL uses the native surface's actual scale when moving between monitors with different DPI; a `40#px` element keeps its logical size, although its physical pixel count can change.

```gaml
overlay position: {10#px, 10#px} size: {200#px, 100#px} background: #white {
    draw "Cycle: " + cycle at: {20#px, 30#px} color: #black;
}
```

> **Action needed:** none for overlays whose contents are drawn with `#px`. Models that draw the contents with model units in an overlay smaller than the view (e.g. `at: location / 3`) may need to express these coordinates in pixels.

---

### Display dimensions and mouse coordinates

`#display_width` and `#display_height` always describe the **visible viewport in logical pixels**,
independent of zoom, layer coordinate mode and overlay size. In graphical scopes, including `event`
callbacks, they use the originating display. Outside graphics they use the frontmost display, or
return `0` when none exists. Dimensions are read when the expression is evaluated; unlike mouse
positions, they are not captured in the event snapshot.

**Breaking behavior change:** in world contexts these constants previously described the displayed
world's pixel extent. Review calculations that relied on that extent or its variation with zoom.
Viewport dimensions multiplied by `#zoom` are not generally equivalent to the old values:
aspect-ratio fitting, letterboxing and camera projection also affect the world.
`#px` still depends on the evaluation context: it is `1` in screen contexts and converts a
logical pixel to model units in world contexts. Stored numbers do not retain coordinate metadata.

Prefer these explicit mouse names in new or migrated models:

| Referential | Preferred name | Other supported names |
|---|---|---|
| World/model units | `#mouse_location_in_world` | `#user_location`, `#user_location_in_world`, legacy `#mouse_world_location` |
| Viewport logical pixels, from the top-left | `#mouse_location_in_display` | `#user_location_in_display`, legacy `#mouse_screen_location` |

The legacy mouse names remain aliases; replacing their spelling is optional and does not change
behavior. Mouse-event callbacks read the originating event's captured position with every alias.
Viewport mouse positions are not overlay-local positions.

For example, normalize a mouse position within the viewport using matching units:

```gaml
event #mouse_move {
    point mouse = #mouse_location_in_display;
    if (#display_width > 0 and #display_height > 0) {
        write {mouse.x / #display_width, mouse.y / #display_height};
    }
}
```

Use `#mouse_location_in_world` instead for comparisons with agent locations or world geometry.
An event block does not inherit a drawing layer's referential, and ordinary point arithmetic does
not convert between world and viewport coordinates. For layer placement and contents, see the
[display-coordinate guide](https://github.com/gama-platform/gama/wiki/DisplayCoordinates).

### Map order for OpenGL displays

Flat maps and map-like environments can avoid depth-buffer conflicts between overlapping
elements by opting into **map ordering**. Both OpenGL backends then draw world layers,
traces and drawings in their existing traversal order, with later fragments covering or
blending over earlier fragments instead of competing for depth.

To enable it for a specific display, add the facet to the display declaration:

```gaml
display my_map renderer: opengl map_order: true {
    species roads;
    species buildings;
    species people;
}
```

Alternatively, enable **Displays > OpenGL Rendering Properties > In OpenGL, draw world
layers in map order instead of using 3D depth** in preferences. This applies to OpenGL
displays without an explicit `map_order:` facet, including existing models without code
changes. The preference defaults to `false`. An explicit facet takes precedence:
use `map_order: false` on a 3D display to retain depth-based rendering when the global
preference is enabled. Java2D displays are unaffected.

**Action needed to use the improvement:** choose the display facet for portable,
per-model behavior or the preference for a local default. Review drawing order first:
a later background or polygon can cover an earlier agent, regardless of elevation.
Map ordering disables depth testing and writes for world drawings, including faces and
mesh cells within a drawing; it is therefore unsuitable for scenes that depend on
physical 3D occlusion. It does not change model coordinates or camera projection, and
camera clipping still applies. Screen layers retain their existing handling. Picking
follows map order, with backend-specific limitations described in the
[display-coordinate guide](https://github.com/gama-platform/gama/wiki/DisplayCoordinates#map-ordering-in-opengl).

Even without map ordering, legacy OpenGL orthographic displays now use the same camera-depth
direction as perspective and OpenGL4. Existing overlapping geometry may consequently look
different; review displays that relied on the former depth behavior.

### OBJ geometry conversion

When an OBJ file is read as GAML geometry, its face buffer now contains **one complete polygon
per OBJ face**. Previously it also contained incomplete polygons created while collecting each
face's vertices. Models that relied on the former geometry count or those intermediate polygons
must be updated; models that only draw the OBJ file directly do not need a syntax change.
OBJ bounds are now obtained without constructing all face geometries, and invalidating the file
clears its parsed data so the next access reloads it.

### Charts - body re-evaluated at every step, legends no longer identify series

The body of a `chart` was only executed once, when the chart was created; only the `value` of its data was then re-evaluated. It is now re-evaluated at every step (#403):

```gaml
chart "Rewards" kind: series {
    if (cycle > 1) { data "Instant reward" value: reward color: #blue; }   // now appears at cycle 2
    data "period " + (cycle div 10) value: reward;                       // a new series every 10 cycles
    loop g over: groups { data g.name value: g.reward; }                 // follows the current groups
}
```

- A series is identified by the statement declaring it and by its current legend. A new legend creates a new series.
- A series that is not declared at some step is **frozen** in `series`, `xy`, `scatter` and `heatmap` charts (its history is kept and it resumes if it is declared again), and **removed** in `pie`, `histogram`, `radar` and `box_whisker` charts.
- Legends are only displayed names (#785): two `data "a"` statements now produce two series (previously, the second replaced the first), and duplicated category labels are no longer merged.

> **Action needed:** none for charts whose body only contains `data`/`datalist` statements with constant legends. Charts whose legends depend on changing expressions (e.g. `data "value at " + cycle ...`) now create a new series at each change: use a constant legend to keep a single series. Models relying on duplicated legends to merge series must use a single `data` statement.

## Data, operators and saved files

### Operator and data semantics

**Numeric loop direction (#1361).** `from:` and `to:` remain inclusive, and an omitted
`step:` still chooses +1 for ascending bounds or -1 for descending bounds. An explicit
positive step with descending bounds, or negative step with ascending bounds, now executes
zero iterations instead of running away from the destination:

```gaml
loop i from: 0 to: -1 { write i; }          // 0, -1 (unchanged)
loop i from: 0 to: -1 step: 1 { write i; }  // no iterations (fixed)
loop i from: 0 to: 3 step: -1 { write i; }  // no iterations (fixed)
loop i from: 0 to: 5 step: 2 { write i; }   // 0, 2, 4; no forced final value
```

For potentially empty lists, use `loop item over: items` when indices are unnecessary.
Otherwise, use `loop i from: 0 to: length(items) - 1 step: 1 { ... }`.
Without the explicit positive step, an empty list gives the descending range `0, -1`,
not an empty range. Reverse indexing similarly needs an explicit `step: -1`.
Use explicit positive steps for row/column index loops over possibly empty matrices too.

Equal bounds still execute once, whatever the step. With unequal bounds, `step: 0` repeats
the initial value until interrupted, for example by `break`. The bounds and step are evaluated
once before iteration: changing their source variables or assigning to the loop variable in
the body does not change the internal progression. Use `while:` when the progression must
be controlled dynamically. Integer iteration now stops rather than wrapping around at integer
limits. Floating-point iteration still follows ordinary rounding: the destination is visited
only if reached, and a step too small to change the counter can prevent progress.

**`ceil` returns an integer.** `ceil(4.2)` is now `5` (an `int`), not `5.0`. Cast explicitly where a
float is required (`float(ceil(x))`); `ceiling` is an equivalent spelling.

**Geometry `envelope` attribute is deprecated.** Use the operator form, e.g. `envelope(shape)` instead
of `shape.envelope`.

**Mesh sources:** bare names such as `mesh terrain;` now use normal variable resolution. Ensure the
name refers to a declared field, grid or file; an unknown name is an undefined-variable error.

**Database skill:** replace `skills: [SQLSKILL]` with `skills: [sql]`.

**SQL results are dataframes** (`gama.extension.database`, including `AgentDB`). `select` no longer
returns `[column names, column types, rows]`, and `insert` replaces `columns:` / `values:` with a single
`data:` argument (a positional list, a named map, or a dataframe for batch insertion). `create ... from:`
on SQL results uses column names. The former `list2Matrix` action is removed. Use `matrix(result)` for cell values, and `result.keys` for the column names; the matrix cast does not carry the original column metadata.

```gaml
// Before
list<list> result <- select(params: PARAMS, select: "SELECT name, age FROM people");
list<list> rows <- result[2];
do insert(params: PARAMS, into: "people", columns: ["name", "age"], values: ["Ann", 32]);

// After
dataframe result <- select(params: PARAMS, select: "SELECT name, age FROM people");
list<string> names <- result column_at "name";
list first_row <- result row_at 0;
do insert(params: PARAMS, into: "people", data: ["name"::"Ann", "age"::32]);
```

**XML:** `xml_file(...).contents` is now the root element, not a map of raw file lines. It has
`name`, `attributes`, `text` and `children` keys; child elements are maps with the same structure.

```gaml
xml_file config <- xml_file("config.xml");
map<string, unknown> root <- config.contents;
map<string, string> attributes <- map(root["attributes"]);
list<map<string, unknown>> children <- list(root["children"]);
write root["name"];
```

Update code that indexes XML by line. This representation is not lossless: comments, processing
instructions, surrounding text whitespace and mixed-content ordering are not preserved. See the
[XML example](https://github.com/gama-platform/gama/blob/main/gama.library/models/Data/Data%20Importation/models/XML%20File%20Import.gaml).

**Unicode strings:** lengths and indices now count Unicode code points, not UTF-16 code units.
Review stored indices and expected results for strings containing supplementary characters, including
uses of `length`, `at`, `index_of`, `last_index_of` and `copy_between`.

**Matrices and statistics:** `append_horizontally` now appends columns. Use `append_vertically`
if the intended result is concatenated rows. Pearson `correlation` has been corrected; review
expected results and thresholds that depended on the former calculation. Replace `morrisAnalysis(path, nb_levels, nb_parameters)` with `morris_analysis(path, nb_levels, nb_parameters)` and `sobolAnalysis(path, report_path, nb_parameters)` with `sobol_analysis(path, report_path, nb_parameters)`. The first argument can now also be a column map or matrix.

**Random reproducibility:** assigning `rng_usage` now resets and advances the generator to an
**absolute** raw-draw position instead of advancing relative to its current position. This does
not restore cached Gaussian values, and the threaded generator cannot be restored this way.
Latin-hypercube designs can also differ from 2025-06 for the same seed. Preserve old generated
plans or regenerate and revalidate them; unchanged legacy `rnd` calls retain their seeded sequences.
Nearest-neighbor ties can also consume random draws in a different order in the spatial index.

**Lists and maps:** see [absence is not emptiness](#lists-and-maps-absence-is-not-emptiness-765).
**Binary saves:** see [binary serialization compatibility](#binary-saved-simulations).

### Binary saved simulations

GAMA 2026 uses Apache Fory exclusively for binary serialization and experiment recording. Existing
FST-produced simulation files and serialized objects cannot be read. Regenerate them from their source
models using GAMA 2026. If their state must be retained, export the necessary model data in a portable
format from the older GAMA version before upgrading.

Remove uses of `gama.pref_binary_serializer` from models and `-Dgama.binary.serializer` from launch
arguments. Backend selection and the `gama.extension.serialize.fst` Java packages have been removed.
Fory is supplied by `gama.dependencies`; plugins must not embed a second copy.

## Interaction, packaging and clients

- **macOS 3D camera modifier:** in OpenGL and OpenGL4, camera navigation that used CTRL now uses
  **CMD** on macOS. CTRL becomes available to model keyboard events. Windows and Linux keep CTRL.
- **Keyboard combinations** (`event "ctrl+shift+a"`, `event #cmd + "+" + #enter`) are additive: existing
  single-key events are unchanged. The modifier set must match exactly, and the block runs on the
  output's owner like any other event (see [Case 5](#case-5-display-event-layers-and-overlay-ui-controls-ui_button-ui_slider-)).
- **Playable packages:** `.gamx` is now the playable-package extension and `.gamp` the editable
  project archive. Rename playable packages previously exported as `.gamp` to `.gamx`; their contents
  are compatible.
- **Experiment files:** standalone experiments and library examples now use `.gaml`. `.experiment`
  files remain supported.
- **Desktop server:** server mode defaults to off for new preferences. Enable **Network → Server mode → Enable GAMA server mode** if clients need to connect. See the [desktop server setup guide](DesktopServer#enable-the-desktop-server).
- **GAMA Server status options (breaking):** the `load` option `simulation_status` now controls lifecycle
  `SimulationStatus` notifications and defaults to `true` (they were previously always sent). Status-bar
  messages (`SimulationStatusInform`, `SimulationStatusError`, `SimulationStatusNeutral`) are now enabled
  with `platform_status` (default `false`). The old `status` load option is accepted only as a deprecated
  alias when `simulation_status` is unset. If you used `status` for the status bar, replace `"status": true`
  with `"platform_status": true`, or remove `"status": false` to keep lifecycle notifications enabled.
  Use `"simulation_status": false` to disable lifecycle notifications. Replace
  `simulation_status_subscribe`/`simulation_status_unsubscribe` with
  `platform_status_subscribe`/`platform_status_unsubscribe` only where they were used for status-bar forwarding.
  The `simulation_status_*` commands now apply to lifecycle notifications and can be sent by any connection.
- **Python client (`gama_client` 2.0):** `GamaBaseClient` is renamed `GamaAsyncClient`, whose
  fire-and-forget methods take an `_async` suffix. In `GamaSyncClient`, plain methods now block until the
  server answers; use the `_awaitable` variants inside `asyncio` code. Python ≥ 3.10 is required.
- **TypeScript / JavaScript client (`@gama-platform/gama-client` 3.0):** replace `disconnectGama`
  with `closeConnection()`. Command answers are `GamaMessage` objects rather than strings; update
  response handling accordingly. These client files are outside the GAML converter's scope.

See [Playable models](PlayableModels) for export, runtime compatibility, extra plugins and output recovery,
or [Editable project archives](ProjectArchives) for project transfer. When reusing a workspace with another
installation, follow [workspace repair](Troubleshooting#repair-a-workspace-after-switching-installations).

## New features that need no migration

These additions do not change existing models. Adopt them when they suit a model:

- **Classes and objects.** GAML now supports **`class`** (a lightweight, purely data-oriented structure with no lifecycle or spatial footprint) alongside the existing **`species`** (full agents with location, shape, and scheduling). See the
  [changelog](Changelog#classes-and-objects) for details.
- **Persistent shell contexts.** The built-in `context` class keeps a shell alive between
  `command(string, context)` calls, preserving its directory and variables:

  ```gaml
  context c <- context();
  c <- command("cd ../includes", c);
  c <- command("ls", c);
  write c.result + " (" + c.status + ") in " + c.directory.path;
  ```

  `commands` and `results` record the history; `result` and `status` describe the last command.
  `directory` is an assignable `folder`. Unlike the string forms of `command`, a failing command
  does not raise an error. `c.close()` terminates the shell; the next command starts a new one in
  the same directory.
- **Asynchronous saving.** `save ... async: true` encodes and writes images and display snapshots in the
  background ([#740](https://github.com/gama-platform/gama/issues/740)).
- **Previous versions.** Open **Versions...** from a file's navigator context menu, or **Show
  versions** from the GAML editor's options menu, to compare or restore saved versions of a
  model. The former **Local history...** item is renamed. See the
  [changelog](Changelog#previous-versions-of-models).
- **Platform-agent operations.** The built-in `gama` agent can inspect and change preferences, open
  experiments, run tests and validate models. See [the platform agent](PlatformAgent).

## Checklist

- [ ] Back up or commit the models, then run **Convert to GAMA 2026 syntax...**.
- [ ] Review and remove every `TODO GAMA 2026` comment.
- [ ] Replace `type:` selector facets with `mode:`, `renderer:`, `kind:` or `device:`; keep typing facets.
- [ ] Add parentheses to explicit `action` declarations; move body-level `arg` declarations into signatures.
- [ ] Replace `set x value: v;` with `x <- v;`.
- [ ] Move action `with:` arguments and direct argument facets into the call: `do move(distance: 2);`.
- [ ] Replace `do ... returns: x;` with an assignment of the action call.
- [ ] Remove braces around `->` expressions; rename the `image` display layer to `picture`.
- [ ] Qualify simulation members used in experiments (`simulation.`, `ask simulation`) and experiment
      members used in outputs or simulation-owned commands (`experiment.`).
- [ ] Add `of: experiment` to parameters and commands that target the experiment.
- [ ] Move presentation-only experiment attributes into `output` as output locals.
- [ ] Use experiment controls (`ask experiment { do pause(); }`, `experiment.is_paused`) instead of
      simulation `pause`, `resume` and `paused`.
- [ ] Review [removed preferences and changed defaults](#preferences-and-defaults); use model-level
      `parallel:` and `group_parameter_sets:` where needed.
- [ ] Declare container types expected by built-in actions, such as `graph<geometry, geometry>`.
- [ ] Use `[]` or `map([])` where an empty container, rather than `nil`, is intended.
- [ ] Replace `matrix_with(cell, "attr")` and `set_values` with `cell[attr]`; use `list(cell) collect ...`
      where a flat list is required.
- [ ] Review overlays drawn in model units, `#display_width` / `#display_height` calculations and
      dynamic chart legends.
- [ ] Review `ceil` results, the geometry `envelope` attribute, SQL results, XML contents, Unicode
      indices, `append_horizontally` and random reproducibility.
- [ ] Regenerate binary saved simulations; rename playable `.gamp` packages to `.gamx`.
- [ ] Update Python and TypeScript GAMA Server clients.
