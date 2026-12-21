# Project X Script API

The public API for writing scripts against the Project X engine.

Scripts can be written in **Kotlin or Java**, and the whole API works from both.
This repository publishes the API the engine gives scripts, which is
all you need to write, build and share them.

**[Browse the API reference](https://ieasyscript.github.io/script-api/)**: every class, function and property
scripts can use, searchable, with its documentation. It is rebuilt for every release. A
**Kotlin | Java** switch at the top shows every signature in either language
([Java view](https://ieasyscript.github.io/script-api/java/)).

## What is published

Each release carries two jars:

| Jar | What it is |
|---|---|
| `projectx-engine-api` | The script API: script types, the action and event API, game entities, the overlay DSL and Compose panels |
| `projectx-core` | Shared types scripts use, including tiles, coordinates and the cache library |

The jars hold signatures only: enough to compile against, with no engine code inside. The engine supplies the
real classes when your script runs, so calling the API outside the client, in a unit test for example, fails.

They are attached to each [release](https://github.com/iEasyScript/script-api/releases).
You do not need to download them by hand: point Gradle at the releases and it
fetches them like any other dependency.

## Using it

```kotlin
repositories {
    mavenCentral { content { excludeGroup("com.projectx") } }
    google { content { excludeGroup("com.projectx") } }
    ivy {
        url = uri("https://github.com/iEasyScript/script-api/releases/download")
        patternLayout { artifact("v[revision]/[artifact]-[revision].[ext]") }
        metadataSources { artifact() }
        content { includeGroup("com.projectx") }
    }
}

dependencies {
    compileOnly("com.projectx:projectx-engine-api:1.66.0")
    compileOnly("com.projectx:projectx-core:1.66.0")
    compileOnly("org.jetbrains.compose.desktop:desktop:1.12.1")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.11.0")
}
```

`compileOnly` is deliberate. The engine already has these classes loaded, so
bundling them into your script jar would shadow the running engine.
Keep the Compose line and `google()` even if you draw no panels: the API refers to
Compose types, and a Java script doesn't compile without them.

Bump the version after each engine update and rebuild: constants are copied into
your jar at compile time, so an old build keeps old values on a new engine. The
[starter template](https://github.com/iEasyScript/script-template) follows the
newest release on its own.

The engine also carries Gson. Scripts save their own data as JSON with
`saveData` / `loadData` and tell the player about events with
`sendNotification`, so neither needs a library of your own. To use Gson
directly, add `compileOnly("com.google.code.gson:gson:2.11.0")` and leave it
out of your jar the same way.

Your IDE completes every call with its parameter names. For what a call does, search the
[API reference](https://ieasyscript.github.io/script-api/).

Build with JDK 25 and Kotlin 2.4.0 to match the engine, and edit in IntelliJ IDEA 2026.1 or newer: older IDEs cannot read Kotlin 2.4 classes and show every API import as unresolved. Java scripts extend
`JavaScript` rather than `Script`; the guide explains why.

Put the scripts you build in `~/.projectx/scripts/dev/`. The engine lists them in the overlay under **Scripts > Local**, apart from everything the store installs in `~/.projectx/scripts/`. A jar placed straight in `~/.projectx/scripts/` is ignored. A build with the same class name as a script on the store only starts for accounts that bought that script, wrote it or are an admin, so give your own script its own class name.

## Where to start

Read [WRITING-SCRIPTS.md](WRITING-SCRIPTS.md) for the full guide, from an empty
folder to a script running in the client.

[script-template](https://github.com/iEasyScript/script-template) is a working
project wired up exactly this way, with an example script in each language. Clone
it, open it in IntelliJ, and you have a build that compiles.

[SHARING-SCRIPTS.md](SHARING-SCRIPTS.md) explains handing out or selling your
script as a jar: how people install it, how to build one that works on their PC,
and what to know before you charge for it.

## Versioning

The API tracks the engine build. A script compiled against one release is not
guaranteed to load against a different one, so rebuild when the engine updates.

## Licence

From 1.64.0 the jars hold the API's signatures only, with no engine code. Use them freely to write, build, share and
sell scripts.

Releases up to 1.63.0 contain the engine itself, which derived from
[project-undercut/engine](https://gitlab.com/project-undercut/engine). They are licensed under the
**GNU General Public License, version 3**, and the full text is in [`LICENSE`](LICENSE). Their source is free for
anyone who asks: tell us the version on [Discord](https://discord.gg/UUwfkXFcub).
