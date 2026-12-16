---
title: "Developing Extensions"
---


GAML can be extended without modifying GAMA itself: new skills, statements, operators, types, species, control architectures, file types, displays... are written in Java, in an Eclipse/OSGi **plugin**, and loaded by GAMA at startup. Two mechanisms work together:

1. **The plugin** declares that it contributes to GAML through the `gaml.extension` extension point (in its
   `plugin.xml`) and depends on `gama.core` (which re-exports `gama.api`, `gama.annotations` and
   `gama.processor`). See [Developing Plugins](Developing-Plugins).
2. **Java annotations** (package `gama.annotations`) mark the classes and methods that implement GAML
   elements. At compile time, the annotation processor (`gama.processor`) reads them and generates, in the
   `gaml/` folder of the plugin, a class `gaml.additions.<shortcut>.GamlAdditions` that registers these
   elements, their documentation and their tests. At startup, GAMA loads the `GamlAdditions` of every plugin
   declaring `gaml.extension`. The generated code must never be edited: it is regenerated at each build.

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
    A["Java classes annotated with<br/>@skill, @symbol, @operator..."] -->|"compiled with<br/>gama.processor (APT)"| B["gaml/gaml/additions/&lt;shortcut&gt;/<br/>GamlAdditions.java"]
    B -->|"plugin declares<br/>gaml.extension"| C["GAMA at startup<br/>(GamaBundleLoader)"]
    C --> D["New keywords available<br/>in the GAML editor and at runtime"]
  classDef result fill:#dcfce7,stroke:#39805a,color:#14532d
  class D result
```

## Prerequisites

You need the development environment described in [Installing the development version](InstallingDevVersion). The **GAMA** menu, dedicated toolbar buttons and artefact wizards on this page are added by the [GAMA Developer Tools](https://github.com/gama-platform/gama.devtools/blob/main/gama.ui.devtools/README.md) Eclipse plugin; they are recommended shortcuts, not requirements for writing an extension. You can create the Java classes and annotations manually by following the pages linked below. Code written for GAMA 2025 or earlier must be migrated (new annotation packages, `gama.api` module...): see the
[GAMA 2026 Java plugin migration guide](Migrating-plugins-from-2025-06).

## Creating artefacts with the developer tools

With GAMA Developer Tools installed, open **GAMA > Create GAMA artefacts** to see the available wizards:

* **New GAMA Plugin**
* **New GAMA Skill**
* **New GAMA Operator**
* **New GAMA Action**
* **New GAMA Type**
* **New GAML Test Model**

![The GAMA menu with the six Create GAMA artefacts wizards](/resources/images/developingGAMA/developingextensions-create-artefacts-menu.png)

For details about each wizard and its generated files, see the [GAMA Developer Tools guide](https://github.com/gama-platform/gama.devtools/blob/main/gama.ui.devtools/README.md).

The same **GAMA** menu includes commands for searching GAML keywords and cleaning GAMA plugins.

## Extension mechanisms

| What | Java element | Main annotations | Page |
|---|---|---|---|
| Plugin | OSGi bundle declaring `gaml.extension` |  -  | [Developing Plugins](Developing-Plugins) |
| Skill (attributes and actions added to species with `skills: [...]`) | Subclass of `gama.api.kernel.skill.Skill` | `@skill`, `@vars`/`@variable`, `@getter`, `@setter`, `@action`/`@arg` | [Developing Skills](DevelopingSkills) |
| Statement | Subclass of `gama.api.gaml.statements.AbstractStatement` (or `AbstractStatementSequence`) | `@symbol`, `@inside`, `@facets`/`@facet`, `@validator` | [Developing Statements](DevelopingStatements) |
| Operator | `static` Java method | `@operator`, `@test`, `@no_test` | [Developing Operators](DevelopingOperators) |
| Type | GAML type class and value class | `@type` | [Developing Types](DevelopingTypes) |
| Built-in species | Agent class | `@species`, `@vars` | [Developing Species](DevelopingSpecies) |
| Control architecture | Subclass of `gama.api.kernel.skill.AbstractArchitecture` (itself a skill) | `@skill` | [Developing Control Architectures](DevelopingControlArchitectures) |
| Non-agent class | Class implementing `IObject` | `@gaml_class` | [Migration guide](Migrating-plugins-from-2025-06#java-backed-built-in-classes) |
| File type, display, experiment type, constants, listeners | Various | `@file`, `@display`, `@experiment`, `@constant`, `@listener` | [Index of annotations](DevelopingIndexAnnotations) |

Every GAML element should be documented with `@doc` (and operators tested with `@example`/`@test`): this documentation is shown in the GAML editor and used to generate the [reference documentation](Documentation). All annotations are described in the [Index of annotations](DevelopingIndexAnnotations).

Some extensions do not use annotations but Eclipse extension points declared by `gama.api`, for instance
`gama.display` (display surfaces), `gama.create`, `gama.save` and `gama.draw` (delegates of the `create`,
`save` and `draw` statements), `gama.event_layer`, `gama.experiment`, `gama.constants`, `gama.metadata` and
`gama.server_command` (gama-server commands). Look at their schemas in `gama.api/schema/` and at their uses in the GAMA plugins.

## Pages of this section

1. [Developing Plugins](Developing-Plugins)
2. [Developing Skills](DevelopingSkills)
3. [Developing Statements](DevelopingStatements)
4. [Developing Operators](DevelopingOperators)
5. [Developing Types](DevelopingTypes)
6. [Developing Species](DevelopingSpecies)
7. [Developing Control Architectures](DevelopingControlArchitectures)
8. [IScope](DevelopingIScope)
9. [Index of annotations](DevelopingIndexAnnotations)
