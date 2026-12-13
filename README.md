![Minecraft Instance Launcher](assets/banner.png)

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-blue.svg)
![Language: C++20](https://img.shields.io/badge/language-C%2B%2B20-blue.svg)

**Minecraft Instance Launcher is a free, open-source desktop application for managing multiple Minecraft installations on Windows.** Create separate game instances, configure mod loaders, manage versions and organize modded and vanilla Minecraft installations from one interface.

## ⬇️ Installation

**Download the Windows application**

1. Open the repository's [Releases](https://github.com/kai59244/Minecraft-Instance-Launcher/releases) page.
2. Download the latest release archive **`Minecraft Instance Launcher 4.4.9.zip`**.
3. Extract the archive into a folder of your choice.
4. Keep **`Minecraft Instance Launcher 4.4.9.exe`** and `libvlc.dll` together in that folder.
5. Double-click **`Minecraft Instance Launcher 4.4.9.exe`** to launch the application.


## Features

- **Multiple Minecraft Instances:** Keep independent Minecraft installations with their own versions, settings, game directories and configurations.
- **Mod Loader Support:** Manage installations using Fabric, Forge and Quilt without maintaining separate launcher setups.
- **Modrinth Integration:** Access the Modrinth mod ecosystem when setting up and managing modded Minecraft instances.
- **Version Management:** Select Minecraft versions and maintain separate installations for different game environments.
- **Instance Isolation:** Keep mods, resource packs, configuration files and other instance-specific content organized independently.
- **Java Configuration:** Configure Java settings for individual Minecraft installations instead of relying on one shared setup.
- **Desktop Interface:** Manage game installations through a Qt-based graphical application built with C++20.

## Overview

![Features](assets/features.png)

The launcher is designed around independent Minecraft instances. Each instance has its own game directory, allowing different Minecraft versions and mod configurations to coexist without requiring users to repeatedly replace files in a shared installation.

This approach is useful for players who switch between vanilla Minecraft, modded survival worlds, mod development environments and installations that require different mod loader versions.

The application builds on the MultiMC-style instance management approach and provides an interface for organizing Minecraft installations and their associated components.

## Usage

1. **Open the launcher:** Start the Windows application and complete the initial setup.
2. **Configure Minecraft:** Select the Minecraft version you want to install or manage.
3. **Create an instance:** Set up a separate installation for the game version or mod configuration you need.
4. **Choose a mod loader:** Select Fabric, Forge or Quilt when creating an appropriate modded installation.
5. **Manage instance content:** Add and organize mods and other supported game files within the selected instance.
6. **Launch Minecraft:** Select an instance and start the game using its configured installation and settings.

## Minecraft Mod Loader Support

Different Minecraft mod loaders serve different modding ecosystems. Keeping them in separate instances makes it easier to maintain installations that depend on specific loader and game versions.

- **Fabric:** For Minecraft installations using the Fabric modding ecosystem.
- **Forge:** For installations using Minecraft Forge and compatible mods.
- **Quilt:** For installations using the Quilt modding ecosystem.
- **Modrinth:** For discovering and managing content from the Modrinth ecosystem.

Mod compatibility depends on the Minecraft version, loader version and requirements of individual mods.

## Security

Minecraft account authentication and game downloads may require network access to the relevant Minecraft services and supported content providers. Game files, instance configurations and downloaded content are maintained as part of the launcher workflow. Only install mods and other game content from sources you trust. Report security concerns or suspected vulnerabilities through the repository's GitHub issue tracker, avoiding public disclosure of exploitable details.

## License

MIT License.