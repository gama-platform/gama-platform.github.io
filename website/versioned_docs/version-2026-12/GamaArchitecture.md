---
title: "Architecture of GAMA"
---


GAMA is an Eclipse RCP application made of OSGi bundles (Eclipse *plugins*), grouped into *features* that are assembled into two *products* (desktop and headless). The projects are organized at the root of the [gama repository](https://github.com/gama-platform/gama); the main Maven/Tycho build is coordinated by `gama.parent`, while `gama.annotations` and `gama.processor` are built separately beforehand.

* A **plugin** (bundle) is a Java project with a `META-INF/MANIFEST.MF` (and often a `plugin.xml`). Its dependencies are declared in the `Require-Bundle` header of the manifest.
* A **feature** is an Eclipse project centered on a `feature.xml` that lists plugins and other features. Features are the units installed by the update site.
* A **product** (`gama.product/gama.product`, `gama.product/gama.headless.product`) lists the features that make up a runnable application.

To create a new plugin, use the **New GAMA Plugin** wizard supplied by the [GAMA Developer Tools](InstallingDevVersion) Eclipse plugin. The GAMA menu and GAMA-specific toolbar buttons are recommended shortcuts added by that plugin; without it, create and configure the plugin manually as described in [Developing Plugins](Developing-Plugins).

## The projects

### Language and core

| Project | Role |
|---|---|
| `gama.annotations` | The Java annotations (`@operator`, `@skill`, `@species`, `@symbol`, `@type`, `@doc`, ...) used to declare GAML elements, and `gama.annotations.constants.IKeyword`. Has no dependency and targets JavaSE-21, as it is also loaded by the annotation processor inside Eclipse. |
| `gama.processor` | The annotation processor. It reads the annotations of each GAMA plugin at compile time and generates `gaml/gaml/additions/<shortcut>/GamlAdditions.java` (plus documentation and tests). It is used through the prebuilt `gama.processor.jar`, referenced by the `.factorypath` of each plugin. |
| `gama.dev` | Low-level developer utilities used everywhere: `gama.dev.DEBUG` (logging, timers) and `gama.dev.FLAGS` (system properties). |
| `gama.dependencies` | Bundles the external Java libraries used by GAMA (JTS, GeoTools, JGraphT, StreamEx, Fory, ... in `libs/`). Plugins must reuse them rather than embed their own copies. |
| `gaml.grammar` | The Xtext grammar of GAML (`src/gaml/grammar/Gaml.xtext`) and its MWE2 generator (`Generate_GAML_Artefacts.mwe2`). It is only needed to regenerate the parser, which is written into `gaml.compiler/src-gen` and `gama.ui.editor/src-gen` (**GAMA > Repair GAMA plugins > Regenerate Xtext grammar**). It is not part of the runtime. |
| `gama.api` | The public API: interfaces (`IAgent`, `IScope`, `IShape`, `IList`, `IType`...), the static factories (`GamaListFactory`, `GamaPointFactory`...), the types (`Types`), the runtime entry point `gama.api.GAMA`, and the loader of language extensions (`gama.api.additions.GamaBundleLoader`). It also declares the extension points used by the other plugins. See [Introduction to the GAMA Java API](Introduction-To-Gama-Java-API). |
| `gaml.compiler` | The GAML compiler (parser, validation, scoping, descriptions, expressions), built on Xtext. Depends on `gama.api`. |
| `gama.core` | The implementation: agents, populations, simulations and experiments, topologies, outputs, and most of the built-in GAML operators (`gama.gaml.operators`), statements (`gama.gaml.statements`) and skills (`gama.gaml.skills`). It also provides the default `reflex` control architecture. Its activator (`gama.core.CoreActivator`) installs the concrete factories into `gama.api` and loads all the language additions. |
| `gama.workspace` | Integration with the Eclipse workspace: GAMA project natures, models manager, status messages. |
| `gama.headless` | The runtime without user interface (batch, server mode, tests). Defines the `gama.headless.product` application. |
| `gama.library` | The models library (examples, tutorials) and model tests shipped with GAMA. |
| `gama.documentation` | Tools that generate the GAML reference documentation. Not part of the products. |

### Extensions

`gama.extension.*` plugins add GAML vocabulary (operators, skills, species, types, file formats...) on top of the core. They usually depend on `gama.core`, `gama.api` and `gama.dependencies`:

| Plugin | Contents |
|---|---|
| `gama.extension.architectures` | FSM, rules, task-based, and user-control architectures; part of the core feature |
| `gama.extension.batch` | Exploration and calibration methods for batch experiments |
| `gama.extension.bdi` | The BDI (Belief-Desire-Intention) architecture |
| `gama.extension.charts` | The `chart`, `data` and `datalist` statements, their JFreeChart rendering and the default chart preferences. Part of the core feature |
| `gama.extension.database` | SQL databases access |
| `gama.extension.dataframe`, `gama.extension.rds` | Data frames and R data files |
| `gama.extension.fipa` | FIPA communication between agents |
| `gama.extension.image` | The `image` type and image manipulation |
| `gama.extension.maths` | Differential equations and solvers |
| `gama.extension.network` | Network communication (TCP, UDP, MQTT, WebSockets, HTTP, serial) |
| `gama.extension.osm`, `gama.extension.gml`, `gama.extension.kml`, `gama.extension.dxf`, `gama.extension.geopackage` | Geographic file formats |
| `gama.extension.pedestrian`, `gama.extension.traffic` | Pedestrian and traffic skills |
| `gama.extension.physics` | Physics engine |
| `gama.extension.serialize` | Saving and restoring agents and simulations |
| `gama.extension.sound` | Sound |
| `gama.extension.stats` | Advanced statistics |

Community plugins (R, Weka, Matlab, the graphical editor...) live in separate repositories, mostly in the [gama-platform-plugins](https://github.com/gama-platform-plugins) organization. With GAMA Developer Tools installed, they can be imported with **GAMA > Install GAMA sources > Install community plugins...** (see [Installing the development version](InstallingDevVersion)); without the plugin, import a cloned repository with Eclipse's *File > Import... > Existing Projects into Workspace*. Community plugins can also be installed in a release (see [Using extensions](Using-extensions)).

### User interface

| Plugin | Role |
|---|---|
| `gama.ui.application` | The Eclipse application (`gama.ui.application.Application`), workbench setup |
| `gama.ui.shared` | Shared UI components, preferences, dialogs, the `IGui` implementation (`gama.ui.shared.utils.SwtGui`) |
| `gama.ui.editor` | The GAML editor (Xtext UI) |
| `gama.ui.navigator` | The models navigator |
| `gama.ui.viewers` | Viewers for files (images, shapefiles, CSV, ...) |
| `gama.ui.experiment` | Experiment views: parameters, inspectors, consoles, monitors |
| `gama.ui.display.java2d` | 2D displays |
| `gama.ui.display.opengl`, `gama.ui.display.opengl4` | 3D displays (`opengl4` is the OpenGL 4.1 shader-based renderer) |

### Export, features and build

| Project | Role |
|---|---|
| `gama.export`, `gama.ui.export` | Exporting models as stand-alone simulation launchers (see [Exporting projects](ExportingProjectsAsSimulationLaunchers)). `gama.export.DocumentApplication` is the application started by the desktop product: it opens documents and delegates to `gama.ui.application`. |
| `gama.feature.*` | The features (see below) |
| `gama.product` | The product definitions (`gama.product`, `gama.headless.product`), launcher icons and `plugin_customization.ini` |
| `gama.p2site` | The p2 update site (`category.xml`) |
| `gama.parent` | The Maven/Tycho parent POM. Its `<modules>` lists every project of the build. `gama.annotations` and `gama.processor` are built separately, before it (see [Creating a release of GAMA](CreatingAReleaseOfGama)). |

## Dependencies between the main plugins

The graph below shows selected direct `Require-Bundle` relationships; Eclipse and third-party bundles are omitted, as are most transitive edges. Extension plugins vary in their requirements: some depend on `gama.api`, some on `gama.core`, and some on both.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 220
    nodeSpacing: 22
    rankSpacing: 28
    padding: 10
    diagramPadding: 8
  look: classic
  fontFamily: "system-ui, sans-serif"
  theme: base
  themeVariables:
    fontFamily: "system-ui, sans-serif"
    fontSize: "14px"
    primaryColor: "#dbeafe"
    primaryTextColor: "#172b4d"
    primaryBorderColor: "#2563a6"
    lineColor: "#526780"
    secondaryColor: "#dcfce7"
    secondaryTextColor: "#14532d"
    secondaryBorderColor: "#39805a"
    tertiaryColor: "#fff1cc"
    tertiaryTextColor: "#713f12"
    tertiaryBorderColor: "#a66b16"
    clusterBkg: "#f1f5f9"
    clusterBorder: "#94a3b8"
    edgeLabelBackground: "#ffffff"
    actorBkg: "#dbeafe"
    actorBorder: "#2563a6"
    actorTextColor: "#172b4d"
    actorLineColor: "#94a3b8"
    signalColor: "#526780"
    signalTextColor: "#172b4d"
    activationBkgColor: "#dcfce7"
    activationBorderColor: "#39805a"
---
graph BT
    annotations[gama.annotations]
    processor[gama.processor] --> annotations
    dev[gama.dev]
    dependencies[gama.dependencies] --> dev
    dependencies --> annotations
    api[gama.api] --> dependencies
    api --> processor
    compiler[gaml.compiler] --> api
    core[gama.core] --> api
    core --> compiler
    workspace[gama.workspace] --> api
    ext["gama.extension.*"] -. may depend on .-> api
    ext -. may depend on .-> core
    headless[gama.headless] --> core
    headless -->|traffic, maths, database, network| ext
    export[gama.export]
    headless --> export
    uiapp[gama.ui.application] --> core
    uiapp --> workspace
    uishared[gama.ui.shared] --> uiapp
    editor[gama.ui.editor] --> uishared
    editor --> compiler
    navigator[gama.ui.navigator] --> uishared
    experiment[gama.ui.experiment] --> uishared
    displays["gama.ui.display.*"] --> experiment
    grammar[gaml.grammar] -. generates .-> compiler
    grammar -. generates .-> editor
```

Notes:

* `gama.api` does not depend on `gama.core`. Plugins that only use interfaces and factories can depend on `gama.api` alone; plugins that subclass implementation classes (e.g. `gama.core.population.AbstractPopulation`, `gama.core.object.GamlObject`) also need `gama.core`.
* `gama.headless` requires some extensions directly (`gama.extension.traffic`, `maths`, `database`, `network`).
* Some UI plugins require extensions for their viewers (e.g. `gama.ui.navigator` requires `gama.extension.osm` and `gama.extension.gml`; `gama.ui.display.java2d` requires `gama.extension.image`).

## Features and products

```mermaid
---
config:
  flowchart:
    wrappingWidth: 220
    nodeSpacing: 22
    rankSpacing: 28
    padding: 10
    diagramPadding: 8
  look: classic
  fontFamily: "system-ui, sans-serif"
  theme: base
  themeVariables:
    fontFamily: "system-ui, sans-serif"
    fontSize: "14px"
    primaryColor: "#dbeafe"
    primaryTextColor: "#172b4d"
    primaryBorderColor: "#2563a6"
    lineColor: "#526780"
    secondaryColor: "#dcfce7"
    secondaryTextColor: "#14532d"
    secondaryBorderColor: "#39805a"
    tertiaryColor: "#fff1cc"
    tertiaryTextColor: "#713f12"
    tertiaryBorderColor: "#a66b16"
    clusterBkg: "#f1f5f9"
    clusterBorder: "#94a3b8"
    edgeLabelBackground: "#ffffff"
    actorBkg: "#dbeafe"
    actorBorder: "#2563a6"
    actorTextColor: "#172b4d"
    actorLineColor: "#94a3b8"
    signalColor: "#526780"
    signalTextColor: "#172b4d"
    activationBkgColor: "#dcfce7"
    activationBorderColor: "#39805a"
---
flowchart TD
  common["Shared features<br/>core · dependencies · library<br/>extensions · extension.image"]
  common --> desktop["gama.product<br/>+ ui · ui.dependencies · ui.editor<br/>+ ui.experiment · export<br/>+ extension.sound · extension.stats"]
  common --> headless["gama.headless.product<br/>Shared features only"]
  classDef result fill:#dcfce7,stroke:#39805a,color:#14532d
  class desktop,headless result
```

| Feature | Plugins |
|---|---|
| `gama.feature.core` | Core runtime, compiler, workspace, processor and standard extensions such as architectures, batch, charts, maths, statistics, traffic and data access plugins |
| `gama.feature.dependencies` | `gama.dependencies` and the third-party bundles it needs |
| `gama.feature.extensions` | Standard extensions: `bdi`, `fipa`, `physics`, `pedestrian`, `serialize`, ... |
| `gama.feature.extension.image` / `.sound` / `.stats` | One extension each |
| `gama.feature.library` | `gama.library` |
| `gama.feature.ui` | `gama.ui.application`, `gama.ui.shared` |
| `gama.feature.ui.dependencies` | Eclipse UI bundles needed by GAMA |
| `gama.feature.ui.editor` | `gama.ui.editor`, `gama.ui.navigator`, `gama.ui.viewers` |
| `gama.feature.ui.experiment` | `gama.ui.experiment`, `gama.ui.display.java2d`, `gama.ui.display.opengl`, `gama.ui.display.opengl4` |
| `gama.feature.export` | `gama.export` |
| `gama.feature.ui.export` | `gama.ui.export` |

The feature and product files are the reference for their exact contents: check `gama.feature.*/feature.xml` and `gama.product/*.product`. The diagrams below summarize those declarations; they do not show every transitive dependency.

## Product feature sets

The product files list the features assembled into each application:

* **Headless** (`gama.product/gama.headless.product`) lists `gama.feature.core`, `gama.feature.library`, `gama.feature.extensions`, `gama.feature.dependencies`, `gama.feature.extension.image` only.
* **Desktop** (`gama.product/gama.product`) lists `gama.feature.core`, `gama.feature.library`, `gama.feature.extensions`, `gama.feature.dependencies`, `gama.feature.ui`, `gama.feature.ui.editor`, `gama.feature.ui.experiment`, `gama.feature.ui.dependencies`, `gama.feature.export`, the image/sound/statistics extension features.

In a development workspace, the [GAMA Developer Tools](InstallingDevVersion) plugin adds the **GAMA > Get started...**, **Install GAMA sources** and **Check workspace...** commands. These are recommended shortcuts. Without the plugin, follow the manual setup in [Installing the development version](InstallingDevVersion): import projects into Eclipse or build them with Maven, then configure a launch. The source installer imports the projects in `gama.parent/pom.xml` plus `gama.annotations`, `gama.processor` and `gaml.grammar` when required.

## How language extensions are loaded

A plugin contributes to GAML by declaring the `gaml.extension` extension point (defined in `gama.api/plugin.xml`) in its `plugin.xml`, e.g. `gama.extension.stats/plugin.xml`:

```xml
<plugin>
   <extension point="gama.standard.distribution">
   </extension>
   <extension point="gaml.extension">
   </extension>
</plugin>
```

(`gama.standard.distribution` marks plugins that are part of the standard GAMA distribution.)

At compile time, `gama.processor` generates, for a plugin whose symbolic name ends with `<shortcut>` (the last segment of the name), the class `gaml.additions.<shortcut>.GamlAdditions` in the `gaml/` source folder (e.g. `gama.extension.stats/gaml/gaml/additions/stats/GamlAdditions.java`). This code registers every annotated operator, skill, species, type, statement... **Never edit it**: it is regenerated at each build (**GAMA > Clean GAMA plugins** deletes and regenerates all the `gaml/` folders).

At startup, `gama.core.CoreActivator` initializes the factories, then calls `GamaBundleLoader.buildContributions()` (`gama.api/src/gama/api/additions/GamaBundleLoader.java`):

```mermaid
---
config:
  sequence:
    actorMargin: 24
    width: 120
    height: 40
    boxMargin: 6
    messageMargin: 24
    mirrorActors: false
    wrap: true
  look: classic
  fontFamily: "system-ui, sans-serif"
  theme: base
  themeVariables:
    fontFamily: "system-ui, sans-serif"
    fontSize: "14px"
    primaryColor: "#dbeafe"
    primaryTextColor: "#172b4d"
    primaryBorderColor: "#2563a6"
    lineColor: "#526780"
    secondaryColor: "#dcfce7"
    secondaryTextColor: "#14532d"
    secondaryBorderColor: "#39805a"
    tertiaryColor: "#fff1cc"
    tertiaryTextColor: "#713f12"
    tertiaryBorderColor: "#a66b16"
    clusterBkg: "#f1f5f9"
    clusterBorder: "#94a3b8"
    edgeLabelBackground: "#ffffff"
    actorBkg: "#dbeafe"
    actorBorder: "#2563a6"
    actorTextColor: "#172b4d"
    actorLineColor: "#94a3b8"
    signalColor: "#526780"
    signalTextColor: "#172b4d"
    activationBkgColor: "#dcfce7"
    activationBorderColor: "#39805a"
---
sequenceDiagram
    participant C as CoreActivator
    participant L as Bundle loader
    participant R as Extension registry
    participant G as GamlAdditions
    C->>C: Initialize factories
    C->>L: buildContributions()
    L->>R: plugins contributing to "gaml.extension"
    L->>G: loadGamlExtensions(gama.api), then (gama.core)
    loop other plugins, ordered by their dependencies
        L->>G: loadGamlExtensions(bundle)<br/>Instantiate GamlAdditions and initialize()
    end
    L->>R: Register extension delegates<br/>(create, save, draw, events, metadata, server commands)
```

* `gama.api` and `gama.core` are loaded first; if they fail, GAMA exits. A failing additional plugin is reported and skipped.
* In headless mode, the display plugins are not loaded.
* Other extension points declared by `gama.api` let plugins provide implementations of delegates: `gama.create` (`create` from new data sources), `gama.save` (new file formats for `save`), `gama.draw`, `gama.event_layer`, `gama.display` (display surfaces), `gama.experiment`, `gama.constants`, `gama.metadata` and `gama.server_command`.
* Models placed in the `models/` folder of a plugin are added to the library; tests in `models/Tests` are added to the tests.
