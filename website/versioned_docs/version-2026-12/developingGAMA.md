---
title: "Developing GAMA"
---


GAMA is written in Java and assembled from Eclipse/OSGi plugins: the GAML language (Xtext), a runtime API and its implementation, a desktop application, a headless runtime, and many extensions. This section explains how to set up a development environment, how the code is organized, and how to extend GAML with new plugins, skills, statements, operators, types and species.

Most of the setup is automated by the [GAMA Developer Tools](https://github.com/gama-platform/gama.devtools/blob/main/gama.ui.devtools/README.md), an Eclipse plugin that installs the sources, checks the workspace, launches GAMA, repairs generated code and creates extension skeletons. **GAMA > Get started...** is the recommended guided route;
the [installation page](InstallingDevVersion) also documents the manual route.

The **GAMA** menu and GAMA-specific toolbar buttons are added by the GAMA Developer Tools plugin; they are not part of the base Eclipse installation. The plugin is recommended because its commands provide shortcuts for common development tasks. The same work can also be done manually: the relevant pages below describe the files and code to create, so the development guide remains usable without the plugin.

## Where to start

Set up your workspace with [Installing the development version](InstallingDevVersion). Then use
[Architecture of GAMA](GamaArchitecture) as your codebase map and
[Introduction to the GAMA Java API](Introduction-To-Gama-Java-API) to explore its main interfaces. For a first extension, follow [Developing Plugins](Developing-Plugins); to package a runnable application, see [Creating a release of GAMA](CreatingAReleaseOfGama).

## Requirements at a glance

| Component | Version |
|---|---|
| IDE | Eclipse IDE for Java and DSL Developers **2026-03 or newer**, with JDT, PDE and Xtext/MWE2, running on Java 21 or newer |
| JDK used to compile and launch GAMA | **JDK 25** (a full JDK, not a JRE) |
| Developer tools | Update site `https://gama-platform.org/gama.devtools/` |
| Command-line build (optional) | Maven 3.9 with Tycho, running on JDK 25 |

## Contents

1. [Installing the development version](InstallingDevVersion)
2. [Introduction to the GAMA Java API](Introduction-To-Gama-Java-API)
    1. [Architecture of GAMA](GamaArchitecture)
    2. [IScope](DevelopingIScope)
3. [Developing Extensions](DevelopingExtensions)
    1. [Developing Plugins](Developing-Plugins)
    2. [Developing Skills](DevelopingSkills)
    3. [Developing Statements](DevelopingStatements)
    4. [Developing Operators](DevelopingOperators)
    5. [Developing Types](DevelopingTypes)
    6. [Developing Species](DevelopingSpecies)
    7. [Developing Control Architectures](DevelopingControlArchitectures)
    8. [Index of annotations](DevelopingIndexAnnotations)
4. [Creating a release of GAMA](CreatingAReleaseOfGama)
5. [Generation of the documentation](Documentation)
6. [Export formats and player internals](ExportPluginTechnicalDocumentation)
7. [Desktop startup and deferred initialization](DesktopStartup)

New contributors should start with [Installing the development version](InstallingDevVersion), choose the guided **Get started...** path or the manual instructions, then read the [architecture](GamaArchitecture) overview. For older models, start with the [migration guide](Migrating-from-2025-06); plugin developers should also consult the [Java plugin migration guide](Migrating-plugins-from-2025-06). Before contributing, see the [contribution guidelines](https://github.com/gama-platform/gama/blob/main/.github/CONTRIBUTING.md).
