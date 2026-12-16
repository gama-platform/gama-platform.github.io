---
title: "Road Traffic"
---


This tutorial shows how to load GIS data, turn spatial features into agents, and use a network of polylines to guide their movement. The shapefiles and models used in the tutorial are available in the model library under `Tutorials` > `Road Traffic`.

If you are not familiar with agent-based models or GAMA, we advise you to have a look at the [prey-predator](PredatorPrey) model first.

## Model Overview

The model simulates traffic in a small city using road polylines and building polygons. Each building has a `NATURE` attribute that identifies it as residential or industrial. People agents travel from residential buildings to industrial buildings in the morning and return in the evening. Each trip wears down the roads used, which affects travel time. The town council repairs roads periodically.

![The Road Traffic city display shows people agents moving among buildings and road polylines.](/resources/images/tutorials/road_traffic.png)

## Step List

This tutorial has seven steps. Each model extends the previous one, from loading the GIS data to repairing roads automatically. Every step explains its purpose and model formulation, then shows the corresponding GAML code.

1. [Loading of GIS data (buildings and roads)](RoadTrafficModel_step1)
1. [Definition of people agents](RoadTrafficModel_step2)
1. [Movement of the people agents](RoadTrafficModel_step3)
1. [Definition of weight for the road network](RoadTrafficModel_step4)
1. [Dynamic update of the road network](RoadTrafficModel_step5)
1. [Definition of a chart display](RoadTrafficModel_step6)
1. [Automatic repair of roads](RoadTrafficModel_step7)
