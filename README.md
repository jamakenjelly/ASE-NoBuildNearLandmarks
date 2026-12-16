# ASE-NoBuildNearLandmarks

Blocks structure placement near map-owned landmark actors (obelisks, tribute/mission terminals, player spawn points). Split out of PVPVE's build-restriction feature so it runs independently.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
- Blocks building near map landmarks: obelisks, mission terminals, Extinction terminals, tribute terminals, Tek cave portals and player spawn points.
- Each landmark type has its own on/off switch and radius in `Landmarks` (for example obelisks and mission terminals 3000 units).
- Players see `BlockedMessage` when a placement is refused.
- Landmarks are found once and cached, then refreshed every `LandmarkRescanIntervalSeconds`, so building checks stay cheap.
- Split out of PVPVE's build restriction so it can run on its own.
## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/NoBuildNearLandmarks/` and run `plugins.load NoBuildNearLandmarks` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
