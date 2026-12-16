---
title: "Troubleshooting"
---


This page covers a few common ways to diagnose problems with GAMA. For problems not covered here, search the [issue tracker](https://github.com/gama-platform/gama/issues). If you report a new issue, include the GAMA version, operating system, steps to reproduce the problem, and a minimal model when possible.

## GAMA does not start

Check that you are launching the application for your operating system and that the installation is complete. If you installed from an archive, keep the launcher and the rest of the extracted files together. See [Installation](Installation) and [Launching GAMA](Launching).

If you start GAMA from a terminal, save any error text printed there. In the selected workspace, also check `.metadata/gama.log`, which records GAMA's diagnostic output for the current session (`gama.log.1` keeps the previous one), and `.metadata/.log`, which records platform errors. Include relevant error details when reporting the problem.

The destination of GAMA's diagnostic output is set by the `-Dgama.log.destination` property in the `-vmargs` section of `Gama.ini`: `both` (default in releases) writes to the console and to `gama.log`, `file` writes diagnostic messages only to `gama.log`, and `console` disables the file. Output printed before a workspace is selected is written to the file once it is known.

## A model does not validate or run

Open the model's entry in the [Validation view](ValidationOfModels) and read the reported errors and warnings. Check that the model's project is open and that imported models and required data files are available. See [Importing models and projects](ImportingModels) for projects that are stored outside the current workspace.

## Repair a workspace after switching installations

GAMA reconciles bundled model projects with the running installation at startup, including workspaces previously opened from Eclipse or another release. Library ownership is stored in workspace metadata independently of installation paths. A user project is not replaced merely because its name matches a library project; the bundled project is imported with a `(library)` suffix instead.

Use **Clean and update workspace...** in the Models navigator to retry reconciliation and rebuild file metadata and projects. Library projects, including legacy projects and projects changed in an older installation, are relinked to the running installation's versions. No user copies or backups of library projects are created. Generated test projects from packaged and development installations are reconciled as the same projects; duplicate workspace references are removed without deleting their files. Original library files and genuine user projects are not deleted.

The result dialog reports unresolved projects and discovery failures. The full latest report, including old and new locations, is in `<workspace>/.metadata/gama-library-repair.log`. Exported standalone simulations do not reconcile the model library.

## Displays are blank or render incorrectly

Try the other display type available to the model, if it provides one. OpenGL displays use the computer's graphics stack; Java2D displays provide an alternative. Include the display type and relevant graphics hardware and driver versions when reporting a reproducible rendering problem.

### macOS Java2D mouse stutter

The desktop product includes the JVM option `-Dsun.java2d.metal=false` on macOS to reduce mouse-movement stalls inside Java2D displays. For a source launch or older installation without it, add the option to the launch configuration's VM arguments, or on its own line after `-vmargs` in the launcher's `.ini` file, then restart GAMA. Remove the option and restart to restore Java's default pipeline.

The option disables the Java2D Metal pipeline for the entire JVM, not GAMA's OpenGL displays. It can reduce stuttering but may not eliminate it; Java2D performance may differ between models and systems.

## GAMA or a model runs out of memory

The **MEM** indicator in GAMA's status area shows the proportion of the Java heap currently used. Hover over it to see the amount used and the maximum heap size. Select the indicator to request garbage collection for memory that is no longer in use.

To inspect the maximum heap size, open GAMA preferences and choose **Execution > Memory**. If **Maximum memory allocated in Mb** is editable, change it there and restart GAMA. If it is disabled, configure the `-Xmx` option in `Gama.ini` and restart; `-Xms` sets the initial heap size, while `-Xmx` sets the maximum. Leave enough memory for the operating system and other applications.

![The complete Preferences window with the Execution tab selected; the maximum-memory field is disabled when its value is managed through Gama.ini.](/resources/images/preferences/pref_execution.png)

![The GAMA memory indicator with the used and maximum heap values.](/resources/images/installationAndLaunching/trouble_memory_status.png)

## Charts do not update while editing a model

Chart and display updates have separate settings. In GAMA preferences, under **Displays > Presentation and Behavior of Graphical Display Views**, enable **Continue to draw charts when in Modeling perspective** to keep charts updating while the Modeling perspective is active. The equivalent setting for displays is **Continue to draw displays when in Modeling perspective**. The chart setting is enabled by default; the display setting is disabled by default.

![The complete Preferences window with the Displays tab selected.](/resources/images/preferences/pref_displays.png)

## A shapefile changes during a simulation

If a shapefile is modified while a model is running, open GAMA preferences, choose **Data and Operators > GIS data and caching**, and disable **Mapping and caching of shapefiles in memory**. This setting controls whether shapefile data is cached in memory; disabling it can help when files change during the simulation.

![The complete Preferences window with the Data and Operators tab selected.](/resources/images/preferences/pref_data_and_operators.png)

## Report a problem

Create an issue in the [GAMA issue tracker](https://github.com/gama-platform/gama/issues/new). Describe the expected and actual behavior, list the steps to reproduce it, and attach a minimal model or other files that help reproduce the problem. Remove private or sensitive information from attachments before sharing them.
