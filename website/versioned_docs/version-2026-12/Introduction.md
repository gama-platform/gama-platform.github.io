---
title: "Introduction"
---


GAMA is a platform for building and running agent-based models. Models and experiment plans are written in GAML, the language used to define agents, their behavior and the conditions for running simulations.

GAMA's design is rooted in research on multi-agent-based simulation. A foundational reference is [Drogoul, Vanbergue and Meurisse, “Multi-Agent Based Simulation: Where Are the Agents?” (2003)](https://doi.org/10.1007/3-540-36483-8_1), which examines how computational agents relate to the different parts of a simulation. This perspective is reflected in GAML, where simulations and experiments are modeled alongside the agents that populate a model.

## From a model to a simulation

A model defines its environment and the types of agents that can exist in it. The `global` species describes model-wide state and behavior; other species describe agent types. When a simulation runs, GAMA creates a model instance and the agents defined by the model.

An experiment plan describes how to run a model. It can define input parameters and outputs, and it selects how the simulation is run, such as through the graphical interface or as a batch experiment. When an experiment starts, GAMA creates an experiment agent to manage one or more simulation agents. Each simulation instantiates the agents defined by the model.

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
  model["Model declaration"] -->|defines| simulations["Simulation agents (one or more)"]
  plan["Experiment plan"] -->|instantiated as| experiment["Experiment agent"]
  experiment -->|manages| simulations
  simulations -->|each initializes| agents["Agents in that simulation"]
  classDef result fill:#dcfce7,stroke:#39805a,color:#14532d
  class agents result
```

## Main terms

| Term | Meaning |
| --- | --- |
| Model | A definition of a simulation, including its global state and agent species. |
| Species | A definition of an agent type, including its attributes and behavior. |
| Agent | A running instance of a species. |
| Global species | The model-wide species that provides the simulation's global state and behavior. |
| Experiment plan | A definition of how to run a model, including its type, parameters and outputs. |
| Simulation | A running instance of a model, managed by an experiment. |

A GAML file can contain model, species and experiment declarations. Experiment plans can also be defined in separate experiment files. The detailed syntax and options are covered in [basic species](ManipulateBasicSpecies), [GUI experiments](DefiningGUIExperiment) and [exploring models](ExploringModels).
