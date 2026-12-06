# <img src="https://cdn.modrinth.com/data/cached_images/d982cde41463b81d29fdff97c71eb20de11fe38a.png" width="32" alt="Pixel lever icon"> Usage

Solid Self works without any setup. This page covers the settings, the optional toggle key and the config file.

## Settings

Open the settings from [Mod Menu](https://modrinth.com/mod/modmenu) (*Mods › Solid Self › Settings*) or with the key **Open Solid Self settings**. The screen has three parts:

| Part | Settings |
|---|---|
| Top | **Solid Self**: everything on or off at once, same as the toggle key |
| Draw as solid | **Players & NPCs**, **Player heads**, **Piglins**, **Banner patterns** and **Semi-transparent pixels**, each on its own |
| Controls | A button that opens Minecraft's key binds right at Solid Self |

## Toggle key

Both keys are unbound by default. Click **Solid Self Key Binds...** in the settings, or:

1. Open *Options › Controls › Key Binds*.
2. Scroll down to the **Solid Self** category.
3. Bind **Toggle Solid Self** and **Open Solid Self settings** to keys you like.

Pressing the key shows "Solid Self: enabled" or "Solid Self: disabled" above the hotbar. The change applies immediately, without a restart or shader reload.

> [!NOTE]
> The key is unbound by default, so it never collides with your other controls.

## Config file

The on/off state is stored in `config/solidself.properties`:

```properties
enabled=true
players=true
playerHeads=true
piglins=true
banners=true
keepSemiTransparentPixels=true
```

You don't need to edit it by hand. If you do, close the game first, because toggling in game overwrites the file.

## Languages

English and German, following your game language.

<br>

| | |
|:---|---:|
| [‹ Installation](Installation) | [How it works ›](How-it-works) |
