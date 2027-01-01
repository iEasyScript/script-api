# Writing Project X scripts

Scripts can be written in **Kotlin or Java**. This guide covers both, from an
empty folder to a script running in the client. Everything compiles against the
published API, so you never need the engine itself.

If you are choosing: Kotlin gives you the API directly and reads more cleanly.
Java is fully supported through a small base class that keeps it safe. Nothing
in the API is limited to one language:

- every Kotlin helper that waits has a Java `Wait` of the same name, taking its
  arguments in the same order, so a Kotlin script converts line by line
- every call that takes or returns a `Tile` has a form Java can call
- Java has its own overlay builder and state machine
- a Kotlin helper that waits cannot be called from Java by mistake: it does not
  compile, which points you at its `Wait`

The one Kotlin-only feature is a [Compose panel](#panels-drawn-with-compose-kotlin),
because Compose needs the Kotlin compiler. Java draws its windows with
[`Overlay`](#6-show-an-overlay), which covers the same controls.

The engine's tests hold the API to this. A release with a Kotlin call that has
no Java form fails them.

The two languages can live in the same project and the same jar.

## 1. Set up a project

Clone the [starter template](https://github.com/iEasyScript/script-template),
which has one working script in each language, and open it in IntelliJ IDEA. The
build downloads the API and, if needed, JDK 25 itself. It builds against the newest
API release on every Gradle sync (`projectxApiVersion=latest`), so after an engine
update you only reload Gradle; put a version number there to pin one instead. Or
build the same structure yourself:

**Use IntelliJ IDEA 2026.1 or newer.** The API is built with Kotlin 2.4, and older
IDEs cannot read its classes: every `com.projectx` import shows as
`Cannot resolve symbol` even though `./gradlew build` succeeds. Update through
the JetBrains Toolbox or Help → Check for Updates.

```
my-scripts/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties      <- projectxApiVersion=1.69.0 (the template says latest)
├── src/main/kotlin/...    <- Kotlin scripts
└── src/main/java/...      <- Java scripts
```

The build file needs Kotlin 2.4.0 and JVM toolchain 25 to match the engine, the
`java` plugin if you want Java scripts, the API as `compileOnly`, and coroutines.
The API is served from the script-api GitHub releases, so it needs its own
repository entry:

```kotlin
plugins {
    java
    kotlin("jvm") version "2.4.0"
}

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

kotlin {
    jvmToolchain(25)
}

dependencies {
    val projectxApi = providers.gradleProperty("projectxApiVersion").get()
    compileOnly("com.projectx:projectx-engine-api:$projectxApi")
    compileOnly("com.projectx:projectx-core:$projectxApi")
    compileOnly("org.jetbrains.compose.desktop:desktop:1.12.1")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.11.0")
}
```

Gradle downloads JDK 25 for you if `settings.gradle.kts` has this:

```kotlin
plugins {
    id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
}
```

`compileOnly` matters. The engine already has these classes loaded, so bundling
them into your jar would shadow the running engine and break in confusing ways.
Keep the Compose line and `google()` even if you draw no panels: the API refers to
Compose types, and a Java script doesn't compile without them.

A hand-written build like this one pins a version, so bump `projectxApiVersion`
after each engine update. Constants such as interface component ids are copied
into your jar when it compiles, so a script built against an old API keeps the old
values even on a new engine. The template's `build.gradle.kts` shows how to follow
the newest release instead.

### Moving from `world.gregs.voidps` to `world.projectx`

Since API 1.67.0 the shared types (`Tile`, `Direction`, `Area`, `Gameval`, `Cache`, `Route` and the item, NPC and
object definitions) live in `world.projectx`. Only the package changed:

```kotlin
import world.gregs.voidps.type.Tile   // before
import world.projectx.type.Tile       // now
```

- **Scripts you already built keep working.** The engine updates the old names as it loads them.
- **Kotlin:** the old imports still compile, with a warning. In IntelliJ press Alt+Enter on one and choose
  *Replace with*, or replace `world.gregs.voidps` with `world.projectx` across the project.
- **Java:** change the imports before you build against 1.67.0. Java has no aliases, so apart from `Gameval` the
  old names no longer compile.
- A script built against 1.67.0 with either name needs engine 2.2.0 or newer.

The jars hold signatures only, so ctrl+click shows a call's declaration. What it does is in the
[API reference](https://ieasyscript.github.io/script-api/).

## 2. Write a script

Both languages use the same `@ScriptDescription` annotation. That annotation is
how the engine discovers your script, so it is not optional.

The examples leave out their imports. The first needs `import com.projectx.script.*` and
`import com.projectx.script.api.*`.

### Kotlin

Extend `Script` and implement `loop()`, which is a suspend function:

```kotlin
import com.projectx.script.Script
import com.projectx.script.ScriptDescription
import com.projectx.script.api.interactClosestObject

@ScriptDescription(
    name = "Example Woodcutter",
    version = "1.0.0",
    author = "Your Name",
    description = "Chops trees and drops the logs.",
)
class ExampleWoodcutter : Script() {

    override suspend fun loop() {
        if (interactClosestObject("Tree", "Chop down")) {
            waitForXPDrop()
            delay(240, 90)
        } else {
            delay(320, 200)
        }
    }
}
```

### Java

Extend `JavaScript` and implement `onLoop()`, which returns a `Wait`:

```java
import com.projectx.script.JavaScript;
import com.projectx.script.ScriptDescription;
import com.projectx.script.Wait;

import static com.projectx.script.api.APIKt.interactClosestObject;

@ScriptDescription(
    name = "Example Java Woodcutter",
    version = "1.0.0",
    author = "Your Name",
    description = "Chops trees and drops the logs."
)
public class ExampleJavaWoodcutter extends JavaScript {

    @Override
    public Wait onLoop() {
        if (interactClosestObject("Tree", "Chop down", 20)) {
            return Wait.xpDrop();
        }
        return Wait.ms(320, 200);
    }
}
```

Import the script types with `import com.projectx.script.*;`, and the API as static
methods with `import static com.projectx.script.api.APIKt.*;`
For overlays, also `import static com.projectx.ui.backend.dsl.Overlay.*;` (see
[Show an overlay](#6-show-an-overlay)).

Kotlin compiles each source file's top-level functions to a class named after
the file, so a few groups of calls live outside `APIKt`. Import the ones you use
the same way:

| `import static com.projectx.script.api.….*;` | What it holds |
|---|---|
| `AbilitiesKt` | `abilityReady`, `abilityOnCooldown`, `abilityCooldownTicks`, `castAbility`, `effectActive`, `effectStacks`, `activeEffects` |
| `BuffBarsKt` | `buffBarIcon`, `debuffBarIcon`, `hasBuffIcon`, `hasDebuffIcon`, `buffBarIcons`, `debuffBarIcons`, `activityBuffBarIcon`, `activityBuffBarIcons` |
| `EquipmentKt` | `isEquipped`, `equipmentItem`, `equipmentClick` |
| `SummoningKt` | `getFamiliarSummoned`, `getFamiliarTimeMins`, `getFamiliarScrolls`, `familiarAttack`, `familiarStoreScrolls`, `getBobStorage` |
| `MiningKt` | `getMiningStaminaBar`, `findRockertunity`, `hasOreBox`, `oreBoxCount`, `emptyOreBoxIntoBank` |
| `TeleportSpellsKt` | `canCastTeleportSpell`, `teleportSpellProblem`, `getCurrentSpellbook`, `magicBookSlot` |
| `RunicAttunerKt`, `SmithingInterfaceKt`, `MakeXKt` | Runecrafting's attuner and soul altar; the smithing and Make-X interfaces |
| `DialogueKt`, `ExtraActionKt`, `PerksKt`, `SerenSpiritsKt`, `TimeSpritesKt` | `continueDialogue`, `clickExtraAction`, `hasPerk`, `findSpirit`, `findTimeSprite` |
| `LoggingKt`, `ClientScriptsKt`, `BanksKt`, `KeyboardKt` | `log`, `runClientScript`, `bankInventoryOption`, `canTypeText` |
| `NpcScanKt`, `LootKt`, `MagicNotepaperKt` | `attackableNpcNamesNearby`, `wantedGroundItems`, `hasRoomFor`, `getCanBeNoted(item)` |
| `ScriptDataKt`, `ScriptNotificationsKt` | `saveData`, `loadData(this, name, Type.class)`, `deleteData`, `getDataDirectory`, `sendNotification` |
| `Shop` (static members), `ShopAmount` | `Shop.isOpen()`, `Shop.stockOf(itemId)`, `Shop.getStock()`, `Shop.showSellTab()`, `ShopAmount.ALL` |

Outside `script.api`: `com.projectx.game.interfaces.ActionBarKt` (`getActionbarSlots`) and
`com.projectx.util.UtilsKt` (`gaussian`, `getXpForLevel`, `formatElapsedTime`). To notify the
player, use `ScriptNotificationsKt.sendNotification` (see [Notifying the player](#notifying-the-player)),
which titles the message with your script's name and keeps a loop from flooding them.

`onStart()`, `onStop()`, `onEvent()`, `render()` and `shouldInterrupt()` are
optional overrides in both languages.

### Why Java returns a Wait instead of waiting

Script bodies run on the client's main-logic tick, on the game thread. So a
script must never block — a `Thread.sleep` would freeze the client.

Kotlin handles this with suspend functions. Java cannot: the Kotlin `loop()`
receives a continuation that Java has no way to honour. A suspend helper called
from Java would return at once without waiting, and the loop would spin at tick
rate, clicking dozens of times a second. So the helpers that wait are hidden
from Java: a call like `delay(600, null)` or `webWalkTo(this, x, y, ...)` does
not compile, and each one has a `Wait` of the same name to return instead.

So `onLoop()` returns the wait it wants and the engine performs it properly.
`loop()` is final in `JavaScript`, so you cannot reach the unsafe path by
accident.

### The waits Java can return

| Wait | What the engine does |
|---|---|
| `Wait.ms(millis)` / `Wait.ms(mean, variance)` | A fixed pause, or a randomised one around `mean` |
| `Wait.between(min, max)` | A pause picked evenly between `min` and `max` ms |
| `Wait.ticks(ticks)` / `Wait.ticks(ticks, jitterMs)` | Game ticks of 600 ms (fractions allowed), plus up to `jitterMs` |
| `Wait.until(condition, timeoutMs)` | Until the condition is true, or the timeout |
| `Wait.whileTrue(condition, timeoutMs)` | While the condition is true, or the timeout |
| `Wait.untilIdle(maxTicks, idleChecks)` | Until the player has stopped moving and animating for `idleChecks` ticks in a row |
| `Wait.untilStoppedMoving(maxTicks, stillChecks)` | Until the player has stopped moving for `stillChecks` ticks in a row, ignoring animation: use after clicking a rock, altar or anything you walk to and keep working at |
| `Wait.xpDrop()` | Until the next experience drop |
| `Wait.event(predicate, timeoutMs)` | Until an event the predicate accepts arrives |
| `Wait.chatContaining(type, text)` | Until a chat message of that type containing the text |
| `Wait.webWalk(x, y, plane)` | Walks there from anywhere on the world map: stairs, ladders, shortcuts, doors, boats and other NPC transport, fairy rings, and teleports when they get there sooner; see [Walking anywhere](#walking-anywhere-the-web-walker) |
| `Wait.traversal(nodes, finished, interrupt, noMovementTimeoutMs, onResult)` | Drives traversal nodes built with `JavaTraversal.nodes` until `finished` holds, `interrupt` fires or the player stands still too long |
| `Wait.ticks(ticks, minJitter, maxJitter)` | Game ticks plus a jitter picked between `minJitter` and `maxJitter` ms |
| `Wait.sequence(step, step, ...)` | Runs steps in order, each performing its own wait |
| `Wait.loop(step)` | Runs a step again and again, performing its wait each time, until it returns `null` |
| `Wait.abort()` | Returned from a step: ends the sequences and loops around it |

`Wait.sequence` is how Java writes "click, wait, click, wait" without blocking.
Each step is a lambda that acts, then returns its wait, or `null` for none. A
step only runs once the previous wait has finished, so it sees the game as it is
by then:

```java
return Wait.sequence(
    () -> { interactClosestObject("Portal", "Enter", 30); return Wait.ticks(3, 120); },
    () -> surge() ? Wait.ticks(1) : null,
    () -> { interactClosestObject("Portal", "Enter", 30); return Wait.untilIdle(10, 2); });
```

A step can return another `Wait.sequence` or a `Wait.loop`; it runs in full
before the next step. A loop is the non-blocking `while`:

```java
return Wait.loop(() -> {
    if (conduitIsFull()) {
        return null;                  // ends the loop
    }
    conduit.interactOrFirst("Repair");
    return Wait.ticks(3);
});
```

Steps can run seconds after `onLoop()` returned. If your script keeps a snapshot
of the game (NPCs, objects, inventory) in fields, refresh it in
`beforeEachStep()`, which the engine calls before every step:

```java
@Override
protected void beforeEachStep() {
    refreshSnapshot();
}
```

The engine also pauses `Script.LOOP_PASS_MILLIS` ms after every loop pass, on
top of the wait you returned.

### How often the loop runs

That pause is 40 ms, which is what lets a script notice something the moment it
happens. Change it from `onStart()` when your script does not need it:

```kotlin
override fun onStart() {
    setLoopOnServerTick()   // one pass per game tick, as the tick lands
    // or setLoop(400)      // a fixed pause of your own
}
```

Prefer `setLoopOnServerTick()` to `setLoop(600)`. The game resolves on a 600 ms
server tick, but a 600 ms *pause* drifts off it, because your pass's own work is
added to it; `setLoopOnServerTick()` starts each pass as the tick lands, so the
pass reads what the tick just changed.

A slower pace costs reaction time: whatever you watch for is noticed up to one
pass later. Anything that has to react at once - a floor marker landing under
you, a boss's animation - either keeps the default or uses `shouldInterrupt()`
below, which is polled while your script waits whatever the pace.

`onTickLoop()` runs once per server tick on the game thread, on the first frame
after the tick lands, even while your loop is waiting (a `BlockingScript`'s
`sleep` and `sleepUntil` included). Never wait in it. It may act: a single click
that does not wait, such as recasting a buff, drinking a potion or renewing a
familiar, goes out straight away and is not held back by `ActionPacer`. Gate each
one on the game state that says it is due, so it fires once and not again on the
next tick:

```kotlin
override fun onTickLoop() {
    if (varps.getVarBit(WEAPON_POISON_VARBIT) == 0) inventory.getItem("Weapon poison++ (4)")?.click("Apply")
}
```

```java
@Override
public void onTickLoop() {
    Item poison = getInventory().getItem("Weapon poison++ (4)");
    if (getVarps().getVarBit(WEAPON_POISON_VARBIT) == 0 && poison != null) poison.click("Apply");
}
```

In a state machine the current state gets it too: `stateTickLoop()` in Kotlin,
`onTickLoop(script)` on a `JavaState`; an override of the script's own
`onTickLoop` must call super.

`ServerTick` lines work up against the game's clock: `ServerTick.millisIntoTick`
is how far into the current 600 ms tick (`ServerTick.TICK_MILLIS`) you are,
`lastTickNanoTime` when the last one ended on the `System.nanoTime` clock, and
`millisIntoTickAtSend()` how far into its tick an action asked for now will
actually go out. `HumanTiming.reactionMs()`, `actionGapMs()` and
`between(lo, hi)` draw human-shaped delays, and `ActionPacer.ACTIONS.await()`
waits for the next human-spaced slot before an action. The dive and Surge
combos below pace themselves this way; your own clicks still need the habit in
[The one habit that matters](#3-the-one-habit-that-matters).

### Logging

`log("...")` prints to the console and to `~/.projectx/logs/`, under your
script's name. A message identical to the one before it is dropped, so a line in
a loop reports a change instead of a wall of the same text:

```kotlin
import com.projectx.script.api.log

log("Banking at ${bank.name}")
```

```java
import com.projectx.script.api.LoggingKt;

LoggingKt.log(this, "Banking at " + bank.getName());
```

If your script already has a `log` of its own, it keeps winning — yours is a
member, this is an extension — so nothing you have written has to change.

### Notifying the player

`sendNotification("...")` tells the player something worth leaving the game for:
a rare drop, a stop, a death. It goes wherever they asked for notifications in
the overlay's Settings (their Discord webhook, the system tray, a sound), titled
with your script's name. You never handle a webhook URL yourself.

```kotlin
import com.projectx.script.api.sendNotification

if (drop.name == "Dragon pickaxe") sendNotification("Dragon pickaxe dropped!")
sendNotification("Stopped", "Out of food")
```

```java
import com.projectx.script.api.ScriptNotificationsKt;

ScriptNotificationsKt.sendNotification(this, "Dragon pickaxe dropped!");
ScriptNotificationsKt.sendNotification(this, "Stopped", "Out of food");
```

It returns `false` when the player has every channel turned off, or when it was
held back: the same message again within five minutes, or more than six from one
script in a minute. That keeps a mistake in a loop from flooding someone's
phone, but notify on events, never on every pass of the loop.

### Saving data between runs

Settings are for what the user chooses. For what your script learns or counts
(totals across runs, spots it found, a route it worked out), save an object as
JSON in the script's own folder, `~/.projectx/script-data/<script class>/`:

```kotlin
import com.projectx.script.api.loadData
import com.projectx.script.api.saveData

data class Tally(val kills: Int = 0, val bestDrop: String = "")

var tally = loadData<Tally>("tally") ?: Tally()
tally = tally.copy(kills = tally.kills + 1)
saveData("tally", tally)
```

```java
import com.projectx.script.api.ScriptDataKt;

public static class Tally { public int kills; public String bestDrop = ""; }

Tally tally = ScriptDataKt.loadData(this, "tally", Tally.class);
if (tally == null) tally = new Tally();
tally.kills++;
ScriptDataKt.saveData(this, "tally", tally);
```

- `loadData` returns `null` when nothing was saved yet, or the file is not valid
  JSON for the class.
- **Give every property of a Kotlin class a default value.** Fields missing from
  an older file then keep their defaults. Without defaults the class is built
  without running its constructor, and missing fields come back `null` even
  when their type says they can't be.
- Load into a class, not a bare `List` or `Map`: a class keeps the types of
  what it holds, and a bare collection loaded by class does not.
- Each save writes the whole file and then swaps it in, so a crash mid-save
  never leaves half a file. Saving does disk work, so save when something
  changes, not every tick.
- Names may use letters, digits, `.`, `_` and `-`; anything else throws.
- `deleteData(name)` removes a file, and `dataDirectory` is the folder itself,
  for files of your own.

The JSON is written by Gson, which the engine carries. To use Gson directly for
your own formats, add `compileOnly("com.google.code.gson:gson:2.11.0")`; don't
bundle it in your jar.

### Reacting to danger mid-wait: shouldInterrupt

To react to something urgent in the middle of a long wait, override
`shouldInterrupt()`. It works in both languages:

- **Checking:** the engine checks it about every 50 ms while the script waits.
- **Java:** returning `true` abandons the current wait and the sequences and
  loops around it, and `onLoop()` runs straight away.
- **Kotlin:** returning `true` cancels the current `loop()` pass at its next
  wait, and the next pass starts straight away.

Keep it cheap. Make it false again once you are handling the situation, or every
wait is cut short.

```java
@Override
protected boolean shouldInterrupt() {
    return standingInFloorMarker() && !alreadyDodging();
}
```

```kotlin
override fun shouldInterrupt() = standingInFloorMarker() && !alreadyDodging()
```

Both languages can also guard a single wait rather than the whole pass. In
Kotlin, `interruptWhen(condition) { ... }` runs the block, cancels it once the
condition holds, and returns `null` if it was cancelled. In Java,
`Wait.interruptWhen(condition, wait, onInterrupted)` cuts that one wait short
and runs `onInterrupted`; the steps after it in a sequence still run:

```kotlin
val mined = interruptWhen({ standingInFloorMarker() }) {
    rock.interact("Mine")
    waitForXPDrop()
    true
}
if (mined == null) dodge()
```

```java
return Wait.sequence(
    () -> rock.interact("Mine") ? Wait.interruptWhen(this::standingInFloorMarker, Wait.xpDrop(), this::dodge) : null,
    () -> Wait.ms(300, 100));
```

### Stopping safely when store access ends

When a player's access to a store script ends while it runs, the engine stops
it. By default that happens within a minute, wherever the script is. A script
in the middle of something that must not be cut short, such as a boss fight,
can say when stopping is safe with `stopOnlyWhen`. The engine then waits for
that moment, for at most 15 minutes, before stopping it:

```kotlin
override fun onStart() {
    stopOnlyWhen { !inFight }
}
```

```java
@Override
public void onStart() {
    StopGuardKt.stopOnlyWhen(this, () -> !inFight);
}
```

The check is asked on the game thread, so it may read game state. A check that
throws counts as safe. It only delays a stop for lapsed access: the Stop button,
`stop()` and the script ending itself all work as before, and a script whose
access has ended still can't be started again.

### Stopping with a reason

When a script can't do its job - missing gear, nothing left to do - stop it with
`stopWithProblem(reason)` and return from the loop. In a script plan that stop
counts as a failed turn with your reason, however long the script ran, so the
player sees what went wrong and the plan moves on. Started by hand, the script
just stops.

```kotlin
override suspend fun loop() {
    if (inventory.count("Rune hatchet") == 0) {
        stopWithProblem("No hatchet in the backpack")
        return
    }
    // ...
}
```

```java
@Override
public Wait onLoop() {
    if (getInventory().count("Rune hatchet") == 0) {
        StopGuardKt.stopWithProblem(this, "No hatchet in the backpack");
        return null;
    }
    // ...
}
```

### Porting a blocking script: BlockingScript

Some scripts are written the blocking way: the loop runs, sleeps, and runs
again. `BlockingScript` lets them keep that shape instead of being rewritten into
coroutines or `Wait`s. Override `onLoop()` and pause it
with `sleep` and `sleepUntil`:

```java
public class Miner extends BlockingScript {
    @Override
    public void onLoop() {
        if (getInventory().isFull()) {
            if (await(Wait.openNearestBank())) depositAllInventory();
            sleepUntil(3000, () -> !getInventory().isFull());
            return;
        }
        interactClosestObject("Mine");
        sleep(600, 150);
    }
}
```

```kotlin
class Miner : BlockingScript() {
    override fun onLoop() {
        if (inventory.isFull) {
            if (awaitSuspend { openNearestBank() }) depositAllInventory()
            sleepUntil(3000) { !inventory.isFull }
            return
        }
        interactClosestObject("Mine")
        sleep(600, 150)
    }
}
```

| Call | What it does |
|---|---|
| `sleep(ms)` | Pauses for `ms` milliseconds |
| `sleep(mean, variance)` | Pauses for a gaussian-random time around `mean` |
| `sleepUntil(timeoutMs, condition)` | Pauses until `condition` holds; false if the time ran out first |
| `await(wait)` | Carries out any `Wait` helper, such as `Wait.webWalk(...)` or `Wait.openNearestBank()`, and returns once it is done |
| `awaitSuspend { ... }` (Kotlin) | Runs any suspending helper, such as `webWalk(...)`, and returns its result |

Calls that wait - walking, banking and the rest - go through `await` or
`awaitSuspend`; everything else is called directly, as in any script.

Passes are paced like any script's: call `setLoopOnServerTick()` from `onStart()`
and each `onLoop()` pass starts on the first frame after a server tick, or
`setLoop(ms)` for a pause of your own (40 ms by default). `onTickLoop()` still
runs every tick while a pass sleeps, so per-tick housekeeping can live there.

The body does not get a thread of its own. It runs on the game thread like every
other script, paused at each sleep and picked up on a later tick, so it can read
the game and act with no risk of reading memory the game is changing, and the
game never waits on it. Two rules follow: sleep only from `onLoop()` and what it
calls, not from `onStart()`, and never while holding a lock. A stopped script is
simply not resumed. Blocking scripts need a client started by launcher 1.43.0 or
newer; on an older one they say so and stop.

### Every Kotlin helper that waits has a Wait

Kotlin helpers that wait are `suspend` functions, which Java cannot call. Each
one has a `Wait` factory of the same name that the engine runs for you, with the
arguments in the Kotlin order: `delayUntil(3000) { bankOpen }` becomes
`Wait.delayUntil(3000, () -> getBankOpen())`. When the helper reports an
outcome, pass an `onResult` callback. The engine calls it when the helper
finishes, and a later step can read what it stored:

```java
private boolean summoned;

@Override
public Wait onLoop() {
    return Wait.sequence(
        () -> Wait.familiarSummonFamiliar(Familiar.SPIRIT_WOLF, ok -> summoned = ok),
        () -> summoned ? Wait.castAndWaitForCd(Ability.SURGE) : Wait.abort());
}
```

`shouldInterrupt()` cuts these waits short like any other. When it does,
`onResult` is not called.

| Kotlin | Java |
|---|---|
| `delay`, `delayBetween`, `delayTicks`, `delayUntil`, `delayWhile` | `Wait.` + the same names; also `Wait.ms`, `between`, `ticks`, `until`, `whileTrue` |
| `waitThenDelayUntil`, `waitThenDelayWhile` | `Wait.waitThenDelayUntil(waitForMs, timeoutMs, condition)`, `Wait.waitThenDelayWhile(...)` |
| `waitForEvent`, `waitForChatContaining`, `waitForXPDrop` | `Wait.` + the same names; also `Wait.event`, `chatContaining`, `xpDrop` |
| `waitUntilIdle`, `waitUntilStoppedMoving`, `waitUntilNotMoving`, `waitUntilNotAniMoving` | `Wait.` + the same names; also `Wait.untilIdle`, `untilStoppedMoving`, `untilNotMoving`, `untilNotAniMoving` |
| `awaitServerTick`, `awaitServerTicks`, `ActionPacer.ACTIONS.await()` | `Wait.awaitServerTick`, `Wait.awaitServerTicks`, `Wait.await(ActionPacer.ACTIONS)` |
| `pauseOthersFor`, `geReaction` | `Wait.pauseOthersFor`, `Wait.geReaction` |
| `webWalk`, `webWalkTo`, `useLodestone`, `lodestoneTeleport`, `teleportWithGroupSystem` | `Wait.webWalk(x, y, plane)`, `Wait.webWalkTo`, `Wait.useLodestone`, `Wait.lodestoneTeleport(lodestone, onResult)`, `Wait.teleportWithGroupSystem` |
| `findWebPath`, `canWebWalkTo`, `findWebPathToTiles`, `canWebWalkToArea` | `Wait.` + the same names, with coordinates for the tile and an `onResult` for the answer |
| `findNearestBank` | `Wait.findNearestBank(site -> ...)` |
| `dive(tile, ability)`, `diveThenSurge`, `surgeThenDive`, `escapeThenDive`, `walkThenEscape` | `Wait.dive(x, y, plane, ability)`, `Wait.diveThenSurge(x, y, plane, dive, hops -> ...)`, `Wait.surgeThenDive(...)`, `Wait.escapeThenDive(x, y, plane, dive, hops -> ...)`, `Wait.walkThenEscape(x, y, plane, false, clicks -> ...)` |
| `MasterFarmerHat.refreshIfUnknown` | `Wait.refreshMasterFarmerHat(count -> ...)` |
| `castTeleportSpell` | `Wait.castTeleportSpell` |
| `webWalkToArea`, `webWalkToTiles`, `findWebPathToArea` | `Wait.webWalkToArea`, `Wait.webWalkToTiles`, `Wait.findWebPathToArea` |
| `randomizedWorldHop`, `randomizedWorldHopQuick`, `checkWorldPop`, `hopToWorld` | `Wait.randomizedWorldHop`, `Wait.randomizedWorldHopQuick`, `Wait.checkWorldPop`, `Wait.hopToWorld` |
| `clickKey`, `findAndPickupItems`, `checkPorter`, `captureSpirit`, `captureSpirits`, `captureSerenSpirit` | `Wait.` + the same names |
| `togglePrayer`, `toggleQuickPrayers` | `Wait.togglePrayer` (a `Prayer`, a `PrayerInfo` or a prayer's name), `Wait.toggleQuickPrayers` |
| `summonConjures` | `Wait.summonConjures` |
| `login`, `logout` | `Wait.login(ok -> ...)`, `Wait.logout(ok -> ...)` |
| `reclaimFromDeath`, `recoverFromDeath`, `faceTile`, `surgeToward` | `Wait.` + the same names |
| `castAndWaitForCd`, `castWithAdren`, `castIf`, `smartCast`, `castWithEffectStacks` | `Wait.` + the same names |
| `makeX`, `makeXSelect`, `makeXConfirm`, `closeMakeX`, `selectMakeCategory`, `makeXReaction` | `Wait.` + the same names |
| `smithSetQuantity`, `smithSelectTier`, `smithSelect`, `smithSelectItem`, `smithMake` | `Wait.` + the same names |
| `familiarSummonFamiliar`, `familiarRenewFromBank`, `familiarRenewFromInterface`, `familiarRecall`, `familiarDismiss`, `familiarTakeScrolls`, `familiarCastSpecial` | `Wait.` + the same names |
| `bobGiveAllItems`, `bobTakeAllItems`, `bobGiveItem`, `bobTake` | `Wait.` + the same names |
| `bobStore`, `bobWithdraw` (pairs) | `Wait.bobStoreById` / `bobStoreByName`, `Wait.bobWithdrawById` / `bobWithdrawByName` (a `Map` of amounts) |
| `joinInstance`, `confirmInstanceDialogue`, `startOrRejoinInstance` | `Wait.` + the same names |
| `typeText`, `pressKey`, `performEmote` | `Wait.` + the same names |
| `Camera.faceCameraNorth`, `Camera.rotateCameraTo`, `Camera.tiltCameraTo`, `Camera.turnCameraTo`, `Camera.zoomCameraTo`, `Camera.zoomCameraIn`, `Camera.zoomCameraOut` | `Wait.` + the same names, e.g. `Wait.rotateCameraTo(90, ok -> ...)`; `Wait.turnCameraTo(x, y)` for a tile |
| `solvePuzzleBox`, `solvePuzzleBox(stopWhen)`, `solvePuzzleBoxResult`, `closePuzzleBox`, `takeFromClueCarrier` | `Wait.` + the same names; `Wait.solvePuzzleBox(stopWhen, ok -> ...)` takes a `BooleanSupplier` |
| `enterBankPin`, `openNearestBank`, `loadLastPresetNearestBank` | `Wait.` + the same names |
| `viewAllBankTabs`, `withdrawBankAmount`, `depositBankAmount`, `equipBankItem`, `loadBankPresetPaged`, `saveBankPreset` | `Wait.` + the same names (by item id or name) |
| `fillOreBox` | `Wait.fillOreBox` |
| `takeLootOnce`, `noteWithMagicNotepaper` | `Wait.takeLootOnce(x, y, plane, radius, everything, name -> ..., ok -> ...)`, `Wait.noteWithMagicNotepaper(item, ok -> ...)` |
| `dropItems` | `Wait.dropItems` (a `Predicate<Item>`) |
| `openShop`, `buyFromShop`, `sellToShop` | `Wait.openShop(npcName, ok -> ...)`, `Wait.buyFromShop(itemId, ShopAmount.ALL, ok -> ...)`, `Wait.sellToShop(itemId, ShopAmount.FIVE_HUNDRED, ok -> ...)` (by item id or name) |
| `geOpen`, `geBuy`, `geBuyAtGuidePrice`, `geSell`, `geAbort`, `geCollectAll`, `awaitGrandExchangePrices` | `Wait.` + the same names; `Wait.geBuyInSlot` / `geBuyAtGuidePriceInSlot` / `geSellInSlot` to pick the slot |
| `webWalkToObject` | `Wait.webWalkToObject(obj, onResult, useLodestones)` |

Kotlin lambdas become Java types in these factories: a condition is a
`BooleanSupplier`, and a name match is a `Predicate<String>`.

### Java-friendly calls

Kotlin's `Tile` is a value class, so any member that takes or returns one
compiles to a name Java cannot call. Every such call has a coordinate form:

| Kotlin | Java |
|---|---|
| `thing.tile` | `thing.getTileX()`, `getTileY()`, `getPlane()` on NPCs, players, scene objects, ground items, lodestones, `TileArea` and the `ManualGroundItem` event; `getCenterX()`, `getCenterY()`, `getPlane()` on `DangerZone` |
| `walkTo(tile, minimap)`, `dive(tile)` | `walkToTile(x, y[, plane][, minimap])`, `diveToTile(x, y[, plane])` |
| `throwBombAt(bomb, tile)`, `throwStickyBomb(tile)`, `item.useOn(tile)` | `HerbBombsKt.throwBombAt(bomb, x, y, plane)`, `HerbBombsKt.throwStickyBomb(x, y, plane)`, `item.useOnTile(x, y, plane)` |
| `faceTile(tile)`, `surgeToward(tile)` | `Wait.faceTile(x, y)`, `Wait.surgeToward(x, y)` |
| `InstanceAnchor(tile)`, `anchor.tile`, `anchor.tile(dx, dy)`, `anchor.contains(tile, ...)` | `new InstanceAnchor(x, y, plane)`, `getX()`, `getY()`, `getPlane()`, `worldX(dx)`, `worldY(dy)`, `contains(x, y, ...)` |
| `findClosestObjectToTile(tile, ...)` and `findClosestReachableObjectToTile`, `findClosestObjectToTileWithOption` | the same names with `(x, y, plane, ...)` |
| `interactClosestReachableObjectToTile(tile, ...)` | `interactClosestReachableObjectToTile(x, y, plane, ...)` |
| `getAllObjectsWithinRange(tile, range)` | `getAllObjectsWithinRange(x, y, plane, range)` |
| `calculateClosestSafeTile(tile, ...)`, `calculateClosestReachableSafeTile(tile, ...)` | the same names with `(x, y, plane, ...)` |
| `bresenhamLos(start, end, obstacles)` | `bresenhamLos(startX, startY, endX, endY, obstacles)` |
| `routeToObject(tile, obj)`, `routeToNPC(tile, npc)`, `routeToTile(from, to)`, `routedDestination(tile, obj)` | the same names with `(x, y, plane, ...)`; `routeToTile(fromX, fromY, plane, toX, toY)`. A `Route` has `getSuccess()`, `getDistance()`, and `RouteKt.toTiles(route, plane)` |
| `hasLineOfSight(src, srcSize, dst, dstSize)` | `hasLineOfSight(srcX, srcY, plane, srcSize, dstX, dstY, dstSize)` |
| traversal steps `path`, `walkExact`, `dive`, `surge`, `chebychevPath`, `interactObj(..., requestTile)` | the same names with coordinates, inside `JavaTraversal.nodes(b -> ...)`, e.g. `b.path(3185, 3436, 3190, 3440, 0)`, `b.dive(3200, 3200, 0, true)` |
| `WorldCollision.sceneBase`, `area.inside(tile)` | `WorldCollision.INSTANCE.getSceneBase()`, `area.inside(x, y)` |
| `DangerZone(tile, radius)`, `TileArea(tile, sizeX, sizeY)` | `new DangerZone(x, y, plane, radius)`, `new TileArea(x, y, plane, sizeX, sizeY)` |
| `Area.Rectangular(tile, tile)`, `Area.Circular(tile, radius)`, `Area.Polygonal(tiles)` | `new Area.Rectangular(x1, y1, x2, y2, plane)`, `new Area.Circular(x, y, plane, radius)`, `new Area.Polygonal(xs, ys, plane)` |
| `area.contains(tile)` | `area.contains(x, y, plane)` |
| `area.getRandomCoordinate()`, `getRandomWalkableCoordinate()`, `getCentroid()` | `area.randomTile()`, `randomWalkableTile()`, `centreTile()`, which return a `Tile` object with `getX()`, `getY()` and `getLevel()` |
| `area.getCoordinatesInArea(tile)`, a rectangle's `getBottomLeft()` / `getTopRight()` | `area.getCoordinatesInArea(plane)`; `getMinX()`, `getMinY()`, `getMaxX()`, `getMaxY()`, `getPlane()` |
| `npc.serverTile`, `arrow.targetTile`, `trail.destination`, `TeleportSpell.X.destination` | `getServerTile()`, `getTargetTile()`, `getDestination()`, returning a `Tile` object or null |
| `entity.localTile`, `hintIcon.tile`, `trailPoint.tile(plane)` | `getLocalTileX()` / `getLocalTileY()`; `getTileX()`, `getTileY()`, `getPlane()` |
| `entity.isFacing(tile, degrees)`, `isFacingAway(tile, degrees)`, `Bearings.between(a, b)` | `isFacing(x, y, degrees)`, `isFacingAway(x, y, degrees)`, `Bearings.between(fromX, fromY, toX, toY)` |
| `bankSite.tile`, `Banks.byDistanceFrom(tile)` | `getTileX()`, `getTileY()`, `getPlane()`; `Banks.byDistanceFrom(x, y, plane)` |
| `walkField.start`, `webPath.tile(i)` | `getStartX()`, `getStartY()`, `getStartPlane()`; `getX(i)`, `getY(i)`, `getPlane(i)` |
| drawing `tile(tile, color)`, `tileArea`, `textOnTile`, `imageOnTile` | the same names with `(x, y, plane, ...)` |

Also:

- **Default arguments:** a Kotlin parameter with a default is optional from
  Java too, so `interactClosestObject("Tree", "Chop down")` works without a
  range.
- **Static members:** a class's companion members are called statically, for
  example `Bank.doBankAction(id)`, `InstanceSystem.hasOngoingInstance()`,
  `Equipment.Slot.getItem(slot)`, `Familiar.getName(id)` and
  `WebWalker.findPathAsync(...)`.
- **Singleton objects:** a standalone object is reached through `INSTANCE`, for
  example `MakeX.INSTANCE.isOpen()`, `Smithing.INSTANCE.getQuantity()`,
  `ImGuiColors.INSTANCE.getWHITE()`. It stays that way so that script jars
  already compiled against these objects keep loading.
- **Other helpers:** `Player.isLoggedIn()` and `Player.isInLobby()` (also `isLoggedIn()` and `isPlayerLoading()`);
  `InstanceSystem.startInstance()`, `rejoinInstance()`, `hasOngoingInstance()`;
  and `getMiningStamina()`, mining stamina in points.

### Looting and noting

`takeLootOnce(x, y, plane, radius, everything) { name -> ... }` makes one take of
the loot your filter accepts around a tile: an item from Area Loot when its
window opens (Loot All when `everything`), otherwise the nearest stack off the
ground. It returns true once the loot shrank, so coins going to the money pouch
count. Call it again, after a pause, for the next item.
`wantedGroundItems(...)` lists what is left that fits the backpack, and
`hasRoomFor(id, stackable)` answers for one item. `findAndPickupItems("Coins",
"Big bones")` picks up named items nearby, one stack at a time.

`noteWithMagicNotepaper(item)` uses magic notepaper from the backpack on an
item and returns true once it turned noted; `item.canBeNoted` says whether it
can be. `attackableNpcNamesNearby(range)` lists the names of the NPCs around
the player that can be attacked, for a target picker in your settings.

### Positions, interaction and items

Use these instead of writing your own:

| Call | What it gives you |
|---|---|
| `thing.getCenterX()` / `getCenterY()` | Centre of an NPC, player or object's footprint, in tiles |
| `thing.distanceTo(x, y)` | Distance in tiles from that centre |
| `playerDistanceTo(x, y)` | Distance from the player |
| `closestObject(list)` / `closestEntity(list)` | The one nearest the player |
| `isTileSafe(x, y, markers, safeDistance)` | Whether a tile is clear of `{x, y}` floor markers |
| `nearestSafeTile(markers, safeDistance, range)` | Where to step to get clear, as `{x, y}` |
| `isTileInZones(x, y, zones)` | Whether a tile is inside any square zone, each `{centreX, centreY, radius}`: a 3x3 marker is radius 1, a 7x7 radius 3 |
| `safeTileOutside(zones, range, preferX, preferY)` | The nearest tile you can actually walk to outside every zone, as `{x, y}`, preferring one near `preferX, preferY` |
| `tileBeside(object)` | The tile just outside an object's footprint nearest you |
| `thing.interactOrFirst(option)` | The named option, or the first one if it is missing |
| `actionBarItemSlot(itemIds...)` | The action bar slot holding one of those items |
| `useInventoryOrActionBarItem(option, itemIds...)` | Use an item from the pack, or the action bar if it is not there |
| `getInventory().findByNameContaining(text)` | The first item whose name contains `text` |
| `getInventory().getUsedSlots()` | How many slots are filled |
| `getInventory().getFreeSlots()`, `getCapacity()` | Free slots, and how many the inventory has: an empty backpack reports 28 free even before the client has built it |
| `dropItems { item -> ... }` | Drops every backpack item the filter picks, one at a time, waiting for each slot to empty before the next; returns how many were dropped |
| `isPlayerIdle()`, `isPlayerBusy()`, `isDiveReady()` | Player state checks |
| `npc.headbarFill(type)` | The current fill of an NPC's or player's headbar of that type, or -1 while it is not shown |
| `npcByServerIndex(index)` | The NPC with that server index, e.g. a player's `target_index`, or null |
| `isComponentOnScreen(interfaceId, componentId)` | Whether the component is actually drawn now, not just its interface open |
| `IFSlot(interfaceId, componentId, slot).ops` | The live op names of an interface slot; `click("Eat")` clicks one by name, `optionIndexOf("Eat")` gives its number |
| `entity.facingAngle`, `facing()`, `isFacing(tile, degrees)`, `isFacingAway(...)` | Which way an NPC or player is turned: a bearing (0 north, 90 east), the nearest `Direction`, or a check against a tile; `Bearings` has the maths |
| `entity.serverTile` | Where the server has the entity, ahead of the drawn model while it walks |
| `dive(tile, Ability.BLADED_DIVE)`, `diveThenSurge(tile, dive)`, `surgeThenDive(tile, dive)`, `escapeThenDive(tile, dive)` | A dive, or a dive and Surge (or Escape) sent as one motion; the combos return how many hops went out |
| `walkThenEscape(behind, minimap)` | A walk click on the tile just behind the player, then Escape, as one motion: the click turns them and Escape goes the other way; returns how many clicks went out |
| `BankLocation.entries`, `bank.area`, `bank.canUseDiscOfReturning` | The banks the walker knows, and whether the Disk of returning can be used from each |
| `Quests.isCompleted("Cook's Assistant")`, `Quests.progress(id)` | Quest state from the cache's quest definitions, by name or id |
| `Achievements.isComplete(id)`, `Achievements.get(name)` | Achievement state from the cache's definitions and the player's vars; see [Achievements](#achievements) |
| `item.hasPerk(Perk.EQUILIBRIUM)`, `Perks.of(item)`, `Perks.rank(item, perk)` | Invention perks on an augmented item |
| `AttackMemory.isUnderAttack()`, `attackedRecently()` | Whether an NPC is attacking you, remembered for a few seconds after |
| `interactClosestNPC(Regex("Cow( calf)?"), "Attack")`, `interactClosestObject(regex, option)` | The nearest NPC or object whose whole name matches, and that offers the option |
| `onGlobalCooldown`, `globalCooldownTicks` | Whether the global cooldown has more than a tick left, and how many ticks |
| `magicBookSlot(abilityId)`, `clickMagicBookSlot(abilityId, option)` | The Magic book's slot for an ability while the book draws it, and a click on it; the server takes the click even when the book's filters hide the slot, so check the outcome |

| `getVarps().getVar(id)` / `getVarps().getVarBit(id)` | Any player var |

If a script of yours needs a general helper that is not here, ask for it in
the API rather than keeping a private copy.

### Interfaces, vars and gameval names

Look game ids up by their Jagex names, the gamevals, instead of writing numbers
into your script. A name survives the game updates that renumber interfaces and
vars, and a misspelt one throws `Gameval: no ... named ...` the first time it
is used rather than quietly reading the wrong thing. Look each one up once, in a
`by lazy` field. The overlay's debugger shows the gameval name of any interface,
component, var, NPC or object you point at.

| Kotlin | Java | Gives |
|---|---|---|
| `Gameval.requireId(Gameval.INTERFACE, "makex2012")` | `Gameval.INSTANCE.requireId(Gameval.INTERFACE, "makex2012")` | An interface id |
| `Gameval.requireComponentHash("bank:bank_cert_button")` | `Gameval.INSTANCE.requireComponentHash(...)` | A component, as `interfaceId shl 16 or componentId` |
| `Gameval.requireId(Gameval.VAR_PLAYER, name)` | the same with `INSTANCE` | A player var, read with `varps.getVar(id)` |
| `Gameval.requireId(Gameval.VARBIT, name)` | the same with `INSTANCE` | A player varbit, read with `varps.getVarBit(id)` |
| `Gameval.requireId(Gameval.VAR_CLIENT, name)` | the same with `INSTANCE` | A client var, read with `varcs.getVar(id)` |
| `Cache.npcVarbit(name)` | the same, static | A varbit on an NPC, read with `npc.getVarBit(name)`; null when there is none |
| `Gameval.requireId(Gameval.OBJ, name)`, `NPC`, `LOC`, `SEQ` | the same with `INSTANCE` | An item, NPC, object or animation id |
| `Gameval.varpLabel(id)`, `componentLabel(i, c)`, ... | the same with `INSTANCE` | A readable "name (id)" for logs |

`Gameval` is in `world.projectx.gameval`. Reading an interface then follows
the same four steps whatever it is:

1. Is it open: `interfaces.isOpen(interfaceId)`, or `isComponentOnScreen(i, c)` for
   one part of it.
2. What does it show: a var, or a component's `text`, `itemId`, `stackSize` and
   `ops` from `interfaces.getComponent(i, c)`.
3. Act on it: `IFSlot(i, c, slot).click("Op")` by the op's name, `click(n)` by
   number, or `dialogueContinue()` for a button that resumes a paused dialogue,
   such as Make-X's Make.
4. Did it work: wait for the var or interface that proves it, never for the click.

```kotlin
object MakeXScreen {
    private val window by lazy { Gameval.requireId(Gameval.INTERFACE, "makex2012") }
    private val activeRecipe by lazy { Gameval.requireId(Gameval.VAR_PLAYER, "makex2012_active_recipe") }
    private val remaining by lazy { Gameval.requireId(Gameval.VAR_CLIENT, "makex2012_total_remaining") }
    private val makeButton by lazy {
        Gameval.requireComponentHash("makex2012:make_click").let { IFSlot(it ushr 16, it and 0xFFFF) }
    }

    val isOpen get() = interfaces.isOpen(window)
    val selectedProduct get() = Cache.obj(varps.getVar(activeRecipe))?.name
    val left get() = varcs.getVar(remaining)
    fun pressMake() = makeButton.dialogueContinue()
}

if (MakeXScreen.pressMake()) delayUntil(gaussian(3000L, 160_000L)) { MakeXScreen.left > 0 }
```

```java
int remaining = Gameval.INSTANCE.requireId(Gameval.VAR_CLIENT, "makex2012_total_remaining");
int hash = Gameval.INSTANCE.requireComponentHash("makex2012:make_click");
IFSlot make = new IFSlot(hash >>> 16, hash & 0xFFFF, -1);

if (make.dialogueContinue()) return Wait.until(() -> getVarcs().getVar(remaining) > 0, 3000);
```

Prefer the API's helper where there is one (`makeX`, `setBankWithdrawNotes`,
`toggleQuickPrayers`); they are written this way. The template's bank crafter
(`crafter/` in [script-template](https://github.com/iEasyScript/script-template))
is a complete script built on these steps, in Kotlin and in Java.

#### Reading everything a window shows

To read a window without knowing its components, go through all of them. Lists
and grids keep their rows in slots that the game adds while the window is open, so
look in those too:

```kotlin
fun windowText(interfaceId: Int): List<String> {
    val window = interfaces[interfaceId] ?: return emptyList()
    val lines = mutableListOf<String>()
    for (componentId in 0 until window.size) {
        val component = window[componentId] ?: continue
        if (component.text.isNotBlank()) lines += "$componentId: ${component.text}"
        val slots = component.dynamicCreatedChildren.ifEmpty { component.createdChildren }
        slots.filter { it.text.isNotBlank() }.forEach { lines += "$componentId[${it.slotId}]: ${it.text}" }
    }
    return lines
}
```

```java
List<String> windowText(int interfaceId) {
    List<String> lines = new ArrayList<>();
    InterfaceParent window = getInterfaces().get(interfaceId);
    if (window == null) return lines;
    for (int componentId = 0; componentId < window.getSize(); componentId++) {
        InterfaceComponent component = window.get(componentId);
        if (component == null) continue;
        if (!component.getText().isBlank()) lines.add(componentId + ": " + component.getText());
        List<InterfaceComponent> slots = component.getDynamicCreatedChildren();
        if (slots.isEmpty()) slots = component.getCreatedChildren();
        for (InterfaceComponent slot : slots) {
            if (!slot.getText().isBlank()) lines.add(componentId + "[" + slot.getSlotId() + "]: " + slot.getText());
        }
    }
    return lines;
}
```

- `interfaces[id]` is null unless the window is open. `interfaces.getRaw(id)` also
  returns one that is loaded but hidden.
- To see which windows are open, test every id:
  `(0 until interfaces.size.toInt()).filter { interfaces.isOpen(it) }`.
- Some of the text may not be drawn. Check `component.onScreen` to keep only what is.
- Text can carry the game's markup, such as `<col=ffffff>` and `<br>`.
- A large window has hundreds of components. Read it once when it opens or changes,
  not on every pass, and use the single component you need after that.

### Opening a bank

`openNearestBank(bankPin)` opens the bank you can reach: a chest or booth you can
walk to, or a banker behind a counter up to 15 tiles away, which it walks up to
and banks with across the counter, as at the Grand Exchange or Prifddinas. Only
when there is none does it travel to the nearest bank it knows. It types
`bankPin` when the bank asks; with no PIN it waits for the player to type it,
and if nobody does it returns false rather than trying another bank, which would
only ask again. Pass the PIN from a `StringConfigItem` setting, as the store's
scripts do.

### Banking any amount, from any tab

`withdrawBankItem(item, amount)` and `depositBankItem(item, amount)` use the
bank's fixed ops, so they only take 1, 5, 10, or 0 for all. Any other amount,
50 included, logs and returns false: the op after "-10" is "-<last X>", the
last amount anyone typed, not 50. For other amounts use the waiting calls:

| Kotlin | What it does |
|---|---|
| `withdrawBankAmount(item, amount)` | Withdraws any amount by item id or name, typing it into Withdraw-X when no fixed op fits |
| `depositBankAmount(item, amount)` | The same from the bank's backpack view |
| `equipBankItem(item)` | Wears a bank item |
| `viewAllBankTabs()` | Switches the bank to View all, so items in other tabs have a slot to click; `bankTabSelected` says whether one tab is showing |
| `loadBankPresetPaged(num)`, `saveBankPreset(num)` | Loads or saves game bank preset 1-18 (`MAX_BANK_PRESET`), turning the Presets tab to the right page first; `bankPresetPage` is the page showing |
| `selectBankPresetTab()`, `selectBankTransferTab()` | The bank's Presets and Transfer side tabs; saving a preset leaves Presets open, so select Transfer before clicking items |

The withdraw and equip calls switch to View all first, so an item in another
tab is found. Java uses `Wait.` with the same names.

```kotlin
if (!withdrawBankAmount("Lobster", 18)) log("No lobsters")
loadBankPresetPaged(12)
```

### Rune pouches and the nexus

`RunePouch` reads the runes inside every rune pouch: small, large, grasping,
Nature's and each colour of them. Each pouch keeps its runes on itself, so two
pouches in the backpack are read apart. The Necromancy nexus keeps its runes in
an inventory of its own; `nexus()` is empty until the game has sent it.

| Kotlin | What it does |
|---|---|
| `RunePouch.contents(item)`, `item.pouchRunes()` | The runes in one pouch as `PouchRune(id, amount)`, with `name`; empty when it is not a pouch |
| `RunePouch.size(item)`, `RunePouch.isPouch(item)` | How many kinds of rune the pouch holds (2, 3 or 4), 0 when it is not one |
| `RunePouch.pouches()` | Every rune pouch in the backpack |
| `RunePouch.carried()` | The runes in all the backpack's pouches together, one entry per rune |
| `RunePouch.count(runeId)`, `RunePouch.count("Fire rune")` | How many of one rune the backpack's pouches hold |
| `RunePouch.nexus()`, `RunePouch.nexusCount(runeId)` | The Necromancy runes in the nexus |

None of them wait. Java calls the same names on `RunePouch`, and the extension
as `RunePouchKt.pouchRunes(item)`.

```kotlin
if (RunePouch.count("Nature rune") < 100) log("Low on natures")
for (pouch in RunePouch.pouches()) pouch.pouchRunes().forEach { log("${it.name} x${it.amount}") }
```

```java
int natures = RunePouch.count("Nature rune");
for (Item pouch : RunePouch.pouches())
    for (PouchRune rune : RunePouch.contents(pouch)) LoggingKt.log(this, rune.getName() + " x" + rune.getAmount());
```

### Seren spirits and Divine blessings

Seren spirits and Divine blessings appear at random while you skill, and
capturing one sends a reward to your bank. Skilling scripts should take them:
call `captureSpirits()` at the top of the loop, and let long waits end early
when one turns up.

```kotlin
override suspend fun loop() {
    if (captureSpirits() > 0) return
    // ...
    delayUntil(60_000) { !localPlayer.isAnimating || findSpirit() != null }
}
```

```java
@Override
public Wait onLoop() {
    if (SerenSpiritsKt.findSpirit() != null) return Wait.captureSpirits();
    // ...
}
```

`captureSpirits` takes up to 4 spirits and returns how many it caught;
`captureSpirit` takes the nearest one and returns whether it got it. Capture is
clicked again every 3 to 4 seconds, at most 5 times and 30 seconds in all, and
never while the player is already on the spirit. One that stays, usually
someone else's, is left alone for 2 minutes; `resetSpirits()` forgets those.

`findSpirit(range)` finds the nearest one. All of them look 15 tiles out by
default, and take the `names` to look for (`SPIRIT_NAMES` is both kinds).
`findSerenSpirit` and `captureSerenSpirit` still work, for Seren spirits only.

### Walking anywhere: the web walker

`walkToTile` clicks one tile, so it only reaches places the game can path to in
one go. The web walker plans the whole route from the game cache's collision
data and walks it: it clicks ahead along the route, opens closed doors on the
way, and plans again if you drift off or stop moving. Planning runs off the
game thread, so a long route never freezes the client.

Routes are not limited to one floor or one island. Alongside walking, the search
can take a **link**: a staircase, a ladder, an agility shortcut, a cave entrance,
a door, a boat or other NPC transport (ferrymen, charter crews, carpets), an item
used on an object, or a fairy ring. The walker performs each one for you when it
reaches it - walking up to it, using it, answering whatever it asks, and waiting
to arrive on the other side.

A route may also **begin with a teleport** when that gets there sooner: any
lodestone you have unlocked, a teleport item you are carrying (in the backpack,
or worn), a spell, or the Passage of the Abyss. The search weighs each teleport's
time against walking, so short walks never teleport. While walking it Dives and
Surges along straight stretches of the route when those abilities are ready.

The link set and its routing come from Query's
[navpathService](https://github.com/ShaggyHW/navpathService), used with his
permission.

Routes are planned by navpathService running on the player's own machine. The
launcher installs it, keeps it and its map up to date, and runs one copy that every
client shares, so a route comes back in milliseconds. It plans Surge and Dive into
the route and varies routes from player to player. The map it plans on holds the
links we measured as well as upstream's. Walking needs it running: with no
launcher-run planner, a walk ends with `NO_PATH` and a message saying to start the
launcher.

While walking it reads the live map: doors that already stand open are walked
through, shut ones are opened from a few steps away, a locked door is routed
around, and a walk that stops moving is planned again.

`walkingDistanceTo(x, y, plane)` gives the walking distance from the player to a
tile on the live map: -1 when no walk gets there within the search range, -2
when the map can't tell (another floor, an instance, or just after a teleport).
It is a better measure than a straight line when there are walls between:

```kotlin
val bank = Banks.entries.minByOrNull { walkingDistanceTo(it.tile.x, it.tile.y, it.tile.plane).takeIf { d -> d >= 0 } ?: Int.MAX_VALUE }
```

For more than one question from the same spot, `LocalNav.field(x, y, plane)`
searches once and returns a `WalkField`: `distanceTo(x, y, plane)`,
`reaches(x, y, plane)`, and `distanceToFootprint(...)` for the nearest side of
an object. `LocalNav.distance(...)` and `LocalNav.walkable(x, y, plane)` answer
single questions; `LocalNav.UNREACHABLE` (-1) and `UNKNOWN` (-2) are the same
answers as above, and `lastTeleportAt` is when the last teleport landed.

`hasWall(x, y, plane, Direction.EAST)` says whether a wall, or the wall half
of a door, fence or gate, closes that side of a tile, whatever stands next to
it. It reads the live map, falling back to cache collision, and answers false
for a diagonal.

`isTileBlocked(x, y, plane)` (or `isTileBlocked(tile)` in Kotlin) says whether
something fills a tile: a solid object, blocked floor or a blocking floor
decoration. It reads the live map, so objects that appear or disappear count,
and it works inside instances, where `LocalNav.walkable` answers false for every
tile. It returns null when the tile isn't loaded, so a dodge can tell "open"
from "don't know". Walls on a tile's edges don't count; `hasWall` answers those.

```kotlin
val safe = candidateTiles.firstOrNull { isTileBlocked(it) == false }
```

```java
if (Boolean.FALSE.equals(isTileBlocked(x, y, plane))) walkToTile(x, y, plane, false);
```

It doesn't say whether you can walk there. The map is refreshed about once a
game tick, so check again just before you move.

`hasLineOfSight` says whether a projectile has a clear path between two tiles,
so a ranged or magic script can tell "in range" from "in range behind a pillar".
The sizes are how many tiles wide each end is: 1 for a player, the NPC's own
size for an NPC. Fences and other things you can shoot over don't count.

```kotlin
import com.projectx.pathfinder.hasLineOfSight

val canHit = hasLineOfSight(localPlayer.tile, 1, npc.tile, npc.getDef().size)
```

```java
import com.projectx.pathfinder.RouteFinderKt;

Player me = getLocalPlayer();
boolean canHit = RouteFinderKt.hasLineOfSight(me.getTileX(), me.getTileY(), me.getPlane(), 1,
    npc.getTileX(), npc.getTileY(), npc.getDef().getSize());
```

It is false across planes and where the map isn't loaded. Inside an instance it
knows the arena as it was built, but not objects that appear or disappear later.

`tileFlags(x, y, plane)` (or `tileFlags(tile)` in Kotlin) is the map's settings
byte for a tile: 0x1 clipped, 0x2 objects lowered, 0x4 under a roof, 0x8 forced
to the bottom floor, 0x10 roof; `RenderFlag` in `world.projectx.map` names
them. Inside an instance it reads the map square the instance was built from,
turned the way the instance places it, so a script can skip tiles a boss arena
marks the same way it would in the open world:

```kotlin
val landing = candidateTiles.firstOrNull { tileFlags(it) and 0x2 == 0 }
```

From Java: `(tileFlags(x, y, plane) & 0x2) == 0`.

Java returns it as a wait. Pass a callback to find out how it ended:

```java
return Wait.webWalk(3185, 3436, 0, 2, result -> {
    if (!result.isSuccess()) {
        System.out.println("Could not walk to the bank: " + result);
    }
});
```

Kotlin calls it directly and gets the result back:

```kotlin
val result = webWalk(Tile.of(3185, 3436, 0), arriveDistance = 2)
if (result.status != WebWalkStatus.ARRIVED) println("Could not walk to the bank: $result")

// Or from coordinates, without building a Tile:
webWalkTo(3185, 3436, plane = 0)
```

The template's navigator (`navigation/` in
[script-template](https://github.com/iEasyScript/script-template)) is a complete
script that plans, draws and walks routes to a tile, an area and an object, picks
the nearest bank by planned route, and handles every result below, in Kotlin and
in Java.

In a state machine, walk from the state's loop and let `checkNext` move on
once you have arrived. A traversal has no web walk step: its steps are the
short, hand-placed ones (`path`, `walkExact`, `interactObj`, ...).

Some gaps only let the player through when the walk starts on one exact tile,
such as the Wilderness guard gates. `walkThrough(origin, destination, reached)`
walks onto `origin`, waits for the player to stop there, then clicks straight to
`destination`, and is done once `reached` holds. When a dialogue answer is what
moves the player, follow it with `awaitArrival(arrived, timeoutMs, what)`: it
clicks nothing until `arrived` holds, and asks for a new route if that takes
longer than `timeoutMs`. The web walker already does both at the gates it knows.

```kotlin
walkThrough(Tile.of(3353, 3872, 0), Tile.of(3351, 3872, 0)) { throughTheGate() }
```

```java
b.walkThrough(3353, 3872, 3351, 3872, 0, () -> throughTheGate());
```

```kotlin
override suspend fun MyScript.stateLoop() {
    webWalk(Tile.of(3185, 3436, 0))
}
```

The arrive distance is how close counts as there, in tiles with diagonals
counting as one; it defaults to 2. The route goes to whichever tile of that
square is quickest to reach, not to the destination itself; `findWebPath` and
`canWebWalkTo` plan the same way. Pass 0 to stand on the exact tile. To walk
without any teleport, pass `useLodestones = false` in Kotlin, or `false` after
the callback in Java: `Wait.webWalk(x, y, plane, 2, null, false)`.

#### Walking to an area

When anywhere in a room, a clue's dig area or a fishing spot's shore will do,
walk to the area itself. The route ends on whichever of its tiles is quickest
to reach, including one a teleport, a staircase or a door lands you on, and the
walk has arrived once you stand on any tile of it.

```kotlin
webWalkToArea(Area.Rectangular(3205, 3209, 3213, 3228, 0))
webWalkToArea(minX = 3205, minY = 3209, maxX = 3213, maxY = 3228, plane = 0)
webWalkToTiles(listOf(Tile.of(3092, 3245, 0), Tile.of(2809, 3439, 0)))
val result = findWebPathToArea(area)   // plans without walking
if (canWebWalkToArea(area)) { /* some tile of it is reachable */ }
```

```java
return Wait.webWalkToArea(new Area.Rectangular(3205, 3209, 3213, 3228, 0), result -> {
    if (!result.isSuccess()) System.out.println("Could not reach the room: " + result);
});
// Or: Wait.webWalkToArea(minX, minY, maxX, maxY, plane, onResult, useLodestones),
// Wait.webWalkToTiles(xs, ys, plane, onResult, useLodestones) and
// Wait.findWebPathToArea(area, onResult).
```

Any `Area` works: a rectangle, a circle or a polygon. A tile list may mix
floors. The server plans to at most 4096 tiles, a 64 by 64 square. A bigger
area is sent as its edge, because walking always enters an area across its
edge. If the edge is still too big, only the 4096 edge tiles nearest you are
sent. The one thing lost is a teleport that lands in the middle of a huge
area. When the server can't be reached, the walker plans to the nearest tiles
you can stand on, trying a few spread around the area until one is reachable.

Two switches on `WebWalker` cover what a script may want to keep for itself:

| Setting | Default | Turn it off when |
|---|---|---|
| `WebWalker.useItemTeleports` | `true` | Your script carries teleport items or the Passage of the Abyss for its own use, so the walker never spends a charge or a tab |
| `WebWalker.useMovementAbilities` | `true` | Your script saves Dive or Surge for something else, such as a boss mechanic |

Java sets them with `WebWalker.INSTANCE.setUseItemTeleports(false)`.

Every walk ends with a `WebWalkResult`: its `status` says what happened,
`message` says why, and `lodestone` names the lodestone it teleported to, if it
used one. A link that fails while walking - a quest the engine could not check,
a worn item it could not reach - is set aside for the rest of that walk and the
route is planned around it, so one bad link does not end the walk.

`plannerUnavailable` is true when the walk failed because the route planner the
Project X launcher runs is not running. No walk can succeed until the player starts
the game from the launcher, so tell them so instead of retrying:

```kotlin
val result = webWalk(bankTile)
if (result.plannerUnavailable) {
    log("Start the game from the Project X launcher, then start the script again")
    return stop()
}
```

| Status | Meaning |
|---|---|
| `ARRIVED` | Within the arrive distance of the destination |
| `NO_PATH` | No route: walled off, or it needs a teleport the walker does not know |
| `TOO_FAR` | The search gave up before reaching it |
| `NOT_IN_WORLD` | The player or the destination is inside an instance |
| `STUCK` | The player stopped making progress, even after planning again |
| `STOPPED` | The script stopped while walking |
| `OTHER_FLOOR` | No longer produced: routes cross floors. Kept so older scripts still compile |

#### Walking to an object

To use an object, walk to a tile it can be used from rather than to the object
itself. `webWalkToObject(obj)` does that, so a door or a wall between you and
the object is part of the route instead of in the way, as with a bookcase
inside a room whose door is shut. `objectInteractTiles(obj)` lists those tiles.

```kotlin
suspend fun Script.search(bookcase: SceneObject): Boolean =
    webWalkToObject(bookcase).isSuccess && bookcase.interactOrFirst("Search")
```

```java
return Wait.webWalkToObject(bookcase, result -> {
    if (!result.isSuccess()) System.out.println("Could not reach it: " + result);
}, true);
```

#### Looking at a route without walking it

```kotlin
val result = findWebPath(Tile.of(3185, 3436, 0))   // suspends; plans off the game thread
if (canWebWalkTo(Tile.of(3185, 3436, 0))) { /* it is reachable */ }
```

A `WebPath` is the route tile by tile. Because a route can change floor, the
plane is per step:

| Call | What it gives you |
|---|---|
| `size`, `lastIndex` | How many steps |
| `getX(i)`, `getY(i)`, `getPlane(i)` | The tile of step `i` |
| `tile(i)`, `tiles` | The same as a `Tile` |
| `linkAt(i)` | The `WebLink` taken to reach step `i`, or null when it was walked. Doors are links too |
| `nextLink(from)` | The next step at or after `from` reached by a link, or -1 |
| `changesPlane`, `linkCount` | What the route needed |

Java scripts use `WebWalker.findPathAsync(startX, startY, destX, destY, plane)`,
which completes with the same result. Never call the blocking
`WebWalker.findPath(...)` from a script body: scripts run on the game thread.

#### Links, and when one is left out

A `WebLink` says where it starts (`from`), where it comes out (`to`), what kind
it is (`kind`) and the option to use (`action`); both endpoints are `WebArea`
rectangles, because a staircase drops you anywhere in the room at the top.
Every link is a step of a route the launcher's navpath service planned; there is
no separate link set to read or add to.

| `kind` | What the walker does | What the link carries |
|---|---|---|
| `OBJECT`, `DOOR` | Clicks the object | `objectId` |
| `NPC` | Uses the NPC, e.g. "Travel" or "Charter" | `target`: the NPC's id, or the start of its name |
| `USE_ON` | Uses an item from the backpack on the object | `target` (the item) and `objectId` |
| `FAIRY_RING` | Opens the ring and dials the other ring's code | `fairyCode`, e.g. `"ckr"` |
| `ITEM` | Uses a carried item's option, e.g. "Rub" | `target` (the item) |
| `INTERFACE` | Clicks a button, such as a spell | the click is the first of `chain` |
| `POA` | Uses the Passage of the Abyss, then picks the jewellery and the place | `target` and `menu` |
| `LODESTONE` | Teleports through the lodestone map | `lodestone` |
| `SPELL` | Casts a teleport spell, a Spellbook Swap first when it is on another book | `spell` |

`kind.isGlobal` is true for the last five. Anything a link does after its first
action is its `chain`, in order: `WebInterfaceStep` clicks on an interface, and
`WebObjectStep` uses of another object - a trapdoor is picked open, then climbed
down. `steps` is the interface clicks alone, as before.

Some links are gated - an agility level, a quest varbit, coins for a fare. Those
conditions read live game state, so they are valued once on the game thread
before the search starts and sent with the route request, and a link the
account cannot use is left out of the route. A condition the engine does not
recognise counts as met, so an unknown gate costs a re-plan rather than making a
place unreachable.

A link that uses an item is only taken while the item is carried. When navpath
finds no route, the walk reports `NO_PATH`.

Some ways through ask where to go rather than simply moving you - Kharid-et's
fort entrance opens a "Choose destination." list. The walker waits for the
dialog and picks the option the link names.

`WebLinks` and `WebLinkPermissions` were removed in 1.47.0, with the engine's own
link set. A script that used them must stop doing so before it runs on engine
1.36.0 or newer.

#### Changing how a walk routes

`WebWalker.options` holds the options every web walk routes with. Turn
`teleports`, `useItems` or `hops` off, or set `surge` and `dive`, for the rest
of the run:

```kotlin
WebWalker.options.useItems = false   // never route through a teleport item
```

Escape is used as a third movement ability whenever it is on the action bar:
cast where the player already faces away from the way on, or after turning
them round. Set `escape = false` to leave it out. `escapeTurn` picks how the
player is turned: `SAFE` (the default) clicks the tile just behind and casts
once they face back, `QUICK` clicks a few tiles back and casts about 250 ms
later. `forceAccelerationPotion = true` drinks a Powerburst of acceleration on
the first walk that will use two or more hops, without the usual saving
checks.

```kotlin
WebWalker.options.escape = false
WebWalker.options.escapeTurn = ClientAbilities.EscapeTurn.QUICK
```

```java
WebWalker.INSTANCE.getOptions().setEscape(false);
WebWalker.INSTANCE.getOptions().setEscapeTurn(ClientAbilities.EscapeTurn.QUICK);
```

Every traversal, hand-built ones included, now stops as `TIMED_OUT` after 15
seconds without the player moving (`Traversal.NO_MOVEMENT_TIMEOUT_MILLIS`).
Pass your own `noMovementTimeoutMillis` to `build(...)` or `JavaTraversal` to
change it.

`WebLink.byOption(n)` makes an `ITEM` link fire the item's option by its number,
counting from one, for an item whose option text changes.

#### Teleport spells

Routes can start with a teleport spell when that is quicker. `TeleportSpell`
lists the ones the planner knows, by ability id (`TeleportSpell.VARROCK`,
`TeleportSpell.byAbilityId(28)`, `TeleportSpell.named("Varrock")`); each has
`spellName`, `magicLevel`, `spellbook` (null when it is on every book) and
`destination`, read from the game cache. `currentSpellbook` is the book you are
on.

`canCastTeleportSpell(spell)` is true when the spell can be cast right now:
unlocked, your Magic level with boosts, and the runes in the backpack, in rune
pouches and from a worn staff, with the spell on an action bar or the magic
book open. A spell on another book also needs that book's Spellbook Swap on an
action bar, and its runes too. `teleportSpellProblem(spell)` says why not, or
gives null. A few unlocks have no var to read (the Livid Farm spells, Mazcab,
the Anachronia totem, the Ardougne cloak and Fur 'n Seek spells): those count
as unlocked only while the spell is on one of your action bars.

```kotlin
if (canCastTeleportSpell(TeleportSpell.CAMELOT)) castTeleportSpell(TeleportSpell.CAMELOT)
```

`castTeleportSpell` swaps book first when it must, casts from the action bar
or the open book, and returns true once you have landed. From Java:
`Wait.castTeleportSpell(TeleportSpell.CAMELOT, landed -> ...)`. In a traversal,
`castSpell(TeleportSpell.CAMELOT, destinationArea)` does the same as a node.
For a spell with more than one destination, name the Magic book op:
`castTeleportSpell(TeleportSpell.VARROCK, "Grand Exchange")`.

#### Teleport items that land late

Some teleport items are used up at once and land seconds later, with no
animation in between: a Dorgesh-Kaan sphere takes about 6.6 seconds. The web
walker and the `clickItem` traversal step wait for the landing instead of using
a second one. If your script clicks or plans a new route while one of those is
running, check `ItemNode.itemTeleportPending()` first. It is true from the
moment the item is used up until you land, and gives up after 9 seconds. It
only watches backpack items the web walker or a traversal clicked, not ones
your script clicks itself.

```kotlin
if (ItemNode.itemTeleportPending()) return delay(150, 50)
```

```java
if (ItemNode.itemTeleportPending()) return Wait.ms(150);
```

`Lodestone.X.isUnlocked()` tells you whether a lodestone is unlocked, and
`useLodestone(Lodestone.X)` teleports to one yourself. `lodestoneTeleport(Lodestone.X)`
does the same and waits out the landing, returning a `LodestoneResult`:
`LANDED`, `NOT_STARTED`, `INTERRUPTED` (a hit or a walk click cancelled the
cast), `STOPPED` or `TIMED_OUT`. `openLodestoneMap()`
opens the lodestone network from the minimap (either minimap layout) and
`isLodestoneUiOpen` tells you when it is open. `Lodestone.WENDLEWICK` is new.
`isUnlocked()` still reports Lunar Isle, Bandit Camp and the City of Um as
locked, but the walker no longer relies on it: it checks each lodestone's unlock
the way navpathService does, so it uses those three too once you have them.

### Time sprites

A time sprite is Archaeology's rockertunity: one settles on an excavation
hotspot for a while, and digging the patch it chose is worth considerably more
than carrying on where you are. Unlike a Seren spirit there is nothing to click
- it only says where to dig.

| Kotlin | Java | What it gives you |
|---|---|---|
| `findTimeSprite(range)` | same | The nearest sprite, or null |
| `timeSpriteTile(range)` | same | The tile it settled on, or null |
| `timeSpriteElsewhere(tile)` | `timeSpriteElsewhereThan(x, y, plane)` | A sprite is up somewhere other than the patch being dug |

Aim the next dig at the sprite, and end a long one early when a sprite appears
elsewhere - the same shape as `findSerenSpirit()`:

```kotlin
val sprite = timeSpriteTile()
val target = sprite?.let { closestHotspotTo(it) } ?: closestHotspot() ?: return
target.interact("Excavate")

delayUntil(180_000) {
    inventory.isFull || findSerenSpirit() != null || timeSpriteElsewhere(target.tile)
}
```

### Mining

Rockertunities, stamina and the ore box are shared by every rock, so the API
carries them and a miner doesn't need its own spot-animation ids or varbits.

| Kotlin | Java | What it gives you |
|---|---|---|
| `findRockertunity(range)` | same | The nearest rockertunity glint, or null |
| `findRockertunityRock(range) { rock -> ... }` | same | The minable rock the glint sits on that your test accepts, or null |
| `miningStaminaBar` | `getMiningStaminaBar()` | Stamina left on the headbar, 0-255, or -1 while no rock is being worked |
| `hasOreBox()` | same | An ore box of any tier is in the backpack |
| `oreBoxCount(oreId)` | same | How many of that ore the box holds |
| `fillOreBox()` | `Wait.fillOreBox` | Fills the box and waits; false when nothing moved because it is full or doesn't take that ore |
| `emptyOreBoxIntoBank()` | same | Empties the box into the open bank |

Clicking the rock you're on refills stamina, so top it up before it runs out
rather than every swing, and take the rockertunity whenever one glints:

```kotlin
val glint = findRockertunityRock { it.name() == "Iron rock" }
if (glint != null) glint.interact("Mine")
else if (miningStaminaBar in 0 until 110) currentRock.interact("Mine")

if (inventory.isFull && !fillOreBox()) openNearestBank()
```

`miningStamina` still reads the stamina var, whose ceiling grows with Mining
level; `miningStaminaBar` reads the same at any level.

### Make-X and smithing

`makeX(itemMatch)` picks a product in the Make-X window and confirms it;
`makeXSelect` and `makeXConfirm` do the two halves. `closeMakeX()` closes the
window with its close button and waits for it to go.

The smithing window lists metals down the left and the selected metal's items
beside them. `Smithing.metals()` and `Smithing.items()` return the icons, each
with its `itemId`, `name`, and `available` (false when the level or materials
are missing). `smithSelect(barId, productId)` opens the metal if the product is
not listed yet and selects the product, by item id, so two items that share a
name across metals cannot be confused. Then set the tier and quantity and make:

```kotlin
if (smithSelect(2361, 9380) && smithSelectTier(0) && smithSetQuantity(1) == 1) smithMake()   // adamant bolts (unf)
```

```java
return Wait.sequence(
    () -> Wait.smithSelect(2361, 9380),
    () -> Smithing.INSTANCE.getBaseObjectId() == 9380 ? Wait.smithSelectTier(0) : Wait.abort(),
    () -> Wait.smithSetQuantity(1),
    () -> Wait.smithMake());
```

`smithSelectItem(match)` selects by name within the metal already shown.

### Logging in and out

`Player.isLoggedIn()` is true while the player is in game, and `Player.isInLobby()`
while the client sits in the lobby. Both are plain static calls in Kotlin and Java.

`logout()` leaves the game for the lobby through the Escape menu's Exit to Lobby and
returns once the lobby is up; `login()` presses the lobby's Play button and returns
once the player is in game. Each returns true when it got there, straight away when
the client already was, and false when the game would not move, for example
`logout()` shortly after combat. They click with the mouse like a player, so the
game runs the buttons' own scripts. Your script keeps running in the lobby, so it
can log back in itself.

```kotlin
if (Player.isInLobby() && !login()) return
if (shouldTakeABreak()) {
    logout()
    delay(300_000, 60_000)
}
```

```java
if (Player.isInLobby()) return Wait.login(ok -> System.out.println("Back in game: " + ok));
if (shouldTakeABreak()) return Wait.sequence(() -> Wait.logout(), () -> Wait.ms(300_000, 60_000), () -> Wait.login());
```

A `BlockingScript` writes `await(Wait.logout())`.

### Typing

`typeText(text)` types into whatever has keyboard focus (a search box, an amount
prompt) the way a physical keyboard does: key-down, the character the OS
translates it to, a human-length hold, key-up, with shift held for capitals and
typing-speed gaps between keys. `pressKey(Key.RETURN)` presses a single key the
same way. Only letters, digits, space, tab, newline and backspace can be typed;
`canTypeText(text)` checks first, and `typeText` returns false without pressing
anything otherwise.

`clickKey` is unchanged: it sends a bare key-down and key-up with no character,
which is right for keybinds but types nothing into a text field.

### The camera

`Camera` tells you which way the camera looks, turns it and zooms it. Directions
are degrees clockwise from north: 0 north, 90 east, 180 south, 270 west.

| Call | What it does |
|---|---|
| `Camera.yaw` | The direction the camera looks, 0 to 359. Null when logged out |
| `Camera.pitch` | How far it looks down: 0 is level, 90 is straight down. Null when logged out |
| `Camera.distance` | How far it is from the player, in tiles: smaller is closer in. Null when logged out |
| `Camera.isCameraFacing(degrees, tolerance)` | Whether it looks that way already |
| `Camera.faceCameraNorth()` | Turns it to look north |
| `Camera.rotateCameraTo(degrees)` | Turns it to a direction, the shorter way round |
| `Camera.tiltCameraTo(degrees)` | Tilts it up or down |
| `Camera.turnCameraTo(tile)`, `Camera.turnCameraTo(entity)` | Turns it to look from the player towards a tile, NPC, player or object |
| `Camera.zoomCameraTo(tiles)` | Zooms in or out until it is that many tiles from the player |
| `Camera.zoomCameraIn(notches)`, `Camera.zoomCameraOut(notches)` | Zooms by notches of the mouse wheel, 5 unless you say |

The calls that turn or tilt it hold an arrow key like a player does, wait until
the camera has stopped, and return true if it ended within `tolerance` degrees
(8 unless you pass your own). They return false when it could not get there, for
example past the game's tilt limit. The key is always let go, even if the script
is stopped half-way.

The calls that zoom it turn the mouse wheel over the middle of the game view. A
notch is a little under half a tile. `zoomCameraTo` returns true if it ended
within `tolerance` tiles (1 unless you pass your own). It returns false when it
could not get there: past the game's own limits (about 3 and 30 tiles when we
tried it), or with a window over the middle of the view, which takes the wheel
for itself. `zoomCameraIn` and `zoomCameraOut` return false when the camera did
not move.

```kotlin
Camera.faceCameraNorth()
Camera.tiltCameraTo(60)
Camera.zoomCameraTo(20)
val boss = findClosestNPC("Raksha")
if (boss != null) Camera.turnCameraTo(boss)
```

```java
if (!Camera.isCameraFacing(0)) return Wait.faceCameraNorth();
return Wait.zoomCameraTo(20, ok -> System.out.println("Zoomed: " + ok));
```

In Java the readings are `Camera.getYaw()`, `Camera.getPitch()` and
`Camera.getDistance()`.

### The clipboard

`Clipboard.copy(text)` puts text on the player's clipboard, so a script can hand
over a list, a log line or a set of settings to paste elsewhere. `readClipboard()`
reads it back and waits for the text, up to 2 seconds by default; it returns null
when the clipboard holds no text. Both go through the overlay and happen in its
next frame, so they work from any thread. `Clipboard.canCopy` and
`Clipboard.canPaste` are false on an old bootstrap, where `copy` does nothing and
`readClipboard` returns null.

```kotlin
Clipboard.copy("Rune bar\nAir rune")
val pasted = readClipboard() ?: return
```

```java
Clipboard.copy("Rune bar\nAir rune");
return Wait.readClipboard(2_000, text -> { if (text != null) items = text; });
```

`Clipboard.paste()` gives a future instead of waiting, for a Compose panel; its
callbacks run on the render thread. Players can also press Ctrl+V in any overlay
text field to paste into it.

### Emotes

`performEmote(name)` plays an emote from the emote tab by the name the tab
shows, ignoring case, and waits for the animation to start. It returns false
when the name is unknown, the emote tab is not open, or nothing started.
`Emotes.names` lists every emote in the tab's order and `Emotes.slot(name)`
finds one's slot, or -1. Both are read from the game's own emote list.

```kotlin
if (performEmote("Jump For Joy")) delayUntil(gaussian(6000L, 1_000_000L)) { findClosestNPC("Uri") != null }
```

### Dialogues

`continueDialogue()` clicks "Click here to continue" on whichever chat box is
showing: an NPC or player line, an item box or a plain message box. It returns
false when none is. To answer a question, `dialogueOptions` maps each option's
text to the button that picks it, and `continueDialogueContaining(text)` picks
the first option containing `text`. Wait for the box to change after each
click rather than clicking again straight away.

```kotlin
while (isDialogOpen()) {
    if (!continueDialogueContaining("something else") && !continueDialogue()) break
    delayUntil(gaussian(1400L, 90_000L)) { !isDialogOpen() }
}
```

Some actions first put up the game's "are you sure?" warning, such as climbing
the Ranging Guild tower. `isWarningOpen()` says whether one is showing, and
`confirmWarning()` answers yes and waits for it to close, returning true once it
has. It returns false when no warning is up, so only call it after the action
that raises one. From Java, return `Wait.confirmWarning(closed -> ...)` from
`loop()` and call `WarningsKt.isWarningOpen()` directly.

```kotlin
if (ladder.interact("Climb-up")) {
    delayUntil(gaussian(1800L, 160_000L)) { isWarningOpen() || localPlayer.plane > 0 }
    if (isWarningOpen()) confirmWarning()
}
```

### Treasure trails

`solvePuzzleBox()` solves an open sliding-tile puzzle box. It moves the gap
with the arrow keys one slide at a time, waits for each slide to land, and
plans again if the board isn't what it expected; once the picture is complete
it presses Check and closes the box. It returns false when no box is open or
the board couldn't be solved, or when the game says pieces are out of place.
`puzzleBoxOpen` says whether one is open, and
`puzzleBoxSolved` whether its picture is complete.

`solvePuzzleBox(stopWhen)` asks `stopWhen` before every slide; once it holds,
the box is left open where it stood and the call returns false, so you can deal
with an attacker or a time limit and solve on later. `closePuzzleBox()` shuts
the box (its close button, then Escape) and returns true once it is gone;
`clickPuzzleBoxClose()` makes one click without waiting. The solver plans off
the game thread, so a long search no longer freezes the client.

`solvePuzzleBoxResult` says how it ended, as a `PuzzleResult`:
`SOLVED_CONFIRMED` when the game answered "Puzzle complete",
`SOLVED_UNCONFIRMED` when the picture was complete but no answer came,
`STOPPED` when `stopWhen` held, and `FAILED` otherwise. With `burst = true` it
sends the slides one after another, at least `minGapMs` apart, instead of
waiting for each to land, and checks the board at the end.

```kotlin
val result = solvePuzzleBoxResult(stopWhen = { underAttack }, burst = true)
if (result == PuzzleResult.FAILED) log("Couldn't solve the puzzle box")
```

```java
return Wait.solvePuzzleBoxResult(() -> underAttack, true, 90L,
    result -> solved = result == PuzzleResult.SOLVED_CONFIRMED);
```

A clue script can list itself under `ScriptCategory.CLUES`.

`takeFromClueCarrier(itemName)` takes one item, such as
`"Sealed clue scroll (hard)"`, out of Charos' clue carrier in the backpack,
opening and closing its window as needed, and returns true once one more is
in the backpack. `clueCarrier` is what the carrier holds; it reads as empty
until the carrier has been opened once this session.

```kotlin
if (inventory.count("Sealed clue scroll (hard)") == 0) takeFromClueCarrier("Sealed clue scroll (hard)")
if (puzzleBoxOpen && !solvePuzzleBox()) log("Couldn't solve the puzzle box")
```

### Running clientscripts

The client's own clientscripts (CS2) can be run from a script, exactly as if the
client had called them. Find one by its Jagex name with `clientScriptId`, which
takes the full name (`"[proc,quicksort]"`) or just the part after the comma:

```kotlin
val id = clientScriptId("[proc,my_proc]") ?: return
runClientScript(id, 12, "text")                        // fire and forget, on the next tick
val result = runClientScriptForResult(id, 12, "text")  // suspends until it has run
val value = result?.int                                // the last int it returned
```

- Arguments are `Int`, `Long` or `String`, in the order the script declares them.
- `runClientScriptForResult` returns the values the script left on its stacks
  (`ints`, `longs`, `strings`, with the last of each in `int`, `long` and
  `string`), or null when clientscripts can't run yet (`clientScriptsReady` is
  false until the client has run one of its own) or the run takes longer than
  `CLIENT_SCRIPT_TIMEOUT_MS`.
- It suspends rather than blocking, so it is safe anywhere in a script.
- A clientscript that acts on an interface sends the same packets the client
  would, so treat one like any other click: only run it when you mean to.

From Java, return `Wait.runClientScriptForResult(id, new Object[] {12, "text"},
result -> ...)` from `loop()`, and call `ClientScriptsKt.runClientScript` or
`ClientScriptsKt.clientScriptId` directly.

### The client cycle, raw actions and cache lookups

`clientCycle` is the client's frame counter. It advances every 20 ms, and
projectile, headbar and hitmark timings are measured in it, so it is the clock to
compare them against:

```kotlin
val now = clientCycle
val bar = localPlayer.headbars.firstOrNull() ?: return
val cyclesLeft = bar.durationClientcycles - (now - bar.createdClientcycle)
```

From Java it is `getClientCycle()` (static on `APIKt`).

A projectile carries its own timing in the same clock. `startCycle` is when it
starts flying and `endCycle` is when it lands and disappears, so the frames left
until it hits are `endCycle - clientCycle`:

```kotlin
val now = clientCycle
val incoming = projectiles.filter { it.lockedOnto(localPlayer) && it.startCycle <= now }
val soonest = incoming.minOfOrNull { it.endCycle - now }   // 20 ms frames until the next hit
if (soonest != null && soonest <= 15) togglePrayer("Deflect Magic", true)
```

From Java: `p.getStartCycle()` and `p.getEndCycle()`. A projectile can be in the list
before `startCycle`, while it waits out its launch delay. On the one frame it first
appears, both are an estimate that can be up to a few frames early; from the next
frame they are exact.

A projectile also says where it is going. `destination` is the tile it lands
on, fixed when it is fired: the ground tile it was aimed at, or where its
locked-on target stood then. It is in the same world coordinates as
`localPlayer.tile`, inside instances too, and null when the projectile holds no
target. `origin` is the tile it was fired from, and `destinationFineX`/`Y` and
`originFineX`/`Y` give the exact points in fine units (512 to a tile).
`landsOn(x, y)` checks a tile:

```kotlin
val skullOnMe = projectiles.any { it.id == DEATH_SKULLS && it.destination == localPlayer.tile }
```

```java
boolean skullOnMe = false;
for (Projectile p : getProjectiles()) {
    if (p.getId() == DEATH_SKULLS && p.landsOn(me.getTileX(), me.getTileY())) skullOnMe = true;
}
```

Every high-level call (walking, interacting, clicking a component) ends in one of
the client's menu actions. When you need the action itself, `DoActionOpcode` fires
it with its three raw parameters:

```kotlin
DoActionOpcode.NPC_2.fire(npc.serverIndex, 0, 0)      // the NPC's second option
DoActionOpcode.WALK.fire(0, 3200, 3200)               // walk to a tile
```

From Java: `DoActionOpcode.NPC_2.fire(npc.getServerIndex(), 0, 0)`. Prefer the
high-level calls where they exist, since they check that the target is there first.

The other way round, every menu entry the player clicks by hand arrives in
`onEvent` as a `ManualDoAction`. It has the action's `opcode` and its `target`
(an `NPC`, a scene object, a `Tile` for a walk, an `IFSlot` for a component or
dialogue, a `ManualGroundItem` or a `ManualItemTarget`). `option` is the menu
text as the game shows it ("Rub", "Climb-up", "Continue"), and `op` is the
interface op sent with a component or dialogue click, -1 for anything else.
Use it to record a route or learn which option a player picks:

```kotlin
override fun onEvent(event: Event) {
    if (event is ManualDoAction && event.target is IFSlot) log("${event.option} -> op ${event.op}")
}
```

```java
@Override
public void onEvent(Event event) {
    if (event instanceof ManualDoAction click && click.getTarget() instanceof IFSlot) {
        LoggingKt.log(this, click.getOption() + " -> op " + click.getOp());
    }
}
```

The game cache's own definitions are public too, through `Cache` in
`world.projectx.cache`:

```kotlin
val name = Cache.obj(4151)?.name              // an item's name
val npcType = Cache.npc(npc.typeId)           // an NPC's definition
val struct = Cache.struct(1234)               // a struct, with its params
```

Java calls the same methods: `Cache.obj(4151)`, `Cache.npc(id)`, `Cache.struct(id)`,
`Cache.enum(id)`. For an NPC you can see, `npc.getDef()` and `npc.name()` already
resolve its current form: `typeId` is the type it has transformed into, and `id`
its base type.

### The Grand Exchange

`GrandExchange` reads the exchange from the client's own state, so offers stay
current with the window closed. From Java its members are static:
`GrandExchange.isOpen()`, `GrandExchange.offers()`.

| Call | What it gives you |
|---|---|
| `GrandExchange.isOpen` | Whether the exchange window is open |
| `GrandExchange.offers()` / `offer(slot)` | Every slot (0-7): status, `BUY`/`SELL`, item, price, quantity, completed quantity and gold |
| `GrandExchange.activeOffers()` / `firstEmptySlot()` | Slots with an offer / the first free one, or -1 |
| `GrandExchange.collectable(slot)` / `hasCollectable()` | Items or coins waiting to be collected |
| `GrandExchange.isSettingUpOffer`, `setupItemId`, `setupQuantity`, `setupPrice`, `setupMarketPrice` | The buy/sell screen, including the exchange's guide price |
| `GrandExchange.searchResults()` | The item search list, as row slot to item name |
| `GrandExchange.itemForms(itemId)` | An item and its banknote, which the exchange treats as one item |
| `coinPouch.count(995)` | Coins in the money pouch |

An offer's `status` is `EMPTY`, `ADDING`, `ACTIVE`, `COMPLETING`, `ABORTING` or
`FINISHED`. A finished offer `isCompleted` when everything traded and
`isAborted` otherwise; `remainingQuantity` is what is left.

Actions wait for the server's answer and return whether it worked:

| Kotlin | Does |
|---|---|
| `geOpen()` | Opens the exchange through the nearest clerk or banker |
| `geBuy(itemId, quantity, price)` | Searches for the item, sets quantity and price, confirms |
| `geBuyAtGuidePrice(itemId, quantity, percentAbove)` | The same, priced at the exchange's own guide price plus `percentAbove` percent |
| `geSell(itemId, quantity, price)` | Offers the item from the backpack, noted or not |
| `geAbort(slot)` | Aborts an offer and waits until it has finished |
| `geCollectAll()` | Collects every slot (coins go to the money pouch) |

`geBuy`, `geBuyAtGuidePrice` and `geSell` use the first empty slot unless you
pass one. They return false if the window is not open, the slot is taken or
locked, or the item cannot be found, typed or offered. A buy checks the item on
the offer screen before confirming, so an item that shares its name with
another (a strung and an unstrung amulet) is never bought by mistake.

`geBuyAtGuidePrice` reads the guide price from the offer screen once it shows
this item's, which suits items too rarely traded for the wiki's live prices to
mean much. The exchange refunds the difference when an offer fills below its
price, so a few percent over guide costs nothing extra and fills faster:

```kotlin
if (!geBuyAtGuidePrice(itemId = 1381, quantity = 1, percentAbove = 5)) println("Couldn't place the offer")
```

`geSell` also returns false when the exchange asks you to confirm a sale far
below the guide price; that prompt is not answered for you.

The exchange withholds 2% of each sale, rounded down per item; items sold for
under 50 coins and bonds are exempt. Buy limits run for four hours from the first
purchase.

Live prices come from the [RuneScape Wiki's real-time price
API](https://prices.runescape.wiki/rs). Refresh, then read the local copy:

```kotlin
if (awaitGrandExchangePrices()) {
    val price = GrandExchangePrices.price(itemId)   // high = instant buy, low = instant sell
    val limit = GrandExchangePrices.item(itemId)?.buyLimit
    val volume = GrandExchangePrices.dailyVolume(itemId)
}
```

Set `GrandExchangePrices.userAgent` to your script's name and a contact: the wiki
asks every API user for one. Refreshes are limited to one a minute and never
block the game. In Java, return `Wait.awaitGrandExchangePrices()` or poll
`GrandExchangePrices.refresh()`.

The exchange state is read on the Windows client; on other platforms
`GrandExchange.isSupported` is false and every slot reads as empty.

### Shops

A shop window has a Buy tab listing the shop's stock and a Sell tab listing your
backpack. Both trade straight from a row's right-click options with no
confirmation, and the helpers switch tabs for you. From Java, `Shop`'s members
are static: `Shop.isOpen()`, `Shop.stockOf(1444)`.

| Call | What it gives you |
|---|---|
| `Shop.isOpen` | Whether a shop window is open |
| `Shop.stock` | The open shop's stock as an inventory; sold-out items stay listed with amount 0 |
| `Shop.stockOf(itemId)` / `stockOf(name)` | How many the open shop has |
| `Shop.isBuyTabShowing`, `isSellTabShowing`, `showBuyTab()`, `showSellTab()` | Which tab is up, and switching it |

Actions wait for the outcome and return whether it happened:

| Kotlin | Does |
|---|---|
| `openShop(npcName)` | Trades with the nearest NPC of that name, across a counter too; true once the window is open |
| `buyFromShop(itemId, amount)` | Buys from the stock; true once the backpack holds more |
| `sellToShop(itemId, amount)` | Sells from the backpack; true once it holds fewer |

`amount` is a `ShopAmount`: `ONE`, `FIVE`, `TEN`, `FIFTY`, `FIVE_HUNDRED` or
`ALL`. The Buy tab offers 1, 5, 10 and All, where All buys as many as the
backpack has room for; the Sell tab offers all six. Both also take an item name.
Selling a noted item puts unnoted copies into the stock, so selling noted items
and buying them back unnoted works as a bank-free restock:

```kotlin
if (openShop("Magestix")) {
    if (Shop.stockOf(1444) == 0) sellToShop(1445, ShopAmount.FIVE_HUNDRED)   // noted water talismans
    buyFromShop(1444, ShopAmount.ALL)
}
```

### The Adventure Guide

`AdventureGuide` reads the guide straight from the game cache: the Hero's
Journey, its 12 tiers, every path and every node, with names, descriptions and
where each node happens. Tier completion comes from the server's own record,
and each node says whether you have done it. From Java the members are static:
`AdventureGuide.getTiers()`, `AdventureGuide.node("Smelt a Bronze Bar")`.

| Call | What it gives you |
|---|---|
| `AdventureGuide.tiers`, `tier(number)`, `currentTier` | The tiers in order; `currentTier` is the first whose golden path is not done |
| `AdventureGuide.paths`, `path(name)`, `nodes`, `node(name)` | Every path and node, found by the name the guide shows |
| `AdventureGuide.trackedNode` | The node tracked on the HUD, or null |
| `AdventureGuide.isOpen`, `selectedTier`, `selectedNode` | The journey window and what it shows |
| `tier.isGoldenPathComplete`, `tier.isComplete` | The tier's golden path done / every node done |
| `tier.nodes`, `tier.goldenPath` | Its nodes as laid out (`column`, `row`, `goldenPath`) / just the golden path |
| `node.status`, `node.isComplete` | `COMPLETE`, `INCOMPLETE` or `UNKNOWN` |
| `node.location`, `node.achievement`, `node.quest`, `node.path` | Where it happens, the achievement or quest behind it, the path it opens |

A node is checked from what its row names: a quest, a skill level, total level,
a number of skills at a level, a var reaching a value, or an achievement whose
requirements are vars, levels and quests. A boss kill or a drop the engine
cannot check yet reports `UNKNOWN` rather than a guess.

Opening and clicking the window wait for the outcome and return whether it
happened:

| Kotlin | Java | Does |
|---|---|---|
| `openAdventureGuide()` | `Wait.openAdventureGuide(ok -> ...)` | Opens the journey window from the achievement tracker or the classic minimap |
| `selectAdventureTier(tier)` | `Wait.selectAdventureTier(tier, ok -> ...)` | Shows that tier, opening the window first |
| `selectAdventureNode(node)` | `Wait.selectAdventureNode(node, ok -> ...)` | Picks the node, switching to its tier first |
| `closeAdventureGuide()` | `Wait.closeAdventureGuide(ok -> ...)` | Closes the window |

```kotlin
val next = AdventureGuide.currentTier?.goldenPath?.firstOrNull { it.status == AdventureNodeStatus.INCOMPLETE }
if (next != null) {
    println("Next step: ${next.name} at ${next.location}")
    selectAdventureNode(next)
}
```

### Achievements

`Achievements` reads every achievement from the game cache and checks it
against the player's live vars, levels and quests, so a script can tell what is
done and what is left without opening the achievements window. A set task such
as "Seers' Village Set Tasks - Easy" lists the tasks that complete it. From Java
the members are static: `Achievements.get(905)`, `Achievements.isComplete(905)`.

| Kotlin | Java | What it gives you |
|---|---|---|
| `Achievements.get(id)`, `Achievements.get(name)` | the same, static | The `Achievement`, or null |
| `Achievements.isComplete(id or name)`, `Achievements.status(id)` | the same, static | `COMPLETE`, `INCOMPLETE` or `UNKNOWN` |
| `achievement.isComplete`, `status` | `isComplete()`, `getStatus()` | Whether the player has done it |
| `achievement.subAchievements` | `getSubAchievements()` | The tasks a set achievement is completed by |
| `achievement.progress` | `getProgress()` | Each counter it waits on: `text`, `current`, `target`, `isMet` |
| `achievement.valueChecks` | `getValueChecks()` | Each var it compares to one value: `text`, the var's `current` value, the `value` named |
| `achievement.name`, `description`, `points` | `getName()`, `getDescription()`, `getPoints()` | As the achievements window shows them |

An achievement that compares a var to one exact value, rather than counting up,
reports `UNKNOWN`: the cache doesn't say how the game combines those checks.
`valueChecks` gives the raw values so a script can read them itself.

```kotlin
val easy = Achievements.get("Seers' Village Set Tasks - Easy") ?: return
for (task in easy.subAchievements.filter { !it.isComplete }) {
    log("${task.name}: ${task.progress.joinToString { "${it.current}/${it.target}" }}")
}
```

```java
Achievement easy = Achievements.get("Seers' Village Set Tasks - Easy");
for (Achievement task : easy.getSubAchievements()) {
    if (task.isComplete()) continue;
    for (AchievementProgress counter : task.getProgress()) LoggingKt.log(this, task.getName() + ": " + counter.getCurrent() + "/" + counter.getTarget());
}
```

### Combat and bossing

Everything a boss script needs is in the API, so no script has to carry its own
copy. It is all Kotlin- and Java-friendly: the managers are plain classes you
call from your loop, and every helper that waits has a `Wait` of the same name.

**Prayers.** `Prayers` lists every prayer in both books, read from the game:
each tier of the boost prayers, Piety, Rigour, Augury, Sanctity, and every curse.
`Prayers.named("Piety")` finds one by the game's spelling, `Prayers.currentBook`
says which book is in use, and `togglePrayer("Piety", true)` turns it on and
waits for the game to agree. A prayer from the other book returns false at once.
`toggleQuickPrayers(true)` uses the player's quick prayers.

| Kotlin | Java | What it gives you |
|---|---|---|
| `Prayers.all()`, `Prayers.inBook(book)`, `Prayers.active()` | the same, static | `PrayerInfo`: `name`, `book`, `level`, `slot`, `active`, `inCurrentBook` |
| `togglePrayer(name or PrayerInfo, on)` | `Wait.togglePrayer(name, on, ok -> ...)` | true once the game shows the change |

**The server tick.** Combat, cooldowns and prayers resolve on the server's
600 ms tick. `delayTicks` is a local timer that drifts away from it within a few
ticks, so anything that must land on a tick boundary counts real ticks instead:

| Kotlin | Java | What it gives you |
|---|---|---|
| `ServerTick.count` | `ServerTick.getCount()` | Server ticks seen so far |
| `ServerTick.millisSinceTick` | `ServerTick.getMillisSinceTick()` | Time since the last tick ended |
| `awaitServerTick()` / `awaitServerTicks(n)` | `Wait.awaitServerTick()` / `Wait.awaitServerTicks(n)` | Wait for the next tick(s) |

**Abilities, prayers and buffs by name.** `Ability` and `Effect` name the common
ones; these reach everything else by the name the game shows (case, the game's
non-breaking spaces and the underscores struct names use do not matter, so
"Scrimshaw Active" finds SCRIMSHAW_ACTIVE):

| Call | What it gives you |
|---|---|
| `castAbility("Greater Flurry")` | Clicks it on the action bar; false when it is not on a bar |
| `abilityUsable(name)` | On a bar, its own cooldown within a tick of ending, and enough adrenaline |
| `abilityReady(name)` / `isOnActionBar(name)` | Off cooldown / on a bar |
| `abilityOnCooldown(name)` | Its own cooldown is running (the global cooldown does not count) |
| `abilityCooldownTicks(name, ignoreGCD)` / `abilityCooldownMillis(name, ignoreGCD)` | Time until it can be used again; 0 when ready |
| `abilityNamed(name)` / `actionBarAbility(name)` | The ability itself: name, adrenaline cost, cooldowns |
| `effectActive("Necrosis")` / `effectActive(id)` | Whether a buff or debuff is on the bar right now |
| `effectStacks(name)` / `effectTimeRemainingMs(name)` | Its stacks, and the time left on it; 0 when it is not up |
| `effectNamed("Necrosis")` / `effectWithId(id)` | The buff or debuff itself: `active()`, `stacks()`, `timeRemainingMs()`, `activeOnOpponent()` |
| `activeEffects()` | Every buff and debuff on the bar right now |
| `hasBuffIcon(graphicId)` / `hasDebuffIcon(graphicId)` | Whether the buff or debuff bar shows an icon drawn with that graphic, whatever put it there |
| `buffBarIcon(graphicId)` / `debuffBarIcon(graphicId)` | That icon: `text` (the timer or stack count drawn over it, such as "38m" or "12"), `graphicId` and the `icon` component; null when it is not shown |
| `buffBarIcons()` / `debuffBarIcons()` | Every icon on each bar right now |
| `activityBuffBarIcon(graphicId)` / `activityBuffBarIcons()` | The same for the row a boss fight shows under its health bar, beside the phase and enrage: the boss's own buffs and their counts |
| `equipFromInventory(name)` | Wields, wears or equips an inventory item |

Prayers and curses on the action bar are cast the same way:
`castAbility("Soul Split")`.

The bar icon calls read the bars themselves, so they work for icons a boss or
an item puts up that no `Effect` describes. The graphic id is the icon's
`graphic` gameval; Java imports them from `BuffBarsKt`:

```kotlin
val darkness = hasBuffIcon(30122)
val vengeanceCooldown = debuffBarIcon(14423)?.text   // "12", or null when it is ready
```

```java
boolean darkness = BuffBarsKt.hasBuffIcon(30122);
BarIcon cooldown = BuffBarsKt.debuffBarIcon(14423);
String left = cooldown == null ? null : cooldown.getText();
```

A boss's own buffs sit on the activity bar under its health bar, with their
count drawn over the icon. Read them the same way, by the icon's graphic:

```kotlin
for (icon in activityBuffBarIcons()) log("boss buff ${icon.graphicId}: ${icon.text}")
```

```java
for (BarIcon icon : BuffBarsKt.activityBuffBarIcons()) LoggingKt.log(this, "boss buff " + icon.getGraphicId() + ": " + icon.getText());
```

**A boss's own vars.** The game keeps vars on NPCs too, and many bosses hold their
current mechanic, phase and timers there, often seconds before the animation that
shows it. `Cache` is in `world.projectx.cache`:

| Call | What it gives you |
|---|---|
| `npc.getVarBit("name")` | The NPC varbit with that gameval name; throws when there is none |
| `npc.getVarBit(id)` / `npc.getVar(id)` | The same by id, and a whole var |
| `Cache.npcVarbit("name")` | The varbit itself, or null when there is none |

A var the game has not set on that NPC reads 0. Names can lag behind a game
update, so check `Cache.npcVarbit` first when the script can manage without:

```kotlin
val mechanic = Cache.npcVarbit("egwd_wen_boss_current_active_mechanic")
val next = if (mechanic == null) 0 else combatTarget?.getVarBit(mechanic.id) ?: 0
```

```java
VarBitType mechanic = Cache.npcVarbit("egwd_wen_boss_current_active_mechanic");
NPC boss = getCombatTarget();
int next = mechanic == null || boss == null ? 0 : boss.getVarBit(mechanic.getId());
```

**Rotations.** Build a rotation as a list of steps and let a `RotationManager`
walk it. `execute()` never blocks: call it every loop alongside everything else
you watch, and it fires the next step only once the previous step's wait has
passed. Mechanics, food and movement can interrupt it on any tick and it
resumes where it left off. Ability steps never click an ability that is not
ready, so a missing or cooling ability costs a step, not a stall.

```kotlin
val opener = listOf(
    RotationStep.ability("Bloat").waitTicks(3),
    RotationStep.ability("Death Skulls").waitTicks(4),
    RotationStep.ability("Finger of Death")
        .onlyIf { Effect.NECROSIS.stacks >= 6 }
        .otherwise("Touch of Death"),
    RotationStep.inventory("Adrenaline renewal").waitTicks(1),
    RotationStep.custom("Target boss") { findClosestNPC("Raksha")?.interact("Attack") == true },
    RotationStep.improvise(CombatStyle.NECROMANCY, spend = true),
)
val rotation = RotationManager()

override suspend fun loop() {
    rotation.load(opener)          // loading the rotation already running changes nothing
    rotation.execute()
}
```

A step waits 3 server ticks unless given `waitTicks` or `waitMillis`. `onlyIf`
guards a step: when it fails, `otherwise(...)` runs instead, or the step is
skipped without waiting. `improvise` casts the style's filler (Necromancy:
executes, stack spenders, conjure commands, builders) and repeats until you load
another rotation. `recentSteps` lists what fired, for an overlay.

**Prayer flicking.** `PrayerFlicker` keeps the right protection prayer up: a
default prayer while nothing threatens, and the highest-priority live threat's
prayer otherwise. Call `update()` every loop; `missingPrayers` names any prayer
it needs that is not on an action bar.

```kotlin
val flicker = PrayerFlicker(
    Prayer.SOUL_SPLIT,
    listOf(
        PrayerThreat.projectile("Magic orb", Prayer.DEFLECT_MAGIC, projectileId = 1234).priority(2),
        PrayerThreat.animation("Slam", Prayer.DEFLECT_MELEE, npcId = 5678, range = 20, 9012).delayTicks(1),
        PrayerThreat.condition("Enrage", Prayer.DEFLECT_RANGE) { bossHealthPercent < 25 }.durationTicks(3),
    ),
)
```

More ways to describe a threat:

| Call | Live while |
|---|---|
| `PrayerThreat.projectile(name, prayer, id, lockedOnPlayer = true)` | A projectile with that id is locked onto the player, so one flying at a minion or another player is ignored |
| `PrayerThreat.projectile(name, prayer, setOf(id1, id2), range, lockedOnPlayer)` | Any of several projectile ids is in flight |
| `PrayerThreat.animation(name, prayer, setOf(npc1, npc2), range, anim1, anim2)` | Any of several NPC ids plays any of the animations, for bosses with many minion ids |
| `PrayerThreat.dynamic(name, listOf(Prayer.DEFLECT_MAGIC, Prayer.DEFLECT_RANGE)) { ... }` | The block returns a prayer; it returns null when there is no threat. Use it when the prayer is only known at the time, such as two Jads alternating styles |

A dynamic threat only ever uses the prayers you list, so the flicker can tell
when the right one is already up; a prayer outside the list counts as no threat.
`threat.currentPrayer()` tells you what any threat calls for right now.

`protectionPrayerFor(style)` gives the protection prayer against a
`CombatStyle` on the player's current prayer book: `PROTECT_MAGIC` on normal
prayers, `DEFLECT_MAGIC` on curses. Pass `curses = true` or `false` to choose
the book yourself.

```kotlin
val jads = PrayerThreat.dynamic("Jads", listOf(Prayer.DEFLECT_MAGIC, Prayer.DEFLECT_RANGE)) {
    val jad = findClosestNPC(JAD, 30) ?: return@dynamic null
    when (jad.animationId) {
        JAD_MAGIC -> protectionPrayerFor(CombatStyle.MAGIC)
        JAD_RANGED -> protectionPrayerFor(CombatStyle.RANGED)
        else -> null
    }
}.priority(15).durationTicks(4)
```

`canUseProtectionPrayers` says whether protection prayers can be used right
now; it is false while an attack has blocked them.

**Target debuffs.** `Effect.BLOAT`, `Effect.DEATH_MARK` and `Effect.HAUNTED`
name the Necromancy debuffs on your target, alongside `Effect.VULNERABILITY`
and `Effect.STUNNED`. Read them with `activeOnOpponent`, for example
`if (Effect.BLOAT.notActiveOnOpponent) castAbility("Bloat")`.

**The extra action button.** Some fights show an extra button beside the
action bar, such as Igneous Vengeance against TzKal-Zuk. `extraActionVisible`
says whether it is on screen, and `clickExtraAction()` presses it, returning
false without pressing when it is not there. Confirm on the fight's own
outcome, and don't press it again on every pass while you wait for that:

```kotlin
if (energyFull && clickExtraAction()) delayUntil(gaussian(1800L, 90_000L)) { !extraActionVisible }
```

**Death's Office.** `inDeathsOffice` says whether the player is in Death's
Office after dying. `reclaimFromDeath()` reclaims the lost items, paying from
the coffer and confirming the payment if the game asks. It gives the office a
few ticks to settle first, waits on every click, and returns true once the
window has closed. Call it again on the next pass when it returns false.

```kotlin
if (inDeathsOffice) {
    if (reclaimFromDeath()) WarsRetreat.teleport()
    return
}
```

`recoverFromDeath()` does the whole trip: it reaches Death through the War's
Retreat portal (teleporting to War's Retreat first if needed), reclaims and
confirms the fee, leaves through the hourglass, takes the first respawn point
and walks an account's first death through Death's tutorial. It returns a
`Deaths.Result`: `RECLAIMED`, `NOTHING_TO_RECLAIM`, `NEEDS_COINS`,
`NO_DEATH_FOUND` or `TIMED_OUT`. `Deaths.itemsHeld` and `Deaths.needsRecovery`
are safe to check on start, since what Death holds survives logout;
`Deaths.step()` is one non-blocking pass for a tick worker.

**Instance anchors.** An instance lands somewhere new each time, so a boss
script measures its arena from something that always stands in the same place
in it, such as an NPC or a loc that never moves. `InstanceAnchor` holds that
tile and converts offsets from it:

| Call | What it gives you |
|---|---|
| `InstanceAnchor.ofNpc(id, range)` / `InstanceAnchor.ofLoc(id, range)` | An anchor on the nearest such NPC or loc, or null when there is none |
| `InstanceAnchor.of(npc)` / `InstanceAnchor(x, y, plane)` / `InstanceAnchor(tile)` | An anchor on an entity or a tile you already have |
| `anchor.tile(dx, dy)` / `anchor.worldX(dx)`, `anchor.worldY(dy)` | The world tile at an offset from the anchor |
| `anchor.offsetX(x)`, `anchor.offsetY(y)` | How far a world tile is from the anchor |
| `anchor.contains(x, y, minDx, minDy, maxDx, maxDy)` / `anchor.contains(tile, ...)` / `anchor.containsPlayer(...)` | Whether a tile, or the player, is inside a rectangle given in offsets, edges included |
| `anchor.area(minDx, minDy, maxDx, maxDy)` | That rectangle as an `Area.Rectangular` |

```kotlin
val anchor = InstanceAnchor.ofNpc(ARENA_ANCHOR) ?: return
if (!anchor.containsPlayer(-15, -35, 15, -4)) return
walkTo(anchor.tile(9, -21), false)
```

Offsets are plain translations, so an anchor assumes the arena is not rotated.

**Throwing bombs.** The Herblore combat bombs, `HerbBomb.VULNERABILITY`,
`HerbBomb.POISON` and `HerbBomb.STICKY`, are thrown two ways:

| Kotlin | Java | What it does |
|---|---|---|
| `throwBomb(bomb)` | `HerbBombsKt.throwBomb(bomb)` | The bomb's Throw option, which hits the NPC you are fighting. Does nothing without a combat target |
| `throwBombAt(bomb, tile)` | `HerbBombsKt.throwBombAt(bomb, x, y, plane)` | Use on the bomb, then a click on the tile, the way a player throws one at the ground |
| `throwStickyBomb(tile)` / `throwStickyBomb()` | `HerbBombsKt.throwStickyBomb(x, y, plane)` / `HerbBombsKt.throwStickyBomb()` | A Sticky bomb at a tile, binding enemies in its area, or at your target |
| `bomb.count`, `bomb.itemId` | `bomb.getCount()`, `bomb.getItemId()` | How many the backpack holds, and the bomb's item id |
| `item.useOn(tile)` | `item.useOnTile(x, y, plane)` | Any item used on the ground at a tile |

Each returns whether the clicks went out: false when no bomb is in the backpack,
or when the tile is on another floor or more than 20 tiles away. Wait on the
bomb's count dropping to know it was thrown. Improved-recipe bombs are made as
the plain bomb, so these cover every recipe level.

Tiles are absolute, so a tile inside an instance works just the same. Measure it
from an anchor:

```kotlin
val before = HerbBomb.STICKY.count
if (throwStickyBomb(anchor.tile(4, -12))) delayUntil(1200) { HerbBomb.STICKY.count < before }
```

```java
int before = HerbBomb.STICKY.getCount();
if (HerbBombsKt.throwStickyBomb(anchor.worldX(4), anchor.worldY(-12), anchor.getPlane()))
    return Wait.until(() -> HerbBomb.STICKY.getCount() < before, 1200);
```

**Aiming Surge.** Surge and Escape fly the way the player faces.
`faceTile(x, y)` steps one tile toward a point, along the nearest of the eight
directions, and waits for the step to land, which leaves the player facing
that way. `surgeToward(x, y)` does that and casts Surge the moment the step
lands, returning whether the player surged. It does nothing when Surge is not
on an action bar or is cooling down. Both take a `Tile` in Kotlin too.

```kotlin
if (quakeIncoming) surgeToward(anchor.worldX(0), anchor.worldY(-6))
```

**Supplies.** `CombatSupplies` eats, drinks and keeps buffs up at thresholds you
set: food, blubber jellyfish, brews, Enhanced Excalibur, prayer restores, the
ancient elven ritual shard, and a War's Retreat teleport when there is nothing
left. `keepUp(listOf(BuffRequest(...)))` keeps buffs up and switches toggle buffs
off once you stop requesting them. Call `update()` every loop.

```kotlin
val supplies = CombatSupplies(
    food = Threshold.percent(60),
    jellyfish = Threshold.percent(70),
    prayerPotion = Threshold.fixed(300),
)
supplies.keepUp(listOf(
    BuffRequest("Overload", Effect.OVERLOADED.type, { drinkOverload() }, refreshAtMillis = 15_000),
))
```

**Eating on your own.** `eatFood()` presses the action bar's Eat Food and
returns false, without pressing it, when the backpack has no food left;
`foodInBackpack` counts what is there (anything with an Eat option). Check the
return value so a script that runs dry restocks or falls back instead of eating
nothing:

```kotlin
if (healthPercent < 40 && !eatFood()) castAbility(Ability.WARS_RETREAT_TELEPORT)
```

**War's Retreat.** One call runs the whole trip between kills: it teleports
there if needed, loads the last preset (entering your bank PIN if the bank asks
for it), restores prayer at the altar, fills adrenaline at the crystal, summons
conjures, prebuilds on a dummy, and enters the boss portal. Each stop runs only
when enabled and still needed, and waits on its own outcome.

```kotlin
val trip = WarsRetreatTrip(portalName = "Portal (Raksha)", summonConjures = true, bankPin = settings.bankPin.value.ifBlank { null })
if (runWarsRetreatTrip(trip)) { /* through the portal */ }
```

A trip remembers the stops it has finished, so a pass that returns before the
portal carries on from where it stopped instead of loading the preset again.
`trip.completed` is that set, and `trip.reset()` clears it if you want the next
run to start over.

**Conjures.** `summonConjures()` raises the undead army and waits for all three
to stand, returning whether they did; `conjuresUp` says whether they already
are. Useful outside a trip too - conjures summoned in a boss lobby are fresh
for the kill, where ones raised at War's Retreat have already been ticking.

Set `trip.advancedMovement = true` to move the way players do: a Dive from the
teleport arrival to the bank, then Surge and Dive north to the crystal or boss
portal. `trip.advancedMovementChance` (0-100) sets how often each shortcut is
taken. Surge and Dive (or Bladed Dive) must be on an action bar; when either is
cooling down, the trip walks.

**Bank PIN.** `enterBankPin(pin)` enters a four-digit PIN on the PIN screen,
waiting for each digit to register; it returns straight away when the screen is
not open. `BankPin.isOpen` and `BankPin.digitsEntered` report the screen.

**Nearest bank.** `openNearestBank(bankPin)` opens the bank in reach, or walks
to the nearest bank in `Banks` and opens that, typing `bankPin` if the bank asks
(leave it null to let the player type it). It returns whether the bank opened.
`findNearestBank()` compares walking routes to the few closest banks and returns
the shortest as a `BankSite` (`name`, `tile`); `Banks.entries` lists them all.

```kotlin
if (openNearestBank(settings.bankPin.value.ifBlank { null })) depositBankInventory()
```

It banks across a counter too, as at the Grand Exchange, where the bankers
can't be walked up to.

**Load Last Preset at the nearest bank.** `loadLastPresetNearestBank()` clicks
Load Last Preset on the bank in reach, or walks to the nearest bank in `Banks`
and clicks it there. It returns true once the preset was clicked; the preset
loads without opening the bank, so wait for the backpack to change to know it
landed.

```kotlin
if (inventory.isFull) {
    val before = inventory.map { it.id to it.amount }
    if (loadLastPresetNearestBank()) delayUntil(gaussian(16_000L, 9_000_000L)) { inventory.map { it.id to it.amount } != before }
}
```

**Withdrawing by id.** `withdrawBankItem(itemId, amount)` withdraws one exact
item while the bank is open, where a name could match several (a strung and an
unstrung amulet, or two snelms). `amount` is 1, 5, 10 or 50, or 0 (the default)
for all of it; any other amount returns false. It returns whether the click
went through, so wait for the backpack to change before counting on it. Items
far down a large bank work too.

```kotlin
if (withdrawBankItem(1698, 1)) delayUntil(gaussian(2400L, 360_000L)) { inventory.any { it.id == 1698 } }
```

**Items' own bank options.** Some items add their own options to the bank's
backpack, such as an essence pouch's "Fill" or an ore box's "Empty - ore".
`bankInventoryOption(itemId, option)` clicks one by name while the bank is
open, and returns false when the item isn't there or has no such option:

```kotlin
for (pouch in inventory.filter { it.name.endsWith("pouch") }) bankInventoryOption(pouch.id, "Fill")
```

## 3. The one habit that matters

**React to outcomes. Never sleep a fixed amount and hope.**

Both examples wait on an experience drop, which returns when the game actually
granted experience. A fixed three-second delay would be wrong twice over: too
short and you act before the action finished, too long and you idle obviously.

Every wait takes a timeout, so a missed interaction cannot hang the script.

| Kotlin | Java | Waits until |
|---|---|---|
| `delayUntil(timeout) { ... }` | `Wait.until(() -> ..., timeout)` | the predicate becomes true |
| `delayWhile(timeout) { ... }` | `Wait.whileTrue(() -> ..., timeout)` | the predicate becomes false |
| `waitForXPDrop()` | `Wait.xpDrop()` | experience is granted |
| `waitForEvent(timeout) { ... }` | `Wait.event(e -> ..., timeout)` | a matching event arrives |
| `waitUntilIdle(maxTicks, checks)` | `Wait.untilIdle(maxTicks, checks)` | the player stops moving and animating |
| `delay(mean, variance)` | `Wait.ms(mean, variance)` | a randomised pause elapses |
| `delayTicks(ticks, jitterMs)` | `Wait.ticks(ticks, jitterMs)` | game ticks elapse |

The second habit: **never interact without a minimum interval.** A loop that
interacts and returns is re-entered on the next tick. Without a delay on every
path, including early returns, that is click spam.

Use the randomised forms rather than a constant. A delay that is always exactly
400ms is a recognisable pattern.

## 4. State machines, for anything with phases

Kotlin scripts with distinct phases should extend `StateMachineScript` rather
than driving flags by hand:

```kotlin
class MyScript : StateMachineScript<MyScript>() {
    override fun getStartState(): State<MyScript> = Gathering
}

private object Gathering : State<MyScript>() {
    override suspend fun MyScript.checkNext(): State<MyScript>? =
        if (inventory.isFull) Banking else null

    override suspend fun MyScript.stateLoop() {
        // one phase's behaviour
    }
}
```

`checkNext()` returns the next state or null to stay put. `stateLoop()` is that
state's body.

Java scripts extend `JavaStateMachineScript` and write each phase as a
`JavaState`, most neatly as enum constants. `checkNext()` works the same way,
and `onLoop()` is the phase's body, returning its wait:

```java
public class MyScript extends JavaStateMachineScript<MyScript> {
    @Override
    public JavaState<MyScript> getStartState() {
        return Phase.GATHERING;
    }
}

enum Phase implements JavaState<MyScript> {
    GATHERING {
        public JavaState<MyScript> checkNext(MyScript script) {
            return getInventory().isFull() ? BANKING : null;
        }

        public Wait onLoop(MyScript script) {
            return interactClosestObject("Tree", "Chop down") ? Wait.xpDrop() : Wait.ms(320, 200);
        }
    },
    BANKING {
        public JavaState<MyScript> checkNext(MyScript script) {
            return getInventory().isEmpty() ? GATHERING : null;
        }

        public Wait onLoop(MyScript script) {
            return Wait.webWalk(3185, 3436, 0);
        }
    }
}
```

A state can also override `onEvent(script, event)` to see the events that
arrive while it is current.

Kotlin's `Traversal` builder, which strings walking and interaction steps into a
state, has no Java form: in Java, write those steps as a `Wait.sequence`.

## 5. Give the user settings

Implement `ConfigurableScript` and declare config items as fields. They appear
in the script's settings panel automatically. This works in both languages:

```kotlin
class MyScript : Script(), ConfigurableScript {
    private val dropLogs = BooleanConfigItem(
        name = "Drop logs",
        description = "Drop instead of banking.",
        initialValue = true,
    )
}
```

```java
public class MyScript extends JavaScript implements ConfigurableScript {
    private final BooleanConfigItem dropLogs =
        new BooleanConfigItem("Drop logs", "Drop instead of banking.", true);
    private final IntConfigItem range = new IntConfigItem("Range", "Search range in tiles.", 20);
}
```

Available types are `BooleanConfigItem`, `IntConfigItem`, `StringConfigItem`,
`OptionsConfigItem`, `EnumConfigItem`, `MultiSelectConfigItem`,
`InfoDisplayConfigItem` and `ConfigSection`. Read a value with `.value`, or
`getValue()` from Java. The trailing constructor arguments are optional in both
languages.

`MultiSelectConfigItem` lets the user tick any number of choices; its value is
the `Set<String>` they ticked. Give it a fixed list, or add a button that fills
the list, such as the NPCs nearby. A ticked choice stays listed when a later
scan no longer finds it, and a long list gets a search box:

```kotlin
val targets = MultiSelectConfigItem("Targets", "NPCs to fight.")
    .withScan("Scan nearby") { attackableNpcNamesNearby(20) }
val prayers = MultiSelectConfigItem("Prayers", "Prayers to keep on.", Prayers.all().map { it.name }.distinct())

if (targets.isSelected(npc.name())) { /* fight it */ }
```

```java
private final MultiSelectConfigItem targets = new MultiSelectConfigItem("Targets", "NPCs to fight.")
    .withScan("Scan nearby", () -> attackableNpcNamesNearby(20));
```

Buttons beside settings (`withAction` and `withScan`) run on the game thread,
so they can read NPCs, objects and the player safely.

Settings are saved as the user changes them and restored on the next run, even
after the client restarts. They are stored by field name, so renaming a field
or changing its type puts that one setting back to your default.

### Keeping settings in their own class

A script with many settings can put them in a `ConfigHolder` instead of opening
with a wall of fields. Declare the holder as a field and the engine finds its
items - in the panel, in what it saves and in the reset button - exactly as if
they were the script's own:

```kotlin
class MinerSettings : ConfigHolder {
    val ore = ConfigSection("Ore", "What to mine and what to do with it.")
    val bankOre = BooleanConfigItem("Bank the ore", "Off drops it.", true)
    val range = IntConfigItem("Range", "Search range in tiles.", 20)
}

class Miner : Script(), ConfigurableScript {
    private val settings = MinerSettings()

    override suspend fun loop() {
        if (settings.bankOre.value) bank()
    }
}
```

A holder may hold further holders. Items inside one are stored under
`<holder field>.<item field>`, so two holders can use the same field name, and
settings saved before you moved your items into a holder are still read back.

### Settings that change while the script runs

The panel redraws itself on every change, so nothing is needed to make a toggle
show. A running script is edited in place: read `.value` when you use a setting,
rather than copying it into a variable at start, and a change takes effect on the
next loop. To react to a change straight away, give the script a public
`onConfigUpdated()`; the engine calls it after every edit:

```kotlin
fun onConfigUpdated() {
    if (!settings.useVeng.value) vengeanceTimer.reset()
}
```

```java
public void onConfigUpdated() {
    if (!settings.useVeng.getValue()) vengeanceTimer.reset();
}
```

To show a setting only when another one is on, implement
`ConfigVisibilityProvider` on the script. It is asked for each item by its field
name (the field inside a `ConfigHolder`, without the holder's name) and hidden
items reappear as soon as the setting they depend on changes:

```kotlin
class Sanctum : Script(), ConfigurableScript, ConfigVisibilityProvider {
    private val settings = SanctumConfig()

    override fun isConfigItemVisible(fieldName: String, item: ConfigItem<*>) = when (fieldName) {
        "bonfirePreset" -> settings.useBonfirePreset.value
        else -> true
    }
}
```

```java
@Override
public boolean isConfigItemVisible(String fieldName, ConfigItem<?> item) {
    return !fieldName.equals("bonfirePreset") || settings.useBonfirePreset.getValue();
}
```

## 6. Show an overlay

Override `render()` to draw a window of your own or to mark things in the game
world. The engine calls it every frame, so read state there but do not act on
it.

Kotlin builds windows with `ImGuiDsl`:

```kotlin
override fun render() {
    ImGuiDsl.window("My Script") {
        section("Status")
        text("Logs: $logs")
        xpProgressBar(Skill.WOODCUTTING)
        button("Stop") { stop() }
    }
    ImGuiDsl.backgroundDrawList {
        tile(targetTile, ImGuiColors.GREEN)
    }
}
```

Java uses `Overlay`, whose builders take the scope as their first argument and a
lambda for the content:

```java
import static com.projectx.ui.backend.dsl.Overlay.*;

@Override
public void render() {
    window("My Script", w -> {
        section(w, "Status");
        text(w, "Logs: " + logs);
        xpProgressBar(w, Skill.WOODCUTTING);
        button(w, "Stop", this::stop);
    });
    backgroundDrawList(draw -> draw.tile(targetX, targetY, 0, ImGuiColors.INSTANCE.getGREEN()));
}
```

`Overlay` covers the controls scripts use:

| Kind | What `Overlay` has |
|---|---|
| Text | `text`, `section`, `separator`, `sameLine`, `spacing`, `progressBar`, `xpProgressBar`, `image` |
| Controls | `button`, `checkbox`, `inputText` (with `INPUT_` flags such as `INPUT_PASSWORD`), `inputTextMultiline`, `inputInt`, `inputFloat2` to `inputFloat4`, `sliderInt`, `sliderFloat`, `combo`, `selectable` |
| Layout | `group`, `child`, `collapsingHeader`, `treeNode`, `table`, `properties` with `row` and `valueRow`, `tabBar` with `tabItem`, `listBox`, `styleColor`, `itemWidth` |
| Popups | `openPopup`, `popup`, `popupModal`; close one from inside with `closeCurrentPopup()` on its scope |
| Menus and dialogs | `menuBar`, `menu`, `menuItem`, `contextMenuItem`, `contextMenuWindow`, `contextMenuVoid`; `confirmationDialog`, `inputDialog`, `choiceDialog`; `tooltip`, `setTooltip`, `itemTooltip` |
| More inputs | `colorEdit3`, `colorEdit4`, `colorPicker4` (`COLOR_` flags), `dragFloat`, `dragInt`, `rangeSliderFloat`, `rangeSliderInt` (`SLIDER_` flags), `arrowButton` (`DIR_`), `iconButton`, `imageButton`, `checkboxGrid`, `multiSelectListBox` (with `indexSetState`) |
| More layout | `indent`, `unindent`, `columns`, `nextColumn`, `setColumnWidth`, `pushItemWidth`, `popItemWidth`, `setNextItemWidth`, `styleVar`, `alignTextToFramePadding`, `isItemHovered`, `isItemClicked` (`MOUSE_` buttons) |
| Window setup | `window(title, flags, open, content)` for a window with a close button; `setNextWindowPos` (with a pivot) and `setNextWindowSize`, and their `Unsafe` forms that may leave the screen; flags as ints: `WINDOW_NO_RESIZE`, `WINDOW_ALWAYS_AUTO_RESIZE`, `COND_FIRST_USE_EVER` and the rest |
| State | `persistentState`, `boolState`, `intState`, `floatState`, `stringState`, for values that last between frames |

Java cannot import `ImGuiTexture`: its package, `com.projectx.ui.backend.native`,
has `native` in its name, which Java reserves. Get a texture with
`graphicTexture(id)` or `textureFromPath(path)` and hold it in a `var` local,
then pass it to `image`, `iconButton` or `imageButton`.

### Marking tiles in the world

Inside `backgroundDrawList` (Kotlin `ImGuiDsl.backgroundDrawList { }`, Java
`backgroundDrawList(draw -> ...)`) the draw scope marks places in the game world.
Each call works out the height of the ground itself, so a marker sits on the
floor wherever it is: on the surface, on a raised platform or in an instance.

| Kotlin | Java | What it draws |
|---|---|---|
| `tile(tile, colour)` | `draw.tile(x, y, plane, colour)` | One tile, outlined and lightly filled |
| `tileArea(tile, size, colour)` | `draw.tileArea(x, y, plane, size, colour)` | A `size` x `size` footprint from its south-west tile, such as a big NPC |
| `textOnTile(tile, colour, text)` | `draw.textOnTile(x, y, plane, colour, text)` | Text just above a tile |

**The third argument of Kotlin's `tile(tile, colour, …)` is a height, not a line
width.** It is the ground height in the game's own units (512 to a tile), and it
replaces the height the engine would work out. Leave it out. Pass it only when
you already hold the exact height, such as an NPC's own, to put a marker under
something that stands above the floor. A small number like `2f` pins the marker
near sea level, so on a raised floor or in an instance it is drawn below the
floor. Outlines are always 2 pixels wide; there is no thickness to set.

```kotlin
override fun render() {
    ImGuiDsl.backgroundDrawList {
        dodgeTile?.let { tile(it, ImGuiColors.RED) }
        for (marker in markers) {
            tile(marker.tile, ImGuiColors.YELLOW)
            textOnTile(marker.tile, ImGuiColors.YELLOW, marker.id.toString())
        }
    }
}
```

```java
@Override
public void render() {
    backgroundDrawList(draw -> {
        for (Marker marker : markers) {
            draw.tile(marker.x, marker.y, marker.plane, ImGuiColors.INSTANCE.getYELLOW());
            draw.textOnTile(marker.x, marker.y, marker.plane, ImGuiColors.INSTANCE.getYELLOW(), String.valueOf(marker.id));
        }
    });
}
```

### Panels drawn with Compose (Kotlin)

The overlay itself is drawn with [Compose](https://www.jetbrains.com/compose-multiplatform/),
and a Kotlin script can draw its panel the same way. The engine shows it as a card
beside the other script windows, in the overlay's look. Implement `ComposePanel`
and write `Panel()` as an ordinary composable:

```kotlin
class MyFisher : Script(), ComposePanel {
    private var status by mutableStateOf("Starting")
    private var spot by mutableStateOf("Net")
    private val freeSlots by live(28) { inventory.freeSlots }

    override suspend fun loop() {
        status = "Fishing"
        if (interactClosestNPC("Fishing spot", spot)) waitForXPDrop(Skill.FISHING)
    }

    @Composable
    override fun Panel() {
        Row(horizontalArrangement = Arrangement.spacedBy(16.dp)) {
            Stat("Status", status, color = Palette.running)
            Stat("Free slots", freeSlots.toString())
        }
        Dropdown(spot, listOf("Net", "Bait", "Lure"), { spot = it })
        ActionButton("Stop", { stop() })
    }
}
```

**`Panel()` must never read the game.** It runs on the render thread while the
game thread is changing the game's memory, so a read there can see a half-written
value or crash the client. Give the panel state it can simply display:

- `mutableStateOf` properties that `loop()` writes. The panel redraws when they change.
- `live(initial) { ... }`, which runs its block on the game thread, every 250 ms
  unless you pass `everyMillis`, and holds the result as state. Use it for values
  the panel shows but `loop()` does not otherwise track, like free slots or hitpoints.

Button handlers and other callbacks also run on the render thread. Setting state
from them is fine, as the `Dropdown` above does. For anything that acts on the
game, set a flag and let `loop()` act on it.

`panelTitle` overrides the card's title, which is the script's name otherwise. A
panel that throws is taken down and logged, and the other cards keep drawing.

The overlay's own components are there to use, so a panel matches the rest of the
UI:

| Package | What it has |
|---|---|
| `com.projectx.ui.compose.components` | `Stat`, `ProgressBar`, `ActionButton` (with `ButtonTone`), `IconButton`, `Pill`, `Toggle`, `ToggleChip`, `Dropdown`, `Segmented`, `PillTabs`, `IntSlider`, `NumberInput`, `TextInput`, `TextArea`, `ColorField`, `MenuButton`, `Card`, `Section`, `SettingRow`, `Hint`, `Readout`, `DataTable` with `TableColumn`, `EmptyState`, `Divider` |
| `com.projectx.ui.compose.theme` | `Palette` for the overlay's colours, and `LocalType` for its text styles |

Plain Compose (`Row`, `Column`, `BasicText`, `Canvas` and the rest) works too.
Text fields take an `OverlayText` (in `com.projectx.ui.compose`). Keep it in a
property, such as `private val note = OverlayText.of(setting(""))`, rather than making
one inside `Panel()`. A new one each frame would lose the keyboard focus.

The build needs the Compose compiler plugin and Compose itself. Compose is
`compileOnly` for the same reason as the API, since the engine already ships it.
Keep the versions below matched to the engine; release notes say when they change.

```kotlin
plugins {
    kotlin("jvm") version "2.4.0"
    kotlin("plugin.compose") version "2.4.0"
}

repositories {
    mavenCentral()
    google()
    // ... the script-api repository as above
}

dependencies {
    compileOnly("org.jetbrains.compose.desktop:desktop:1.12.1")
}
```

Java scripts, and Kotlin scripts that prefer it, keep using `render()` with
`ImGuiDsl` or `Overlay` as above. Those windows are drawn as Compose cards too, so
they get the same look without changing anything.

### Experience per hour

For a skilling script, `SkillTracker` does the tracking and gives you a finished
readout: runtime, level and levels gained, XP gained and per hour, time to the
next level, a progress bar, and any counts you report.

In a Compose panel, read it on the game thread with `live` and show the snapshot
with `SkillTrackerReadout`:

```kotlin
class MyWoodcutter : Script(), ComposePanel {
    private val tracker = SkillTracker(Skill.WOODCUTTING)
    private val progress by live(SkillTrackerSnapshot()) { tracker.snapshot() }

    override suspend fun loop() {
        // ...
        if (logCut) tracker.add("Logs")
    }

    @Composable
    override fun Panel() = SkillTrackerReadout(progress)
}
```

`tracker.snapshot()` reads the game, so it belongs in `live`, never inside
`Panel()`. Java scripts, and Kotlin scripts still on `render()`, draw the same
readout as a window:

```kotlin
override fun render() = tracker.window("My Woodcutter")
```

```java
private final SkillTracker tracker = new SkillTracker(Skill.WOODCUTTING);

@Override
public void render() {
    tracker.window("My Woodcutter");
}
```

Give it no skills to show every skill that gains experience. It starts
measuring the first time it is drawn while you are logged in; `reset()` starts
again. To put it inside a window of your own, call `tracker.draw(scope)`. The
numbers are there too: `xpGained`, `xpPerHour`, `levelsGained`,
`millisToLevel`, `countOf`, `countPerHour` and `runtimeMillis`.

## 7. Run it

```bash
./gradlew installScripts
```

That builds the jar and copies it to `~/.projectx/scripts/dev/`, the folder for
scripts you build yourself. Kotlin and Java scripts ship in the same jar and are
discovered the same way. Start the engine, or click **Reload** in the overlay,
then open **Scripts > Local**: your scripts are listed there, apart from the
Library and the Store, which only hold what the store installs. A local build of
a script that is also on the store shows separately and never replaces the
store's copy. It still runs only once your account has the script on the store:
bought, written by you, or as an admin. A free trial does not count.

Over MCP, `start_script` takes `"Name (local)"` or `"Name (store)"` to pick a
copy; a bare name prefers your local build.

To find the ids a script needs, turn on **Settings > Hover details** in the
overlay and hold CTRL over an interface, item, NPC, ground item or object. A
card shows its ids, gameval names, actions and tile, and a rune pouch in the
backpack lists its runes. Press C while holding CTRL to copy the card.

While iterating, rebuild and hot-reload rather than restarting the client.

## 8. Distributing

Your jar is yours. Building against the API asks nothing of you in return: you don't have
to open-source what you write or contribute it back.

Two practical notes. Scripts are compiled JVM bytecode, so a jar is
decompilable — treat obfuscation as a speed bump, not protection. And the API
tracks the engine build, so a jar built against one release is not guaranteed to
load against another. Say which engine version yours targets, and rebuild when
it moves.

[SHARING-SCRIPTS.md](SHARING-SCRIPTS.md) covers handing out or selling a jar in
full: how the engine loads it, building a jar that works on someone else's PC,
obfuscation, and what buyers should know.
