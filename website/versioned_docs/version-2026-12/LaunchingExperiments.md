---
title: "Launching experiments from the user interface"
---


After a model has been validated, you can launch one of its experiments from the editor or the **Navigator** view.

## From the editor

Open the model in the GAML editor. Its available experiments appear in the editor toolbar as individual buttons or in a **Run Experiment...** menu. Select the experiment to launch it.

![The GAML editor shows the Basic and Interactive experiment buttons above the Boids model source.](/resources/images/runningExperiments/launch_editor_current.png)

## From the Navigator

In the **Navigator** view, expand a project and model to see its experiment entries. Double-click an entry labelled **Experiment &lt;name> | Double-click to run** to launch that experiment.

![An experiment entry appears below its model in the Navigator and can be double-clicked to run.](/resources/images/runningExperiments/launch_navigator_current.png)


## Run an experiment automatically

To make one experiment start automatically when it is launched, add the `autorun` facet to its declaration:

```gaml
experiment example mode: gui autorun: true {
    output {}
}
```

See [Defining GUI experiments](DefiningGUIExperiment) for experiment declarations.

## Run several simulations

To run several simulations of the same model under one experiment, define the additional simulations in GAML. See [Run several simulations](RunSeveralSimulations) for an example.

![Three Ant Foraging simulations and their Food Gathered comparison chart in the GAMA experiment window.](/resources/images/runningExperiments/launch_run_several_simulations_current.png)
