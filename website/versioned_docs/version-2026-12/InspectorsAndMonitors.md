---
title: "Inspectors and monitors"
---


GAMA offers tools to obtain information about one or several agents. There are two kinds of such tools:

* the agent browser (the **Browser** view), which looks at a whole population,
* the agent inspector (the **Inspector** view), which looks at a single agent.

Monitors display the value of a GAML expression during a simulation.

## Agent Browser

The **Browser** view displays all agents of a species or a selected group. Open it from the **Agents** menu under the simulation and choose **`Browse <species> population...`**. The menu can also offer groups of individual agents. It lists species that currently have agents.

![The Agents menu, opened through Simulation 0 on the population of a species, with the entry that browses it and, below it, the groups of individuals.](/resources/images/runningExperiments/inspectMonitor_browse_menu.png)

It displays in a table one line per agent, with a column per attribute: the tab itself is titled "Browse(0): population of prey". The attributes are listed on the left side of the view, under "Attributes": toggle each attribute to show or hide its column. Two commands complete the toolbar: **Browse a species** changes the population displayed in the table, and **Save as CSV** writes the agents and their attributes to a `.csv` file, so that the population can be examined later in another software.

![The Browser view on the prey species: the list of attributes on the left with their check boxes, the values on the right, one line per agent.](/resources/images/runningExperiments/inspectMonitor_browse_result.png)

![The Browser toolbar with its species selector open beside the CSV export control.](/resources/images/runningExperiments/inspectMonitor_browse_additional_actions.png)

Right-clicking on a line performs on that agent the same actions as right-clicking on it in a display: inspect it, focus on it, highlight it, kill it.

## Agent Inspector

The agent inspector provides information about one specific agent, and lets the modeler change the value of its variables while the simulation runs: each attribute is a field, colours are picked as they are in the rest of the interface. It is available from the **Agents** menu, from the contextual menu of a display (open the layer of the species, then the agent, then "Inspect"), from a line of the browser, or from the inspector of another agent.

![The inspector opened on a single agent, reached by a right-click on it in a display: every attribute in its own field, with its type, and an Actions row at the bottom.](/resources/images/runningExperiments/inspectMonitor_Agent_inspector.png)

The tab title and header identify the selected agent. Each attribute appears in its own row, with an editor suited to its value type: for example, a point has separate `x` and `y` fields, and a colour has a swatch. Rows can be reordered with their handles. The **Actions** row contains commands available for that agent.

Changing an attribute in the inspector takes effect immediately, but the model may assign it a different value during a later cycle. Pause the simulation before editing an agent that could be removed or whose values are updated by the model.

Highlighting draws a colored frame around the agent on every display; the color is the one given by "Default highlight color", in the "Default Rendering Properties" group of the **Displays** tab of the [preferences](Preferences) (`pref_display_highlight_color`).

![The prey149 context menu with Highlight on all displays visible.](/resources/images/runningExperiments/inspectMonitor_Inspector_highlight.png)

![An orange-highlighted prey is visible among nearby agents in the zoomed main_display.](/resources/images/runningExperiments/inspectMonitor_Inspector_highlight_result.png)

![The complete Preferences window on Displays, with Default highlight color in the Default Rendering Properties group.](/resources/images/runningExperiments/inspectMonitor_Inspector_change_highlight_color.png)

## Monitor
A monitor displays the current value of a GAML expression. A model can declare monitors with the `monitor` statement, as in the **Predator Prey** tutorial. With the default settings, the [Parameters view](ParametersView) includes a **Monitors** section for declared monitors, with controls to pause or remove each one.

![The Parameters view shows the declared Number of preys monitor in its Monitors section.](/resources/images/runningExperiments/inspectMonitor_parameters_monitors.png)

A monitor can be defined inside a model (see [this page](DefiningMonitorsAndInspectors)) or through the interface.

During an experiment, choose **Views > Add Monitor** to define one through the interface. Enter the expression you want to follow in the monitor's editor.

![The Views menu of the simulation perspective, open on Add Monitor.](/resources/images/runningExperiments/inspectMonitor_add_monitor.png)

To show the monitor list in a dedicated **Monitors** view, turn off **Display monitors in the parameters view** under **Execution** in [Preferences](Preferences). Expand a monitor in this view to edit its **Title** and **Expression**. When the expression evaluates successfully, the monitor header displays its current value.

For example, a monitor titled **Total number of agents** can use `length(prey) + length(predator)` to add the sizes of the two populations.

![The expanded Total number of agents monitor shows its editable Title and Expression fields and the current value 220.](/resources/images/runningExperiments/inspectMonitor_monitor_definition.png)

The expression is written in the GAML language. See [this page](GamlReference) for more details about it.
