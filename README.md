# Electroblob's Wizardry

Find spell books, equip a wand and discover new spells as you explore. This Thorfusion fork maintains Electroblob's Wizardry for Forge 1.7.10 and adds deepslate crystal ore support for Et Futurum Requiem.

For the author's published builds, visit [Electroblob's Wizardry on CurseForge](https://www.curseforge.com/minecraft/mc-mods/electroblobs-wizardry). For development, see the [contribution guide](guide_for_contributing.md) and [credits](CREDITS.md).

## Build from source

Use JDK 25 to launch the Gradle 9.3.1 wrapper. RetroFuturaGradle compiles the mod with a Java 8 toolchain. The first build needs internet access to resolve dependencies.

```sh
./gradlew clean fullBuild
```

On Windows, run `.\gradlew.bat clean fullBuild`. The build checks the Forge JAR and its version metadata. Find the playable JAR in `build/libs/` without a `-dev` or `-sources` suffix.

## Builds and releases

Wizardry publishes the playable JAR and a `-dev` JAR for developers. Install only the playable JAR in your modpack. Sources stay in this GitHub repository.

- [GitHub Actions](https://github.com/Thorfusion/Wizardry/actions/workflows/gradle.yml) keeps both JARs for one day. Pull requests run on GitHub-hosted runners and have no publishing credentials.
- Branch pushes, scheduled builds and manual development builds publish to [development Maven](https://mavenfiles.thorfusion.com/dev/electroblob/wizardry/Wizardry/maven-metadata.xml). The build number is appended to the mod version.
- [GitHub releases](https://github.com/Thorfusion/Wizardry/releases) and [release Maven](https://mavenfiles.thorfusion.com/thorfusion/electroblob/wizardry/Wizardry/maven-metadata.xml) use the version in [gradle.properties](gradle.properties). The Maven coordinates are `electroblob.wizardry:Wizardry:1.7.10-<mod_version>`.

To publish, set `mod_version` and publish a GitHub release with exactly that tag. To fill a release that already exists, run [Publish release](https://github.com/Thorfusion/Wizardry/actions/workflows/maven.yml) on the `1.7.10` branch and enter the existing tag. The workflow checks the tagged source and refuses to replace conflicting release assets.

Local `./gradlew publish` writes to `build/maven-repository/` by default. Actions uses the Thorfusion Reposilite secrets `MAVEN_URL`, `MAVEN_USERNAME`, `MAVEN_TOKEN`, `MAVEN_DEVREPO` and `MAVEN_REPO`. Leave the relevant repository name unset to skip its Maven upload.

## Credits and license

This is a fork of [Electroblob's Wizardry](https://github.com/Electroblob77/Wizardry). See [LICENSE.md](LICENSE.md) for the distribution terms. This fork's workflows target GitHub and Maven for the Thorfusion modpack. They do not publish to CurseForge or Modrinth. The IDs in [release.properties](release.properties) are reserved for reference only.
