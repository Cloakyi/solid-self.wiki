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

On Windows use `gradlew.bat build`. The jar is written to `build/libs/solidself-<version>.jar`.

## Project layout

| Path | Content |
|---|---|
| `src/main/java/dev/cloakiy/solidself/SolidSelf.java` | Entrypoint, toggle key and config file |
| `src/main/java/dev/cloakiy/solidself/mixin/LivingEntityRendererMixin.java` | Fix for players |
| `src/main/java/dev/cloakiy/solidself/mixin/PlayerSkinRenderInfoMixin.java` | Fix for player heads |
| `src/main/resources/fabric.mod.json` | Mod metadata |
| `src/main/resources/assets/solidself/lang/` | Translations |
| `gradle.properties` | Minecraft, Loader, Fabric API and mod versions |

## Automated builds

| Workflow | When it runs | What it does |
|---|---|---|
| [Build](https://github.com/Cloakyi/solid-self/actions/workflows/build.yml) | Every push and pull request | Builds the mod and keeps the jar as an artifact |
| [Publish release](https://github.com/Cloakyi/solid-self/actions/workflows/publish.yml) | When a release is published | Attaches the jar to the release and publishes the package |

Contributions are welcome, see the [contributing guide](https://github.com/Cloakyi/solid-self/blob/main/CONTRIBUTING.md).

<br>

| | |
|:---|---:|
| [‹ FAQ](FAQ) |  |
