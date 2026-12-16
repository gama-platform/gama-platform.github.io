---
title: "Using Comodel"
---


## Introduction
Co-modeling combines models that represent different parts or processes of a system. In GAMA, a model can import other models and create their experiments as child experiments, then exchange data or coordinate their simulation steps.

## Example of a Comodel

A co-model imports one or more other GAML models, creates experiments from them, and coordinates those experiments. This page uses *imported model* for a model referenced by an alias, and *host model* for the model that imports it.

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
  hostModel["Host GAML model"] -->|imports| importedModel["Imported GAML model"]
  hostModel -->|declares| hostPlan["Host experiment plan"]
  importedModel -->|declares| importedPlan["Imported experiment plan"]
  hostPlan -->|instantiated as| hostExperiment["Host experiment agent"]
  hostExperiment -->|creates from imported plan| childExperiment["Child experiment agent"]
  importedPlan -->|defines| childExperiment
  childExperiment -->|initializes| childSimulation["Child simulation agent"]
  hostExperiment -->|can coordinate| childSimulation
  classDef result fill:#dcfce7,stroke:#39805a,color:#14532d
  class childSimulation result
```

## Why and when can we use Comodel?

This structure is useful when parts of a system can be represented by separate models that need to interact. Each model can retain its own experiment and simulation state while the host coordinates them.

## Use of Comodel in a GAML model

### Importing a model

Import a model with an alias to refer to its experiments:
``` 
import <path to the GAML model> as <identifier>
```
For example:
```
import "Prey Predator Adapter.gaml" as Organism
```

### Creating a child experiment

Create an experiment declared in the imported model with the `create` statement. This creates a child experiment and initializes its simulation as part of the current host experiment; it does not launch a separate top-level GAMA run.
```
create <model alias>.<experiment name> [facets];
```
The model alias and experiment name are separated by a period. The `number:` facet can create multiple child experiments, and `with:` can supply experiment parameter values.

For example, this creates three child experiments and passes parameter values:
```
global {
    init {
        create Organism.Simple number: 3
            with: (shape: square(100), preyinit: 10, predatorinit: 1);
    }
}
```

### Coordinating child simulations

A child experiment can be accessed through the imported model alias and experiment name. Its `simulation` attribute refers to the associated simulation. The host can step those simulations explicitly, for example:

```
ask (Organism.Simple collect each.simulation) {
    do _step_();
}
```
Place this code where it fits the host experiment's schedule. A model can also refer to a specific child by index, such as `Organism.Simple[0]`.

## Visualization of the micro-model

Agents from child simulations can be included in an output display using an `agents` layer. The host model can aggregate lists returned by actions on the child experiments, as in this example:

For example, the following layers combine agents returned by actions on the child experiments:
```
display Comodel_display title: "Comodel display" {
    agents "agentprey" value: (Organism.Simple accumulate each.get_prey());
    agents "agentpredator" value: (Organism.Simple accumulate each.get_predator());
}
```

## Example of the comodel

The following examples are included in the GAMA model library.

### Urbanization model with a Traffic model

Open `Demos/Comodels/Urban and Traffic/Urbanization And Traffic Comodel.gaml` from the Models view to inspect the complete example.

{/* SCREENSHOT NEEDED: Capture the synchronized Comodel Display after both child simulations run. The example declares one shared display for agents from both models, not two separate display panes. In the current build, launching it reports that no current simulation is available for the Traffic transform action; capture only after the example runs successfully. */}

### Flood model with Evacuation model

The aim of this model is to couple the two existing models: Flood Simulation and Evacuation.

[Demos/Evacuation/models/Continuous Move.gaml](https://github.com/gama-platform/gama/blob/main/gama.library/models/Demos/Evacuation/models/Continuous%20Move.gaml)

![Co-modeling example: the evacuation model.](/resources/images/comodel/continuous_move_model_display.png)

[Demos/Flood Simulation/models/Hydrological Model.gaml](https://github.com/gama-platform/gama/blob/main/gama.library/models/Demos/Flood%20Simulation/models/Hydrological%20Model.gaml)

![Co-modeling example: the flood model.](/resources/images/comodel/hydro_model_display.png)

The comodel explores the effect of a flood on an evacuation plan:

![Co-modeling example: coupling of the flood and evacuation models.](/resources/images/comodel/comodel_disp_Flood_Evacuation.png)

![The co-model display combines the flood grid, evacuation agents and routes, and the casualty counter after several simulation steps.](/resources/images/comodel/comodel_disp_Flood_Evacuation.png)
