---
title: "Using Differential Equations"
---


## Introduction

ODEs (Ordinary Differential Equations) models are often used in physics, chemistry, biology, ecology and epidemiology. They allow tracking continuous changes of a system, and offer the possibility of a mathematical analysis. GAMA can numerically integrate systems of first-order ordinary differential equations (ODEs).

In population dynamics, systems of ODEs are used to describe the macroscopic evolution over time of a population, which is usually split into several compartments. The state of the population is described by the number of individuals in each compartment. Each equation of the ODE system describes the evolution of the number of individuals in a compartment. In such an approach, individuals are not taken into account individually, with own features and behaviors. On the contrary, they are aggregated and only the population density is considered.

Compartmental models are widely used to represent the spread of a disease in a population, with a large variety of models derived from the classical Kermack-McKendrick model, often referred to as the SIR model. More information about compartmental models in epidemiology can be found [here](https://en.wikipedia.org/wiki/Compartmental_models_in_epidemiology).

In SIR class models, the population is split into 3 (or more) compartments: S (Susceptible), I (Infected), R (Recovered). It is not usually possible to find an analytical solution of the ODE system, and an approximate solution has to be found, using various numerical schemes (such as Euler, Runge-Kutta, Dormand-Prince...)

## Example of a SIR model

In the SIR model, the population is split into 3 compartments: S (Susceptible), I (Infected), R (Recovered). Susceptible individuals become infected (move from compartment S to I) at a rate proportional to the size of both S and I populations. People recover (are removed from compartment I) at a constant rate. This can be represented by the following Forrester diagram: boxes represent compartments and arrows are flows. Arrows hold the rate of a compartment population flowing to another compartment.

![SIR compartment representation.](/resources/images/multiParadigmModeling/SIR-compartment.png)

The corresponding ODE system contains one equation per compartment. For example, the I compartment evolution is influenced by an inner (so positive) flow from the S compartment and an outer (so negative) flow to the R compartment.

![SIR equation system.](/resources/images/multiParadigmModeling/SIR-equations.png)

Given an initial condition (initial values) at time t=0, such as

* S = 499
* I = 1
* R = 0
* beta = 0.4
* gamma = 0.1
* h = 0.1

one can obtain the evolution of S, I and R over time by integrating the ODE system using a numerical scheme.

![Plot of SIR system integration.](/resources/images/multiParadigmModeling/SIR-result.png)

## Why and when can we use ODE in agent-based models?

ODE models are often used when a system can be considered at a macro (population) level, i.e when individual variability has little influence on dynamics at the aggregated level.

It is relevant to use ODE in agent-based models in several cases:

* Large scale agent-based models require many resources to run and a very large computation time. For example, if we want to implement a model describing the worldwide epidemic spread and the impact of air traffic on it, we cannot simulate the 7 billion people. Instead we can represent only cities with airports and airplanes as agents. In this case, cities are entities are represented by a compartment, on which a SIR class epidemiological model can be run, using an ODE system. Such a model combines some advantages of agent-based models (detailed description of the disease spread from one city to another with the plane agents) and mathematical modeling (good description of an epidemiological dynamics at a city level, using fewer resources and less computation time).

* Some processes may be easier to manipulate at the aggregated level, for several reasons: 1) a global description of a system may turn sometimes more informative than a detailed one, 2) a detailed description may require to fit too many parameters for which there is no sufficient data, in that case it is easier to fit a global model with less parameters, and 3) when one wants to keep a low number of parameters, in order to avoid overfitting or to optimize [Akaike Information Criterion](https://en.wikipedia.org/wiki/Akaike_information_criterion).

* Some systems are better described with a continuous dynamics than with a discrete one. This is the case for many physical or biological systems (physics laws such as gravity or water dynamics, biological processes such as respiration or cell growth). Coupling ABM and ODE model allow considering individual/discrete processes along with continuous processes.

* Some models already exist in an ODE version, and could be coupled to another model in Gama without having to rewrite an Agent-Based version of the model.

## Use of ODE in a GAML model

A stereotypical use of ODE in a GAMA agent-based model is to describe species where some agents attribute evolution is described using an ODE system.

As a consequence, the GAML language has been increased by two main concepts (as two statements):

* equations can be written with the `equation` statement. An `equation` block is composed of a set of `diff` statement describing the evolution of species attributes.
* an equation can be numerically integrated using the `solve` statement

An ODE system can also be distributed across several species and agents. For example, if there are three species (resp. agent) involved in a common dynamics, it is possible to declare each equation inside the corresponding species (resp. agent) definition. An example is shown [below](#Split-a-system-into-several-agents).

## Defining and solving an ODE system

### Defining an ODE system with `equation`

Defining a new ODE system needs to define a new `equation` block in a species. As an example, the following `eqSI` system describes the evolution of a population with 2 compartments (S and I) and the flow from S to I compartments:

``` 
species userSI {
    float t ;
    float I ; 
    float S ; 
    int N ;
    float beta<-0.4 ;
    float h ;
	
    equation eqSI {
	diff(S,t) = -beta * S * I / N ;
	diff(I,t) = beta * S * I / N ;
    }
}			
```

This equation has to be defined in a species with `t`, `S` and `I` attributes. `beta` (and other similar parameters) can be defined either in the specific species (if it is specific to each agent) or in the `global` if it is a constant.

Note: it is mandatory to declare a differentiation variable (here `t`) as an attribute in the species. It is automatically updated using the `solve` statement and contains the time elapsed in the equation integration.

## `solve` an ODE system

Once the equation or system of equations has been defined, it is necessary to execute a `solve` statement inside a reflex in order to numerically integrate the ODE system. The reflex is executed at each cycle, and the values of the attributes used in the equations (`S` and `I` in the previous example) are updated with the values obtained by integrating the system over the integration interval for the current cycle.

```
reflex solving {
    solve eqSI method: #rk4 step_size: h;
}
```
Several numerical schemes are available to solve the ODE system. More details about the numerical schemes and the `solve` syntax are provided [below](#More-details).

## Alternative way to define an ODE system

### Split a system into several agents

An equation system can be split into several species and each part of the system are synchronized using the `simultaneously` facet of `equation`. The linked equations can be integrated by one call to the `solve` statement. Notice that all the `equation` definition must have the same name.

For example, the SI system presented above can be defined in two different species `S_agt` (containing the equation defining the evolution of the S value) and `I_agt` (containing the equation defining the evolution of the I value). These two equations are linked using the `simultaneously` facet of the `equation` statement. The facet identifies the other agents whose equations belong to the same system. The integration is called only once in a simulation step, e.g. in the `S_agt` agent.
```
global {	
    int N <- 1000;
    float hRK4 <- 0.01;
}

species S_agt {
    float t ;		
    float Ssize ;
	
    equation evol simultaneously: [ I_agt ] {
	diff(Ssize, t) = (- sum(I_agt accumulate [each.beta * each.Isize]) * self.Ssize / N);
    }
	
    reflex solving {solve evol method: #rk4 step_size: hRK4 ;}	
}

species I_agt {
    float t ;
    float Isize ; // number of infected	
    float beta ;

    equation evol simultaneously: [ S_agt ] {
	diff(Isize, t) = (beta * first(S_agt).Ssize * Isize / N);
    }
}
```

The interest is that the modeler can create several agents for each compartment, which different values. For example in the SI model, the modeler can choose to create 1 agent `S_agt` and 2 agents `I_agt`. The `beta` attribute will have different values in the two agents, in order to represent 2 different strains.

```
global {
    int number_S <- 495 ; // The number of susceptible
    int number_I <- 5   ; // The number of infected
    int nb_I <- 2;
    float gbeta  <- 0.3  ; // The parameter Beta
	
    int N <- number_S + nb_I * number_I ;
    float hRK4 <- 0.1 ;

    init {
	create S_agt {
	    Ssize <- float(number_S) ;
	}
	create I_agt number: nb_I {
	    Isize <- float(number_I) ;
	    self.beta <- myself.gbeta + rnd(0.5) ;
	}
    }
}
``` 

The example model in the GAMA library uses the RK4 method. Its complete source, including initialization and experiment setup, is available in [SIR (Split in Agents)](https://github.com/gama-platform/gama/blob/main/gama.library/models/Demos/Epidemiology/models/SIR%20%28Split%20in%20Agents%29.gaml). The example shown here uses:

* number_S = 495
* number_I = 5
* nb_I = 2
* gbeta = 0.3
* hKR4 = 0.1

![SI-split-results.png](/resources/images/multiParadigmModeling/SI-split-results.png)

Important: `solve` integrates every equation system that has the matching name, including systems linked through `simultaneously`. Call it once per intended system and simulation cycle. If the species containing the `solve` reflex has multiple agents, guard the reflex so only one of them performs the integration. The runnable [SIR model split across agents](https://github.com/gama-platform/gama/blob/main/gama.library/models/Demos/Epidemiology/models/SIR%20%28Split%20in%20Agents%29.gaml) demonstrates one solve call for linked equations.

## More details

### Details about the `solve` statement

The `solve` statement can have a huge set of facets (see [this page](Statements#solve) for more details). The basic use of the `solve` statement requires only the equation identifier. By default, the integration method is Runge-Kutta 4 with a fixed integration step of `0.005*step`, which means that each simulation step (cycle) is divided into 200 smaller integration steps that are used to simulate a continuous evolution of the system.

For fixed integration step numerical schemes such as Runge-Kutta 4, the length of the integration step is defined in the `step_size` facet. Increasing the integration step results in faster computation at the cost of accuracy.

#### Integration method with the `method` facet

Several integration methods are available through the `method` facet. The GAMA build uses Apache Commons Math 3.6.1. See the [versioned ODE integrator reference](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/package-summary.html) for the corresponding classes. The GAML constants are:

* Fixed Step Integrators
  * `#Euler` for [Euler](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/EulerIntegrator.html). It implements [the Euler integration method](https://en.wikipedia.org/wiki/Euler_method), which is mainly used for academic illustration of numerical schemes. It should not be used outside of this purpose due to its lack of precision (a very small integration step is required for an acceptable precision).
  * `#Midpoint` for [Midpoint](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/MidpointIntegrator.html)
  * `#rk4` for [Runge-Kutta 4](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/ClassicalRungeKuttaIntegrator.html). It implements [the Runge-Kutta 4 integration method](https://en.wikipedia.org/wiki/Runge%E2%80%93Kutta_methods). It provides a faster convergence than the Euler method, and thus does not require very small integration steps. The user must choose the integration step. For that reason, it is recommended to try an adaptive-step integrator such as the Dormand-Prince 5(4) method first.
  * `#Gill` for [Gill](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/GillIntegrator.html)
  * `#ThreeEighthes` for [3/8](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/ThreeEighthesIntegrator.html)
  * `#Luther` for [Luther](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/LutherIntegrator.html)
* Adaptive Stepsize Integrators
  * `#HighamHall54` for [Higham and Hall](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/HighamHall54Integrator.html)
  * `#DormandPrince54` for [Dormand-Prince 5(4)](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/DormandPrince54Integrator.html). It implements [the Dormand-Prince 5(4) integration method](https://en.wikipedia.org/wiki/Dormand%E2%80%93Prince_method). It is similar to MATLAB's `ode45`. This method is based on the Runge-Kutta solver family. It estimates the local error and adapts the step size to keep it within tolerance. It is recommended to try this method first, even though it may not be the best one for [stiff problems](https://en.wikipedia.org/wiki/Stiff_equation).
  * `#dp853` for [Dormand-Prince 8(5,3)](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/DormandPrince853Integrator.html).
  * `#GraggBulirschStoer` for [Gragg-Bulirsch-Stoer](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/GraggBulirschStoerIntegrator.html)
  * `#AdamsBashforth` for [Adams-Bashforth](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/AdamsBashforthIntegrator.html)
  * `#AdamsMoulton` for [Adams-Moulton](https://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/ode/nonstiff/AdamsMoultonIntegrator.html)

#### Integration steps

The length of the integration step has a huge impact on precision: a smaller integration step means more evaluation points, which results in a better precision but a longer computation time. In order to improve the precision of the integration or its speed, the integration step can be set using the `step_size` facet for fixed steps methods.

* `step_size` (float): integration step, use with most fixed steps integrator methods (default value: `0.005*step`)

Adaptive step-size integrators (e.g. `#DormandPrince54`) automatically determine and set the integration step according to a given error tolerance.
Some of them also use different integration steps all over the computation, since parts of the solution that are stable enough do not require a very small integration step, while parts with high variations need more precision. The `dp853` method accepts the following additional facets:

* `min_step`, `max_step` (float): these 2 values define the range of variation for the integration step. As an example, we can use: `min_step:0.01 max_step:0.1`.
* `scalAbsoluteTolerance` and `scalRelativeTolerance` (float): allowed absolute and relative errors for the `dp853` method. For example: `method: "dp853" min_step: 0.01 max_step: 0.1 scalAbsoluteTolerance: 0.0001 scalRelativeTolerance: 0.0001`.

#### Synchronization between simulation and integration

**The simulation and the integration are synchronized**: if one simulation step represents 1 second, then one call of the `solve` statement will integrate over 1s in the ODE system. This means that the `step` attribute of the `global` has an impact on the integration. See below to observe this influence.

It is thus important to specify the unit of the parameters used in the ODE system (in particular relatively to time).

It is also important to notice that the integration step `step_size` will only control the precision of the integration. If `step` (of the `global`) is `1#s`, then after 1 call of `solve`, `1#s` has flowed in the equation system. If `step_size` is set to `1#s` or to `0.01#s` will not impact this fact. The only difference is that in the latter case, the solver made 100x more computations than in the former one (increasing the precision of the final result).

#### Additional facets

Here are additional facets that be added to the `solve` statement:

* `t0` (float): the first bound of the integration interval (default value: cycle*step, the time at the beginning of the current cycle.)
* `tf` (float): the second bound of the integration interval. Can be smaller than t0 for a backward integration (default value: cycle*step, the time at the beginning of the current cycle.)

This might be useful more model coupling, when the sytem to integrate is not linked to the time evolution of the main simulation.

#### Intermediate results

In one simulation step, if the statement `solve` is called one time, several integration steps will be done internally. Intermediate computation results can be accessed using the notation: `var[]` that returns the list of intermediate values of the variable `var` involved in a differential equation. As an example, with a SIR equation:

```
species agent_with_SIR_dynamic {
    int N <- 1500 ;
    int iInit <- 1;		
    float t;  
    float S <- N - float(iInit); 	      
    float I <- float(iInit); 
    float R <- 0.0; 
	
    float alpha <- 0.2 min: 0.0 max: 1.0;
    float beta <- 0.8 min: 0.0 max: 1.0;
    float h <- 0.01;
   
    equation SIR{ 
	diff(S,t) = (- beta * S * I / N);
	diff(I,t) = (beta * S * I / N) - (alpha * I);
	diff(R,t) = (alpha * I);
    }
  
    reflex solving {
        solve SIR method: #rk4 step_size: h ;
    	
    	write S[];
      	write I[];
      	write R[];
    	write t[];
    }  
}
``` 

We can use `S[]`, `I[]`, `R[]` and `t[]` to access the list of intermediate variables of these 4 variables. Since`S[]` is a list the first element can be accessed with `S[][0]`.

Note that the current value of a variable, i.e. `S`, equals to the last value of the list `S[]`: `S` = `last(S[])`.

Accessing the intermediate values can be useful to provide smooth continuous charts. A way to do so is to provide the display with the full list of integration times and values, such as:

```
experiment continuous_display mode: gui {
	output {	
		display display_charts axes: false{
			chart 'SIR' type: series x_serie: first(agent_with_SIR_dynamic).t[] y_range: {0,1000} background: #white {
				data "S" value: first(agent_with_SIR_dynamic).S[] color: #green marker: false;
				data "I" value: first(agent_with_SIR_dynamic).I[] color: #red marker: false;
				data "R" value: first(agent_with_SIR_dynamic).R[] color: #blue marker: false;
			}
		}
	}
}
```
The top plot shows the values sampled at simulation cycles. The bottom plot uses the intermediate values recorded during integration to draw the continuous curves.

![The same epidemic computed with the Euler method: cycle-sampled values are shown above, and curves drawn from intermediate integration values are shown below.](/resources/images/multiParadigmModeling/euler_discrete_and_continuous.png)

### Example of the influence of the integration step

The `step` facet of `global` and the `step_size` facet of `solve` can have a large influence on the results. `step_size` affects the integration accuracy. Changing `step` changes how much simulated time passes in one cycle, so it changes the horizontal time scale of the curves.

The example compares SIR runs with simulation steps of 2 seconds and 10 seconds per cycle. Since each cycle advances by a different amount of model time, the plots cover different time ranges.

![SIR populations with a 2-second simulation step.](/resources/images/multiParadigmModeling/SIR-step-size-2s.png)

![SIR populations with a 10-second simulation step.](/resources/images/multiParadigmModeling/SIR-step-size-10s.png)

When changing this facet, be sure that the time scale of the ODE system remains consistent with the one of the other agents.

[//]: # (endConcept|equation)
