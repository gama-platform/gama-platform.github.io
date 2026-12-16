---
title: "Introduction to the GAMA Java API"
---


This page is a practical tour of the Java API of GAMA for developers who write plugins or contribute to the platform: where the interfaces are, how to create GAMA values (lists, maps, points, geometries...), how to cast between types, how to manipulate agents and populations, and how to find the Java code behind a GAML keyword.

The API was deeply reorganized in GAMA 2026. If you are porting code written for an earlier version, read the [GAMA 2026 Java plugin migration guide](Migrating-plugins-from-2025-06), which summarizes the breaking changes and migration steps. The overall organization of the plugins is described in [Architecture of GAMA](GamaArchitecture).

## `gama.api` and `gama.core`

| Plugin | Contains | Depend on it when... |
|---|---|---|
| `gama.api` | The public contracts: interfaces (`IAgent`, `IShape`, `IList`, `IScope`, `IType`...), the static factories, `Types` and `Cast`, the `GAMA` entry point, exceptions, the loader of extensions | Always. Most plugins only need `gama.api` (plus `gama.annotations` and `gama.dependencies`). |
| `gama.core` | The implementations: agents, populations, simulations and experiments, topologies, outputs and displays, most built-in operators, statements and skills | You extend an implementation class (e.g. `gama.core.population.AbstractPopulation`, `gama.core.object.GamlObject`) or call a built-in operator class directly. |

Write your code against the interfaces of `gama.api` and create values with its factories: implementation classes can change without notice. The factories of `gama.api` delegate to builders installed by `gama.core` at startup (`gama.core.CoreActivator.initializeFactories()`).

The main packages of `gama.api` are:

| Package | Contents |
|---|---|
| `gama.api` | `GAMA`, the static entry point of the platform |
| `gama.api.types.*` | Data structures and their factories: `list`, `map`, `matrix`, `pair`, `geometry` (`IShape`, `IPoint`), `color`, `date`, `font`, `file`, `graph`, `topology`, `message`, `misc` (`IContainer`, `IValue`) |
| `gama.api.gaml.types` | `IType`, `Types`, `Cast` and all the `Gama*Type` classes |
| `gama.api.gaml.expressions`, `.statements`, `.symbols`, `.variables` | `IExpression`, `IStatement`, `AbstractStatement`... |
| `gama.api.kernel.*` | The meta-model: `agent` (`IAgent`, `IPopulation`, `IMacroAgent`), `species` (`ISpecies`, `IModelSpecies`), `simulation` (`ISimulationAgent`, `IExperimentAgent`, `IClock`), `skill` (`Skill`), `object` (`IObject`, `IClass`) |
| `gama.api.runtime.scope` | `IScope`, `ExecutionScope`, `InScope`, `IExecutionResult` |
| `gama.api.compilation.*` | Descriptions, validation, compilation errors |
| `gama.api.exceptions` | `GamaRuntimeException` and its subclasses |
| `gama.api.ui.*` | `IGui`, outputs, displays and layers interfaces |
| `gama.api.utils.*` | `prefs` (`GamaPreferences`), `random` (`IRandom`), `json`, `files`, `geometry`, `StringUtils`, `MathUtils`... |
| `gama.api.additions` | `GamaBundleLoader` and the registries filled by the generated `GamlAdditions` |

The annotations used to declare GAML elements (`@operator`, `@skill`, `@action`, `@doc`...) are in `gama.annotations`, and the GAML keywords constants in `gama.annotations.constants.IKeyword`.

## Factories instead of constructors

Do not instantiate GAMA values with `new`: use the static factories of `gama.api`. They attach the right GAML type to the value and work whatever the implementation.

