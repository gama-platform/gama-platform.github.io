---
title: "6. Exploration of the model"
---

This final step illustrates how to explore the model through the introduction of batch experiments.

## Formulation

* Add an experiment to launch 10 simulations to analyze the sensitivity toward stochasticity.
* Add an experiment to explore the impact of the `proba_leave` parameter.
* Add an experiment to calibrate the model.

These three additions each declare an experiment with `mode: batch`. See the [batch experiment guide](BatchExperiments) for details.

## Model Definition

### Sensitivity analysis toward stochasticity

The aim is to run many simulations with the default values for parameters to analyze the impact of stochasticity over the simulation results. We choose as indicator to compare the simulations the `infected_rate` value after 2hours of simulations. The batch experiment runs 10 replications and writes the mean and standard deviation of this variable to the experiment output.

To this purpose we need to define a new experiment with the following facet values:

* `type`: the type of the experiment, here we choose the `batch` mode to be able to launch many simulations in one launch.
* `until`: the stop condition in the batch experiment, here `time > 2#h`.
* `repeat`: the number of simulations to run with the same parameter values (number of replications), here 10.

```
experiment test_robustness mode: batch until: time > 2#h repeat: 10 {
    reflex information {
	list<float> vals <- simulations collect each.infected_rate;
	write "mean: " + mean(vals) + " standard deviation: " + standard_deviation(vals);	
    }
}
```

The experiment reflex reads the completed runs from `simulations`, collects their `infected_rate` values and writes their mean and standard deviation.

### Exploration

The aim here is to explore the impact of one parameter over the simulations' results. We keep the same indicator. We add the `parameter` to explore the `experiment` and specify the possibility it can take with either the `among` facet or the combination of `min`, `max`, and `step` facets.

```
experiment explore_model mode: batch until: time > 2#h repeat: 2 {
    parameter "proba_leave" var: proba_leave among: [0, 0.01, 0.05, 0.1, 1.0];
	
    reflex save_results {
	ask simulations {
	    write "proba_leave: " + proba_leave + " infected_rate: " + self.infected_rate;
	    save [proba_leave, self.infected_rate] to:"results.csv" rewrite: (int(self) = 0) ? true : false header: true ;
	}
    }
}
```

The experiment saves the parameter value and corresponding `infected_rate` to `results.csv` with the [`save` statement](Statements#save).

### Calibration

The calibration process corresponds to the search of parameter values that maximize/minimize indicators. To this purpose, we need to define:

* the parameters to explore, with their possible values,
* the indicator to minimize/maximize,
* the exploration method.

Here we choose to minimize the value `abs(infected_rate - 0.5)` (i.e. we want to find parameters' value that makes the simulation having an `infected_rate` as close as possible to 0.5) after 2hours of simulation. The chosen optimization method is a genetic algorithm ([more details on this page](ExplorationMethods)).

```
experiment calibration_model mode: batch until: time > 2#h repeat: 3 {
    parameter "infection distance" var: infection_distance min: 1.0 max: 20.0 step: 1;
    parameter "proba infection" var: proba_infection min: 0.01 max: 1.0 step: 0.01;
	
    method genetic pop_dim: 3 max_gen: 5 minimize: abs(infected_rate - 0.5);
}
```

## Complete Model

```gaml reference
https://github.com/gama-platform/gama/blob/main/gama.library/models/Tutorials/Luneray%20flu/models/model6.gaml
```
