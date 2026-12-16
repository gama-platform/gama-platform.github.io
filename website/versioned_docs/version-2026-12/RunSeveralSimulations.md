---
title: "Run Several Simulations"
---

[//]: # (startConcept|run_simulations_as_agents)

A GUI experiment starts a model simulation. It can also create more simulations with different parameter values, manage them through the `simulations` list and compare their outputs.

## Create additional simulations

The model-library example **Recipes > Define Simulations > Multi-Simulation** creates a second simulation from the experiment's `init` block. Each simulation has its own model variables, so the new instance can use different values for `nb_agents`, `agent_speed` and `agent_color`:

```gaml
experiment main mode: gui {
    init {
        create simulation(nb_agents: 5, agent_speed: 5.0, agent_color: #red);
    }
}
```

The experiment creates its first simulation automatically. The `create simulation(...)` statement adds another one; its named arguments initialize the new simulation's model variables. The full example also arranges the simulation displays side by side and shows each instance's `agent_speed`.

## Compare simulation outputs

The `simulations` list lets an experiment build an output that reads values from each running simulation. The **Demos > Ants (Foraging and Sorting) > Ant Foraging** model uses an experiment named **3 Simulations** to create two additional instances and plot `food_gathered` for each one:

```gaml
experiment "3 Simulations" mode: gui parent: base {
    init {
        create ants_model(ants_number: 200, evaporation_per_cycle: 100, diffusion_rate: 0.2);
        create ants_model(ants_number: 10, evaporation_per_cycle: 72, diffusion_rate: 0.6);
    }
    permanent {
        display Comparison background: #white renderer: 3d4 {
            chart "Food Gathered" kind: series {
                loop s over: simulations {
                    if (!dead(s)) {
                        data "Food " + int(s) value: s.food_gathered
                            color: s.color marker: false style: line thickness: 5;
                    }
                }
            }
        }
    }
}
```

The `permanent` block belongs to the experiment and can read the values of its currently running simulations.

![The Ant Foraging experiment with three simulations and a permanent chart comparing food gathered over time](/resources/images/exploringModel/three_simulations_permanent_plot.png)

*The “3 Simulations” experiment displays three Ant Foraging runs and plots food gathered for each run.*

[//]: # (endConcept|run_simulations_as_agents)
[//]: # (startConcept|control_randomness)
[//]: # (keyword|concept_random)
## Seeds and random number generators

Every simulation has a random-number generator (RNG). The experiment supplies the default RNG and seed to its simulations. A `create simulation(...)` statement can set different values for an additional instance:

```gaml
experiment compare mode: gui {
    init {
        create simulation(seed: 123.0, rng: "mersenne");
    }
}
```

For a reproducible random stream, use the same seed, the same RNG and the same sequence of random calls. A model can diverge even when two simulations start from the same seed if one of them consumes more random values. Setting `seed` reinitializes that simulation's RNG; setting it to `0` asks GAMA to choose a random seed.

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
    E[Experiment defaults<br/>seed and RNG] --> S1[Automatically created simulation]
    E --> S2[Additional simulation]
    C[create simulation arguments] -->|override seed or RNG| S2
    S1 --> R1[Simulation 1 RNG]
    S2 --> R2[Simulation 2 RNG]
    R1 --> X[Random values depend on<br/>seed, RNG and call order]
    R2 --> X
```

The current model-library example **Recipes > Define Simulations > Random Number Generators** demonstrates seeded replay with `mersenne`, `java` and `parallel`, and shows that `threaded` does not replay a stream from a user-specified seed. Use the generator choices available in the target release; changing the generator or the order of random calls changes subsequent values.

[//]: # (endConcept|control_randomness)
