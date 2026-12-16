---
title: "GAML Language Reference"
---


This page provides cross-links to all GAML constructs organized by category. For complete operator and statement documentation, see the [Statements](Statements) and [Expressions](Expressions) reference pages.

## Core Types

| Type | Documentation |
|---|---|
| `action` | [Defining Actions and Behaviors](DefiningActionsAndBehaviors) |
| `float` | [Data Type#float](DataTypes#float) |
| `int` | [Data Type#int](DataTypes#int) |
| `bool` | [Data Type#bool](DataTypes#bool) |
| `string` | [Data Type#string](DataTypes#string) |
| `point` | [Data Type#point](DataTypes#point) |
| `color` | [Data Type#rgb](DataTypes#rgb) |
| `list` | [Data Type#list](DataTypes#list) |
| `matrix` | [Data Type#matrix](DataTypes#matrix) |
| `map` | [Data Type#map](DataTypes#map) |
| `geometry` | [Data Type#geometry](DataTypes#geometry) |
| `type` | [Data Type#gaml_type](DataTypes#gaml_type) |
| `image` | [Data Type#image](DataTypes#image) |

## Declarations

| Keyword | Documentation |
|---|---|
| `species` | [Manipulate basic Species](ManipulateBasicSpecies) + [Defining Advanced Species](DefiningAdvancedSpecies) |
| `experiment` | [Defining GUI Experiment](DefiningGUIExperiment) |
| `model` | [Organization of a Model](ModelOrganization) |
| `global` | [Organization of a Model](ModelOrganization) |
| `action` | [Defining Actions and Behaviors](DefiningActionsAndBehaviors) |
| variable declarations | [Variables And Attributes](VariablesAndAttributes) |
| `class` | [Statements#class](Statements#class) |
| `object` | [Classes and Objects](ClassDefinition) |
| `default` | [Literals](Literals) |
| `virtual` | [Inheritance#virtual-action](Inheritance#virtual-action) |

## Control Flow

| Keyword | Documentation |
|---|---|
| `if` | [Basic programming concepts in GAML](BasicProgrammingConceptsInGAML) |
| `else` | [Basic programming concepts in GAML](BasicProgrammingConceptsInGAML) |
| `loop` | [Statements#loop](Statements#loop) |
| `switch` / `match` | [Statements#switch](Statements#switch) |
| `do` | [Statements#do](Statements#do) |
| `do_rule` | [Built-in Architectures#rules](BuiltInArchitectures#rules) |

## Actions & Invocation

| Keyword | Documentation |
|---|---|
| `do` | [Statements#do](Statements#do) |
| `invoke` | [Statements#invoke](Statements#invoke) |

## Operators

| Operator Category | Documentation |
|---|---|
| Arithmetic | [Arithmetic operators](Exhaustive-list-of-GAMA-Keywords#arithmetic-operators) |
| Logical | [Logical operators](Exhaustive-list-of-GAMA-Keywords#logical-operators) |
| Comparison | [Comparison operators](Exhaustive-list-of-GAMA-Keywords#comparison-operators) |
| String | [Strings-related operators](Exhaustive-list-of-GAMA-Keywords#strings-related-operators) |
| List / Container | [Containers-related operators](Exhaustive-list-of-GAMA-Keywords#containers-related-operators) |
| Map | [Map-related operators](Exhaustive-list-of-GAMA-Keywords#map-related-operators) |
| Matrix | [Matrix-related operators](Exhaustive-list-of-GAMA-Keywords#matrix-related-operators) |
| Dataframe | [Dataframe-related operators](Exhaustive-list-of-GAMA-Keywords#dataframe-related-operators) |
| Spatial / Geometry | [Spatial operators](Exhaustive-list-of-GAMA-Keywords#spatial-operators) |
| Point | [Points-related operators](Exhaustive-list-of-GAMA-Keywords#points-related-operators) |
| Color | [Color-related operators](Exhaustive-list-of-GAMA-Keywords#color-related-operators) |

See also [Data Types](DataTypes) for type-specific operators.

## Pattern Matching

| Operator | Documentation |
|---|---|
| `match_regex` | [Statements#match_regex](Statements#match_regex) |
| `match_one`, `match_between` | [Statements#match_one](Statements#match_one), [Statements#match_between](Statements#match_between) |

## Output & Data

| Keyword | Documentation |
|---|---|
| `data` | [Statements#data](Statements#data) |
| `datalist` | [Statements#datalist](Statements#datalist) |
| `output` | [Organization of a Model](ModelOrganization) |

## Debugging & System

| Keyword | Documentation |
|---|---|
| `benchmark` | [Statements#benchmark](Statements#benchmark) |
| `abort` | [Statements#abort](Statements#abort) |

## Environment & Layout

| Keyword | Documentation |
|---|---|
| `highlight` | [Statements#highlight](Statements#highlight) |
| `layout` | [Statements#layout](Statements#layout) |
| `migrate` | [Statements#migrate](Statements#migrate) |
| `mesh` | [Statements#mesh](Statements#mesh) |
| `reflex` | [Built-in Architectures#reflex](BuiltInArchitectures#reflex) |
| `init` | [Statements#init](Statements#init) |

## Advanced Species

| Feature | Documentation |
|---|---|
| `grid` | [Grid Species](GridSpecies) |
| `graph` | [Graph Species](GraphSpecies) |
| `mirror` | [Mirror Species](MirrorSpecies) |
| `parent:` | [Inheritance](Inheritance) |

## File Types

| Type | Documentation |
|---|---|
| `simulation` | [Save and restore Simulations](Save-and-restore-simulations) |
| `csv` | [Defining Export files](DefiningExportFiles) |
| `image` / `picture` | [Defining Displays Generalities](DefiningDisplaysGeneralities) |

## Pseudo Variables

See [Pseudo Variables](PseudoVariables) for the full list of built-in pseudo variables (`self`, `super`, `myself`, `each`).

## Operators Reference

See [Expressions](Expressions) → [Operators [A-A]](OperatorsAA) through [Operators [S-Z]](OperatorsSZ).
