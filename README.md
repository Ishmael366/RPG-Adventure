# RPG Adventure

A third-person RPG with a choice between a mage and a warrior, two different combat styles, roaming enemies, and collectible loot.

## Build and run

Open `RPGProject/RPGProject.uproject` in the Unreal Engine version specified by that project. Build/package through Unreal Editor or its Automation Tool.

## Project files

The actual source files, configuration, and included assets are stored in this repository. Original documentation is retained under `docs/Source-README.md` when supplied. Original license and copyright notices remain with the source.

## Local editor entry point

Open `RPGProject/RPGProject.uproject` in Unreal Engine 4.24. Open `Content/ThirdPersonBP/Maps/ThirdPersonExampleMap.umap` and use Play to test the included Blueprint game. The descriptor previously listed an absent native module. No included map or asset references that module, so the descriptor now opens as a Blueprint project. This is a source/configuration check; editor execution and packaging have not been tested.
