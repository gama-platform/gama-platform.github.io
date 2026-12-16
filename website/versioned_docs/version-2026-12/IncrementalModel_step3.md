---
title: "3. Integrating GIS data"
---


This step loads building and road features from shapefiles and creates corresponding GAMA agents. People agents are placed inside a building, and the map draws roads, buildings and people together.

![Incremental model 3: integration of shapefile data inside the model.](/resources/images/tutorials/Incremental_model3.png)

## Load the shapefiles and create agents

The project stores the shapefiles in its `includes` directory. The `from` facet creates one agent for each feature; the world geometry uses the roads' envelope. Each person is initialized at a location inside one of the loaded buildings.

```gaml
global {
	int nb_people <- 500;
	float agent_speed <- 5.0 #km / #h;
	float step <- 1 #minutes;
	float infection_distance <- 2.0 #m;
	float proba_infection <- 0.05;
	int nb_infected_init <- 5;
	file roads_shapefile <- file("../includes/road.shp");
	file buildings_shapefile <- file("../includes/building.shp");
	geometry shape <- envelope(roads_shapefile);
	int nb_people_infected <- nb_infected_init update: people count (each.is_infected);
	int nb_people_not_infected <- nb_people - nb_infected_init update: nb_people - nb_people_infected;
	float infected_rate update: nb_people_infected / nb_people;

	init {
		create road from: roads_shapefile;
		create building from: buildings_shapefile;
		create people number: nb_people {
			speed <- agent_speed;
			location <- any_location_in(one_of(building));
		}

		ask nb_infected_init among people {
			is_infected <- true;
		}
	}
}
```

## Draw the loaded features

The `road` and `building` species use each agent's geometry as its shape. Roads are black and buildings are gray with a black border.

```gaml
species road {
	aspect default {
		draw shape color: #black;
	}
}

species building {
	aspect default {
		draw shape color: #gray border: #black;
	}
}
```

The map display draws the road and building layers before the people layer.

```gaml
display map map_order: true {
	species road;
	species building;
	species people;
}
```

For the full runnable model, see [Incremental Model 3](https://github.com/gama-platform/gama/blob/main/gama.library/models/Tutorials/Incremental%20Model/models/Incremental%20Model%203.gaml). The model's `includes` directory contains the shapefile data used by its relative paths.
