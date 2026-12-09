# <img src="https://cdn.modrinth.com/data/cached_images/ab222e2e712612b189883a9529567dcafdc602da.png" width="32" alt="Pixel ladybug icon"> Troubleshooting

Common problems and how to solve them.

## Players are still see-through or have no outlines

1. Press your toggle key and check that it says "Solid Self: enabled".
2. Make sure the mod is loaded: it should appear in the mod list and under *Key Binds*.
3. Check that a shader pack is active and its outline option, if it has one, is turned on.
4. Test with only Fabric API, Iris, Sodium and Solid Self. If it works then, another mod changes how players are drawn. Please open a [compatibility report](https://github.com/Cloakyi/solid-self/issues/new?template=compatibility_report.yml).

## Player heads still look see-through

Player heads are covered since Solid Self 1.2.0. Update the mod and make sure it's enabled with your toggle key.

## My player is completely invisible

Check whether you have the **Invisibility** effect. Vanilla then hides the hand and shows you only as a ghost, and with shaders the ghost can vanish entirely. Solid Self doesn't touch this. Drink milk or wait until the effect ends.

## The game crashes or the mod doesn't load

- Use Minecraft 26.1 to 26.3 with Fabric Loader 0.20.0 or newer, and the Solid Self file made for your Minecraft version.
- Install Fabric API.
- Look for lines with `solidself` in `logs/latest.log` and attach the file to a [bug report](https://github.com/Cloakyi/solid-self/issues/new?template=bug_report.yml).

## Parts of my skin look different

Since 1.3.0 partly transparent skin pixels are kept on players. If they still look off, check that *Semi-transparent skin pixels* is on in the settings (Mod Menu). Player heads still show them fully visible or fully invisible. See [How it works](How-it-works#semi-transparent-skin-pixels).

## Black parts of a skin get no outline

This comes from the shader pack, not from Solid Self. The *World Outline* of Complementary Reimagined makes the existing colour brighter at edges, in proportion to the colour itself, and black stays black. Dark colours only get a faint outline. Try the pack's *Dark Outline* option instead, which draws dark edges.

## Still stuck?

[Bug report](https://github.com/Cloakyi/solid-self/issues/new?template=bug_report.yml) · [Discord](https://discord.gg/suwEMTC9b7) · [support@cloaki.de](mailto:support@cloaki.de)

<br>

| | |
|:---|---:|
| [‹ Compatibility](Compatibility) | [FAQ ›](FAQ) |
