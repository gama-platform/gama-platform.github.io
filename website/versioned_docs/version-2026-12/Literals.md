---
title: "Literals"
---


_(some literal expressions are also described in [data types](DataTypes))_

A literal is an unnamed value written directly in the code, of a given data type. GAML provides literals for the types used most often; the other types are built through the constructors of the next section.

## Simple Types
Values of simple (i.e. not composed) types are written directly:

* **bool**: `true` and `false`.
* **int**: decimal value, such as `100`, or hexadecimal value if preceded by `'#'` (e.g. `#AAAAAA`, which returns the int `11184810`).
* **float**: the value in plain digits, using `'.'` for the decimal point (e.g. `123.297`)
* **string**: a sequence of characters enclosed between quotes (`'my string'`) or double quotes (`"my string"`)

## Literal Constructors
Although they are not strictly literals in the sense given above, some special constructs (called _literal constructors_) allow the modeler to declare constants of other data types. They are actually [operators](Operators) but can be thought of literals when used with constant operands.

* **pair**: the key and the value separated by `::` (e.g. `12::'abc'`)
* **list**: the elements, separated by commas, enclosed inside square brackets (e.g. `[12,15,15]`)
* **map**: a list of pairs (e.g. `[12::'abc', 13::'def']`)
* **point**: 2 or 3 int or float ordinates enclosed inside curly brackets (e.g. `{10.0,10.0,10.0}`)

## Universal Literal
A last literal, `nil`, is of type `unknown` and is shared by the data types and by all the agent types (the species). Every type accepts it — `string s <- nil;` is correct — with the exception of `bool`, `int` and `float`, which do not derive from `unknown` and therefore reject it.

* **unknown**: `nil`, which represents the non-initialized (or, literally, _unknown_) value.
