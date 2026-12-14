# Electroblob's Wizardry

Find spell books, equip a wand and discover new spells as you explore. This Thorfusion fork maintains Electroblob's Wizardry for Forge 1.7.10 and adds deepslate crystal ore support for Et Futurum Requiem.

For the author's published builds, visit [Electroblob's Wizardry on CurseForge](https://www.curseforge.com/minecraft/mc-mods/electroblobs-wizardry). For development, see the [contribution guide](guide_for_contributing.md) and [credits](CREDITS.md).

## Build from source

Use JDK 25 to launch the Gradle 9.3.1 wrapper. RetroFuturaGradle compiles the mod with a Java 8 toolchain. The first build needs internet access to resolve dependencies.

```sh
./gradlew clean fullBuild
```

On Windows, run `.\gradlew.bat clean fullBuild`. The build checks the Forge JAR and its version metadata. Find the playable JAR in `build/libs/` without a `-dev` or `-sources` suffix.

## Credits and license

This is a fork of [Electroblob's Wizardry](https://github.com/Electroblob77/Wizardry). The [license](LICENSE.md) permits modified forks on GitHub and requires prior written permission to distribute compiled versions or share the source outside GitHub.

GitHub Actions builds and verifies the mod on pushes, pull requests and published releases. It uploads no JARs or artifacts. [release.properties](release.properties) reserves the CurseForge and Modrinth ID fields for reference only. Filling them in does not enable publication.
