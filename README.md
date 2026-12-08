# RuneMasters

RuneMasters is a turn-based, hex-grid strategy prototype developed in Unity with C#.

> This repository was originally forked from Alep91/RuneMasters and is now standalone. Preserve upstream attribution and review third-party assets before reuse.

## What I did here

This repository was originally forked from [Alep91/RuneMasters](https://github.com/Alep91/RuneMasters) and is now a standalone repository. Upstream attribution is preserved, and the MIT license still applies. I did not create the original game or its assets.

My work on this fork (November 2026):
- Expanded the README with the project and asset catalog.
- Clarified the project setup and contribution scope, and added the MIT license.
- Expanded the Unity and IDE ignore rules.

There is currently no screenshot or demo link in this repository.

## Overview

- Hex-based tactical map and movement systems
- Turn-based gameplay logic
- Unity project structure and C# scripts
- Game-design documentation and technical contribution notes

## Repository contents

- `Assets/` — Unity assets and project source material
- `Packages/` — Unity package declarations
- `ProjectSettings/` — Unity project configuration
- `CONTRIBUTIONS.md` — role and contribution summary
- `docs/` — available design and project documentation

## Requirements

Use a Unity Editor version compatible with the project files. Before opening or rebuilding the project, review `Packages/manifest.json` and `ProjectSettings/ProjectVersion.txt`.

A typical workflow is:

1. Clone the repository.
2. Open the repository root with Unity Hub.
3. Select the Unity version recorded by the project, if available.
4. Let Unity regenerate local Library and cache files.
5. Open a suitable scene and test in Play Mode.

Do not commit generated folders such as `Library`, `Temp`, `Obj`, `Logs`, `Build`, or local IDE settings.

## Third-party content

Some assets may originate from third-party sources or be covered by individual licenses. Do not redistribute an asset, sound, model, texture, or plugin until its source and license permit redistribution. This repository-level MIT license does not override the terms of third-party assets.

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).
