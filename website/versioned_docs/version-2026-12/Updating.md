---
title: "Updating GAMA"
---


Unless you are running a version of GAMA built from the sources of the project (see [Installing a development version](InstallingDevVersion)), you are running a **release**, identified by a version number (2025.06.4, 2026-12, ...), which installs a fixed set of plugins on your machine. GAMA supports updating itself from the project's update site: it can fetch newer versions of the plugins that constitute the platform, and add plugins that were not installed at first.

New plugins from the community or from third-party developers are covered by the page dedicated to [the installation of new plugins](InstallingPlugins); this one deals with keeping the platform itself up to date.

## Manual Update

The **Support** menu contains the commands for updating GAMA and installing extensions:

* **Check for updates...** checks the update sites already configured for updates to installed software.
* **Install third-party extensions...** opens the available-software dialog so you can select an update site and choose software from it.
* **Manage extensions...** opens the installed software list, where extensions can be removed; see [Installing plugins](InstallingPlugins).

![The current GAMA Support menu with Check for updates... and Manage extensions... visible.](/resources/images/installationAndLaunching/support_menu_updates.png)

Choose the command that matches your task. The available-software dialog opens with no site selected:

![The current available-software dialog with the Work with site selector, Add and Manage controls, and the available-software list.](/resources/images/installationAndLaunching/up2.dialog_install.png)

For a GAMA update, select the update site published for the release line installed on your computer. The project lists its available sites at [updates.gama-platform.org](https://updates.gama-platform.org/). The server root is an index, not an update site; use the address of the matching release folder. The address and available content can change between releases.

After selecting a site, GAMA lists the software it provides. The list depends on the selected site and the installed release.

Select the software you want and follow the wizard. Review the selected features and any license terms before confirming. If GAMA asks to restart after installation, restart it before using the updated software. The wizard pages depend on the selected site and software.
