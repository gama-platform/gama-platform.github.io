---
title: "Developing Types"
---


GAML has built-in [data types](DataTypes) (`int`, `float`, `point`, `list`, `geometry`, `date`...). A plugin can add new ones. For example, `gama.extension.kml` adds the `kml` type, `gama.extension.image` adds `image`, and `gama.extension.dataframe` adds `dataframe`. Once declared, a type can be used like any other type:

```gaml
kml k <- kml(nil);            // casting operator generated automatically
list<kml> exports;            // as content type of a container
```

A type declaration associates a Java type class with one or more Java value classes:

1. the **value class**: the Java class of the values of the type (e.g. `GamaKmlExport`);
2. the **type class**: an implementation of `IType`, commonly a subclass of `GamaType`, annotated with `@type`. It describes the type to GAML and converts other values into it (e.g. `GamaKmlExportType`).

The annotation processor (`gama.processor`) registers the type in the plugin's generated `gaml/` folder (class `gaml.additions.<shortcut>.GamlAdditions`). Never edit that code by hand. See [Developing Plugins](Developing-Plugins) for the plugin set-up.

```mermaid
---
config:
  class:
    nodeSpacing: 24
    rankSpacing: 32
    padding: 8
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
classDiagram
    class GamaType~Support~ {
        <<abstract>>
        +cast(IScope, Object obj, Object param, boolean copy) Support
        +getDefault() Support
        +canCastToConst() boolean
    }
    class GamaKmlExportType {
        @type(name = "kml")
    }
    class GamaKmlExport
    GamaType <|-- GamaKmlExportType
    GamaKmlExportType ..> GamaKmlExport : wraps
```

## The value class

The value class can be a plain Java class. The KML example uses one (`gama.extension.kml/src/gama/extension/kml/GamaKmlExport.java`). Implement `gama.api.types.misc.IValue` when the value itself needs the standard GAMA value operations. Its relevant methods include:

- `String stringValue(IScope scope)`: a human-readable representation;
- `IValue copy(IScope scope)`: a copy of the value;
- `IType<?> getGamlType()`: the GAML type of the value;
- `String serializeToGaml(boolean includingBuiltIn)`: its GAML representation;
- `IJsonValue serializeToJson(IJson json)`: its JSON representation.

These methods come from `IValue` and its parent interfaces. The type class still defines how casts behave; implementing `IValue` does not by itself define the type's cast or default value.

### Attributes of the values

To let modelers write `my_value.name`, declare the attributes on the value class (or on its interface) with `@vars`/`@variable` and give each one a `@getter` (and optionally a `@setter`). For example, `gama.api/src/gama/api/types/color/IColor.java` declares the attributes of colours:

```java
@vars ({ @variable (name = IKeyword.COLOR_RED, type = IType.INT, doc = { @doc ("Returns the red component of the color (between 0 and 255)") }),
         ... })
public interface IColor extends IValue, ... {

    @getter (IKeyword.COLOR_RED)
    default Integer red() { ... }
    ...
}
```

