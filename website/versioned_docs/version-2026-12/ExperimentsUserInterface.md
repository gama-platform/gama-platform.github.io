---
title: "Experiments User Interface"
---


Launching a GUI experiment opens the **Simulation** perspective. The **Models** view remains available, and models can still be edited while an experiment is open. The workspace layout depends on the experiment and the views it uses.

Once an experiment is running, the window is the one below: the editor has given way to the views of the
simulation, the parameters of the experiment stand on the left, and each `display` of the model occupies its
own pane on the right.

![The simulation perspective with its experiment controls and status field highlighted above the Parameters view and model display.](/resources/images/runningExperiments/menuCommand_toolbar_context.png)

The toolbar at the top of the window controls the experiment. It shows the selected simulation and provides controls to run or step the experiment, set the step duration, reload the experiment, and stop it.

The Parameters view groups the experiment's parameters under the categories declared in the model. Expand a category to view or change its parameters. The **More...** menu provides commands for the view.

![Detail of the Parameters view on the left of that window, with the three categories the model declares.](/resources/images/runningExperiments/launch_experiment_param.png)

The actual contents of the simulation perspective depend on the experiment being run and on the [outputs it defines](DefiningDisplaysGeneralities): a display is a view, and so are the inspectors, the monitors and the charts. The next sections present the most common of them ([inspectors and monitors](InspectorsAndMonitors) and [displays](Displays)), together with the views that an output does not create, such as the [Parameters](ParametersView) or the [Errors view](ErrorsView). An overview of the [menus and commands](MenusAndCommands) specific to the simulation perspective is also available.
