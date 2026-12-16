---
title: "Contribute to GAMA"
---


Contributions can improve the software, the documentation, extensions and example models. Use the route that matches the change.

## Report a problem or discuss an idea

Use [GitHub Discussions](https://github.com/gama-platform/gama/discussions) for questions and proposals. Report reproducible software problems in [GitHub Issues](https://github.com/gama-platform/gama/issues). Include the GAMA version, operating system, steps to reproduce the problem and any relevant model or error output.

## Improve the documentation

The wiki source is maintained in the [GAMA GitHub wiki](https://github.com/gama-platform/gama/wiki). Open the page you want to change on GitHub and use its edit action, or edit the corresponding Markdown file in a clone of the wiki repository. The public documentation site is built from this wiki source by the [website repository's workflow](https://github.com/gama-platform/gama-platform.github.io/blob/sources/.github/workflows/github-travis.yml); an edit appears on the website after that build completes.

## Contribute code or an extension

The [GAMA source repository](https://github.com/gama-platform/gama) contains the platform source. Follow [the developer setup guide](InstallingDevVersion) to prepare Eclipse and build GAMA from source. GAMA can also be extended with plugins; see [Developing Plugins](Developing-Plugins).

## Share a model

The [GAMA model registry](https://github.com/gama-platform/gama.models) makes community models discoverable. Submit a project ZIP, an editable `.gamp` project archive or a playable `.gamx` model:

1. Put the file at a direct, permanent download URL. A GitHub release asset, Zenodo or OSF can provide a stable link; a branch archive or preview page can change or fail to download directly.
2. Fill in the [Share a GAMA model form](https://github.com/gama-platform/gama.models/issues/new?template=submit-model.yml) with the file URL, version, licence and model information. See the registry's [contribution guide](https://github.com/gama-platform/gama.models/blob/main/CONTRIBUTING.md) for the full requirements.
3. The registry checks the archive and compiles every `.gaml` file with the selected GAMA version. If it passes, a pull request is opened for maintainer review. Compilation does not run the simulation, so include instructions and data needed to reproduce the model.

The archive types serve different purposes: `.gamp` is for importing and editing a project, while `.gamx` is for launching a playable model. The [model export guide](ExportingProjectsAsSimulationLaunchers) explains how to create them and how recipients open them.

## Contact the community

Community questions and announcements are also discussed in the [GAMA Platform Google Group](https://groups.google.com/g/gama-platform).
