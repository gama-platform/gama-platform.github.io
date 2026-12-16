---
title: "Luneray's flu"
---


This tutorial develops a GAMA model in six steps. It introduces agent behavior, charts, GIS data, graph-based movement, 3D displays and batch experiments. The model and its data files are available in the [Luneray flu project archive](/resources/other/models/Luneray_flu.zip).

The importation of models is described [here](ImportingModels).

## Model Overview
The tutorial model represents flu transmission among people agents in Luneray, France.

![Introduction to the Luneray's flu tutorial models.](/resources/images/tutorials/Luneray.jpg)

Two layers of GIS data are used: a road layer (polylines) and a building layer (polygons). In this model, people agents are moving from building to building using the road network. Each infected people can infect their neighbor people.

The model uses these parameter values and assumptions:

* The simulation step is 5 minutes.
* The model initializes 2,147 people agents and 5 infected agents.
* Each people agent receives a speed between 2 and 5 km/h.
* In models 1–5, infection is attempted within 10 m at a probability of 0.05 per step; model 6 uses an infection distance of 5 m with the same probability.
* Infected agents are not cured in these models.

## Step List

The six models in the tutorial project add these features progressively. Each step page explains its model changes and links to the corresponding GAML source.

1. [Creation of a first basic disease spreading model](LuneraysFlu_step1)
1. [Definition of monitors and chart outputs](LuneraysFlu_step2)
1. [Importation of GIS data](LuneraysFlu_step3)
1. [Use of a graph to constraint the movements of people](LuneraysFlu_step4)
1. [Definition of 3D displays](LuneraysFlu_step5)
1. [Exploration of the model](LuneraysFlu_step6)
