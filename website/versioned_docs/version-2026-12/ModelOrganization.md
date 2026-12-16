---
title: "Organization of a model"
---


Most GAML model files contain a model declaration, a `global` section, one or more species declarations, and one or more experiments. The sections below explain these parts and the optional imports between them.

## Model declaration

The header of a model file begins with the declaration of the name of the model. Unlike most GAML statements, the model declaration does not end with a semicolon.
```
model name_of_the_model
```
The model name does not have to match the file name. It must be a valid GAML identifier: it starts with a letter, `_` or `$`, followed by letters, digits, `_` or `$`.

For example:
```
model dummy
```
## Importing another model file

Optional `import` statements follow the model declaration. Each import names a GAML file and **does not** end with a semicolon.

An import without an alias makes the imported declarations available to the current model:
```
import "relative_path_to_a_model_file"
import "relative_path_to_another_model_file"
```
An import with an alias makes the imported model available by that name, for example when using it as a [co-model](Comodel):
```
import "relative_path_to_a_model_file" as model_identifier
```
The model's [`global` section](GlobalSpecies) declares model-wide attributes and behaviors:
```
global {
    // Definition of [global attributes](GlobalSpecies#declaration), [actions and behaviors](DefiningActionsAndBehaviors)
}
```

A model file starts with a `model` declaration. Imports and a `global` section are optional when they are not needed.

## Species declarations

The header is followed by the declaration of the different species of agents that populate the model.

The special species [`global`](GlobalSpecies) represents the model world. It is unique and has no declared species name. Put model-wide attributes, actions and behaviors there.
```
global {
    // definition of global attributes, actions, behaviors
}
```
[Regular species](RegularSpecies) can be declared with the keyword `species`. You can declare several regular species, and they all have to be named. A species defines its [attributes](RegularSpecies#declaration), [actions and behaviors](DefiningActionsAndBehaviors) and [aspects](RegularSpecies#the-aspect-statement).
```
species nameOfSpecies {
	// definition of your species attributes, actions, behaviors and aspects
}
```
Regular species can be declared at the model level, inside `global`, or inside another species. A species declared inside another species is a micro-species: each enclosing agent has its own population of that species.
```
species household {
    int resident_count -> length(resident);

    action create_residents() {
        create resident number: 3;
    }

    species resident {
        int age;
    }
}
```

After creating a household, call `create_residents()` on it to populate its micro-species. The population can then be accessed through that household agent, for example `first(household).resident`. Use top-level species declarations for populations that are not scoped to another agent:
```
species road {...}
species vehicle {...}
```

## Experiment declarations

Experiments are commonly declared after the model and species definitions. They start with `experiment` and can define [parameters](DefiningParameters) and outputs such as [displays](DefiningDisplaysGeneralities), [monitors, and inspectors](DefiningMonitorsAndInspectors). A model can declare multiple experiments.

```
experiment first_experiment {
    // definition of parameters (inputs)

    // definition of output
    output {...}
}

experiment second_experiment {
    // definition of parameters (inputs)

    // definition of output
}
```

Common experiment types include:

* A [GUI experiment](DefiningGUIExperiment) allows you to display a graphical interface with input parameters and outputs. It is declared with the following structure:
```
experiment gui_experiment mode:gui {
   [parameters]
   [output]
   [...]
}
```

* A [Batch experiment](BatchExperiments) allows you to execute numerous successive simulation runs (often used for model exploration). It is declared with the following structure:
```
experiment batch_experiment mode:batch {
   [parameters]
   [exploration method]
   [...]
}
``` 

* A [Test experiment](Writing_Tests) allows you to write unit tests on a model (used to ensure its quality). It is declared with the following structure:
```
experiment test_experiment mode:test autorun: true {
   [setup]
   [tests]
   [...]
}
```

The `record:` facet stores simulation states for the experiment’s backward controls (see [Save and restore simulations](Save-and-restore-simulations)). It cannot be used with batch experiments:

```
experiment recorded_experiment mode:gui record: true {
   [parameters]
   [output]
   [...]
}
```

The value is a boolean expression evaluated by each simulation at every cycle, so recording can be conditional. For example, `record: every(10 #cycles)` records one step out of ten.

## Basic skeleton of a model

A model file can follow this general structure:
```
model name_of_the_model

global {
	// definition of [global attributes](GlobalSpecies#declaration), actions, behaviours
}

species my_specie {
	// definition of attributes, actions, behaviors
}

experiment my_experiment /* Choose one execution mode: mode: gui, mode: batch, or mode: test. */
{
	// here the definition of your experiment, with...
	// ... your inputs
	output {
		// ... and your outputs
	}
}
```
Use this structure as a starting point and add the declarations your model needs.
