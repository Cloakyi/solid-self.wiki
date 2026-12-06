# <img src="https://cdn.modrinth.com/data/cached_images/fa84eeb7ab6355f19b77751e779c50a4ed7087b9.png" width="32" alt="Pixel pickaxe icon"> Building from source

How to compile Solid Self yourself.

## Requirements

- JDK 25
- Git

## Build

```bash
git clone https://github.com/Cloakyi/solid-self.git
cd solid-self
./gradlew build
```

This builds the Minecraft 26.3 file. For another version add the target, for example `./gradlew build -Pmc_target=26.1`. Targets: 26.1, 26.2, 26.3 and 26.4.

On Windows use `gradlew.bat build`. The jar is written to `build/libs/solidself-<version>+<target>.jar`.

## Project layout

| Path | Content |
|---|---|
| `src/main/java/dev/cloakiy/solidself/SolidSelf.java` | Entrypoint, toggle key and config file |
| `src/main/java/dev/cloakiy/solidself/mixin/LivingEntityRendererMixin.java` | Fix for players, piglins and NPCs |
| `src/main/java/dev/cloakiy/solidself/mixin/BannerPatternMixin.java` | Fix for banner and shield patterns |
| `src/main/java/dev/cloakiy/solidself/SkinMasks.java` | Splits skins into solid and glass masks |
| `src/main/java/dev/cloakiy/solidself/SolidSelfScreen.java` | Settings screen |
| `versions/<target>/gradle.properties` | Minecraft, Fabric API and Mod Menu versions per target |
| `versions/compat/` | Code that differs between Minecraft versions |
| `src/main/java/dev/cloakiy/solidself/mixin/PlayerSkinRenderInfoMixin.java` | Fix for player heads |
| `src/main/resources/fabric.mod.json` | Mod metadata |
| `src/main/resources/assets/solidself/lang/` | Translations |
| `gradle.properties` | Loader and mod version, default target |

## Automated builds

| Workflow | When it runs | What it does |
|---|---|---|
| [Build](https://github.com/Cloakyi/solid-self/actions/workflows/build.yml) | Every push and pull request | Builds every target and keeps the jars as artifacts |
| [Publish release](https://github.com/Cloakyi/solid-self/actions/workflows/publish.yml) | When a release is published | Attaches the jars to the release and publishes the packages |

Contributions are welcome, see the [contributing guide](https://github.com/Cloakyi/solid-self/blob/main/CONTRIBUTING.md).

<br>

| | |
|:---|---:|
| [‹ FAQ](FAQ) |  |
