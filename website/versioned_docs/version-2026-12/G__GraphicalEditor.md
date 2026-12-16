---
title: "Graphical modeling"
---


The optional [Graphical Modeling extension](https://github.com/gama-platform-plugins/gama.graphical.modeling) displays a live diagram of a GAML model. As the model changes in the GAML editor, the diagram updates to show species, their attributes and actions, and the organization of display layers.

The diagram is read-only: edit the model in the GAML editor. The extension provides editable snapshots to save and restore diagram states, a palette designed for readability, and distinct colors for display-layer bodies.

## Install the extension

Open **Support > Install GAMA extensions...** and check whether **Graphical Modeling** is available for the installed GAMA version. The extensions in this list depend on the configured GAMA update sites. See [Installing plugins](InstallingPlugins) for installation and update instructions.

For compatibility information and extension-specific instructions, use the [maintainer's repository](https://github.com/gama-platform-plugins/gama.graphical.modeling).

## Use the diagram

Open a GAML model in the editor. When the extension is installed and enabled, it provides a diagram view of the model structure. The diagram helps inspect relationships between model elements; it does not replace the source model or provide graphical editing.

{/* SCREENSHOT NEEDED: resources/images/graphicalEditor/live-model-diagram.png
     Shows: the current Graphical Modeling extension's diagram for a GAML model, with species, attributes, actions and display layers visible. Capture at native resolution and include enough of the Eclipse window to identify the GAML editor and diagram view.
     When the image is added, replace this comment with: ![A live diagram of a GAML model](/resources/images/graphicalEditor/live-model-diagram.png)
*/}

{/* SCREENSHOT NEEDED: resources/images/graphicalEditor/diagram-snapshot-controls.png
     Shows: the current diagram view with its save/restore snapshot controls and color-coded display layers visible.
     When the image is added, replace this comment with: ![Diagram snapshot controls and color-coded display layers](/resources/images/graphicalEditor/diagram-snapshot-controls.png)
*/}

GAML source files remain the model's editable form. See [Editing models](EditingModels) for using the GAML editor and [Writing models](WritingModels) for model organization.
