---
title: "The global species"
---

[//]: # (startConcept|global_species)
[//]: # (keyword|concept_global)

A model declares one `global` species. Each simulation has one world agent, which holds model-wide state and defines the environment. Use the global `init` block to initialize that state and create the model's initial agents.

## Declare the world

```gaml
model simple_population

global {
    geometry shape <- square(100);
    int initial_population <- 20;

    init {
        create walker number: initial_population;
    }
}

species walker {}

experiment simple_population mode: gui {}
```

The `shape` variable defines the environment geometry. Global variables and actions can be accessed from other agents through `world`, for example `world.initial_population`. See the [built-in species reference](BuiltInSpecies) for model and simulation variables and actions.

## Wraparound environments

Set `torus: true` when agents that cross an environment edge should reappear at the opposite edge. Without this facet, the environment does not wrap around.

![An agent leaving one edge of a torus-shaped environment reappears at the opposite edge.](/resources/images/manipulateBasicSpecies/torus.png)

```gaml
global torus: true {
    geometry shape <- square(100);
}
```

[//]: # (endConcept|global_species)
