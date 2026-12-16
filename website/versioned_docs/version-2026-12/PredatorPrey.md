---
title: "Predator Prey"
---


This tutorial builds a predator–prey model in 13 steps, introducing species, a grid environment, agent behavior, experiment outputs and batch exploration.

All the files related to this tutorial (images and models) are available in the Models Library (project Tutorials/Predator Prey).

## Model Overview
The final model includes prey, predator and vegetation-cell agents. Prey consume food from their current cell, and predators consume prey in their current cell. Agents lose energy, may die when it reaches zero, and may reproduce under the model’s energy and probability conditions. Vegetation cells replenish food at each simulation step. The earlier steps introduce these features incrementally.

![Predator–Prey experiment with parameter controls, two spatial displays, population counts and energy distributions.](/resources/images/tutorials/predator_prey.png)

*The final model after 10 cycles, with both populations and their charts visible.*

## Step List

The 13 models in the Models Library project add features progressively. Each step page describes a change and links to its GAML source.

1. [Basic model (prey agents)](PredatorPrey_step1)
1. [Dynamic of the vegetation (grid)](PredatorPrey_step2)
1. [Behavior of the prey agent](PredatorPrey_step3)
1. [Use of Inspectors/monitors](PredatorPrey_step4)
1. [Predator agents (parent species)](PredatorPrey_step5)
1. [Breeding of prey and predator agents](PredatorPrey_step6)
1. [Agent display (aspect)](PredatorPrey_step7)
1. [Complex behaviors for the preys and predators](PredatorPrey_step8)
1. [Adding of a stopping condition](PredatorPrey_step9)
1. [Definition of charts](PredatorPrey_step10)
1. [Writing files](PredatorPrey_step11)
1. [Image loading (raster data)](PredatorPrey_step12)
1. [Exploration of the model](PredatorPrey_step13)
