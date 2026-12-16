---
title: "Regular species"
---

[//]: # (startConcept|regular_species)
[//]: # (keyword|concept_species)

A regular species defines a type of agent in a model. It can declare attributes, actions, behaviors and aspects. Each agent created from the species has its own attribute values.

## Declare a species

Use the `species` keyword followed by the species name. The `init` block sets values when a new agent is created.

```gaml
model single_marker

global {
    geometry shape <- square(100);

    init {
        create marker number: 1 with: (location: {50, 50});
    }
}

species marker {
    init {
        write "Marker created at " + location;
    }

    aspect default {
        draw circle(3) color: #blue;
    }
}

experiment single_marker mode: gui {
    output {
        display map {
            species marker aspect: default;
        }
    }
}
```

## Create and display agents

The `create` statement creates agents from a species. Use `number:` to choose how many to create and `with:` to set initial values for selected attributes. Agents also have built-in variables and actions; see the [built-in species reference](BuiltInSpecies).

An aspect describes how agents appear in a display. Declare it in the species, then refer to it in the experiment's display. See [display layers](DefiningDisplaysGeneralities) for more display options.

[//]: # (endConcept|regular_species)
