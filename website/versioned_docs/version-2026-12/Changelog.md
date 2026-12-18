---
title: "Changelog"
---

## GAMA 2026-12

GAMA 2026-12 introduces classes and objects in GAML, the `dataframe` type for tabular data, changes to GAML syntax and experiment execution, and improvements to simulation performance, displays and the modeling environment. This changelog covers the changes between [2025.06.4](https://github.com/gama-platform/gama/releases/tag/2025.06.4) and [2026.12.1](https://github.com/gama-platform/gama/releases/tag/2026.12.1). See the [complete source comparison](https://github.com/gama-platform/gama/compare/2025.06.4...2026.12.1).

Before upgrading an existing model, review the [model migration guide](Migrating-from-2025-06), particularly GAML syntax, experiment/simulation ownership, explicit nil containers, display coordinates and simulation saves. Java plugin authors should consult the [plugin migration guide](Migrating-plugins-from-2025-06).

## GAML language and dataframes

### Classes and objects

GAML now supports `class` and `object`. Define a class with attributes and actions to represent data such as points, configurations or parameters without creating a population or scheduling agents. Instantiate objects with named initial values. Omitted attributes retain their defaults. Objects can be stored in containers, passed to actions and accessed through dot notation.

```gaml
class point2d {
    float x <- 0.0;
    float y <- 0.0;
    float distance_to(point2d other) {
        return sqrt((x - other.x) ^ 2 + (y - other.y) ^ 2);
    }
}

global {
    init {
        point2d p <- point2d(x: 3.0, y: 4.0);
        write p.distance_to(point2d());
    }
}
```

Classes can inherit attributes and actions with `parent:`, override actions and call parent implementations. `object` is the implicit root class. Unlike species, classes cannot declare agent lifecycle or spatial behaviors such as reflexes and aspects. See the bundled [Define Classes recipes](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Recipes/Define%20Classes) for constructors, inheritance, virtual classes and other examples.

### Dataframes and database migration

The new `dataframe` type represents an immutable table with named, heterogeneous columns. A dataframe is a container of row maps: iteration, `where`, `collect` and `first` operate on rows, while column access yields lists. The properties `keys`, `rows` and `columns` expose its schema and size. Create a table with the new [`dataframe_with`](OperatorsDH#dataframe_with) operator and format it for inspection with [`pretty_print`](OperatorsNR#pretty_print). Operations that modify data return a new dataframe. The dataframe file buffer is a mutable view that also supports adding, replacing and removing rows.

```gaml
global {
    init {
        dataframe students <- dataframe_with(["name", "grade"], [["Alice", 16.5], ["Bob", 12.0]]);
        write students column_at "grade";
        write pretty_print(students);
    }
}
```

- Load CSV, JSON, XLSX, Parquet and Avro data with `dataframe_file`. The `save` statement exports these formats, accepts `encoding:` and can save a map of dataframes in separate Excel sheets.
- Access rows and columns with `row_at`, `column_at`, `rows_list`, `columns_list`, [`iloc`](OperatorsIM#iloc) and [`cell`](OperatorsBC#cell). Transform tables with [`add_column`](OperatorsAA#add_column), [`select_columns`](OperatorsSZ#select_columns), [`remove_empty`](OperatorsNR#remove_empty), [`filter`](OperatorsDH#filter), [`pivot`](OperatorsNR#pivot), keyed [`join`](OperatorsIM#join) (inner/left/right/full) and `+` concatenation.
- SQL `select` returns a dataframe, including `AgentDB` results. Update result indexing and `create ... from:` to use column names. The former `list2Matrix` action has been removed. Use `matrix(result)` for cell values and `result.keys` for column names. SQL `insert` now accepts a single `data:` argument, a positional list, named map or dataframe for batch insertion. JDBC helpers include [`load_table`](OperatorsIM#load_table), [`load_sql`](OperatorsIM#load_sql) and [`save_table`](OperatorsSZ#save_table).
- [`sparql_query(query, endpoint[, timeout_ms])`](OperatorsSZ#sparql_query) executes SPARQL SELECT queries and returns a dataframe, including absent OPTIONAL bindings.

See the [Using Dataframes recipe](https://github.com/gama-platform/gama/blob/2026.12.1/gama.extension.dataframe/models/Recipes/Dataframes/models/Using%20Dataframes.gaml) and the [dataframe import and export examples](https://github.com/gama-platform/gama/tree/2026.12.1/gama.extension.dataframe/models/Data).

### GAML syntax and model conversion

The new grammar standardizes action declarations, calls and named arguments. Existing models may need conversion. For example, declare `action move(float distance <- 1.0) { ... }` and call it with `do move(distance: 2.0);`. The old body-level `arg` declarations and `set` assignment statements are removed. A bare call such as `do move;` still parses with a warning. Parentheses are mandatory on explicit `action` headers.

- Functional creation uses `create person(age: 20) number: 10;`. The former `create ... with:` syntax is deprecated. Ordinary maps still use `::`.
- Arrow expressions use `float doubled -> value * 2;`. The `image` display layer is renamed `picture`. Displays and experiments can use an identifier and a separate `title:` (quoted names remain accepted).
- Selector facets are now `mode:` for experiments, `renderer:` for displays, `kind:` for charts and lights, and `device:` for events. The old selector `type:` produces a deprecation warning. The `inspect` and `browse` statements distinguish agents from tables.
- Renamed skills and operators include `advanced_driving` → `driving`, `skill_road` → `road_skill`, `skill_road_node` → `intersection`, `communicating` → `fipa`, `as_json_string` → `to_json`, `user_input` → `user_input_dialog`, and `with_optimizer_type` → `with_shortestpath_algorithm`. Use `save` in place of `save_simulation()`.
- Typed `let` and `list ... of:` declarations remain accepted. The preferred forms use typed declarations such as `list<int>` and ordinary assignments. `diffuse var: heat` and FSM `transition to: idle` retain their existing syntax.

The navigator command **Convert to GAMA 2026 syntax...** converts selected projects, folders, `.gaml` and `.experiment` files in place. It saves open editors, asks for confirmation, and marks uncertain conversions with `TODO GAMA 2026` comments. Review these comments, inspect the diff and validate the models. The [migration guide](Migrating-from-2025-06#syntax-changes) includes the complete syntax table, examples and semantic migration cases.

### Compiler diagnostics and expression evaluation

GAML catches more errors during model validation and handles action arguments, nested expressions and remote scopes more consistently. Several previously accepted invalid constructs now report errors or warnings.

- The compiler reports incompatible container element types, ambiguous operator overloads, deprecated syntax, duplicate default facets and unsupported declarations inside classes. Facets after parenthesized `do` or `invoke` calls produce errors.
- Action arguments evaluate in the caller's scope. Remote temporary variables and nested iterator bindings are preserved. Class attributes, parent-action dispatch and indexed assignments use the correct types and scope. Float indices are supported. Invalid display-event action calls report their errors.
- Date parsing, formatting and arithmetic support negative years, and calendar-based `every` with `#month` or `#year` is corrected. Date casts accept `[text, pattern]` and `[text, pattern, locale]`.
- Pasted Unicode whitespace parses correctly. Expressions compiled from strings use the active scope. `do` can resolve operator expressions. Non-constant parameter initializers can populate choices, and batch `sample:` and `levels:` accept expressions.
- Generic-file field getters, platform-specific `project_path` separators, bare mesh-source identifiers and aliased co-model imports (including paths with spaces) have been corrected.

### Container types and explicit nil

Two changes to container semantics affect existing models. Built-in actions now check the key and content types declared by their Java annotations. Spatial networks passed to movement, driving and pedestrian actions should be declared as `graph<geometry, geometry>`. Preserve these types on variables and action parameters throughout the model. The [migration guide](Migrating-from-2025-06#explicit-container-types-for-built-in-action-arguments) covers other container arguments.

Lists and maps without an initializer create independent empty containers. Explicit `nil` is preserved on initialization, assignment and casts, including object construction and agent creation. `[] = nil` evaluates to `false`. Indexing a nil container raises a runtime error. Use `[]` or `map([])` when an empty container is intended.

Nested containers propagate declared key and content types. A `map<string, map<string, unknown>>` can contain different value types even when its initial maps contain only floats. `pref_cast_container_contents` controls casting of inserted values and defaults to `true`.

### Percentage literals

Numeric values can now use `%` as a postfix percentage suffix: `100%` is equivalent to `100 #percent` and evaluates to `1.0`. This also works with decimal values and in larger expressions, for example `2.5%` or `100% + 2%`.

### Loop and iterator semantics

The behavior of GAML loops has been standardized across numeric ranges, fixed repetition counts, conditions and container iteration. This includes consistent rules for loop bounds and steps, validation of facet combinations, and improvements to iterator scoping and execution performance.

The normalization changes the behavior of some existing loops, especially when an explicit step is incompatible with the range, when both bounds are equal, or when an integer counter reaches its limits.

Numeric loops (`from:`, `to:`, `step:`) follow these rules.

- Both bounds are inclusive. An omitted step defaults to +1 for ascending ranges and -1 for descending ranges. The destination is visited only if reached by the step, subject to floating-point rounding.
- An explicit nonzero step pointing away from the destination produces zero iterations. Equal bounds execute once regardless of the step. With unequal bounds, a zero step repeats the initial value until interrupted, for example by `break`. A floating-point step too small to change the counter can also prevent progress.
- Bounds and step are evaluated once before iteration. The loop variable is an `int` when all supplied facets are integers and a `float` otherwise. Assigning to the variable inside the body does not change the internal counter. Integer counters stop at their limits without overflowing.

The following table compares the values visited in GAMA 2025-06 and GAMA 2026-12, assuming the body runs without interruption except where a `break` is shown.

| GAML | GAMA 2025-06 | GAMA 2026-12 |
|---|---|---|
| `loop i from: 0 to: -1 { ... }` | `0, -1` | `0, -1` |
| `loop i from: 0 to: -1 step: 1 { ... }` | `0, 1, 2, ...` (infinite loop) | No iterations |
| `loop i from: 0 to: 3 step: -1 { ... }` | `0, -1, -2, ...` (infinite loop) | No iterations |
| `loop i from: 0 to: 5 step: 2 { ... }` | `0, 2, 4` | `0, 2, 4` |
| `loop i from: 1 to: 1 step: 0 { ... }` | `1, 1, 1, ...` | `1`, once |
| `loop i from: 1 to: 1 step: -1 { ... }` | `1, 0, -1, ...` | `1`, once |
| `loop i from: 0 to: 1 step: 0 { write i; break; }` | `0`, once before the break | `0`, once before the break |
| `loop i from: 2147483646 to: 2147483647 step: 1 { ... }` | `2147483646, 2147483647, -2147483648, ...` (integer overflow) | `2147483646, 2147483647` |

**Migration:** if a loop with an incompatible step relied on an initial iteration followed by a `break`, its body no longer runs. Use a step matching the intended direction, or use `while:` with an explicit condition for custom progression. For an empty list, `loop i from: 0 to: length(items) - 1 step: 1 { ... }` now executes zero iterations. Use this form when indices are needed, or `loop item over: items` when they are not. Loops with equal bounds that intentionally repeated a value should use `times:` for a fixed number of repetitions or `while:` for condition-controlled repetition. See the [migration guide](Migrating-from-2025-06#operator-and-data-semantics).

Facet requirements and exclusions are now enforced through shared validation and reflected in editor completion and hover. Numeric ranges require both `from:` and `to:` and cannot be combined with `over:`, `while:` or `times:`. Container iterators restore their outer `each` or named iterator bindings after evaluation, including nested operations.

Numeric, `times:`, `while:` and `over:` loops reuse execution frames where possible, reducing allocations while keeping iteration-local variables isolated. Long loops and statement sequences check for experiment cancellation. Container iteration is more efficient, and `sort_by` (and `sort` with a sorting expression) evaluates its key once per element before sorting.

The [Loop and Iterations recipes](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Recipes/Loop%20And%20Iterations) illustrate the loop forms, container traversal, iterators and control flow.

### Reduce and scan iterators

Two new operators let models combine collection elements without maintaining an explicit accumulator variable in a loop. [`reduce`](OperatorsNR#reduce) returns the final accumulated value and [`scan`](OperatorsSZ#scan) returns all intermediate accumulator values, for example when computing running totals. Both evaluate sequentially in container iteration order, with `@` representing the accumulator and `each` the current element.

| Expression | Result |
|---|---|
| `[1,2,3,4] reduce (@ + each)` | `10` |
| `[1,2,3] reduce (10, @ + each)` | `16` |
| `[1,2,3,4] scan (@ + each)` | `[1,3,6,10]` |
| `[1,2,3,4] scan (0, @ + each)` | `[0,1,3,6,10]` |

With an initial value, the accumulator starts at that value, the body runs for every element, and `scan` includes the initial value as its first result. Without an initial value, the first element initializes the accumulator. An empty seeded `reduce` returns its seed; an empty seeded `scan` returns `[seed]`. Without a seed, an empty `reduce` raises an error and an empty `scan` returns `[]`. Maps iterate over values. Nested iterators bind their own `@` and `each`, and the accumulator body must return a compatible value. `scan` retains accumulated values without deep copying them.

See the [Reduce](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Recipes/Loop%20And%20Iterations/Reduce.gaml) and [Scan](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Recipes/Loop%20And%20Iterations/Scan.gaml) recipes.

### Strings, containers and numerical operators

**New and extended operators**

- New string operators [`starts_with`](OperatorsSZ#starts_with) and [`ends_with`](OperatorsDH#ends_with) test prefixes and suffixes, [`trim`](OperatorsSZ#trim) removes surrounding whitespace, [`whitespace`](OperatorsSZ#whitespace)/[`is_whitespace`](OperatorsIM#is_whitespace) tests whether a string consists only of whitespace, [`format`](OperatorsDH#format) inserts values into a format string, [`tokenize_regex`](OperatorsSZ#tokenize_regex) splits text using a regular expression, [`replace_first`](OperatorsNR#replace_first) replaces a first occurrence, and [`string_with`](OperatorsSZ#string_with) repeats a string. New predicates test whether strings contain only letters ([`is_alpha`](OperatorsIM#is_alpha)), letters and digits ([`is_alphanum`](OperatorsIM#is_alphanum)), ASCII characters ([`is_ascii`](OperatorsIM#is_ascii)), decimal characters ([`is_decimal`](OperatorsIM#is_decimal)) or digits ([`is_digit`](OperatorsIM#is_digit)), and whether their letters are lowercase ([`is_lower`](OperatorsIM#is_lower)) or uppercase ([`is_upper`](OperatorsIM#is_upper)). The existing `count` operator gains a string-occurrence overload, `join` is an alias for string concatenation, and `split` is available for tokenizing text. Repeated regular expressions are cached to speed up text processing.
- New container operators select and reorder data without manual loops. [`slice`](OperatorsSZ#slice) supports inclusive bounds, negative indices and optional forward/reverse steps on lists, matrices and fields. [`sublist`](OperatorsSZ#sublist) selects ordered indices including duplicates, [`submatrix`](OperatorsSZ#submatrix) selects rows and columns, and [`as_list`](OperatorsAA#as_list) flattens matrices/fields in row-major order. The existing `copy_between` retains an exclusive upper bound. Searches can now find `nil` in lists, maps and matrices.
- [`replace_row`](OperatorsNR#replace_row) and [`replace_column`](OperatorsNR#replace_column) are new operators that return copies with a complete row or column replaced, using zero-based indices.
- [`enumerate`](OperatorsDH#enumerate) returns index/element pairs, `atan2_rad` computes a two-argument arctangent in radians, and [`from_hsb`](OperatorsDH#from_hsb) is a new alias for `hsb`. Integer exponentiation avoids floating-point rounding; [`ceiling`](OperatorsBC#ceiling) is a new spelling for `ceil`.
- `migrate source:` now accepts a species, a micro-agent or a container of micro-agents owned by the executor. Species expose a read-only `skills` attribute, files expose their `text`, and simulations support the new `sleep(duration: ...)` action.
- Graph operators support K-shortest paths in non-spatial graphs, and `beta_index` returns zero for an empty graph. Graph index and neighborhood return types are corrected.

**Changes to existing operators**

- String indices and lengths now count Unicode code points, so `length`, `index_of`, `last_index_of`, `copy_between`, `at`, `first`, `last` and `capitalize` handle supplementary characters consistently. Indices may differ in models processing emoji or other supplementary characters. `compress` and `uncompress` use UTF-8. `to_gaml` and `from_gaml` correctly round-trip quoted strings and backslashes, and `is_number` rejects trailing nonnumeric characters.
- `ceil(float)` now returns an int. Use an explicit cast where a float is required.
- `append_horizontally` now appends columns, correcting the former row-appending behavior. Matrix concatenation promotes mixed numeric types, accepts object matrices and rejects incompatible dimensions. Integer and float matrices compare by dimensions and values; any zero dimension gives an empty `0 × 0` matrix.
- Float comparisons handle same-sign infinities, paired NaNs and nil operands consistently. Integer modulo by zero, invalid indices, ragged matrices, malformed regular expressions, invalid dates and precision requests produce contextual GAML errors. Color, font and geometry operators validate invalid numerical inputs, and three-digit hexadecimal colors are accepted.

### Benchmark statement

`benchmark` now accepts `returns:` to declare a temporary `list<float>` containing one duration per execution, in milliseconds and execution order (#329). The variable remains available in the enclosing scope after the block, without predeclaration or casts. `console: false` suppresses the summary while retaining timing and result collection; output produced inside the block is unaffected. By default, the block runs once and the console summary is unchanged. `repeat:` must be positive; zero and negative values raise a runtime error. Repetitions do not reset model state.

```gaml
benchmark "List construction" repeat: 5 returns: durations console: false {
    list<int> values <- [1, 2, 3];
}
float first_duration <- durations[0];
write "Average duration: " + mean(durations) + " ms";
```

This is separate from experiment-wide profiling via `experiment ... benchmark: true`. See the [Benchmarking recipe](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Recipes/System/Benchmarking.gaml).

## Data, spatial operations and statistics

### GeoPackage, raster and file interoperability

Models can now read vector layers directly from GeoPackage files, avoiding the need to convert each layer to a separate file before import. Improvements to existing file readers and writers also extend the range of usable datasets and reduce the cost of loading large rasters.

- The new GeoPackage extension reads `.gpkg` feature layers with `geopackage_file(path)` or `geopackage_file(path, layer_name)`. Without a layer name it selects the first feature layer; unknown layers and files without feature layers produce explicit errors. Navigator metadata includes layer information, feature count, CRS and extent; bundled examples demonstrate layer selection. GeoPackage support covers vector feature layers.
- OSM PBF import works with modern protobuf dependencies through a reader handling dense nodes, ways, relations, bounds and raw/zlib blobs. Relation members retain relation tags and `osm_relation_id`; multipolygon-hole subtraction preserves valid working geometry.
- Large GeoTIFFs are read in tiles with progress feedback. CRS-key handling and multiband mesh colors are corrected. Large raster meshes use reduced display detail and reusable buffers; oversized agent grids are rejected before allocation with memory guidance, rather than attempting an allocation that cannot fit. This does not remove the memory cost of creating millions of agents; use fields when individual cell agents are unnecessary.
- ASC import accepts whitespace-separated headers, optional NODATA values and independent `DX` / `DY` spacing. Cell-center coordinates and bounds are corrected, cached contents are cleared on invalidation, and parse failures identify the file and line.
- Shapefile features remain available after their datastore is disposed, including when memory mapping is disabled. Read failures include contextual GAML errors.
- CSV import strips byte-order marks, handles empty input and preserves the first data row when headers are explicitly disabled, without overriding an explicit content type. JSON output preserves full floating-point precision; malformed JSON reports a GAML error, and serializer thread-local state is cleared after use.
- File paths are cached per experiment, CSV-to-matrix parsing is corrected, and saving an empty string no longer fails with an out-of-bounds exception.
- File-extension dispatch is case-insensitive at runtime. `save` checks actual disk existence when buffering is disabled, avoiding incorrect header/overwrite decisions based on pending buffered writes.
- Saving `nil` writes nothing. GIS saving validates attribute names and reports nonexistent agent attributes; MySQL geometry construction uses `ST_GeomFromText`.
- JSON object members convert to actual GAML values, and JSON writing correctly separates members, including empty typed objects. Binary persistence supports spatial graph structure/ weights, spatial paths and mailbox messages through the current serializer adapters; this does **not** restore compatibility with FST-produced files.
- The database skill is now named **`sql`**, replacing `SQLSKILL`; MySQL, SQLite and PostGIS examples use the new spelling.

- Raster export to TIF/ASC uses GeoTools, and GeoTIFF saving accepts the new `no_data:` option. Projection factories initialize asynchronously to reduce model-loading delays.

### XML files: structured contents and saving

`xml_file` now reads XML documents into nested GAML maps instead of a map of raw file lines (#472). The file's `contents` represents the root element as a `map<string, unknown>` with four keys: `name` (tag name), `attributes` (`map<string, string>`), `text` (trimmed direct text) and `children` (an ordered list of element maps). Repeated child tags remain separate elements. The file's `attributes` returns the names of the root element's XML attributes.

The new `xml_file(path, root_map)` constructor supports creating or modifying XML documents; `save xml_file(path, root_map);` writes the structure as UTF-8 XML. The representation omits comments and processing instructions, trims surrounding text whitespace, and does not preserve mixed text/element ordering. Reading rejects DTDs and external entities.

The library includes [XML File Import](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Data/Data%20Importation/models/XML%20File%20Import.gaml), with an XML ecosystem configuration, and [Save to XML](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Data/Data%20Exportation/models/Save%20to%20XML.gaml), which saves agent data and reads it back.

### RDS files: import and export R serialized data

GAMA can now exchange data directly with R through **RDS serialization version 2**. The new `gama.extension.rds` extension is included in the standard desktop and headless distributions. It works independently of the statistics extension and needs no installed R runtime.

Use `rds_file("data.rds")` to load an object and `save value to: "output.rds" format: "rds";` to export one. Supported values include typed vectors/lists, string-keyed maps, two-dimensional matrices and dataframes. Missing values are preserved as `nil`; factors are imported as labels. Agent collections can be exported as dataframe snapshots, including selected or computed attributes.

Input may be gzip-compressed or uncompressed; exports use gzip-compressed XDR version 2 and can be read with R's `readRDS`. **Version 3, R workspace files (`.RData`), other compression formats, and unsupported object types are rejected explicitly.** Export compatible input from R with `saveRDS(object, "data.rds", version = 2)`. Each save writes one object; appending is not supported, and conversion failures do not replace an existing destination.

The navigator identifies RDS files with a violet **R** document icon and displays serialization version and compression. Metadata inspection reads only the stream header, without deserializing the object or adding background computation. See the [RDS guide](RDSFiles) for conversion details and limitations, and the bundled [RDS Files examples](https://github.com/gama-platform/gama/tree/2026.12.1/gama.extension.rds/models/Data/RDS%20Files) for usage.

### Matrix computation and grid integration

GAML has gained numerical operations that previously required custom loops or per-cell calculations. Models involving cellular automata, raster data, diffusion or spatial neighborhood rules can now express more of their computation directly on matrices and fields.

- **New operators.** [`convolution`](OperatorsBC#convolution) (also [`convolve`](OperatorsBC#convolve)) applies a two-dimensional kernel, for example to count neighboring cells or compute a spatial filter. [`shift`](OperatorsSZ#shift) offsets a matrix in space, with optional wrapping at the edges. [`ifelse`](OperatorsIM#ifelse) selects values element by element from a matrix condition.
- **Extended operators.** Matrix expressions now support element-wise powers (`^`), comparisons with scalars that produce masks, and mathematical functions such as `abs`, `sin`, `cos` and `exp`. Arithmetic operators perform element-wise calculations. The dot operator (`.`) performs matrix multiplication.
- **Performance.** Matrix and field arithmetic and compatible diffusion computations use the Java Vector API to process several numeric values in a single CPU instruction. This greatly reduces the cost of large, dense numerical computations compared with writing the equivalent operations as GAML loops over individual cells. Existing compatible matrix operations also benefit automatically. Gains depend on the workload, matrix size and hardware.
- **New grid access syntax.** `cell[attribute]` reads a grid species attribute as a typed spatial matrix. `cell[attribute] <- values;` writes a matrix back with checked dimensions and normal attribute setter behavior. Float snapshots can be cast to fields without a conversion copy. The same syntax works on ordinary species: `animal[energy]` returns a typed list in population order, and `animal[energy] <- values;` assigns one value per agent after checking the list length. Inherited attributes and typed species aliases are supported.
- **Changes requiring migration.** `cell collect expression` now returns a spatial matrix instead of a flat list. Use `list(cell) collect each.attribute` when a list is required. Lists of cells and filtered grids still produce lists. The old string-based `matrix_with(grid, "attribute")` and `set_values` operators have been removed. Use the bracket syntax for grid attributes. `{columns, rows} matrix_with expression` remains available.

The [Life Using Matrices model](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Demos/Life/Life%20Using%20Matrices.gaml) demonstrates a whole-grid update: it reads the current cell states, counts neighbors with one convolution, applies Conway's rules with matrix comparisons and `ifelse`, then writes the next generation back to the grid. The [matrix benchmark](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Recipes/Benchmarks/models/Matrix%20Computation.gaml) exercises dense matrix operations at different sizes.

### Random draws and statistical correctness

New statistical operators give modelers more ways to compare simulation outputs and assess the number of replications required. Several sampling methods have also been corrected.

**New random and statistical operators**

- `boltzmann_distribution(scores)` converts a map of scores to selection probabilities proportional to `exp(score / temperature)`. `boltzmann_choice(scores)` draws one key with those probabilities, using the simulation's random generator. This makes it possible to implement probabilistic choices that favor higher-scoring alternatives. Both accept an optional temperature (default `1.0`); lower temperatures favor high scores more strongly, while higher temperatures make selection more uniform. Scores must be finite (negative values are allowed) and the temperature finite and strictly positive. For example, `boltzmann_distribution(["a"::2, "b"::0], 2.0)` gives probabilities of approximately `0.731` and `0.269`. Both return `nil` for nil input; an empty map yields an empty distribution or a nil choice. See the [operator definitions](https://github.com/gama-platform/gama/blob/2026.12.1/gama.core/src/gama/gaml/operators/Random.java).
- [`anova`](OperatorsAA#anova) compares the means of groups of observations (one-way ANOVA), and [`multi_anova`](OperatorsIM#multi_anova) tests the effects and interaction of two factors. [`spearman_correlation`](OperatorsSZ#spearman_correlation) measures rank correlation. [`hsic`](OperatorsDH#hsic) and [`hsic_p_value`](OperatorsDH#hsic_p_value) measure statistical dependence, including nonlinear relationships, and test its significance using permutations.
- [`rolling_vc`](OperatorsNR#rolling_vc) and [`rolling_se`](OperatorsNR#rolling_se) show how the coefficient of variation and standard error evolve as observations accumulate. [`power_test`](OperatorsNR#power_test) estimates the number of observations required for a specified statistical power and effect size. These operators help assess whether enough replications have been run.
- The new [`stochanalysis`](OperatorsSZ#stochanalysis) operator analyzes stochasticity using existing CSV files, column maps or matrices.
- The new [`glm`](OperatorsDH#glm) entry point fits a regression model using ordinary least squares. Regression results also expose coefficient standard errors and p-values. Arbitrary GLM families and link functions are unsupported by this implementation.

**Extended and corrected operations**

- The sensitivity analysis operators `morrisAnalysis` and `sobolAnalysis` have been renamed to [`morris_analysis`](OperatorsIM#morris_analysis) and [`sobol_analysis`](OperatorsSZ#sobol_analysis). They also accept column maps and matrices in addition to CSV files, so saved or in-memory exploration results can be analyzed directly. Update existing calls to use the new names.

- New opt-in overloads `rnd(max, true)` and `rnd(min, max, true)` draw integers directly with inclusive bounds. Existing `rnd` forms retain their legacy seeded sequences, while the new forms produce different sequences. Assigning `rng_usage` now restores an absolute raw-draw position by resetting and advancing the RNG. This restores the raw stream only; cached Gaussian values and the threaded generator cannot be restored this way.
- Latin-hypercube sampling produces the requested number of samples and uses ESE-inspired maximin optimization to spread points through the parameter space. `outer_iter` (default 50) and `inner_iter` (default 100) configure optimization effort. Existing designs may differ with the same seed. Sobol, Morris and stochasticity analyses also have corrected sampling and reporting.
- `binomial(n, 1)` now terminates immediately; weighted `rnd_choice` accepts integer as well as float weights. Hierarchical spatial clustering retains nested merges and updates distances correctly.
- **Faster sampling.** When `sample` draws a large number of elements without replacement, with or without weights, it now uses an indexed tree instead of repeatedly removing elements from lists. This reduces the cost from repeated linear scans or shifts to an initial linear pass and logarithmic work per draw. Negative weights raise a GAML error.
- Stepped `rnd` validates finite, nonzero steps and their direction, including descending and equal-bound cases. `exp_rnd` and `exp_density` require a finite, positive scale (the mean).
- The existing Pearson `correlation` operator now uses consistent covariance and standard-deviation formulas, keeping results within `[-1, 1]`. HSIC p-values are bounded, and interrupted tests raise an error instead of returning incomplete results.
- Statistical operators report GAML errors for malformed `kmeans` points, invalid probabilities or samples in `power_test`, out-of-range `quantile` probabilities, impossible `split_in` bin counts and missing or undersized `t_test` samples. `split_in` also honors its strict/non-strict boundary argument.

### Geometry and spatial operations

Spatial operations now support three-dimensional neighborhoods more consistently, with new geometry transformations and corrections to existing grid and graph operations.

- Worlds with depth use an octree for three-dimensional spatial indexing, allowing spatial searches to account for elevation. Flat worlds retain a quadtree. Envelope operations distinguish projected and full-3D intersections, while point math treats missing Z coordinates as zero for valid 2D operations. Generated 3D arcs interpolate elevation, and quaternion axis/angle extraction and application are corrected.
- The existing image-flip operators `horizontal_flip` and `vertical_flip` now also transform geometries. Matrix-based `transformed_by` and the new [`rotation_matrix`](OperatorsNR#rotation_matrix) and [`scale_matrix`](OperatorsSZ#scale_matrix) operators let models compose rotations, scaling and other transformations. `envelope(file, depth)` supports georeferenced 3D worlds. Geometry-envelope calculations use projected geometry consistently; the geometry `envelope` attribute is deprecated in favor of the operator.
- Invalid non-finite agent coordinates now raise errors instead of triggering unbounded spatial-index subdivision. Quadtree bounds checks use the 2D coordinates appropriately; `square` accepts negative sizes like `rectangle`, using their absolute size.
- Difficult triangulations retry after geometry cleanup and precision/tolerance adjustment. Network endpoint snapping edits actual coordinates, and `split_lines(..., true)` retains attributes while using the normal splitting algorithm.
- Hex-grid lookup uses cell locations; combining diffusion operations avoids modifying the list being iterated. Graph edge-agent populations avoid node-only topologies and guard dead endpoints. Indexed Fruchterman-Reingold layout validates theta in `[0,1]`.
- Spatial indices expand beyond the original world bounds so queries find out-of-world agents. Non-point `at_distance` queries and path-finder end-segment selection are corrected.

### River flood simulation

GAMA now includes the `flooding` skill in its core. Models can simulate river flooding directly from a digital elevation model (DEM), river geometries and optional barriers, using either a specified river stage or a discharge time series supplied to `set_hydrograph`. Initialize the model with `initialize_flooding` and advance it with `flooding_step`. The engine computes flooding based on hydraulic connectivity and the speed of the advancing water front. Dykes block flooding until a breach is opened with `open_breach`, while buildings can act as impassable barriers.

The skill provides the water depth, maximum reached depth, arrival time and other spatial fields, together with indicators such as flooded area and flood volume. These values can drive evacuation, infrastructure exposure or other agent behaviors. The [Fast Bathtub Flood example](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Demos/Flood%20Simulation/models/Fast%20Bathtub%20Flood.gaml) demonstrates a Red River flood with scheduled dyke breaches and GIS data. The implementation is available in the standard GAMA installation, using `skills: [flooding]`. Models written for the former external spreading plugin need to adapt to the new skill's API.

### Physics and joints

The physical simulation engine can now model articulated assemblies, vehicles and other connected bodies through the new `joint` type and operators to create, inspect, update and destroy constraints. Both physics backends support hinge, slider, ball-and-socket and fixed joints using [`create_hinge_joint`](OperatorsBC#create_hinge_joint), [`create_hinge_joint_with_axis`](OperatorsBC#create_hinge_joint_with_axis), [`create_slider_joint`](OperatorsBC#create_slider_joint), [`create_slider_joint_with_axis`](OperatorsBC#create_slider_joint_with_axis), [`create_ball_and_socket_joint`](OperatorsBC#create_ball_and_socket_joint) and [`create_fixed_joint`](OperatorsBC#create_fixed_joint). Box2D also supports distance, rope and wheel constraints ([`create_distance_joint`](OperatorsBC#create_distance_joint), [`create_rope_joint`](OperatorsBC#create_rope_joint), [`create_wheel_joint`](OperatorsBC#create_wheel_joint)), while Bullet supports cone-twist joints ([`create_cone_twist_joint`](OperatorsBC#create_cone_twist_joint)). [`with_motor_speed`](OperatorsSZ#with_motor_speed) and [`with_max_motor_force`](OperatorsSZ#with_max_motor_force) change live motor settings, and [`destroy_joint`](OperatorsDH#destroy_joint) removes a constraint. Constraints are also removed before their bodies are removed or rebuilt. The operator reference gives backend-specific capabilities and units.

Box2D coordinate/orientation and engine-consistency fixes accompany articulated-arm, jointed-snake, wheel-car, cone-twist-tentacle and pedestrian-flow/evacuation examples.

### Pedestrian and driving skills

Pedestrian movement gains configurable deviations from a planned path, and the pedestrian, driving and physics algorithms include performance and correctness fixes.

- Pedestrian `walk` obstacle avoidance is corrected; the new `path_deviation` and `path_deviation_radius` settings add noise to followed paths ([`b29a87a7f`](https://github.com/gama-platform/gama/commit/b29a87a7f), PR #1161).
- Bullet tracks dynamic bodies and reuses temporary math objects; collision-detection bounds use min/max extents. Driving avoids redundant location updates and corrects headings near segment goals.

### Belief, desire and intention (BDI)

A new `thinking_capacity` attribute lets agents using `simple_bdi` or `parallel_bdi` control how many thoughts are retained (default 5, newest first). Zero clears and disables automatic history; negative values raise an error. Reducing the capacity discards the oldest entries.

Mental-state operations, `rule`, `coping`, `law` and emotion calculations now share implementation code while preserving the order of effects, custom modality names and existing numerical behavior. The documentation clarifies intensity, decay and accepted ranges. The decay coefficient remains `0.00028`.

## Simulation and experiment execution

### Experiment and simulation ownership

The roles of the experiment agent and its simulation agents have been separated more strictly, particularly when an experiment controls several simulations or imported models. Experiment code must now select its target simulation explicitly for creation and population access. Direct population operations on model species in experiment context are compilation errors, while dynamic accesses are checked at runtime. Imported co-model experiments remain valid creation targets. Use `actions_context: simulation` for experiment-declared actions that should execute in the current simulation context.

Parameters and experiment `user_command` select their owner with `of: simulation` (default) or `of: experiment`. Simulation-owned commands act on one simulation. Experiment `until:` and `record:` and optimization `minimize:`/`maximize:` compile in model context and evaluate in a simulation. Exploration `outputs:` names simulation attributes, while method configuration and optimization initialization use experiment scope.

In batch `init`, simulation globals may be unavailable because the first simulation is created during exploration. Use fixed parameters or move per-simulation setup to `global init`. See [ExperimentAgent](ExperimentAgent#experiment-and-simulation-contexts) and the [migration examples](Migrating-from-2025-06#experiment-and-simulation-ownership).

### Experiment execution controls and pause-state migration

Models can now control the execution of an experiment directly from GAML. Experiment agents expose the new actions `play`, `pause`, `step_once`, `step_back`, `synchronize`, `desynchronize` and `reload`. Execution commands target the receiving experiment's controller and all its scheduled simulations, using the existing GUI/server execution paths. Stepping, rewinding and reload requests are deferred to the current experiment-cycle boundary and processed asynchronously. Rewinding requires recording (`record: true`) and an available recorder. Reload replaces the experiment and simulation agents; reacquire references afterwards. `die` remains the experiment-close action; it does not quit GAMA. Non-interactive headless controllers reject unsupported execution controls with a runtime error. Display synchronization remains platform-wide.

Read-only `experiment.status` uses the server status query (`RUNNING`, `PAUSED`, `NONE`). `experiment.is_paused` is equivalent to `status = "PAUSED"`; `experiment.is_synchronized` reports the shared rendering synchronization flag. Read-only `simulation.is_on_user_hold` reports only the simulation's user-interaction hold, independently of the controller pause state. A held user panel can coexist with `RUNNING`; `play` does not release that hold.

**Migration:** simulation/model-species `pause` and `resume` are deprecated delegates, retaining their `nil` return. Replace them with `ask experiment { do pause(); }` and `ask experiment { do play(); }`. Simulation `paused` is deprecated and now read-only; its combined getter remains available. Read `experiment.is_paused` for scheduler pause, `simulation.is_on_user_hold` for user hold, or their logical OR for the combined state with an active controller. The former `paused` setter did nothing; assignments now fail validation. Replace assignments intended to pause/resume execution with experiment actions, not assignments to the new read-only flags. See the [experiment-agent guide](ExperimentAgent) for all controls, existing maintenance actions, limitations and examples.

### Simulation concurrency defaults

The global preference for parallel simulation scheduling has been removed. Experiments without a `parallel:` facet use the configured thread count (four by default), except headless non-batch experiments, which remain sequential. Set `parallel: false` to step simulations sequentially, `parallel: true` to use the configured thread count, or `parallel: n` to cap the number of concurrent simulations. Each simulation still has its own thread regardless of the scheduling limit. Existing models and scripts that relied on `gama.pref_parallel_simulations` must use the experiment facet instead.

Batch experiments now default to grouping simulations from different parameter sets in both GUI and headless modes. Use `group_parameter_sets: false` to process one parameter set at a time. This choice changes when experiment behaviors and outputs are stepped and can affect optimization behavior; it does not set the concurrency limit. The former `gama.pref_parallel_simulations_all` preference has been removed. GUI batches that relied on its default of `false` should use `group_parameter_sets: false` to preserve their evaluation strategy.

### Batch exploration and simulation lifecycle

Batch experiments provide more control over the parameters being explored, the output data being collected and the lifecycle of the simulations. Models can keep selected parameters fixed while varying others, and failures during an exploration are reported without leaving the batch waiting indefinitely.

- Batch parameters support the new constant facet `explore: false` to exclude an attribute from automatic exploration while using its `init:` value for each simulation, without showing it in the batch experiment's UI parameters. This also fixes a boolean value without an `among:` list. `explore: true` explicitly requests exploration and requires `among:` or both `min:` and `max:`, except for booleans. Omitting the facet preserves existing inference. Explicit `method exploration with:` and `from:` plans can still override the initial value.
- **Migration:** experiment code can no longer access model globals implicitly. In a batch experiment's `init`, qualifying them with `simulation.` is not a general replacement: the first simulation is not automatically created until exploration, and direct references now produce a warning. Use a fixed parameter for initial values, or move per-simulation setup into `global init` as appropriate. See [batch initialization migration](Migrating-from-2025-06#case-1-reading-or-initializing-simulation-globals-from-experiment-init-reflexes-attributes) (#1350).
- Batch experiments resolve a default exploration when no method is declared. Default float sweeps include the minimum and booleans can be explored without artificial bounds. Exploration plans accept variable references for outputs and explicit parameter sets.
- Exploration panels report the plan and estimated sample count, handle strings and honor `among:` choices. CSV plans resolve relative to the model; omitted output paths default to `<experiment>_results.csv`. `results:` controls the raw-results path and `outputs:` selects tracked variables; simulation time can be captured as an output.
- Simulation initialization, stepping, recording and restoration run through dedicated per-simulation execution threads. Execution scopes isolate invocation arguments, callers, topology overrides and parallel tasks, preventing scope leaks and cross-simulation races. The `thread` skill uses virtual threads.
- Batch simulations run autonomously, honor their own `until` conditions, and are collected and replaced as they finish. Runner threads terminate, status/reload handling is corrected, and simulations that die during initialization or execution no longer leave the batch waiting forever. Failed explicit explorations report their runtime error and terminate the failed run.
- `using` restores the previous topology override rather than pinning an agent's topology into subsequent operations. Model-level `schedules:` / `frequency:` declarations survive compilation instead of being lost during built-in species handling.
- Restoring a recorded simulation retains the restored snapshot in history, so subsequent backward navigation does not skip it.
- Excessive nested action calls report a GAML stack-overflow error while retaining the original cause for diagnostics, rather than exposing only an unhandled Java `StackOverflowError`.
- Experiment-parameter initialization now rejects action calls with an explanation: defaults are evaluated before a simulation exists. Use a simulation-independent expression or an experiment-level parameter declaration. Imports retain declaration order.
- Experiment agents expose `is_gui`. Co-modeling repairs aliased-model type resolution and experiment/simulation population lookup; updated examples use standalone experiment adapters instead of requiring coupling-specific experiments in base models.
- Co-model creation arguments can initialize a child experiment's attributes and model globals before its simulation initialization. The experiment UI can also select nested experiments and simulations in co-models.

### Scheduling and spatial-index synchronization

The spatial index is synchronized automatically where a simulation can execute concurrent code, including interactive displays and inspectors, event layers, parallel species/grid scheduling, parallel `ask` and the `thread` skill. Nonconstant `parallel:` expressions enable protection even when initially false. Sequential headless simulations without displays retain the unsynchronized path. Independent parallel batch simulations alone do not require index synchronization. The obsolete `gama.pref_synchronize_quadtree` preference has been removed. Index synchronization protects index operations and can reduce throughput; shared agent state still requires careful handling.

Default reflex-architecture populations with no reflexes, variable updates, step override or micro-species skip automatic scheduling. Explicit actions and steps remain available. Custom populations and architectures, mirror species and explicit scheduling facets retain normal scheduling. Standard agents use cheaper attribute and population lookups while preserving explicit nil, defaults and variable checks.

### Spatial routing and simulation performance

Models that repeatedly locate nearby agents, move along networks or recalculate routes can perform more of this work without scanning all candidates or rebuilding unchanged routing data. Most of these performance improvements are automatic.

- Quadtree and octree nearest-neighbor queries traverse closest partitions first. Distance searches use tighter envelopes; point movement within a leaf updates the current entry and spatial keys can be reused during insertions and splits. Distances retain their previous 2D/3D semantics. Equal-distance candidates remain randomly chosen, but the order or number of draws can change seeded runs.
- Routing between locations on networks of edge agents now uses spatial indices to find nearby endpoints, reducing the cost of repeated path queries on large networks. All equally near edges are still considered. Only the winning route is converted into oriented and trimmed path geometry. Mixed/geometry-edge graphs and the experimental location-based distance setting retain exhaustive lookup. Routing candidate queries consume no random draws.
- Graph movement indexes edges lazily and reuses destination projections, road lengths and final-edge information. Dynamic weights, intersection choices and returned paths retain their behavior. Batch weight updates skip unchanged values and invalidate route calculations only once. Route caches share suffix storage while keeping returned routes independently mutable.
- Graph operations benefit from indexed vertex lookup and a binary heap for A* pathfinding. Floyd–Warshall skips unreachable intermediate paths, and repeated path computations reuse cached indices. These changes reduce routing overhead, particularly on large graphs.
- Population storage uses indexed agent slots and caches snapshots of living agents, reducing overhead when creating or removing agents and iterating over populations. List and map creation and matrix arithmetic also avoid unnecessary allocations or copies.
- Repeated container types reuse type descriptions. Two-argument numeric `min`/`max` compare operands directly (two ints return int; mixed/float return float). Generated unary/binary operator invocation avoids argument arrays. Runtime action arguments preserve their object identity without hashing complete container values. Population size and emptiness queries avoid allocating filtered lists.

### Simulation recording and binary saves

Recording and restoration of simulations now support more model data types. The binary serializer has changed, which also affects saved simulations and serialized objects produced with earlier GAMA versions. Apache Fory is supplied and exported by `gama.dependencies` so generated serializers can access it. This lets generated serializers access Fory from model bundles, fixing record-experiment failures involving image files, OBJ files and grids while retaining JIT compilation.

Fory is the sole binary serializer. The embedded FST implementation, backend-selection preference (`pref_binary_serializer`) and `gama.binary.serializer` system property have been removed. Binary saves produced with FST are not supported; regenerate saved simulations and serialized objects with GAMA 2026. There is no legacy reader or automatic conversion.

### System commands and process cleanup

The new built-in `context` class and `command(string, context)` overload let GAML models reuse a shell context across successive system commands, preserving the working directory and environment variables. Contexts expose command/output history, the latest result and exit status, an assignable directory, and `close()`. Unlike the string-returning command overloads, a nonzero exit status is available for inspection rather than automatically raising an error. See the [migration guide](Migrating-from-2025-06#new-features-that-need-no-migration).

Agent-owned command processes and subprocesses are terminated when their owner is disposed, including managed background commands.

### Parameters: display units (`unit:` facet)

The `unit:` facet of `parameter` (#197) now controls how numeric values are displayed in the parameters view. It affects display only: stored values, `min:`, `max:` and `step:` are unchanged.

| GAML | Display |
|---|---|
| `parameter "Duration" var: d min: 1#h max: 10#h unit: #h;` | `9000.0` (s) is shown as `2.5 h` |
| `parameter "Speed" var: v unit: #km/#h;` | `10.0` (m/s) is shown as `36 km/h` |
| `parameter "Density" var: dens min: 0.0 max: 1.0 unit: #percent;` | `0.7` is shown as `70 %` |
| `parameter "Speed" var: v unit: "#km/#h";` | Same conversion: the string is a numeric expression |
| `parameter "Flood speed" var: f unit: "m/min";` | Label only, no conversion |
| `parameter "Opening hour" var: h min: 6 max: 12 unit: "h";` | Int parameters accept labels only |

- Numeric units (constants, compound expressions or strings that compile to them) convert float values; the label is taken from the expression as written (`#km/#h` is shown as `km/h`, `#percent` as `%`). Use `#percent` for fractions in [0,1], and the label `"%"` for values that are already percentages.
- Sliders show the converted value and its unit; float and int text editors keep the stored value editable and show the conversion (`= 36 km/h`) or the label, in gray, beside it.
- Slider values and unit annotations are left-aligned in a fixed column, so editors no longer shift while a slider is moved, and adding a unit no longer changes the displayed precision.
- Non-constant numeric units, non-positive factors and numeric units on non-float parameters are rejected at compilation. Calendar-dependent units (`#month`, `#year`) are not supported.
- Library models now use units where relevant (Road Traffic, Moussaid, Incremental Model, SIR, Schelling, Sugarscape, Clock, Life, Ants, Boids, City Escape, Vote, etc.), and the **Declaration of Parameters** recipe illustrates each form.

### Parameters, monitors and launch controls

The experiment interface can now save an editable parameter preset as a model and provides more reliable feedback and cancellation while an experiment is starting.

- Experiments that close themselves with `do die()` during initialization no longer access disposed outputs or leave the launching overlay visible.
- The Parameters view can create a standalone model with a GUI experiment importing and inheriting the current model experiment, using editable parameter values as defaults without modifying the original model (#793).
- Numeric parameter editors hide increment/decrement buttons with `among:`, accept inclusive bounds and handle nil initial values. Monitors appear in the Parameters view when enabled, and the Synchronize button reflects the state after reload.
- The launching overlay avoids duplicate messages, remains above native OpenGL canvases, coordinates toolbar/perspective transitions and exits cleanly on startup failure. It also provides cancellation, model/experiment identification and scrollable startup output; display views are opened and laid out as a batch to reduce flashing.
- Simulation-speed sliders use normalized positions; a failed list-editor parse preserves the original value rather than replacing it with an empty list.

### Platform-agent operations

The unique `gama` platform agent now exposes actions to inspect, update and reset platform preferences (`preferences`, `set_preference`, `reset_preference`), open an experiment (`open`), execute tests (`run_tests`), validate workspace models or GAML snippets (`validate_workspace`, `validate_code`), and open playable models (`play_package`). Opening an experiment asks before replacing an active one by default; `confirm: false` is available for intentional scripted chains. Preference changes are temporary by default and restore on experiment close; `persist: true` keeps the updated value in the preference store. Model and test operations accept file paths or workspace-relative paths; GUI experiment opening and `.gamx` playback require the workbench. See the [platform-agent guide](PlatformAgent) for examples and limitations.

## Displays, charts and user interaction

### Explicit display-layer coordinates

Layer placement is now explicit: `coordinates: #world` uses model units and follows the camera; `coordinates: #screen` attaches the frame to the viewport and uses logical pixels, with values strictly below 1 interpreted as fractions. Negative screen positions count from the opposite edge, and omitting `size:` fills the reference extent. Overlays and charts default to screen placement; graphics and spatial layers default to world placement. For `graphics` and `overlay`, `referential:` can independently select the coordinate system of the drawings: world contents use model units, while screen contents use the layer frame. Screen overlays fit world drawings uniformly; screen graphics fit them independently on each axis. Overflow is not clipped.

The former hybrid interpretation is not inferred automatically. In particular `{1,1}` is now one pixel by one pixel, not the full viewport, and layer-frame backgrounds default to transparent. Use omitted `size:` for a full-frame layer and specify an explicit background when needed. Review old fractional spatial placements and overlay geometry during migration. The [coordinate guide](DisplayCoordinates) covers defaults, units, referentials, examples and migration.

### Display viewport dimensions and mouse-coordinate aliases

`#display_width` and `#display_height` now always return the visible viewport dimensions in logical pixels, independent of zoom and layer referential. In graphical scopes, including `event` callbacks, they use the originating display; outside graphics they use the frontmost display, or return `0` if none exists. They no longer return the zoomed world's pixel extent in world contexts and never denote overlay-local size. `#px` remains contextual: one logical pixel in screen contexts, a pixel-to-model-unit conversion in world contexts.

`#mouse_location_in_world` joins `#user_location` and `#user_location_in_world` as a world-coordinate synonym. `#mouse_location_in_display` is a synonym of `#user_location_in_display`, measured from the viewport's top-left in logical pixels. The old `#mouse_world_location` and `#mouse_screen_location` names remain compatibility aliases. All aliases retain the originating mouse-event snapshot behavior. Both OpenGL backends convert native mouse-event pixels to logical viewport pixels using the actual native surface scale, fixing undersized overlay hit areas on HiDPI displays. Camera picking retains physical pixels. World-layer layout uses non-negative fitted viewport dimensions scaled by zoom instead of a camera-projected point, preventing valid layer sizes from becoming negative during camera movement. Camera-matrix reads used for projected world coordinates are synchronized with updates in both OpenGL backends.

**Migration:** review dimension expressions that relied on zoom-dependent world extents. Use viewport mouse coordinates with viewport dimensions, and world mouse coordinates with world geometry; point arithmetic does not convert between referentials. Multiplying viewport dimensions by `#zoom` is not a general replacement for the former extent because aspect-ratio fitting and projection also affect it. See the [migration reference](Migrating-from-2025-06#display-dimensions-and-mouse-coordinates) and [display-coordinate guide](DisplayCoordinates).

### Persistent output presentation locals

GAML now supports persistent local variables in `output` blocks. A model can keep presentation values such as fonts, colors and positions alongside the visualizations that use them, without having to declare them as simulation or experiment attributes. They are available to child displays, layers, monitors and callbacks, and can be bound to overlay controls. Declarations belong to the enclosing output rather than the `display` body. `update:` and `function:` attribute semantics do not apply to these locals.

An output with omitted `of:` or `of: simulation` initializes independent storage per simulation. `of: experiment` (or legacy `permanent`) initializes storage once per experiment. Values remain live across refreshes and reopening, and experiment output locals initialize after experiment attributes but before `init`. Remote callbacks retain their lexical bindings while `self` is the target. Inherited experiment declarations are rebound to child storage; a child declaration with the same name overrides the inherited declaration. Display inheritance copies facets and layers with their original lexical bindings.

Keep parameter targets and controller/model state as agent attributes. Move presentation-only values into output locals, or qualify experiment attributes explicitly from simulation outputs. See [migration examples](Migrating-from-2025-06#presentation-variables-in-experiments-migrate-to-output-locals).

### Overlay UI controls and adaptive text

Display overlays can now contain interactive model controls directly in GAML. The new `ui_button`, `ui_switch`, `ui_radio` and `ui_slider` statements are supported across Java2D, OpenGL and OpenGL4. `var:` binds a writable model value; `value:` is read-only and requires a change handler. Buttons can be momentary or boolean toggles, radios clear other selections in their overlay group, and sliders support bounds, steps and optional continuous updates. Handlers run in the enclosing output's context. Controls are pointer-only in this release.

Control labels default to `#adaptive`, which chooses black or white using the rendered background; ordinary `draw` text can opt in with `color: #adaptive`. Adaptive controls share a bounded scene readback per overlay; ordinary adaptive text samples the scene per string, which can be costly in OpenGL for many labels. Prefer explicit colors for high-volume ordinary text. See the [control and coordinate guide](DisplayCoordinates#overlay-ui-controls).

### Static layer visibility

In both OpenGL backends, `refresh: false` layers can be hidden and shown without losing their static behavior. A layer is built when first visible and rebuilt once when shown again after being hidden, using the current model state; it remains cached between those transitions. See the [display-layer guide](DisplayCoordinates#static-layers-and-visibility) for an example and details.

Both OpenGL backends now wait for a visible, initialized viewport before building the first scene, rather than rebuilding all static layers immediately afterward. Random expressions in static aspects are therefore not re-evaluated by that startup redraw.

### Snapshots and asynchronous image saving

Display snapshots and image saves are faster (#740). The saved expression is evaluated only once, PNG files use fast lossless compression, OpenGL pixel readback and conversion are cheaper, and Java2D snapshots wait for the paint notification instead of polling.

`save` accepts a new `async` facet (`false` by default) for image values, including snapshots. With `async: true`, the image is still computed and copied synchronously, but encoding and writing run on a background thread, so the simulation can continue during disk I/O:

```gaml
reflex capture {
	save snapshot("my_display") to: "frames/frame_" + string(cycle) + ".png" format: "png" async: true;
}
```

- Files are written in the order of the `save` statements, by a single background writer.
- At most two images wait in the queue. If disk writing cannot keep up, the next asynchronous `save` waits, which bounds memory use.
- When the statement returns, the file may not exist yet. Do not read it back immediately after an asynchronous save.
- Write errors are reported to the runtime when they occur, not by the `save` statement itself.
- `async: true` requires a `to:` destination and an image value. Fields, grids and other file formats raise an error rather than being saved synchronously.

GUI snapshots remain more expensive than headless ones. In headless mode every display is rendered offscreen as an `image` display, at 500×500 pixels by default. In the GUI, a snapshot waits for the on-screen display to render and then reads pixels back at native, possibly high-DPI, resolution. To reduce this cost, request a smaller image with `snapshot(agent, "my_display", {width, height})` and save it with `async: true`.

### OpenGL and OpenGL4 rendering

GAMA adds a second 3D renderer, `opengl4`, based on the modern OpenGL 4.1 core profile. It is an alternative to the existing `opengl` renderer. Repeated objects, large grids and map layers can be drawn using fewer graphics commands and fewer geometry uploads. Existing OpenGL also benefits from improvements to caching and display handling. OpenGL4 supports directional, point and spot lights with attenuation, two-sided ambient/diffuse lighting and up to eight active diffuse lights. Textured draws follow the same blending as legacy OpenGL. The default light intensity is now 180 (previously 160), and both renderers constrain the effective `z_near` to at least `z_far / 100000` to preserve depth precision.

- OpenGL4 reuses GPU buffers for primitive shapes, polygon tessellation, extrusions, text and OBJ models. Compatible opaque maps and lines use batched drawing; compatible opaque, untextured sphere/point layers use instanced drawing. Changing geometry, texture mapping or mesh data invalidates retained buffers. Colors, transforms, lighting and picking remain dynamic. Large refreshed layers use bounded streaming buffers rather than repeatedly retaining individual geometry. These optimizations are automatic.
- Raster uploads reuse packed ARGB data and texture allocations. Mipmaps are regenerated after content changes, and fixes prevent incomplete textures or black charts. Text contour normalization fixes hole and edge artifacts in fonts. The renderer avoids unconditional GPU completion waits between frames, and lighting runs per vertex, as in legacy OpenGL.
- OBJ parsing uses vertex bounds, retains one polygon per face, accepts negative indices and handles concurrent requests from several displays. Both renderers batch compatible faces while preserving material and face order. Legacy OpenGL also caches polygon tessellation and prepared text.
- Both renderers render on their animator threads and improve first-frame presentation, high-DPI and fullscreen transitions, native-window lifecycle, mouse depth queries and FPS-overlay shutdown. Empty 3D displays show their axes. OpenGL4 diagnostics report buffer uploads and draw counts; the **Log OpenGL rendering diagnostics** preference is off by default. Timings are CPU-side elapsed measurements.
- CPU-side display preparation reuses invariant primitive geometry, snapshots mutable drawing data for asynchronous rendering and avoids unnecessary geometry construction. Static layers, traces, dynamic facets and aspect side effects retain their semantics. See [display preparation and profiling](DisplayCoordinates#cpu-side-display-preparation).

### Map ordering in OpenGL

Both OpenGL backends now support **map ordering**, an opt-in rendering mode for flat maps and map-like environments where overlapping backgrounds, grids, roads, polygons, agents and labels should follow their existing drawing order. Instead of letting the depth buffer decide which coplanar fragments are visible, it composites world layers and drawings in traversal order: later fragments cover or blend over earlier ones. This provides a more reliable way to avoid z-fighting between overlapping map elements than small depth offsets alone.

Enable it per display with `map_order: true`, or enable **Displays > OpenGL Rendering Properties > In OpenGL, draw world layers in map order instead of using 3D depth**. The preference defaults to `false`; an explicit display facet overrides it. Java2D is unaffected. Selected library map displays have been updated to demonstrate the option.

Map ordering disables world depth testing and writes, including within individual drawings, so it is not a general solution for 3D scenes: elevated surfaces, meshes and overlapping faces may no longer appear in spatial depth order. Camera clipping still applies, screen layers keep their existing ordering, and picking has backend-specific limitations. Legacy orthographic OpenGL also now uses the same camera-depth direction as perspective and OpenGL4, so overlapping geometry in existing depth-based displays can look different even when map ordering is disabled.

**Migration:** existing displays do not opt in automatically. Add the facet to suitable displays or enable the preference; use `map_order: false` to retain depth-based rendering for a particular display when the preference is enabled. See [map-order migration](Migrating-from-2025-06#map-order-for-opengl-displays) and the [display-coordinate guide](DisplayCoordinates#map-ordering-in-opengl).

### Display responsiveness and corrections

Interactive Java2D displays should respond more smoothly during mouse movement, and models with synchronized displays are less prone to blocking when an event requests a refresh. Java2D coalesces render requests, paints directly on the AWT thread and acknowledges synchronized updates after painting, including hidden/closing displays. Mouse overlays refresh at most 30 times per second. Event actions that request refresh no longer block the AWT thread waiting for itself. The macOS desktop product disables Java2D's Metal pipeline to reduce mouse stutter.

- Java2D draws antialiased grid and mesh images using accelerated bilinear scaling when available. Fractional image sizes prevent tile gaps; trace matrices, static layer textures, grid colors and borders, camera orientation, mesh palettes, image texture updates and high-DPI canvas sizing are corrected. Skipped OpenGL refreshes are retried when paused.
- The **Lock scale** toolbar action preserves the view scale on resize in Java2D and both OpenGL backends. Fullscreen defaults to GAMA's monitor when unspecified. Mixed-DPI monitors, macOS fullscreen and Windows native embedding are handled consistently.
- Permanent outputs support `synchronized:` and `autosave:`. Rendering synchronization in one experiment no longer blocks independent experiments. Display menus show event layers, and `#camera_up`, `#camera_right` and `#mouse_click` extend display events and controls.

### Chart series, styling and rendering

Charts can now follow changing sets of agents or categories, create series dynamically and display several series with the same label. The release also introduces new chart styling options and reduces rendering work for large or unchanged time series.

**Changes to chart series**

- The body of a `chart` (its `data` and `datalist` statements and any `if`, `loop`… around them) is now re-evaluated at every step (#403). Series can appear conditionally, be created in loops, or get a new legend (which creates a new series). A series that is no longer declared is frozen (kept, but no longer updated) in charts showing a history of values (`series`, `xy`, `scatter`, `heatmap`) and removed in charts showing a snapshot (`pie`, `histogram`, `radar`, `box_whisker`). The other facets of `chart` keep their previous behaviour.
- Series are identified internally, independently of their legend (#785): several `data` statements can share the same legend, and pie labels, radar legends, histogram bar labels, tooltips and saved histories display legends rather than internal ids. Categories (`x_serie_labels`, `datalist` categories) are identified by position, so duplicated labels such as `["a", "b", "a"]` give three distinct categories.
- Histograms, radars and box-whisker charts keep their colors when the number of values of a `datalist` changes (#801).
- `y2_tick_values_visible` hides the tick values of the second y axis (#783).
- `include_init: false` skips the initial chart sample; the default remains `true`.

Manual regression models are available in `Tests/Chart Tests/models` (`Chart Varying Datalist Regression`, `Chart Duplicate Names Regression`, `Chart Dynamic Body Regression`).

**New chart configuration options**

- Chart legends support left/right/top/bottom placement, hidden (`none`) and anchored on-chart placement with a transparent background.
- Charts accept fixed `x_min`, `x_max`, `y_min` and `y_max` bounds and `legend_orientation`. `data` / `datalist` legends accept booleans, `nil`, strings or lists with blank entries; blank labels can be hidden. Histogram on-chart text respects its text color.
- **Default chart properties** preferences configure fonts, background/text/grid colors, gridlines, thickness, palette, pivot color, markers and series style. `pref_chart_continue_drawing` allows hidden charts or charts outside the Simulation perspective to continue updating; histogram series default to bars.

**Migration.** The interactive **Properties** dialog in a chart layer's display menu has been removed: its edits were overwritten by chart facets and default chart properties while the simulation ran. Configure charts with `chart` facets or **Displays > Default Chart Properties**; the **Save history...** entry is unchanged.

The chart facet `quality:` (0.1–2.0) overrides the **Chart raster scale** preference for an individual chart where the renderer uses a raster. The preference scales raster-backed charts relative to device resolution and is capped by image dimensions and memory limits. Native Java2D JFreeChart rendering draws directly to the target rather than applying this raster scale; recent Java2D work improves chart responsiveness and rendering quality through direct drawing and safer offscreen updates. Chart typography and logical layout are independent of raster scale. See the [chart resolution guide](DisplayCoordinates#chart-resolution-and-typography).

**Rendering performance.** Series, XY and scatter charts capture independent rendering snapshots under the live-data lock, then paint without holding that lock. Snapshots include interval datasets, axes, renderers, marker sizes, category labels and legends. Unchanged charts reuse their last completed image; data, style, image-size and antialiasing changes trigger a redraw. Every chart update and recorded/exported value is retained, and synchronized display acknowledgments are unchanged. Other chart types retain their existing live-data rendering lock.

Chart raster sizes use the magnitude of signed OpenGL layer dimensions, preventing negative image sizes when camera projection produces negative screen coordinates. Zero-size layers are not drawn, and chart-quality scaling keeps nonempty OpenGL chart images at least one pixel wide. Other layer positioning and scaling are unchanged.

### Display events and keyboard shortcuts

The `event` statement now supports **explicit keyboard combinations** in Java2D, OpenGL and OpenGL4 displays (#332). Models can bind several modifiers to a character or named key without replacing existing single-key events:

```gaml
event "ctrl+shift+a" { write "CTRL+SHIFT+A"; }
event "alt+arrow_up" { write "ALT+UP"; }
event #ctrl + "a" { write "CTRL+A"; }
event #cmd + "+" + #enter { write "Command/Windows+Enter"; }
```

Use `ctrl`, `shift`, `alt`, and `cmd`, followed by one character or a named keyboard key. Modifier order and capitalization do not matter, but the modifier set must match **exactly**: `ctrl+a` does not match `ctrl+shift+a`. Letters are case-insensitive inside combinations; declare `shift` explicitly. `space` names the space key, and `ctrl++` names CTRL with the plus character (add `shift` if producing `+` requires it on your keyboard). Modifier-only combinations, duplicate modifiers, unknown names and mouse-event combinations are rejected.

Existing `#ctrl`, `#cmd`, `#shift`, and `#alt` constants retain their string values and standalone-event behavior. They can also be concatenated directly: `#ctrl + "a"` and `#ctrl + #shift + "a"` are accepted compact spellings of `ctrl+a` and `ctrl+shift+a`. The explicit separator form, e.g. `#ctrl + "+a"`, is recommended for readability. `control` aliases `ctrl`; `command`, `meta`, `win`, and `windows` alias `cmd`. CMD means Command on macOS and Windows/Meta elsewhere; it is **not** a portable alias for CTRL.

Combinations fire on key press, including native auto-repeat, when the display has keyboard focus. Their blocks execute on the output's owner: the simulation by default, the experiment in `output of: experiment`. Legacy key events continue to be dispatched as before. Built-in camera, display and workbench shortcuts remain active rather than being overridden. Validation warns specifically about CTRL-based OpenGL events on Windows and known shortcut conflicts; OS or workbench interception can still prevent delivery.

See the runnable [Keyboard Combinations](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Recipes/User%20Interaction/models/Keyboard%20Combinations.gaml) recipe for string syntax, constant concatenation, multiple modifiers, named keys and unchanged single-key events.

An event layer can observe all keyboard presses or all supported mouse actions without declaring a separate layer for each one. For example, inside a display:

```gaml
event #key_listener {
    write "Key: " + #key_pressed;
}
event #mouse_listener {
    write #mouse_action + " / " + #mouse_button + " at " + #user_location;
}
```

`#key_pressed` is the character produced by the key, preserving case; the space bar produces a literal space (`" "`). Non-character keys use names such as `arrow_up`, `enter`, `backspace`, `ctrl` and `f1`. If a modifier produces a control character, the unmodified key is used when known. Unknown keys are reported as `key_<native code>`, whose code is platform-dependent. Modifiers can produce their own press events, and holding a key can trigger repeats.

`#mouse_action` is one of `#mouse_down`, `#mouse_up`, `#mouse_click`, `#mouse_move`, `#mouse_drag`, `#mouse_enter`, `#mouse_exit` or `#mouse_menu`. `#mouse_button` is `"left"`, `"middle"`, `"right"`, `"button_N"` for an additional button, or `"none"` when the event has no associated button. A drag reports the first pressed button known to the backend; click and menu detection depend on the platform. Within a mouse callback, `#user_location` and `#user_location_in_display` are snapshots from the display that received the event.

The three new input values are scoped to their corresponding callback, including nested `ask` blocks and called actions; outside it they are empty strings, not the last event. Store a value in a model variable to use it later. Blocks run on the output's owner (the simulation by default, the experiment in `output of: experiment`); use `experiment.` or `ask simulation` to cross that boundary. Listeners observe rather than consume input: existing event layers, display navigation, context menus and shortcuts remain active. Mouse wheel and key-release events are not included, and the operating system or workbench may intercept input before it reaches the display.

The [Keyboard Fireworks](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Recipes/User%20Interaction/models/Keyboard%20Fireworks.gaml) and [Mouse Garden](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Recipes/User%20Interaction/models/Mouse%20Garden.gaml) recipes demonstrate both listeners in Java2D and OpenGL displays.

In **both OpenGL and OpenGL4**, the camera modifier is now **CMD only on macOS**. Previously, both CTRL and CMD could activate modified camera navigation. macOS users who held CTRL while rotating or moving the camera must now hold **CMD** instead. CTRL is no longer a camera modifier and can be used for model-defined keyboard events without also activating that modifier's camera behavior.

**Windows and Linux keep CTRL as their camera modifier**; the Windows/Meta key does not substitute for it. The platform-specific selection applies to mouse and keyboard camera interaction and to the camera helper's display shortcuts. Unmodified navigation and SHIFT-based controls are unchanged. On macOS, **CTRL-click still opens the contextual menu**; this change does not override operating-system or workbench shortcuts.

Display callbacks run on the simulation thread between steps (on the experiment thread if no simulation exists). Mouse events retain their originating position. Pending callbacks are discarded if the display closes or the simulation dies or changes. Consecutive specific mouse-move and drag events can be coalesced to approximately 30 per second; button, keyboard and generic listener events retain individual delivery.

## Editor, workspace and model library

### Editing GAML

Editing large models can now be made more responsive by controlling validation, and completion understands the type of the object or agent being edited. The correction and navigation changes below apply to the GAML editor.

- The formatter supports the new grammar, and content assist proposes receiver-specific attributes and actions, groups overloads, and shows types and documentation. Hover works on uncompiled models. Reference search is accessible from editors and consoles, the console has a search field, and operator documentation displays parameter names and hides internal iterator arguments. Code minings, folding and template insertion have been corrected.
- The editor's options menu offers **Automatic validation** (enabled by default) and **Validate now**. Turning off automatic validation pauses semantic checks and documentation updates for the current file while preserving parsing and syntax coloring. A grey-circle icon marks the file; **Validate now** refreshes its diagnostics, and launching still compiles it. The setting is stored in the workspace.
- **Preferences > Editors > Edition** provides two delays (0–3000 ms, default 0) before rereading code/model updates and before checking errors. Each edit restarts the delay. **Validate now** bypasses both. Cancelled or failed validation no longer leaves stale launch controls or opens an interrupting error dialog.
- The Find/Replace toolbar action uses the same interface as Cmd/Ctrl-F. Edit-location history remains available. The outline uses grouped Attributes, Parameters, Actions, Behaviors, Aspects and Tests, with type and role icons shared with the navigator.

### Previous versions of models

The new **Previous versions** view lets users inspect, compare and restore saved model revisions without leaving GAMA. Open **Versions...** from the navigator or **Show versions** from the editor options. The view tracks the active workspace file, groups revisions by date and updates on saves. A revision can be opened as text, compared with the current file or used to replace it. Replacing asks for confirmation and preserves the overwritten contents in local history.

GAMA defaults to unlimited Eclipse local-history retention. Workspace preferences can restore age, version-count and size limits. History is local to the workspace and may increase disk usage.

### Model creation and navigation

The **New > GAML file** wizard has tabs for models and standalone experiments, with file-name-based identifier defaults. Standalone experiment files can use `.gaml` and support pragmas, while legacy `.experiment` files remain supported. GAML creation/editing wizards cover species, grids, classes, actions, reflexes, experiments, displays and layers with contextual validation and undo. The action wizard can extract selected statements into an action. Display layer edits preserve other source and comments.

**Show dependencies** opens a graph of saved model imports. Files can be opened from their cards, shared dependencies appear once and missing imports remain visible. Optional **Sync with editor** follows active files; enabling resource display shows literal file paths, without evaluating dynamically generated paths. See [navigator documentation](NavigatorReference#dependencies).

The navigator supports user group folders, **Title/Body** search (filename, tags or saved source), an **All/Models** filter, and optional modification dates/recent-first sorting. External files can be copied into a project or linked, with distinct link icons. Workspace recovery handles stale locks and resource metadata, library refresh reconciles duplicate generated tests, and **Clean and update workspace...** refreshes the tree. Empty top-level folders are hidden.

### File viewers and editors: CSV, JSON/GeoJSON, SVG and GML

Users can inspect and edit more data formats directly in the workspace, and opening large tables performs less work upfront.

- Large CSVs use a virtual, lazy-loading viewer. Spatial-file viewing supports QGIS `.qmd` styles, and external file changes invalidate cached metadata.
- A JSON/GeoJSON source editor provides syntax presentation, validation, outline and formatting. SVG files open in the image viewer with dimensions/metadata; GML files gain a GIS viewer and navigator metadata/associated-file support.

### Remote image loading

Models can use more web map image services, and remote image loading handles temporary network failures and response formats more reliably.

- Images downloaded from extensionless service URLs are decoded from their contents instead of assuming JPEG. Failed image loads abort drawing with a descriptive error rather than causing a secondary null-pointer exception.
- New keyless image-import examples use Esri's public map services: **Esri Image Import**, **Esri Image Import As Background Image** and **Esri Map Styles Import**. The Bing Maps, MapBox and MapQuest examples request their keys at startup and point to their Esri counterparts. **Azure Map Image Import** uses Azure Maps with a subscription key. HTTP download failures report the status and server response. Downloads of remote files retry with increasing delays for HTTP 429, 502, 503 and 504.
- The OSM/Images example uses the Geofabrik Guernsey and Jersey PBF extract when no local OSM file is available, avoiding a live Overpass query. It downloads Esri World Imagery, saves world and projection files, and draws vector overlays above the image. Failed OSM downloads warn and skip the OSM layers rather than aborting initialization, unless warnings are configured to stop execution. Only features entirely contained in the image's study-area bounding box are created and exported.

### Tests view and test execution

The **Tests** view uses a single test tree for experiments, tests and assertions. It shows a completed/total counter, the active model/test, failure details and source navigation, and provides problems-only filtering, severity sorting and report export. The legacy view and its selection preference are removed.

- **Stop tests** interrupts the active experiment, preserves completed results and marks the active test as interrupted. The default experiment timeout is 10 seconds (**Execution > Tests > Test experiment timeout**). A timeout interrupts the experiment and continues with the next one after it exits. Unexecuted tests and assertions are marked **not reached**. Executed tests with no assertions are marked **empty**.
- **Advanced > Tests > Run tests in a separate headless process** uses a reusable worker that can be terminated if a native or Java operator ignores cancellation. The timeout covers experiment initialization and execution. This mode requires saved local models; the default JVM mode can run the editor's compiled model.
- **Run the same tests again** repeats a prior run. **Run this test only** replaces a selected test result within its original report; **Run this test** executes the declaration under the editor caret. The view retains up to 20 run reports while open.
- Headless `-test` reports the complete test tree. Failed assertions show evaluated operands; warning assertions allow subsequent assertions to run. Test output can be routed to the normal console.

### Workbench and preferences

Desktop startup is faster because graphics, physics and parts of the navigator are initialized only when needed. The navigator menu **Show...** controls which top-level folders appear; User is always visible.

Runtime errors, including experiment launch failures (#286), remain visible as red text on the normal top-right status background until clicked, rather than being replaced by background activity or the idle timer. Click the error text to open its source location in the editor; hover to read the full error, or right-click to open an error-details dialog. If no source location is available, clicking opens the details instead. The dropdown arrow still opens status history, where errors also provide their full text on hover and link to the editor.

- The normal console is available in the Modeling perspective and can retain output across experiments with **Keep contents** (`pref_keep_console`, enabled by default); word wrapping can be changed directly in the view. Initialization errors survive partial-simulation cleanup and the Errors view remains available instead of closing with simulation views.
- The interactive console retains declared variables across commands and permits later reassignment. Assigning model variables works again, including through server expressions.
- Interactive-console history navigation preserves draft input and respects prompt/editing boundaries, with startup help and clearer errors.

Swiss, Warm Amber and Mineral add eight-color categorical palettes alongside the existing simulation/chart schemes, also available through [`vintage_colors(name)`](OperatorsSZ#vintage_colors) in GAML. Swiss becomes the default for unset simulation and chart preferences; default agents use muted blue and highlights burnt orange. Customized preferences and explicit model colors are preserved. Box2D's cream paper (`#f8f6f0`) is used by the splash and default simulation/chart backgrounds. Theme > UI offers an opt-in custom-background switch (off by default) and separate light/dark UI colors, all requiring restart. System mode restores the original Eclipse/SWT backgrounds.

The same families provide optional light/dark editor configurations alongside GAMA 2026 and GAMA 2025. Each configuration includes independently editable light/dark editor backgrounds, applied on Save and included in version 2 exports; version 1 imports remain supported. Game of Life (grid agents), the basic agent-based SIR and simple Lotka-Volterra demos receive a paper-and-ink visual treatment. See [palette documentation and examples](VintageColorPalettes).

Before persisted preferences are loaded, GAMA checks a hidden migration-version marker. For each covered changed default, a stored value matching the 2025 default is removed so the new default applies; a different value is preserved. An intentional choice equal to an old default is indistinguishable and also adopts the new default. JVM `-D` overrides still take precedence. Per-theme editor colors are preserved when any saved color differs from the 2025 palette, and that theme is switched to use the saved colors. Removed keys, including `pref_error_text_color` and `pref_warning_text_color`, are cleaned up. See the [preference migration guide](Migrating-from-2025-06#preferences-and-defaults).

An individual preference's revert control can restore its built-in default even when the value has not been edited in the current preferences session. If the value has been edited, the first revert restores the value from when the editor opened; the control can then restore the default.

The memory control displays **MEM xx%** beside garbage collection and refreshes the measurement after collection. See the [preference comparison](Preference-changes-2025-06-to-2026) for the changed, added and removed preference keys, their defaults, types and GAML visibility.

### Model library reorganization and new examples

The library is organized into **Demos** (complete simulations), **Recipes** (focused GAML examples), **Data** (import, export and conversion examples), and **Tutorials** (progressive models). Plugin-contributed models follow the same category structure and can also provide Library and Tests projects.

New or updated examples include:

- [Define Classes](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Recipes/Define%20Classes), [iteration operators](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Recipes/Loop%20And%20Iterations), [benchmarks](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Recipes/Benchmarks), [system commands](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Recipes/System), [keyboard and mouse interaction](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Recipes/User%20Interaction), dataframe and matrix examples, and physics joints.
- [SIR sensitivity analysis](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Tutorials/SIR%20Analysis), covering Latin hypercube, Morris, Sobol, stochasticity and beta-distribution exploration.
- [Cellular Automaton Generator](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Demos/Cellular%20Automata/models/Cellular%20Automaton%20Generator.gaml), [K Nearest Neighbours](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Demos/Learning/models/K%20Nearest%20Neighbours.gaml), [Life with time](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Demos/Life/Life%20with%20time.gaml) and [Particle Life](https://github.com/gama-platform/gama/blob/2026.12.1/gama.library/models/Demos/Life/Particle%20Life.gaml).
- [Co-models](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Demos/Comodels) for Boids and cities, flood evacuation, mixing ant and predator-prey behavior, plant growth and weather, and urban traffic. Pedestrian networks, road traffic, OSM, raster and driving models have been corrected.

Browse the [model library at the release tag](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models), including [Demos](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Demos), [Recipes](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Recipes), [Data](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Data), and [Tutorials](https://github.com/gama-platform/gama/tree/2026.12.1/gama.library/models/Tutorials). Chart recipes are maintained with the [Charts bundle](https://github.com/gama-platform/gama/tree/2026.12.1/gama.extension.charts/models/Recipes/Charts).

### Community models

The **Community** folder in the navigator is provided by the GAMA Shared Models extension, included in the standard product. It lists published model projects from a registry and repository projects from [gama.models](https://github.com/gama-platform/gama.models). An import copies the latest ZIP project into **User**, with its source and version recorded. Imports verify checksums and safe archive paths, avoid overwriting existing projects, and can be cancelled. Cached catalogues are available offline. The separate update site supports installation and updates; see [gama.shared.models](https://github.com/gama-platform/gama.shared.models).

## Sharing models and external control

### Project archives and playable models

The archive extensions now distinguish two different workflows: `.gamp` is an editable project archive that can be imported into a modeling workspace, while `.gamx` is a playable model package that opens in GAMA's isolated player. Both are ZIP-based, but opening them has different effects. Playable packages previously exported with the `.gamp` suffix must be renamed to `.gamx`; the playable archive contents remain compatible. Legacy project ZIP import remains supported. See [Editable project archives](ProjectArchives).

Use **File > Export as playable model...** to choose experiments, a title, description, illustration and default experiment. The exporter bundles model files, data and required compatible non-standard Java plugins. A recipient with a compatible GAMA installation can open the package directly in a player with its own workspace and preferences. On exit, the player offers to export generated data as a ZIP archive. See [Playable models](PlayableModels) for export options, dependencies and compatibility.

`gama-headless` can now generate, validate and run `.gamx` playable models and `.gamp` project archives, with the same exporters and checks as the GUI. `-package <source> <output.gamx|output.gamp>` writes an archive from a project directory or a model; `-validate-package <archive>` checks its layout, manifest, plugins, host compatibility and models; `-run-package <archive>` runs one experiment until cycle N (`-until-cycle N`), or until its `until:` condition is true. Archive plugins and `-plugin <file.jar>` plugins are installed for the duration of the command only. A run exits with a nonzero status when the simulation raises a runtime error. The CI checks these commands on Linux and macOS.

### GAMA Server and headless execution

Models can now be controlled by several client connections, external applications can monitor their lifecycle, and a desktop user can inspect incoming commands without a separate logging tool. The desktop WebSocket server defaults to disabled (`pref_enable_server = false` for new preference stores). Enable it in **Preferences > Network > Server mode** or with `-Dpref_enable_server=true`. The new **Server Console** view starts, stops or restarts the server, configures its port, lists connections and shows a bounded request/error journal that can be searched and exported. Stopping disconnects clients and leaves the experiment open. See [DesktopServer](DesktopServer).

- Command queuing is bounded by `pref_server_command_queue_size` (default 50). Load/reload/step errors return explicit replies, controllers are cleaned up on reload or disconnect, and asynchronous multi-step commands no longer stop after ten steps. Model queries and actions synchronize with simulation cycles, including when paused; controller operations stay asynchronous. `ask` validates existing agents, action names and arguments. Step-back requires a recorded experiment.
- `load` supports imported co-model experiment names (`m.experiment`), and desktop loading honors parameters, stop conditions and forwarding options. Parameters and seed are set before initialization/reload. Compact parameter objects such as `{"var1":42}` are accepted in addition to arrays. A desktop experiment pauses and reports `SimulationEnded` at its stop condition; reload it before running again.
- `simulation_status` (default true) selects lifecycle notifications, while `platform_status` (default false) selects status-bar messages. Several clients can follow one experiment with `simulation_status_subscribe`, `simulation_status_unsubscribe` and `simulation_status_request`. Headless subscribers that did not load the experiment specify the owner’s `socket_id`. The old `status` option is deprecated. `platform_status_subscribe` and `platform_status_unsubscribe` change forwarding for the loading connection. `describe` includes experiment `mode` and `virtual`.
- `get_preferences` and `set_preference` read and change GAML-accessible platform preferences before loading an experiment. Runtime changes affect the whole GAMA instance, and `persist: true` saves them for future launches. Clients receive validation and persistence errors. See [preference commands](HeadlessServer#platform-preference-commands).
- Optional exchange logs record WebSocket messages, timestamps, connection IDs and binary/control frames in JSON Lines under `~/.gama/server-logs/`. Logging is off by default. It can be controlled through preferences, `-server-log`, `-server-log-directory`, `-no-server-log` or the `server_log` command; a directory change applies to the next server run. See [exchange logging](HeadlessServer#server-exchange-logs).
- Headless batch `play` runs all parameter sets and emits one final `SimulationEnded`; `sync: true` waits for that event. Requests to play or step a completed batch are rejected. Headless `-validate` and `-test` report compilation failures and source diagnostics, resolve paths consistently with the GUI and return nonzero exit codes on failures. Launchers improve quoting and Windows help. TCP connections preserve UTF-8 messages, serialize concurrent writes and close cleanly; WebSocket requests accept UTF-8 JSON text or binary frames.

See the [server protocol](HeadlessServer) for lifecycle, command arguments, response formats and examples. The `gama.server_command` extension point allows Java plugins to register commands.

### GAMA Server client libraries (gama.clients)

The Python and TypeScript/JavaScript clients in [gama.clients](https://github.com/gama-platform/gama.clients) have been rewritten to improve integration with external applications, handle command responses and support more server operations. Both expose methods for loading, playing, pausing, stepping, rewinding, reloading and stopping experiments, evaluating expressions, invoking actions, describing and validating models, transferring files and exiting.

**Python 2.0.x** (`gama_client`, Python ≥ 3.10). `GamaBaseClient` becomes `GamaAsyncClient` with fire-and-forget `_async` methods, while `GamaSyncClient` blocks for answers and also exposes `_awaitable` methods for asyncio. All synchronous/awaitable commands accept per-call timeouts and the client has a `default_timeout`. `load` and `reload` accept `seed`. The internal event loop replaces `nest_asyncio`, connection errors no longer terminate the host program, and the message size is configurable.

**TypeScript/JavaScript 3.0.0** (`@gama-platform/gama-client`, Node ≥ 20 or a browser). The package ships ESM and CJS builds, exported types and constants, named/default `GamaClient` exports and native browser WebSockets. Commands return typed `GamaMessage` responses matched to requests. `stepback` is deprecated in favor of `stepBack`, `disconnectGama` is replaced by `closeConnection()`, and `disposeSync()` supports browser shutdown. Lifecycle helpers distinguish interruption from pause and wait for experiment stop. Logging uses LogTape. Browser demos include a control panel and Mapbox visualization.

Both libraries share GAML test models and run CI against releases and prereleases. The new preference commands, `server_log` and `evaluate`/`back` aliases can be sent as raw JSON where a client wrapper is unavailable.

### Reinforcement-learning client libraries

The companion Python libraries connect GAMA simulations to standard reinforcement-learning frameworks, with support for both individual learners and multi-agent training environments.

- **gama-gymnasium** ([repository](https://github.com/gama-platform/gama-gymnasium)) - exposes a GAMA model as a [Gymnasium](https://www.gymnasium.dev/) environment so you can plug any RL algorithm (PPO, SAC, DQN, ...) from Stable-Baselines3 or RLlib directly into your simulation. This release brings performance optimizations and improved stability for long training runs.
- **gama-pettingzoo** ([repository](https://github.com/gama-platform/gama-pettingzoo)) - first stable release. Exposes a GAMA model as a [PettingZoo](https://pettingzoo.farama.org/) multi-agent environment, enabling multi-agent reinforcement learning (MARL) where multiple learners interact with the same GAMA world.

Both libraries communicate over the same WebSocket protocol as `gama-server` and require no additional GAMA-side setup beyond running a model in server mode.

## Java API, development and distribution

### Architecture and core API (`gama.api`)

The new `gama.api` bundle separates public interfaces and shared types from implementations in `gama.core`. Many Java packages have moved, and the GAML compiler uses a stateless architecture.

`gama.core` no longer depends directly on the GAML compiler or Xtext, and the experiment profiling implementation moved from `gama.api` to `gama.core`. The multi-criteria decision operators now come from `gama.extension.stats`: their GAML names and criterion-map keys are unchanged, but custom products must include the Stats bundle to provide them. See the [Java plugin migration guide](Migrating-plugins-from-2025-06#core-compiler-benchmarking-and-statistics-bundles) for updated imports and bundle dependencies.

Charts moved out of `gama.core` into the new `gama.extension.charts` bundle, part of the core feature. It contains the `chart`, `data` and `datalist` statements, the chart rendering classes, the JFreeChart library (no longer provided by `gama.dependencies`), the **Default Chart Properties** preferences and the `Recipes > Charts` library models. GAML syntax and preference keys are unchanged. Layers are now created by their layer statements, so `gama.core` and the user interface no longer reference chart classes. See the [Java plugin migration guide](Migrating-plugins-from-2025-06#charts-extension-and-chart-api).

The FSM, rule-based, task-based and user-control architectures now live in `gama.extension.architectures`. The server implementation and its preference declarations moved to `gama.server`; shared server contracts remain in `gama.api`. Both bundles are included in the standard GAMA installation, and existing GAML architecture names remain available. Java plugins using the relocated classes must update imports and bundle dependencies. See the [server migration](Migrating-plugins-from-2025-06#gama-server-implementation-bundle) and [architecture migration](Migrating-plugins-from-2025-06#alternative-control-architectures-extension).

### Extension APIs

`IType.NEW_TEMP_ID` has been removed. Temporary-declaring facets use `declares_new_temp = true` with ordinary `type`, `of`, and `index` metadata. `ITypeProvider.STATEMENT_TYPE` describes the statement's computed type; `INFERRED_TYPE` uses its declaration/value/iteration inference, preserving nested container types. Built-in declarations and generated documentation have been migrated. Extensions must migrate affected annotations and regenerate their additions; see the [migration guide](Migrating-plugins-from-2025-06#temporary-declaring-facets-replacing-new_temp_id).

- Java plugins can register non-agent GAML classes with `@gaml_class`, including constructors, inherited attributes and actions. Object and agent construction share the `getConstructor()` API; see the [Java-backed class migration guide](Migrating-plugins-from-2025-06#java-backed-built-in-classes).
- Annotation-driven regression coverage is expanded across operators, constants, units and types; the processor generates separate tests per annotation and operator/cast fuzz tests. Robustness suites cover Unicode, nil, invalid input and numerical edge cases.

The `gama.ui.navigator.topLevelFolders` extension point lets plugins add independent top-level folders and virtual hierarchies to the GAMA navigator. Contributions specify a stable, plugin-qualified ID, a provider class, an anchor before a built-in folder and an optional order. They can provide their own context-menu actions while opting out of standard workspace operations. The API does not register model-library categories or create workspace projects. GAMA's own Data, Demos, Library, Recipes, Tutorials, Tests and User folders use the same registry. See the [navigator extension guide](NavigatorReference#declaration-and-placement).

### Extension API: asynchronous save delegates

`ISaveDelegate` implementations can opt in to the `async` facet by overriding `supportsAsync()` to return `true` and reading `SaveOptions.async()` in `save(...)`. The default is `false`, and `save` rejects `async: true` for delegates that do not support it. `SaveOptions` gains a trailing `async` component and `withAsync(boolean)`; its former canonical constructor remains available and keeps saves synchronous.

An asynchronous implementation may perform encoding and I/O on a background thread. It must:

- read the agents, expressions and mutable values it needs synchronously, while `save` runs, and copy them into data owned by the background task;
- never use the `IScope` from the background task;
- preserve the order of writes to the same file, for example with one writer per destination;
- bound queued work, for example with a small queue that blocks when full;
- report failures explicitly, because the `save` statement has already returned.

`gama.extension.image.AsyncImageWriter` is the reference implementation. It copies pixels before queuing them and uses a single-thread executor with a two-item queue. A full queue blocks the caller, and errors are reported through `GAMA.reportError` with the current runtime scope.

### GAMA Developer Tools

The separate [gama.devtools](https://github.com/gama-platform/gama.devtools) plugin adds a GAMA menu, toolbar and Eclipse wizards for developers. Install it through the plugin's update site. It supports the JDK 25 workspace and can install core and community sources, check workspace/bundle configuration, and generate GUI, headless and test launches.

- **Get started**, **Check workspace**, clean/rebuild and guided source installation assist setup and recovery (including initialization failures with exit code 42).
- Workspace launches and **Build local release...** create a runnable product with bundled JDK, with selectable features and plugins. The tool manages Maven and processor builds.
- Search GAML keywords to locate Java implementations. Dependency graphs, missing-annotation reports and quick fixes help maintain plugin sources.
- Wizards create annotated plugins, skills, operators, actions, types and GAML tests. Project import and **Add to GAMA build...** integrate model libraries and plugins with the product/reactor.
- Builds and update-site categories can reuse `gama.category` and the plugin's `p2-categories` action. Automatic workspace rebuilding follows processor, grammar and branch changes. Refer to the [developer documentation](developingGAMA) and [plugin migration guide](Migrating-plugins-from-2025-06) for setup and Java compatibility.

### Platform, build and extension packaging

GAMA adopts a new Java, Eclipse and GeoTools baseline, bringing runtime improvements and affecting the requirements for custom products and Java plugins. Distribution and desktop startup have also been updated.

- Windows desktop builds include Eclipse's native dark-theme support for the menu bar and scrollbars (#491).
- The platform moves to **Eclipse 2026-03**, **Java 25** and **GeoTools 33.4**. Packaged startup raises the initial heap from 2 GB to 4 GB (`-Xms`, not a new maximum) and uses an XWayland-compatible SWT path under Wayland. Sound playback dependencies are modernized and the desktop product includes the sound/statistics features.
- Builds and headless launchers target JDK 25; macOS archives distinguish `MacOS_Intel` and `MacOS_Silicon`. Log4j is updated to 2.26.0.
- OSM, KML, GML and dataframe support are separate extension bundles; distribution operators and MOEA dependencies move into the statistics extension without changing their GAML names. Plugins can contribute display types with `@display(viewId=..., is3D=...)` and server commands through `gama.server_command`.
- Distribution/build tooling repairs generated p2 deployment, validates embedded-JDK download checksums and signs nested macOS libraries with spaced paths. Release publication runs code tests; documentation generation publishes an updated Prism GAML syntax definition.
- Platform output (`DEBUG.*`, SLF4J, `System.out`/`System.err`) can be written to `<workspace>/.metadata/gama.log`, controlled by `-Dgama.log.destination=console|file|both` (#651). Packaged GUI and headless launchers use `both`; launches from Eclipse keep `console` unless the property is set. The previous file is kept as `gama.log.1`. With `file`, `DEBUG` output goes only to the file, while `System.out`/`System.err` still reach the console because they can carry command results. `DEBUG.ERR(message, throwable)` is also reported to the Eclipse log (`.metadata/.log`) unless `-consoleLog` is used.

Plugins contribute bundled projects under `models/{Data,Demos,Library,Recipes,Tutorials,Tests}/`. The former `gama.models` extension point is removed. Projects are classified by location and their contributor is recorded in `.project`; legacy GAMA natures are migrated to `gama.workspace.nature`.

## Optional plugins

Optional extensions have their own release and compatibility schedules. Features published on the extension update sites can be installed from GAMA. See [Using extensions](Using-extensions).

### Installation and updates

**Support > Install GAMA extensions...** discovers available features from GAMA, community plugin, Shared Models and Copilot update sites. **Choose plugins to install...** resolves selected features together and reviews dependency changes. The simplified installer accepts dependencies' licenses and enables **Trust all plugin publishers, including unsigned plugins** by default. Uncheck this option to retain Eclipse trust prompts. See the [installation documentation](https://github.com/gama-platform/gama/blob/2026.12.1/.github/SUPPORT.md#installing-gama-extensions).

### New and updated extensions

| Extension | Changes in GAMA 2026-12 |
|---|---|
| [Solvers](https://github.com/gama-platform-plugins/gama.plugin.solvers) | Shared GAML syntax for constraint programming and mixed-integer linear programming (MILP). |
| [ONNX](https://github.com/gama-platform-plugins/gama.plugin.onnx) | Load pre-trained models, supply input tensors and run inference with ONNX Runtime. |
| [PMML](https://github.com/gama-platform-plugins/gama.plugin.across-lab) | Run PMML predictive models. The updated syntax uses variables in place of getter operators and removes the former skill-based API. |
| [ROS](https://github.com/projet-tango/gama.plugin.ros) | Skill and operators for communicating with ROS nodes and topics, with Gazebo/RViz, location-tracking and path examples. |
| [Gamepad](https://github.com/gama-platform-plugins/gama.plugin.gamepad) | Read buttons, axes and triggers in GAML and associate them with model actions. |
| [Argumentation](https://github.com/gama-platform-plugins/gama.plugin.inrae/tree/GAMA_2026-12/gama.plugin.argumentation) | Provides argumentation-based reasoning in GAML, distributed as an optional feature of the INRAE plugin repository. |

The external [MPI plugin](https://github.com/gama-platform/gama.experimental/tree/4d4c0904437ecf55cc412d07ae25dc670b96c09d/gama.experimental.MPI), for distributed simulations using Message Passing Interface, received an [update on April 9, 2026](https://github.com/gama-platform/gama.experimental/commit/4d4c0904437ecf55cc412d07ae25dc670b96c09d). The update uses Open MPI 5.0.9, fixes deserialization in `MPI_GATHERV`, and modernizes the example models (`send_recv`, `mpi_scatter`, `rank_size`) and the `startHeadless` and `startMpiModel` scripts. Its source is hosted in the archived experimental repository; installation and compatibility with GAMA 2026.12.1 have not been verified.

Community plugins are maintained in [gama-platform-plugins](https://github.com/gama-platform-plugins). The old `gama.experimental` repository is archived.

### GitHub Copilot

The optional integration is published by [gama.copilot](https://github.com/gama-platform/gama.copilot) and uses Microsoft's Copilot for Eclipse. Install it with **Support > Install GAMA extensions... > Install Copilot extension**, restart GAMA and sign in to a GitHub account with Copilot access. The update site contains GAMA's wrapper and adapter; upstream Copilot and Eclipse 2026-03 dependencies are resolved from their own repositories. Updates use the normal GAMA update mechanism.

The main GAMA build no longer publishes `gama.feature.copilot`. Generic editor hooks remain in GAMA and a pre-workbench startup extension point (`gama.ui.application.startup`) supports optional adapters. See the [Java migration notes](Migrating-plugins-from-2025-06#optional-copilot-integration-and-pre-workbench-initialization).

### LLM plugin

The LangChain4j-based [LLM plugin](https://github.com/gama-platform-plugins/gama.plugin.llm) replaces the former MCP plugin. The `llm` skill provides chat models (OpenAI and Ollama), memory, tool executors, external MCP clients, retrieval-augmented generation (RAG) and assistants. Entry points include `create_chat_model`, `create_chat_memory`, `send_to_llm`, `create_tool_executor`, `create_mcp_client`, `create_rag` and `create_assistant`. It includes types and models for these objects and supports asynchronous requests with `send_to_llm_async`, `send_to_llm_async_without_memory`, `send_to_assistant_async`, `has_llm_result`, `get_llm_result` and `cancel_llm_request`. Pending requests return `nil` from `get_llm_result`. RAG dependencies and concurrent memory operations have been corrected. The repository also contains unpublished MCP server and WebRTC display prototypes.

### Graphical modeling

The [diagram editor](https://github.com/gama-platform-plugins/gama.graphical.modeling) is an optional plugin (`gama.ui.feature.diagram`). **Switch to diagram** opens a live read-only view of the current GAML editor, including unsaved edits; when the model has errors it retains the last valid diagram. The Edit tool or **Save As** creates an independent editable `.gadl` snapshot. Diagram editing shares GAML wizards, supports classes, preserves source bodies, equations, inheritance and comments, and offers undoable edits. Layout uses Jungrapht hierarchical positioning, with updated node and connection styling, pan, zoom and fit-to-view controls.
