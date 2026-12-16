---
title: "Parameters view"
---


A GUI experiment can declare model variables as parameters. While the experiment is running, the **Parameters** view displays those parameters, grouped by the categories defined in the model.

The control depends on the parameter type and its declaration. For example, numeric parameters with minimum and maximum values can use a slider; color, list, and matrix values have controls suited to those types.

![The Parameters view groups the Ant Foraging experiment's numeric parameters and uses fields and sliders.](/resources/images/runningExperiments/parameters_simple_parameter_view.png)

For example, a model can declare parameters for an integer and a bounded float like this:

```gaml
global {
    int population_size <- 100;
    float rate <- 0.5 min: 0.0 max: 1.0;
}

experiment example mode: gui {
    parameter "Population size" var: population_size;
    parameter "Rate" var: rate;
    output {}
}
```

## Change parameter values

Editing a parameter changes its value for the selected simulation. Any model behavior that reads the value during execution can respond to that change. Values used only when the simulation is initialized, such as a population size used to create agents, take effect when the experiment is reloaded.

To restore the parameters to their initial values, select **More... > Revert parameter values** in the Parameters view.

![The Parameters view's More menu is open beside the parameter controls, with Revert parameter values visible.](/resources/images/runningExperiments/parameters_view_more_menu_current.png)

For details about how parameters are declared in GAML, see [Defining parameters](DefiningParameters). For an overview of the simulation layout and its other views, see [Experiments user interface](ExperimentsUserInterface).