| To create | Use | Examples of methods |
|---|---|---|
| `IList` | `GamaListFactory` | `create()`, `create(Types.FLOAT)`, `create(scope, Types.STRING, "a", "b")`, `createWithoutCasting(type, ...)`, `wrap(type, javaList)`, `toGamaList()` (collector) |
| `IMap` | `GamaMapFactory` | `create()`, `create(Types.STRING, Types.INT)`, `create(keyType, valueType, ordered)`, `createOrdered()`, `createUnordered()`, `wrap(...)` |
| `IPoint` | `GamaPointFactory` | `create(x, y)`, `create(x, y, z)`, `create(otherPoint)`, `createImmutable(...)`, `castToPoint(scope, obj)` |
| `IShape` | `GamaShapeFactory` | `buildCircle(radius, location)`, `buildRectangle(w, h, location)`, `buildSquare(...)`, `buildLine(p1, p2)`, `buildPolyline(points)`, `buildPolygon(points)`, `createFrom(jtsGeometry)` |
| `IColor` | `GamaColorFactory` | `get(r, g, b)`, `get(rgba)`, `createWithRGBA(r, g, b, a)`, `createWithAlpha(...)` |
| `IDate` | `GamaDateFactory` | `now()`, `createFromISOString(s)`, `createWith(scope, value, pattern)` |
| `IPair` | `GamaPairFactory` | `createWith(key, value)`, `createWith(key, value, keyType, valueType)` |
| `IMatrix`, `IField` | `GamaMatrixFactory` | `createIntMatrix(...)`, `createFloatMatrix(...)`, `createObjectMatrix(...)`, `createField(...)` |
| `IGraph` | `GamaGraphFactory` | `createFromList(scope, list, spatial)`, `createFromMap(scope, map, spatial)` |
| `IPath` | `GamaPathFactory` | `createFrom(graph, vertices)`, `createFrom(graph, start, target, edges)`, or `createFrom(scope, topology, shapeNodes, weight)` |
| `ITopology` | `GamaTopologyFactory` | `createContinuous(...)`, `createGrid(...)`, `createGraph(...)` |

Check the exact signatures in the factory classes (`gama.api/src/gama/api/types/...`).

Containers are typed: the content type (one of the constants of `Types`) is given at creation, and the `create(...)` methods **convert the elements** to this type. Use `createWithoutCasting` when the elements are known to have the right type already.

```java
IList<Double> distribution = GamaListFactory.create(Types.FLOAT);
IMap<String, IList<?>> data = GamaMapFactory.create(Types.STRING, Types.LIST);
IPoint p = GamaPointFactory.create(10.0, 20.0);
IShape disk = GamaShapeFactory.buildCircle(5.0, p);
```

Maps created by `GamaMapFactory.create()` are ordered (insertion order), which keeps simulations reproducible: avoid unordered Java hash sets and maps whenever their iteration order can influence the results.

