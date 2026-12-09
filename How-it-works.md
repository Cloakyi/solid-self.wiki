# <img src="https://cdn.modrinth.com/data/cached_images/501bc86a5da826baf1660f0e99878f8adc064e8b.png" width="32" alt="Pixel check mark icon"> How it works

Why players turn see-through with shaders, and what Solid Self changes.

## Why it happens

Vanilla draws the player model with the translucent entity render type, `RenderTypes.entityTranslucent`. Without shaders that makes no difference.

Shader packs running on [Iris](https://modrinth.com/mod/iris) work in stages:

| Stage | What is drawn or calculated |
|---|---|
| 1. Opaque pass | Terrain and solid entities fill the depth buffer |
| 2. Deferred passes | Effects like world outlines, ambient occlusion and reflections read that depth buffer |
| 3. Translucent pass | Water, glass and translucent entities |

Players only appear in stage 3, so the effects in stage 2 never see them:

- **No outlines.** Blocks, mobs and cosmetics get outlined, the player doesn't.
- **See-through players.** The player is blended with what's behind it, which shows most against a bright sky.

Upstream report: [Iris #3105](https://github.com/IrisShaders/Iris/issues/3105).

## The fix

A [mixin](https://wiki.fabricmc.net/tutorial:mixin_introduction) hooks into `LivingEntityRenderer#getRenderType`. For entities drawn with the player model or the piglin model it replaces the vanilla translucent type with the cutout type that most mobs use:

```java
if (cir.getReturnValue() == RenderTypes.entityTranslucent(texture)) {
    cir.setReturnValue(RenderTypes.entityCutout(texture));
}
```

The player is now drawn in stage 1 and every shader effect picks it up. The check looks at the model, so mannequins, piglins, piglin brutes, zombified piglins and NPC mods that use the player model are covered too. Source: [`LivingEntityRendererMixin.java`](https://github.com/Cloakyi/solid-self/blob/main/src/main/java/dev/cloakiy/solidself/mixin/LivingEntityRendererMixin.java)

## Player heads

Player heads use the player's skin and are drawn with the translucent render type as well, through `PlayerSkinRenderCache.RenderInfo#renderType`. That covers placed heads, heads in item frames, heads in your hand and heads worn by players, mobs or armor stands. A second mixin replaces that type with `RenderTypes.entityCutoutZOffset`, the same type vanilla uses for every other mob head.

Source: [`PlayerSkinRenderInfoMixin.java`](https://github.com/Cloakyi/solid-self/blob/main/src/main/java/dev/cloakiy/solidself/mixin/PlayerSkinRenderInfoMixin.java)

## Banner and shield patterns

The patterns on banners and shields use their own render type, `RenderTypes.bannerPattern`. Iris draws it with its program for translucent blocks, after the deferred passes, so a pattern looks lighter than the cloth under it and can glow against a bright sky.

A third mixin wraps the call in `BannerRenderer#submitPatternLayer` that picks the render type. When the pattern's sprite has no soft pixels, it uses `RenderTypes.entityCutout` instead, and Iris draws the pattern together with the cloth. Minecraft marks every sprite as opaque, cut out or soft when it builds the atlas, so the check is a simple lookup and covers resource packs as well. Soft patterns like the gradients keep the vanilla type, because cutout would give them hard edges.

Source: [`BannerPatternMixin.java`](https://github.com/Cloakyi/solid-self/blob/main/src/main/java/dev/cloakiy/solidself/mixin/BannerPatternMixin.java)

## Semi-transparent skin pixels

Cutout rendering only knows visible and invisible. To keep partly transparent skin pixels, Solid Self checks each skin once when it is downloaded. If it has such pixels, it is split into two masks:

- the **solid mask** with every fully opaque pixel, drawn in stage 1 with the other solid entities
- the **glass mask** with only the semi-transparent pixels, drawn in stage 3 as translucent

The solid mask fills the depth buffer first, so glass pixels behind the body are hidden and nothing shines through solid pixels. Skins without semi-transparent pixels keep the single cutout pass. You can turn this off in the settings.

Skins that change while you play are checked again. On Minecraft 26.1 to 26.3 that also covers mods that load skins their own way instead of through Minecraft's skin download, or that change a skin's pixels directly. A skin with the same pixels as before is not checked twice.

## Remembered render types

Which solid render type replaces which translucent one is worked out once per skin and texture and then remembered, instead of in every frame (since 1.4.1). The memory is cleared whenever a setting changes or a skin gets new masks, so a changed skin is never drawn with an old type.

## What stays untouched

| | |
|---|---|
| Invisibility and spectators | The vanilla ghost look uses a different render type |
| First-person hand | Drawn by a separate method |
| See-through mobs | Allays, vexes, slimes, breezes and other mobs that are meant to be see-through stay vanilla |
| Other mods | If a mod already changed the player's render type, Solid Self leaves it alone |

> [!NOTE]
> Player heads show partly transparent skin pixels fully or not at all. Fully transparent pixels work as before.

<br>

| | |
|:---|---:|
| [‹ Usage](Usage) | [Compatibility ›](Compatibility) |
