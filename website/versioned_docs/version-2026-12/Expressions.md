---
title: "Expressions"
---


Expressions in GAML are the part of a statement that computes a value: they are what the facets of a [statement](Statements) receive, what appears to the right of `<-` in a definition, what the condition of a reflex or of a `loop` is evaluated against, and what an operator or an action takes as operand or argument. An expression is not a statement: a statement is executed and can change the state of the simulation, an expression is evaluated and returns a value.

An expression can be a [literal](Literals) (the composed types included, through their literal constructors), a numeric value qualified by a [unit](UnitsAndConstants), a named [constant](UnitsAndConstants), the name of a [variable or of an attribute](VariablesAndAttributes), one of the [pseudo-variables](PseudoVariables) that the context of execution provides (`self`, `myself`, `each`, `experiment`), or the application of one or several [operators](Operators), which is how complex expressions are composed: an operand is itself an expression.

Each expression has a type. GAML being statically typed, that type is known at compile time: it is the type declared for the result in the *Possible uses* of the operator, attribute or constant involved, listed in the corresponding reference. See [Types](DataTypes) for the types themselves and for the casting operations that bring a value to the type an expression expects: many operators cast their operands on their own: an expression used in a condition is cast to `bool` as it stands, and an integer is accepted where a float is expected.
