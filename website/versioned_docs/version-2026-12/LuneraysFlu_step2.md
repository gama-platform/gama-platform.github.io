---
title: "2. Monitors and charts"
---


This step adds live statistics and a chart to the disease-spread model. The experiment pauses when every person is infected.

![Result of the Luneray Flu model 2.](/resources/images/tutorials/luneray2.png)

## Track infection counts

The `update` facets recalculate the infected and susceptible counts at each simulation step. `infected_rate` is their infected proportion. The global reflex pauses the experiment when that proportion reaches `1.0`.

```gaml
global {
	int nb_people <- 2147;
	int nb_infected_init <- 5;
	float step <- 5 #mn;
	geometry shape <- square(1500 #m);

	int nb_people_infected <- nb_infected_init update: people count (each.is_infected);
	int nb_people_not_infected <- nb_people - nb_infected_init update: nb_people - nb_people_infected;
	float infected_rate update: nb_people_infected / nb_people;

	init {
		create people number: nb_people;
		ask nb_infected_init among people {
			is_infected <- true;
		}
	}

	reflex end_simulation when: infected_rate = 1.0 {
		experiment.pause();
	}
}
```

## Display a monitor and chart

The monitor displays the infected proportion. The series chart plots infected and susceptible counts and refreshes every ten simulation cycles.

```gaml
experiment main mode: gui {
	parameter "Nb people infected at init" var: nb_infected_init min: 1 max: 2147;

	output {
		monitor "Infected people rate" value: infected_rate;

		display map {
			species people aspect: circle;
		}

		display chart_display refresh: every(10 #cycles) renderer: 2d {
			chart "Disease spreading" kind: series {
				data "susceptible" value: nb_people_not_infected color: #green;
				data "infected" value: nb_people_infected color: #red;
			}
		}
	}
}
```

For the complete model, including the people behavior from [step 1](LuneraysFlu_step1), see [Luneray Flu model 2](https://github.com/gama-platform/gama/blob/main/gama.library/models/Tutorials/Luneray%20flu/models/model2.gaml).
