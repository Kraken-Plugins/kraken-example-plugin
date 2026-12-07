<br />
<div align="center">
  <a href="https://kraken-plugins.com">
    <img src="src/main/resources/kraken.png" alt="Logo" width="128" height="128">
  </a>

<h3 align="center">Kraken Example Plugins</h3>

  <p align="center">
   Example plugins built with the Kraken API
    <br />
</div>

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]

# Kraken Example Plugins

A multi module Gradle build of skilling automation plugins written with the [Kraken API](https://github.com/Kraken-Plugins/kraken-api).
It doubles as the reference for building, sideloading and publishing your own plugins: the build applies the
[Kraken Gradle plugin](https://github.com/Kraken-Plugins/kraken-gradle-plugin), and CI publishes a signed release that the Kraken client loads as an
[external repository](https://kraken-plugins.com/docs/api/external-repositories.html).

The plugins are Mining, Woodcutting, Fishing, Jewelry, Firemaking, Runecrafting and Combat. Each one needs the
[Kraken client](https://kraken-plugins.com/docs/client/download.html), which provides RuneLite and the Kraken API at runtime. Details and requirements:

- [Mining Plugin](docs/MINING.md)
- [Woodcutting Plugin](docs/WOODCUTTING.md)
- [Fishing Plugin](docs/FISHING.md)
- [Jewelry Plugin](docs/JEWELRY.md)
- [Firemaking Plugin](docs/FIREMAKING.md)
- [Runecrafting Plugin](docs/RUNECRAFTING.md)

## Use the plugins

### From the external repository

In the Kraken client, open the Kraken plugin in the sidebar, go to **External Plugins**, click **Add Repository** and paste:

```text
https://github.com/Kraken-Plugins/kraken-example-plugin/releases/latest/download/manifest.json
```

![external-repo](docs/images/add-repo.png)

Review the repository and click **Approve and load**:

![repo-loaded](docs/images/repo-loaded.png)

The plugins appear in the Kraken plugins list:

![sideloaded-plugins-list](docs/images/sideloaded.png)

The manifest is signed. The review screen shows the signing key's fingerprint, which should be:

```text
9174 A4AA 201D BB92
```

![signed](docs/images/signed.png)

### Sideload the jars by hand

Download the jars from the [latest release](https://github.com/Kraken-Plugins/kraken-example-plugin/releases/latest), or build them
with `./gradlew assemble`, and put them in `~/.runelite/kraken/sideloaded-plugins`. The client loads every jar in that
folder at startup.

## Develop

Install the Kraken client and JDK 17, then run:

```shell
# Every example plugin at once
./gradlew runKraken

# A single plugin
./gradlew :mining:runKraken

# Log in as a Jagex profile linked with the Profiles plugin, and/or wait for a debugger on port 5005
./gradlew :mining:runKraken --profile MyCharacter --debug-jvm
```

`runKraken` builds the plugin jars and starts the client the same way the Kraken launcher does, so the client brings the
Kraken API built for the current RuneLite. Nothing is copied into `~/.runelite/kraken/sideloaded-plugins`.

```shell
./gradlew build           # compile, test and check every plugin against the Kraken API the client runs
./gradlew krakenCheck     # only the API check
./gradlew :mining:krakenVersions
```

`krakenCheck` looks up every Kraken API call in the API jar the production Kraken bootstrap ships, so a call the client
doesn't have fails the build instead of throwing `NoSuchMethodError` in the client.

Each plugin's jar is built as `<plugin>/build/libs/<plugin>-<version>.jar`, with the version set in that plugin's
`build.gradle`. The Kraken API comes from the public Kraken Maven repository (`https://repo.kraken-plugins.com`), so no
GitHub account or token is needed. Set `KRAKEN_API_VERSION` to build against a different API version than the one pinned
in the root `build.gradle`.

Each plugin also has a `Run<Plugin>PluginTest` class in its `src/test/java` that starts plain RuneLite with the plugin
from your IDE. Add `-ea` to the VM args and `--developer-mode` to the program arguments. That path uses the Kraken API
you compile against, not the client's, so keep `krakenApiVersion` and `runeLiteVersion` in the root `build.gradle` current.

## Publish a release

CI (`.github/workflows/workflow.yml`) publishes every push to `master` as a GitHub release. The work happens in one
Gradle task:

```shell
KRAKEN_SIGNING_KEY="$(cat signing-key.pem)" VERSION=1.0.90 ./gradlew krakenRelease
```

It checks every plugin with `krakenCheck`, then writes the jars and a signed `manifest.json` to `build/kraken-release`.
`./gradlew krakenManifest` writes the unsigned manifest to `build/kraken/manifest.json`, and `./gradlew krakenKeygen`
creates a signing key for a repository of your own. The release attaches the jars and manifest to the GitHub release
tagged `v<version>`, which is why the manifest URL above ends in `releases/latest/download/manifest.json`.

## Use the Gradle plugin in your own project

```groovy
// settings.gradle
pluginManagement {
    repositories {
        maven { url = 'https://repo.kraken-plugins.com' }
        gradlePluginPortal()
    }
}
```

```groovy
// build.gradle
plugins {
    id 'com.krakenplugins.plugin' version '0.2.1'
}

kraken {
    apiVersion = '5.5.2'        // adds com.github.kraken:kraken-api
    runeliteVersion = '1.13.9'  // adds net.runelite:client
    lombokVersion = '1.18.30'   // optional

    release {
        name = 'My Plugins'
        github = 'me/my-plugins' // jars are downloaded from this repository's GitHub releases
    }
}
```

The plugin adds the repositories these resolve from and declares both dependencies `compileOnly` and
`testImplementation`, since the client provides them at runtime. See the
[Kraken Gradle plugin README](https://github.com/Kraken-Plugins/kraken-gradle-plugin#readme) for every option and the
[Kraken API README](https://github.com/Kraken-Plugins/kraken-api#readme) for the latest API version.

## Built with

* [Java](https://www.java.com/) and [Gradle](https://gradle.org/)
* [RuneLite](https://runelite.net), the backbone for the API
* [Kraken API](https://github.com/Kraken-Plugins/kraken-api), the interaction API

## License

This project is licensed under the [GNU General Public License 3.0](LICENSE).

[contributors-shield]: https://img.shields.io/github/contributors/Kraken-Plugins/kraken-example-plugin.svg?style=for-the-badge
[contributors-url]: https://github.com/Kraken-Plugins/kraken-example-plugin/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/Kraken-Plugins/kraken-example-plugin.svg?style=for-the-badge
[forks-url]: https://github.com/Kraken-Plugins/kraken-example-plugin/network/members
[stars-shield]: https://img.shields.io/github/stars/Kraken-Plugins/kraken-example-plugin.svg?style=for-the-badge
[stars-url]: https://github.com/Kraken-Plugins/kraken-example-plugin/stargazers
[issues-shield]: https://img.shields.io/github/issues/Kraken-Plugins/kraken-example-plugin.svg?style=for-the-badge
[issues-url]: https://github.com/Kraken-Plugins/kraken-example-plugin/issues