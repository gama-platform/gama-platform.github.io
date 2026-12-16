---
title: "Exporting models and projects"
---


Choose the format according to what the recipient needs:

| Format | Recipient's goal | Guide |
|---|---|---|
| `.gamx` playable model | Run selected experiments in a compatible GAMA installation, without opening the modeling workspace. GAMA and a JDK are not included. | [Playable models](PlayableModels) |
| `.gamp` project archive | Import an editable project into a GAMA workspace and continue developing it. No experiment is required. | [Editable project archives](ProjectArchives) |
| Standalone application | Distribute a bundled GAMA application rather than a portable model archive. | [Application-bundling implementation](ExportPluginTechnicalDocumentation#application-bundling-implementation) |

Playable models and editable project archives can include required non-standard plugins, subject to the limitations described in their guides. Only open archives and install plugins from authors you trust: they are not sandboxed.

## Command-line use

The headless launcher can create, validate and run `.gamx` and `.gamp` archives; a `.gamp` run selects a model from its project. See [Headless mode](HeadlessBatch) and the installed `gama-headless` help for the options supported by your GAMA version.

## Developer reference

See [Export plugin: technical documentation](ExportPluginTechnicalDocumentation) for archive formats, APIs, dependency discovery, player startup and product integration.
