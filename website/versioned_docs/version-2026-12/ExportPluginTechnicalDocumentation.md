---
title: "Export plugin: technical documentation"
---


This reference describes the GAMA 2026 source implementation of playable model packages (`.gamx`) and editable project archives (`.gamp`). The UI handlers are in `gama.ui.export`; packaging and launch support are in `gama.export`. For user instructions, see [Playable models](PlayableModels) and [Editable project archives](ProjectArchives). Source links refer to the development branch, not necessarily an older installed product.

## Playable model package (`.gamx`)

- [`ExportModels`](https://github.com/gama-platform/gama/blob/main/gama.export/src/gama/export/ExportModels.java) discovers selected GAML files, experiments, projects, data dependencies and required plugins.
- [`SimulationPackageExporter`](https://github.com/gama-platform/gama/blob/main/gama.export/src/gama/export/SimulationPackageExporter.java) assembles the selected models, data and package metadata, and automatically includes required, compatible non-standard plugin JARs.
- [`SimulationPackage`](https://github.com/gama-platform/gama/blob/main/gama.export/src/gama/export/SimulationPackage.java) writes and validates the portable archive.
- [`SimulationPackageLauncher`](https://github.com/gama-platform/gama/blob/main/gama.export/src/gama/export/SimulationPackageLauncher.java) prepares a package for the installed GAMA runtime. [`SimulationPackageOpening`](https://github.com/gama-platform/gama/blob/main/gama.export/src/gama/export/SimulationPackageOpening.java) opens it in the player.
- [`SimulationPackageSessions`](https://github.com/gama-platform/gama/blob/main/gama.export/src/gama/export/SimulationPackageSessions.java) manages extracted package sessions; [`SimulationArtifacts`](https://github.com/gama-platform/gama/blob/main/gama.export/src/gama/export/SimulationArtifacts.java) handles files produced by a run.

A playable model package contains model content and metadata, not a full GAMA distribution. The package manifest declares the GAMA version requirement and plugin dependencies.

### Archive API and manifest

The archive API is independent of the GAMA runtime. `SimulationPackage.write(stagingDirectory, destination, manifest)` packages staged `workspace/<project>/...` files, optional `plugins/*.jar` payloads and the existing `configuration/gama-launcher.properties` / `configuration/gama-launcher-image` presentation assets. Use `LauncherConfiguration.serialize()` for launcher settings. Experiment selections use `experimentName@Project/models/model.gaml`; names and model paths cannot contain the reserved `@` and `#` separators.

The UTF-8 `manifest.properties` declares format version 1, package identity/version, a minimum GAMA runtime version, experiments and bundle requirements. Ordinary project files can be added, changed or removed without updating the manifest, but required experiment models, project descriptions, launcher configuration and declared plugins must exist. Update declarations when changing project or plugin structures.

An empty bundle artifact denotes a dependency supplied by the host at the recorded version or newer. An embedded plugin payload requires an exact identity/version match. Neither `.gamx` nor `.gamp` generates or verifies a per-file inventory; older inventory fields are ignored. File-count, path-safety and extraction-byte limits remain enforced. Eclipse `.metadata` and source symbolic links are rejected instead of copying author-specific workspace state.

`SimulationPackage.inspect()` checks structure and declared limits without activating GAMA. `SimulationPackage.extract()` checks runtime compatibility and payload integrity into a fresh private directory under an application-owned session directory. The caller owns a successful session and its eventual cleanup; a failed extraction cleans up only its newly created directory. `SimulationLaunchContext.fromPackage()` supplies explicit content/workspace paths and experiment choices to the player without changing installation files or global preferences.

### Standard distribution and dependency discovery

`GamaBundleLoader` builds the standard plugin inventory at startup from `gama.standard.distribution` extensions, identically in PDE development launches and installed releases. Stock GAMA plugins declare `<extension point="gama.standard.distribution"/>` in `plugin.xml`. Stock third-party bundle IDs come from the existing `gama.feature.dependencies` and `gama.feature.ui.dependencies` declarations, without a duplicate list. Installing an optional extension does not make it standard.

Development export reads those two features from sibling source projects without requiring a Maven build; releases include copies of the same feature files. Export does not read product metadata. A product-feature-graph comparison can check consistency with these declarations during development.

Dependency discovery follows transitive OSGi bundle and package wiring. Only the required non-standard closure is embedded, including when the exporter API is called without manually selected plugins. Traversal stops at standard plugins, whose dependencies are supplied by GAMA. Directories, fragments, native code and nested JARs are unsupported extra payloads and block package export rather than silently requiring the recipient to install them.

### Player bootstrap and isolation

Opening a single package in a closed installed product prepares its private runtime before Equinox starts. The startup JAR delegates to the standard Eclipse launcher and runs the player in the original native launcher's JVM/process, without modifying installation files or forking another Java process. A small Cocoa bridge collects Finder's initial open-document event on macOS. Multiple/mixed startup documents and events arriving after early collection use the pre-core router as a fallback; a late ordinary document is forwarded without reopening an already handled package.

The package title, description and optional illustration generate a private personalized splash; without an illustration, the splash uses a title-only presentation. The usual GAMA splash is not displayed first. Player splashes omit Eclipse's progress bar and "Starting GAMA..." message, while normal modeling startup retains its standard progress display. The installed application's operating-system identity and icon remain GAMA's.

The player uses a private Equinox configuration, bundle inventory, preference store and workspace under `~/.gama/package-sessions/`. Installed bundle paths are referenced without changing the application. Required host bundles must meet minimum versions; actual OSGi resolution and model compilation still report incompatibilities. Package plugins cannot replace installed bundles. Additional Java-only plugins are checked against their JAR manifests and resolved before GAMA core initialization. Plugins contributing Eclipse extensions must declare `singleton:=true`; fragments, native-code declarations, native-library filenames and nested JARs are rejected.

The player's WebSocket server starts disabled. Player startup selects the Home perspective and opens its view before reporting readiness, rather than trusting cached perspective state. Home and the launch overlay share their presentation component; illustrations are scaled down to fit a 560 by 240 pixel area without changing aspect ratio. Normal modeling launches retain their existing overlay.

Runtime directories are retained for output recovery, including `player.log`. Running players are protected by a lifetime file lease and process identity. Internal cleanup does not follow symbolic links or remove unrelated or legacy unregistered directories; existing results are not automatically deleted. See the [user guide](PlayableModels#keep-generated-results) for saving generated workspace data on close.

### Product integration and artwork

GUI product assembly installs `gama-launcher.jar` and its build-generated bundle locations. Local macOS assembly builds the universal Cocoa bridge with Clang; when products are assembled on Linux, the macOS release workflow builds it before signing, so it is signed with the rest of GAMA.

The macOS product declares the `.gamx` document type. The Windows installer registers an Open With entry; the Linux Debian package supplies a desktop handler and shared MIME definition without overriding user-selected defaults. `.gamp` is registered as an import document. These associations and their icons require installing a rebuilt product.

Playable documents reuse the green Play artwork. Editable `.gaml` and `.experiment` files share the blue-G artwork. The product supplies Finder `.icns`, multi-resolution Windows `.ico` and Linux PNG MIME icons. Artwork sources are `Model.icns` and `Experiment.icns` under `gama.product/extraresources`; `StandaloneModel.icns` is a copy of `Experiment.icns`. The navigator uses light/dark `gama.ui.shared/icons_svg/{light,dark}/navigator/files/file.gamx.svg` variants.

For example, regenerate Windows/Linux document artwork from PNGs decoded from the original ICNS files on macOS:

```sh
sips -s format png gama.product/extraresources/Experiment.icns --out /tmp/gama-play.png
java -Djava.awt.headless=true gama.product/icons/GenerateDocumentIcons.java \
  gama.product/extraresources StandaloneModel /tmp/gama-play.png
sips -s format png gama.product/extraresources/Model.icns --out /tmp/gama-model.png
java -Djava.awt.headless=true gama.product/icons/GenerateDocumentIcons.java \
  gama.product/extraresources Model /tmp/gama-model.png
```

### Verification boundaries

Archive inspection does not execute models or prove that plugin code is safe or portable. Checks of manifest compatibility and payload structure do not replace OSGi resolution or model compilation. Finder, Windows and Linux document routing, signed distribution launches and cross-platform execution require verification on the actual packaged products.

## Editable project archive (`.gamp`)

- [`ProjectArchiveExporter`](https://github.com/gama-platform/gama/blob/main/gama.export/src/gama/export/ProjectArchiveExporter.java) plans and writes a project archive, optionally resolving linked resources and including required plugins.
- [`ProjectArchive`](https://github.com/gama-platform/gama/blob/main/gama.export/src/gama/export/ProjectArchive.java) reads, validates and extracts the archive.
- [`ProjectPlugins`](https://github.com/gama-platform/gama/blob/main/gama.export/src/gama/export/ProjectPlugins.java) prepares any bundled plugin dependencies for import.

The archive preserves the project for import into a workspace; it is not a playable application. The ZIP container has a versioned `gama-project.properties` manifest, project resources under `workspace/<project>/` and optional extra plugins under `plugins/`. See [Editable project archives](ProjectArchives) for linked resources, collision handling, backups and plugin-installation consent.

## Application bundling implementation

[`GamaZipBuilder`](https://github.com/gama-platform/gama/blob/main/gama.export/src/gama/export/GamaZipBuilder.java) and its helpers implement the application-bundling path. This path builds a configured GAMA distribution with an embedded workspace; it is separate from the `.gamx` and `.gamp` archive workflows described above.

The UI implementation is in [`gama.ui.export`](https://github.com/gama-platform/gama/tree/main/gama.ui.export/src/gama/ui/export), including the dialogs and commands for each export format. The headless packaging commands are in [`gama.headless`](https://github.com/gama-platform/gama/tree/main/gama.headless/src/gama/headless/packaging).

For a historical source audit of editor saving, project/archive transfer, external model opening, drag-and-drop, file arguments and playback, see [Models, projects, packages and file workflows](ModelProjectWorkflowAudit). Its findings and proposals have not been revalidated against later changes.
