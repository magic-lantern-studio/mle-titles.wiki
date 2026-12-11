The Test Title is a small Magic Lantern title with content, made for the tests of mle-titles. Its Digital Workprint has a Stage, a Set and a Group of three Actors, two of which have a Role on the Set. The Actors, Roles and the Set record what they do, so a test can check that the title was loaded, initialized and played as it should be. This page discusses how to build the title and run it on the Linux Platform, with the Magic Lantern Rehearsal Player and with the Magic Lantern Runtime Engine.

The title is in the "_Titles/test/linux/testTitle_" directory of mle-titles. Unlike the [Null Title](Null-Title-for-Linux-Platform), whose Group is empty, it exercises the loading of Actors, their properties and their Roles, the attaching of the Roles to the Set, and the scheduler.

## Table of Contents
* [The Title](#the-title)
  * [Digital Workprint](#digital-workprint)
  * [What the Title Records](#what-the-title-records)
* [Rehearsal Player Variant](#rehearsal-player-variant)
  * [Build for the Rehearsal Player](#build-for-the-rehearsal-player)
  * [Execute with the Rehearsal Player](#execute-with-the-rehearsal-player)
* [Runtime Variant](#runtime-variant)
  * [Build for the Runtime Engine](#build-for-the-runtime-engine)
  * [Execute with the Runtime Engine](#execute-with-the-runtime-engine)
* [Tests](#tests)

# The Title

| File | Contents |
|------|----------|
| `workprints/testTitle.dwp` | the Digital Workprint |
| `src/TestTitle.h` | the declarations of the Actor, Role and Set, and the function that records |
| `src/TestTitleActor.cpp` | `TestTitleActor`, with an integer property `id` |
| `src/TestTitleRole.cpp` | `TestTitleRole`, a Role that records each frame |
| `src/TestTitleSet.cpp` | `TestTitleSet`, a Set that records the Roles attached to it |
| `src/main.cpp`, `src/title.cpp`, `src/callback.cpp`, `src/callback.h` | the program: it loads the Digital Playprint and runs the title loop (a copy of the program of the Null Title) |
| `CMakeLists.txt` | the runtime variant: masters the workprint and builds the title |
| `rehearsal/CMakeLists.txt` | the rehearsal variant: builds the Actor, Role and Set as modules |

## Digital Workprint

The workprint has a Stage (`MleIvStage`, the Inventor Stage, a window of 640 by 480 pixels) with the Set `theSet`, and one Scene with one Group of three Actors:

| Actor | `id` | Role |
|-------|------|------|
| `first` | 1 | `TestTitleRole` on `theSet` |
| `second` | 2 | `TestTitleRole` on `theSet` |
| `third` | 3 | none |

## What the Title Records

Each Actor, Role and the Set add lines to the file named by the environment variable `TITLE_TEST_RECORD`, if it is set:

| Line | Recorded by |
|------|-------------|
| `set init` | the Set, when it is initialized |
| `attach <id>` | the Set, when the Role of the Actor with that `id` is attached to it |
| `init <id>` | the Actor, when it is initialized |
| `frame <id> <n>` | the Actor, in the _n_th frame (the Actor phase of the scheduler) |
| `role <id> <n>` | the Role, in the _n_th frame (the Role phase of the scheduler) |

The first Actor that is initialized ends the title after it has played `TITLE_TEST_FRAMES` frames (one, if the variable is not set). The title also ends when its window is closed.

For `TITLE_TEST_FRAMES=2` the record is:

~~~~~
set init
attach 1
attach 2
init 1
init 2
init 3
frame 1 1
frame 2 1
frame 3 1
role 1 1
role 2 1
frame 1 2
frame 2 2
frame 3 2
role 1 2
role 2 2
~~~~~

# Rehearsal Player Variant

The Rehearsal Player plays the Digital Workprint directly. The Actor, Role and Set are loaded by the player as modules, by the name of their class: `TestTitleActor`, `TestTitleRole` and `TestTitleSet`. The names begin with `TestTitle` because the player loads a class by its name from "_$MLE_ROOT/lib/rehearsal_", where the unit tests of the Runtime Engine also have a `TestActor` of their own.

## Build for the Rehearsal Player

The Magic Lantern Core and the Rehearsal Player must be installed in `$MLE_ROOT` (see [CMake Build Instructions](CMake-Build-Instructions)). Then, from the `mle-titles` directory:

~~~~~
cmake -S Titles/test/linux/testTitle/rehearsal -B build/testTitleRehearsal \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT
cmake --build build/testTitleRehearsal --parallel 4
cmake --install build/testTitleRehearsal
~~~~~

This installs `TestTitleActor.so`, `TestTitleRole.so` and `TestTitleSet.so` in "_$MLE_ROOT/lib/rehearsal_". A Debug build has the postfix `d` (`TestTitleActord.so`). The workprint is not mastered.

## Execute with the Rehearsal Player

An X server is needed (use `xvfb-run` if there is none).

~~~~~
export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib:/usr/local/lib
export TITLE_TEST_RECORD=/tmp/testTitle.record
export TITLE_TEST_FRAMES=3
$MLE_ROOT/bin/rehearsal/player Titles/test/linux/testTitle/workprints/testTitle.dwp
cat /tmp/testTitle.record
~~~~~

The player opens the window of the Inventor Stage (it shows nothing: the title has nothing to draw), plays three frames, and ends. Without `TITLE_TEST_FRAMES` it plays one frame and ends; with a large number (`TITLE_TEST_FRAMES=2000000000`) it plays until the window is closed.

# Runtime Variant

The Runtime Engine plays a Digital Playprint, which is made from the workprint by the mastering tools. The Actor, Role and Set are compiled into the title, and the tables that find them are generated.

## Build for the Runtime Engine

The Magic Lantern Core (with the mastering tools of mle-core-dpp), the Runtime Engine, the loaders and the Inventor Stage must be installed in `$MLE_ROOT` (see [CMake Build Instructions](CMake-Build-Instructions)). Then, from the `mle-titles` directory:

~~~~~
cmake -S Titles/test/linux/testTitle -B build/testTitle \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT;$HOME/coin_install;$HOME/soxt_install"
cmake --build build/testTitle --parallel 4
cmake --install build/testTitle
~~~~~

Building does these steps, which are those of [Null Title for Linux Platform](Null-Title-for-Linux-Platform) (`MLE_WORKPRINTS` is `$MLE_ROOT/include`, and the files are made in the `gen` directory of the build directory):

1. `gengroup`, `genscene` and `genmedia` make the id headers (`actorid.h`, `groupid.h`, `sceneid.h`), the chunks (`group1.chk`, `scene1.chk`, `theSet.chk`) and the Bill of Materials (`testTitle.BOM`).
2. `gentables` makes `mltables.cxx`, the tables of the classes and properties of the title.
3. `genppscript` makes the script `testTitle.py` and `mlchunk.h` and `mlchunk.cxx`; `gendpp` runs the script and makes the Digital Playprint `testTitle.dpp`.
4. The title is compiled from the generated files, the Actor, Role and Set, and the title's own `main.cpp`, `title.cpp` and `callback.cpp` (copied from the Null Title, so the Test Title builds without it), and linked with the Runtime Engine and the Inventor Stage.

`testTitle` and `testTitle.dpp` are installed in "_$MLE_ROOT/bin/runtime_".

A class of the title needs, in the runtime variant, its own `getProperty` and `setProperty` (the generated tables call them); `TestTitleActor` defines them for both variants.

## Execute with the Runtime Engine

~~~~~
export LD_LIBRARY_PATH=$MLE_ROOT/lib/runtime:$MLE_ROOT/lib:$HOME/coin_install/lib:$HOME/soxt_install/lib
export TITLE_TEST_RECORD=/tmp/testTitle.record
export TITLE_TEST_FRAMES=3
$MLE_ROOT/bin/runtime/testTitle $MLE_ROOT/bin/runtime/testTitle.dpp
cat /tmp/testTitle.record
~~~~~

The title opens the window of the Inventor Stage, plays three frames, and ends. It prints its usage with no playprint, or with more than one, and an error if the file is missing or is not a Digital Playprint.

# Tests

The tests of the title are in "_Titles/test/linux/titleTest_" (`testTestTitle.cxx`), and run in the [Continuous Integration](Continuous-Integration) unit test workflow:

* the mastering tools make the tables and the Digital Playprint of the workprint, and the tables and the ids have the three Actors and the classes;
* the runtime title initializes its Actors, attaches the Roles of the first two, plays every Actor and Role in each frame, and ends after the frames asked for;
* the runtime title ends when its window is closed, plays frames at the rate of its loop (it waits for events and does not use the processor all the time), and fails on a file that is not a playprint;
* the Rehearsal Player plays the workprint with the same record, and ends when its window is closed.
