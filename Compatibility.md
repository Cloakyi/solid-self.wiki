# <img src="https://cdn.modrinth.com/data/cached_images/28ef5fb89fc49aac86e4a6e941c05dae38d99c4f.png" width="32" alt="Pixel puzzle piece icon"> Compatibility

What Solid Self has been tested with, and where its limits are.

## Tested

| Mod or pack | Version | Notes |
|---|---|---|
| [Iris](https://modrinth.com/mod/iris) | 1.11.4 | Needed for the fix to matter |
| [Sodium](https://modrinth.com/mod/sodium) | 0.9.2 | |
| [Complementary Reimagined](https://modrinth.com/shader/complementary-reimagined) | r5.0 | Including the World Outline option |
| [3D Skin Layers](https://modrinth.com/mod/3dskinlayers) | 1.11.3 | |
| [Entity Model Features](https://modrinth.com/mod/entity-model-features) | 3.3.8 | |
| [Entity Texture Features](https://modrinth.com/mod/entitytexturefeatures) | 7.2.4 | |
| Fresh Moves | 3.1.1 | Player animation resource pack |

Singleplayer and multiplayer both work.

## Other shader packs

The underlying problem affects shader packs in general, so Solid Self should help with most packs that use deferred effects. If one behaves differently, please open a [compatibility report](https://github.com/Cloakyi/solid-self/issues/new?template=compatibility_report.yml).

## Limitations

- Partly transparent skin pixels on player heads are shown fully visible or fully invisible ([details](How-it-works#semi-transparent-skin-pixels)).
- Mods that set their own render type for players take priority over Solid Self.
- Minecraft 1.21.11 and older don't need Solid Self: the problem started with 26.1.

## Minecraft versions

| Solid Self | Minecraft |
|---|---|
| 1.4.1 | 26.1 to 26.1.2, 26.2, 26.3 (one file each), 26.4 follows soon |
| 1.4.0 | 26.1 to 26.1.2, 26.2, 26.3 (one file each) |
| 1.3.0 | 26.1 to 26.1.2, 26.2, 26.3 (one file each) |
| 1.2.1 | 26.2, 26.3 |
| 1.2.0 | 26.2 |
| 1.1.0 | 26.2 |

<br>

| | |
|:---|---:|
| [‹ How it works](How-it-works) | [Troubleshooting ›](Troubleshooting) |