GAMA containers can be streamed with [StreamEx](https://github.com/amaembo/streamex) (`IContainer.stream(scope)`), and collected back into a GAMA list:

```java
IList<IAgent> alive = agents.stream(scope).filter(a -> !a.dead()).collect(GamaListFactory.toGamaList());
```

## Types and casting

Every GAML type is represented by an `IType` (`gama.api.gaml.types`). The built-in ones are available as constants of `Types` (`Types.INT`, `Types.FLOAT`, `Types.BOOL`, `Types.STRING`, `Types.POINT`, `Types.GEOMETRY`, `Types.COLOR`, `Types.LIST`, `Types.MAP`, `Types.MATRIX`, `Types.PAIR`, `Types.GRAPH`, `Types.FILE`, `Types.AGENT`, `Types.NO_TYPE`...), or by id or Java class with `Types.get(IType.FLOAT)`, `Types.get("float")`, `Types.get(Double.class)`.

Casting is done by the types themselves, with `IType.cast(scope, object, param, copy)`:

```java
IPoint pt = Types.POINT.cast(scope, value, null, false);
IList list = Types.LIST.cast(scope, value, null, false);
IList<IColor> colors = Types.LIST.cast(scope, value, null, Types.INT, Types.COLOR, false); // with key and content types
```

`param` is an optional parameter (usually `null`); `copy` asks for a copy even if `value` already has the right type. The `Cast` class only keeps the conversions to Java primitive types and a few helpers: `Cast.asInt`, `Cast.asFloat`, `Cast.asBool`, `Cast.asString`, `Cast.asAgent`, `Cast.asSpecies`, `Cast.as(scope, value, type)`.

Use `type.createDefaultValue(scope)` to initialize a variable that has no initial value (a new empty container for lists and maps), and `type.getDefault()` for the fallback value of the type (which is `null` for containers).

## Agents, species and populations

| Interface | Package | Role |
|---|---|---|
| `IAgent` | `gama.api.kernel.agent` | An agent. Also a shape (`IDelegatingShape`): `getLocation(scope)`, `setLocation(scope, point)`, `getGeometry()`. `getSpecies()`, `getPopulation()`, `getHost()`, `dead()`, `getDirectVarValue(scope, name)`, `setDirectVarValue(scope, name, value)` |
| `IMacroAgent` | `gama.api.kernel.agent` | An agent that hosts micro-populations: `getMicroPopulation(species or name)` |
| `IPopulation` | `gama.api.kernel.agent` | The agents of a species in a host. A list of agents with `createAgents(...)`, `createOneAgent(scope, initialValues)`, `createAgentAtIndex(...)`, `getAgent(...)`, `getSpecies()`, `getHost()` |
| `ISpecies` | `gama.api.kernel.species` | The description of a species: `getPopulation(scope)`, `getVar(name)`, `getAction(name)` |
| `ISimulationAgent`, `IExperimentAgent` | `gama.api.kernel.simulation` | The top-level agents |
| `IObject`, `IClass` | `gama.api.kernel.object` | Instances of GAML `class`es (non-agent objects) and their descriptions |

Typical code (adapted from `gama.core/src/gama/core/util/graph/GamaGraph.java` and `gama.api/src/gama/api/kernel/serialization/SerialisedAgent.java`):

```java
IPopulation<? extends IAgent> pop = scope.getSimulation().getPopulationFor(species);
IList<? extends IAgent> created = pop.createAgents(scope, 1, initialValues, false, true, null);
```

Agents must not be modified through their container interface: read and write their attributes with `getDirectVarValue` / `setDirectVarValue` or by evaluating expressions in their context (`scope.evaluate(expression, agent)`). New population implementations should extend `gama.core.population.AbstractPopulation`.

## The scope

Almost every method of the API takes an `IScope` (`gama.api.runtime.scope.IScope`) as first argument. It represents the current execution context (current agent, local variables, random generator, clock...) and must be passed along, never replaced by `null`. Its use, and the rules for copying it, are described in [IScope](DevelopingIScope).

```java
IAgent agent = scope.getAgent();
double r = scope.getRandom().between(0.0, 1.0);
int cycle = scope.getClock().getCycle();
```

## The `GAMA` class

`gama.api.GAMA` gives static access to the platform. The most useful methods are:

| Method | Purpose |
|---|---|
| `GAMA.getRuntimeScope()` | The scope of the current simulation (or experiment, or platform) when you have none |
| `GAMA.run(InScope<T>)` | Runs a function in a temporary copy of the runtime scope, closed afterwards |
| `GAMA.releaseScope(scope)` | Releases a scope copy |
| `GAMA.getSimulation()`, `GAMA.getExperiment()`, `GAMA.getExperimentAgent()`, `GAMA.getModel()` | The frontmost simulation, experiment and model |
| `GAMA.getPlatformAgent()` | The platform agent (top-level agent of the platform) |
| `GAMA.getGui()` | The current `IGui` (desktop or headless) |
| `GAMA.isInHeadLessMode()`, `GAMA.isInServerMode()` | The running mode |
| `GAMA.getCurrentRandom()` | The random generator of the current experiment, or of the platform |
| `GAMA.reportError(scope, exception, stop)`, `GAMA.reportAndThrowIfNeeded(...)` | Error reporting |
| `GAMA.getPreferenceStore()`, `GAMA.getWorkspaceManager()`, `GAMA.getJsonEncoder()` | Platform services |
| `GAMA.getFrontmostController()`, `GAMA.closeAllExperiments(...)`, `GAMA.pauseFrontmostExperiment(...)`... | Control of experiments |

## Exceptions

Runtime errors are `GamaRuntimeException`s (`gama.api.exceptions`), always created with the scope:

```java
if (data == null) throw GamaRuntimeException.error("auto_correlation requires non-nil data", scope);
...
} catch (final Exception e) {
    throw GamaRuntimeException.create(e, scope);
}
```

`GamaRuntimeException.warning(message, scope)` creates a warning. See [IScope](DevelopingIScope#errors) for how errors are reported.

## Logging and debugging

`gama.dev.DEBUG` (plugin `gama.dev`) replaces `System.out`:

* `DEBUG.LOG(message)` always prints; `DEBUG.OUT(object)` and `DEBUG.ERR(message)` only print when debugging is turned on for the calling class. Turn it on or off for a class with `DEBUG.ON()` / `DEBUG.OFF()`, usually in a static initializer: `static { DEBUG.OFF(); }`.
* `DEBUG.TIMER(...)` measures and logs the duration of an operation.
* Debug messages can be globally disabled with the `enable_debug` system property, and logging with `enable_logging` (see `gama.dev.FLAGS` and [Using GAMA flags](UsingGamaFlags)).

## Documentation and tests

Java elements are documented and tested through their annotations, e.g. in `gama.extension.stats/src/gama/extension/stats/Stats.java`:

```java
@doc (value = "Returns the auto-correlation of a data sequence given some lag",
      examples = { @example (value = "auto_correlation([1,0,1,0,1,0],2)", equals = "1") })
@tests ({ @test ("list<float> series <- [1.0, 2.0, 3.0, 4.0, 5.0]; auto_correlation(series, 1) = 0.5") })
public static Double opAutoCorrelation(final IScope scope, final IContainer data, final Integer lag) { ... }
```

The annotation processor turns them into the GAML documentation and test models, and warns about undocumented elements and untested operators. See [Index of annotations](DevelopingIndexAnnotations) and [Writing tests](Writing_Tests).

## Finding the Java implementation of a GAML keyword

The built-in vocabulary is spread over many classes: most operators are in `gama.core/src/gama/gaml/operators` (`Maths`, `Strings`, `Containers`, `Graphs`, `spatial/Spatial*`...), statements in `gama.core/src/gama/gaml/statements`, skills in `gama.core/src/gama/gaml/skills`, some operators are declared directly on the interfaces of `gama.api` (`IContainer`, `IMap`, `IPoint`...), and the rest is in the extensions.

The [GAMA Developer Tools](https://github.com/gama-platform/gama.devtools/blob/main/gama.ui.devtools/README.md) Eclipse plugin adds the **GAMA > Search GAML keyword...** command and its GAMA-specific toolbar buttons; these are recommended shortcuts, not part of base Eclipse. The command (`Ctrl/Cmd+Shift+Alt+K`) lists the GAML keywords declared in the Java sources of the workspace (operators, statements, skills, species, types, actions and their arguments, attributes with their getters and setters, facets, constants...) and opens the Java element that implements the selected one. The pattern matches the beginning of the names; prefix it with a kind to restrict the search (`op:+`, `statement:draw`, `facet:speed`, `action:go`, `attr:location`). Invoked with the caret on a word, in the GAML editor or any other editor, it searches for that word. Without the plugin, search the Java sources using Eclipse's Java Search or text search. See the [developer tools guide](https://github.com/gama-platform/gama.devtools/blob/main/gama.ui.devtools/README.md#finding-the-java-implementation-of-a-gaml-keyword).

![Search GAML keyword dialog showing the Java implementation of `draw`](/resources/images/developingGAMA/java-api-search-gaml-keyword.png)