A getter on a value class has no parameter, or only an `IScope`. See [@vars](DevelopingIndexAnnotations#@vars), [@getter](DevelopingIndexAnnotations#@getter) and [@setter](DevelopingIndexAnnotations#@setter).

## The type class

The type class extends `gama.api.gaml.types.GamaType<Support>`, where `Support` is the value class. It is annotated with `@type`. Here is the complete Java class of the `kml` type (`gama.extension.kml/src/gama/extension/kml/GamaKmlExportType.java`):

```java
package gama.extension.kml;

import gama.annotations.doc;
import gama.annotations.type;
import gama.annotations.support.IConcept;
import gama.annotations.support.ISymbolKind;
import gama.api.exceptions.GamaRuntimeException;
import gama.api.gaml.types.GamaType;
import gama.api.gaml.types.IType;
import gama.api.gaml.types.ITypesManager;
import gama.api.runtime.scope.IScope;

@type (
        name = "kml",
        id = GamaKmlExportType.ID,
        wraps = { GamaKmlExport.class },
        kind = ISymbolKind.REGULAR,
        concept = { IConcept.TYPE },
        doc = { @doc ("Type of variables that enables to store objects and to export them into a KML (Keyhole Markup Language) file") })
public class GamaKmlExportType extends GamaType<GamaKmlExport> {

    static final int ID = IType.BEGINNING_OF_CUSTOM_TYPES + 29;

    public GamaKmlExportType(final ITypesManager typesManager) {
        super(typesManager);
    }

    @Override
    public boolean canCastToConst() { return true; }

    @Override
    @doc ("Returns a kml exportation object if the argument is already of type kml, otherwise nil")
    public GamaKmlExport cast(final IScope scope, final Object obj, final Object param, final boolean copy)
            throws GamaRuntimeException {
        if (obj instanceof GamaKmlExport) return (GamaKmlExport) obj;
        return null;
    }

    @Override
    public GamaKmlExport getDefault() { return new GamaKmlExport(); }
}
```

The processor checks that the class implements `IType`, then generates registration code that constructs it with the type manager. With `GamaType`, provide a constructor that accepts `ITypesManager` and passes it to `super`.

### The `@type` annotation

| Attribute | Default | Use |
|---|---|---|
| `name` | (required) | The GAML keyword of the type. |
| `id` | (required) | A unique integer id (see below). |
| `wraps` | (required) | The Java classes of the values. The first one is the preferred one. GAMA uses these classes to find the GAML type of a Java value, for example the return type of an operator. |
| `kind` | `ISymbolKind.REGULAR` | `REGULAR` for most types, `NUMBER` for numeric types. |
| `concept` | `{}` | Keywords from `IConcept`, used by the documentation. |
| `category` | `{}` | Categories used by the documentation. |
| `internal` | `false` | Hides the type from the documentation. |
| `doc` | `{}` | The documentation of the type. |

### Choosing the id

The ids of the built-in types are constants of `gama.api.gaml.types.IType` (`IType.INT` = 1, `IType.FLOAT` = 2, `IType.GEOMETRY` = 13, `IType.DATE` = 23...). GAMA uses these ranges:

| Range | Used for |
|---|---|
| below 5000 | built-in types of GAMA |
| from `IType.BEGINNING_OF_CUSTOM_TYPES` (5000) to below `IType.BEGINNING_OF_SPECIES_TYPES` (10000) | plugin types, according to the `@type` annotation contract |
| from `IType.BEGINNING_OF_SPECIES_TYPES` (10000) | types created for species, numbered automatically |
| from `IType.BEGINNING_OF_FILE_TYPES` (20000) | types created for `@file` declarations, numbered automatically |

Define the id of your type as `IType.BEGINNING_OF_CUSTOM_TYPES + n`, using a free value below `IType.BEGINNING_OF_SPECIES_TYPES`. Search the workspace for existing ids before choosing one (for example, `kml` uses offset 29, `image` 30 and `dataframe` 35). The old constant `AVAILABLE_TYPE` and the old advice to use ids above `SPECIES_TYPE` are obsolete.

### Methods to implement

- `Support cast(IScope scope, Object obj, Object param, boolean copy)` (abstract): defines how a value is converted. The implementation decides whether to reuse or copy an existing value, how to handle other inputs, and what to return when conversion is not possible. `param` is an optional parameter of the cast. Document this method with `@doc`; the type processor checks for documentation on this four-parameter method.
- `Support getDefault()`: the default value of variables of this type (`null` means `nil`).
- `boolean canCastToConst()`: `true` if a cast of a constant can be computed at compile time.
- `Support deserializeFromJson(IScope scope, IMap<String, Object> map2)` (optional override): rebuilds a value from its JSON form. `GamaType` supplies a default implementation that reports that deserialization is not implemented; override it when the type needs to be restored from JSON.

`GamaType` has other methods that you can override, for example to declare a content type or a key type for container-like types. Container types extend `GamaContainerType` instead (see `gama.extension.dataframe/src/gama/extension/dataframe/GamaDataFrameType.java`).

## Operators on the new type

Operators can use the value class as parameter or return type: GAMA finds the GAML type through `wraps`. If the Java return type is not precise enough, set `type = <your id>` in `@operator`. You can also put `@operator` directly on methods of the value class: the value then becomes the first operand. See [Developing Operators](DevelopingOperators).

## Creating a type with the developer tools

The [GAMA Developer Tools](https://github.com/gama-platform/gama.devtools/blob/main/gama.ui.devtools/README.md) Eclipse plugin provides this wizard and adds the **GAMA** menu and GAMA-specific toolbar buttons; these are recommended shortcuts, not part of base Eclipse. The wizard is **GAMA > Create GAMA artefacts > New GAMA Type** (also in **File > New > Other... > GAMA Development**). It "creates a new GAML type and the Java class of its values". It asks for the plugin, the package, the class name (default `MyThingType`) and the type name. It generates:

- `MyThingType extends GamaType<MyThing>`, with the `@type` annotation, the constants `NAME` and `ID = IType.BEGINNING_OF_CUSTOM_TYPES + <offset>`, `cast` (with copy support), `getDefault()` (returning `null`), `canCastToConst()` (returning `true`) and `deserializeFromJson`;
- `MyThing implements IValue`, with a `name` attribute declared with `@vars` and `@getter("name")`.

Without the wizard, create the type and value classes in the plugin's `src/` folder and add the annotations described on this page. The annotation processor generates the registration when the plugin is configured as described in [Developing Plugins](Developing-Plugins).

The offset of the id is computed from the name of the type. If it collides with the id of another type, change it.

![New GAMA Type wizard with the plugin, Java package, value class and GAML type name](/resources/images/developingGAMA/developingtypes-new-type-wizard.png)

## Alternative: GAML classes

If your values are structured objects with attributes and actions, you can declare a GAML class instead of a type: annotate a Java class implementing `IObject` with `@gaml_class`. Modelers can then create instances with `my_class(...)`, use them as types, and even inherit from them in GAML with `class ... parent: ...`. See [Developing Species](DevelopingSpecies#gaml-classes-gaml_class) and the [migration guide](Migrating-plugins-from-2025-06).
