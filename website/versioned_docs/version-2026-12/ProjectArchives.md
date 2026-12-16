---
title: "Editable project archives (.gamp)"
---


A `.gamp` archive preserves an editable GAMA project for import into a workspace. It does not require an experiment, so a project that does not currently compile can still be archived. To distribute experiments for playback instead, use a [`.gamx` playable model](PlayableModels).

This guide describes the GAMA 2026 project-archive implementation. Operating-system file associations take effect with the rebuilt/installed product, subject to the system's default-application settings.

## Export a project

Select a project in the navigator and choose **Export > Project**. The compact options dialog exports the entire selected project rather than showing a file-selection tree.

**Resolve and export linked resources** includes linked files and folders as ordinary project resources. With this option unchecked, only link definitions are preserved; importing on another machine may require repairing those external locations.

When additional plugins are needed, **Export required GAMA plugins** offers to include them. Incomplete plugin discovery is reported and prevents plugin embedding. Referenced projects and dynamically accessed external data are not collected automatically.

Choose **Choose destination...** to open the native save dialog, which suggests `[Project Name].gamp`. Canceling the save dialog returns to the export options.

## Import a project

Open/double-click a `.gamp`, choose **File > Import... > Project...**, or use **Import** on an archive in the navigator menu. The same importer accepts legacy project ZIPs containing `.project` descriptions.

The importer previews projects, links and dependencies and lets you choose a navigator group. For a project-name collision, choose **Cancel**, **Replace existing model**, or **Rename and import**.

Replacement retains the original under the workspace's `.metadata/gama-project-backups/`. Built-in and externally registered projects cannot be replaced. Renaming updates project references and static cross-project resource paths, but not dynamically constructed paths or external programs.

### Included plugins

Missing plugins from the archive are installed only with explicit consent into the installation's Dropins folder, followed by a restart prompt. Permissions and conflicts are checked before projects are changed; installed incompatible bundles are not overwritten. Read-only installations require normal [plugin provisioning](InstallingPlugins).

Declining installation still imports the editable projects, which may not compile until their dependencies are available. **Install plugins only from trusted sources:** project archives are neither signed nor sandboxed.

## Archive format and related workflows

A `.gamp` is a ZIP container with a versioned `gama-project.properties` manifest, project resources under `workspace/<project>/` and optional non-standard plugin JARs under `plugins/`. It does not generate or verify a per-file inventory; path-safety and extraction limits still apply.

Generic file/ZIP transfer and advanced directory-project import remain separate operations. See [Importing models](ImportingModels), the [export format overview](ExportingProjectsAsSimulationLaunchers) and the [technical reference](ExportPluginTechnicalDocumentation).
