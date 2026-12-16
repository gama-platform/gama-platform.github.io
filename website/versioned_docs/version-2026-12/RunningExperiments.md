---
title: "Running Experiments"
---


_Running an experiment_ is the only way, in GAMA, to execute simulations on a model. Experiments can be run in different ways.

1. The first, and most common way, consists in [launching an experiment](LaunchingExperiments) from the Modeling perspective, using the [user interface](ExperimentsUserInterface) proposed by the simulation perspective to run simulations.
1. The second way, detailed on this [page](Launching), allows to automatically launch an experiment when opening GAMA, subsequently using the same [user interface](ExperimentsUserInterface).
1. The last way, known as running [headless experiments](RunningHeadless), does not make use of the user interface and allows to manipulate GAMA entirely from the command line.

All three ways are strictly equivalent in terms of computations (with the exception of the last one omitting all the computations necessary to render simulations on displays or in the UI). They simply differ by their usage:

1. The first one is heavily used when designing models or demonstrating several models.
1. The second is intended to be used when demonstrating or experimenting a single model.
1. The last one is useful when running large sets of simulations, especially over networks or grids of computers.

Once an experiment is running, expressions can also be evaluated, and the documentation of any keyword looked up, directly from the [interactive console](InteractiveConsole).

## Generic knowledge to start GAMA Headless

There are two ways to run a GAMA experiment in headless mode: using a dedicated bash wrapper (recommended) or directly from the command line.

### Bash Wrapper
The file can be found in the `headless` directory located inside the [GAMA's installed folder](Installation). It is named `gama-headless.sh` on macOS and Linux, or `gama-headless.bat` on Windows.

```
 bash gama-headless.sh [m/c/t/hpc/v] $1 $2
```

* with:
    * `$1` the input parameter file: an XML file describing the experiment parameters and the expected outputs
    * `$2` the output directory: a directory which will contain the simulation results (numerical data and snapshots)
    * two options are read by the script itself:
        * `-m <memory>` the maximum memory allocated to GAMA (the value defined in `../Gama.ini` is used otherwise)
        * `-ws <workspace>` the workspace to run in
    * every other argument is passed on to the headless application itself (`gama.headless`), which reads them all.
    * the parameters of the application worth knowing are (the full list is printed by `-help` and is
      documented in [RunningHeadless](RunningHeadless)):
        * `-c` starts the console, which lets you write the XML parameter file interactively
        * `-v` verbose mode (forces the debug traces of the platform)
        * `-hpc <cores>` limits the number of cores the experimentation plan may use
        * `-steps <steps>` sets the number of steps to run
        * `-p` starts a pipeline (tunneling) to interact with another framework
        * `-socket <port>` / `-ssocket <port>` start an unencrypted / secure WebSocket server
          (see [HeadlessServer](HeadlessServer) for these and for `-jks`, `-spwd`, `-kpwd`,
          `-ping_interval`, `-server-log`)
        * `-validate`, `-test`, `-xml`, `-check`, `-runLibrary`, `-write-xmi`, `-version`, `-help`
          act on the model library rather than run an experiment

* For example (using the provided sample), navigate in your terminal to the `headless` folder inside your GAMA root folder and type:

```
bash gama-headless.sh samples/predatorPrey.xml outputHeadLess
```

As specified in **predatorPrey.xml**, this command runs the predator and prey model for 1000 steps and record a screenshot of the main display every 5 steps. The screenshots are recorded in the directory `outputHeadLess` (under the GAMA root folder).

The script looks for the launcher and the configuration **relative to its own folder**, so it must be run from `GAMA/headless`. Without a parameter file it prints the help. Unless `-ws` is given, it runs in a **temporary workspace that is deleted when the command ends** (after the log has been printed, should the run have failed): pass `-ws` to keep the results and the markers of the run. See [RunningHeadless](RunningHeadless) for the direct Java invocation and for the description of the XML files.

### Java Command

```
java -cp $GAMA_CLASSPATH -Xms512m -Xmx2048m -Djava.awt.headless=true org.eclipse.core.launcher.Main -application gama.headless.product $1 $2
```

* with:
  * $GAMA\_CLASSPATH GAMA classpath: contains the relative or absolute path of jars inside the GAMA plugin directory and jars created by users
  * $1 input parameter file: an XML file determining experiment parameters and attended outputs
  * $2 output directory path: a directory which contains simulation results (numerical data and simulation snapshot)

Note that the output directory is created during the experiment and should not exist before.
