---
title: "6. Charts"
---


This step adds charts to summarize road wear and the people agents' current objectives.

## Formulation

* Add a chart for the mean and maximum `destruction_coeff` across road agents.
* Add a chart for the number of people whose objective is `working` or `resting`.
* Refresh the chart display every 10 simulation cycles.

## Model Definition

### chart display

The series chart displays the mean and maximum road coefficient. The pie chart counts people with each objective. Both charts are defined in one chart display, refreshed every 10 cycles.

```gaml
output {
    display chart_display refresh: every(10#cycles) renderer: 2d {
        chart "Road Status" coordinates: #screen kind: series size: {#display_width, 0.5} position: {0, 0} {
            data "Mean road destruction" value: mean(road collect each.destruction_coeff) style: line color: #green;
            data "Max road destruction" value: road max_of each.destruction_coeff style: line color: #red;
        }
        chart "People Objectif" coordinates: #screen kind: pie style: exploded size: {#display_width, 0.5} position: {0, 0.5} {
            data "Working" value: people count (each.objective = "working") color: #magenta;
            data "Resting" value: people count (each.objective = "resting") color: #blue;
        }
    }
}
```

## Complete Model

```gaml reference
https://github.com/gama-platform/gama/blob/main/gama.library/models/Tutorials/Road%20Traffic/models/Model%2006.gaml
```
