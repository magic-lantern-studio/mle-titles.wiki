The Moving Teapot Title (mtea) shows a teapot that spins on the 3D Set of an Inventor Stage. This page discusses how to master the title, build it and run it with the Magic Lantern Runtime Engine on the Linux Platform. To play the same title with the Rehearsal Player instead, see [Moving Teapot Title for Rehearsal Player](Moving-Teapot-Title-for-Rehearsal-Player).

The runtime title is in the "_Titles/mtea/linux_" directory of mle-titles. It is mastered from the same Digital Workprint as the rehearsal title, "_Titles/mtea/src/mtea.dwp_", for the tags `linux:inventor`.

## Table of Contents
* [The Title](#the-title)
  * [Digital Workprint](#digital-workprint)
* [Build the Moving Teapot Title](#build-the-moving-teapot-title)
  * [Prerequisites](#prerequisites)
  * [Using CMake](#using-cmake)
  * [Mastering the Title](#mastering-the-title)
* [Execute the Moving Teapot Title](#execute-the-moving-teapot-title)
* [Continuous Integration](#continuous-integration)

# The Title

| File | Contents |
|------|----------|
| `src/mtea.dwp` | the Digital Workprint, shared with the Rehearsal Player and the BRender title |
| `src/spinnera.cxx`, `src/spinnera.h` | the `SpinnerActor`, which turns its model a little in each frame |
| `media/teapot.iv` | the teapot model, in Open Inventor format |
| `linux/CMakeLists.txt` | masters the workprint and builds the runtime title |
| `linux/src/main.cpp`, `title.cpp`, `callback.cpp` | the program: it loads the Digital Playprint and runs the title loop |
| `build/linux/CMakeLists.txt` | the `SpinnerActor` module for the Rehearsal Player, and its workprints |

The program is that of the [Null Title](Null-Title-for-Linux-Platform), with the `SpinnerActor` compiled in. Its loop handles the X events and Xt timers as soon as they come, plays a frame (the scheduled phases), draws the Stage, and waits until the next frame is due, at 60 frames a second.

## Digital Workprint

The workprint has items for several platforms, chosen by their tags. For `linux:inventor`, the mastering tools take:

* The Stage `inventor` (`MleIvStage`, the Inventor Stage, a window of 640 by 480 pixels) with the 3D Set `teaSet` (`Mle3dSet`, the Inventor 3D Set, which has a headlight that follows the camera).
* The Scene `Scene1` with the Group `g0`, of three Actors:

| Actor | Class | What it does |
|-------|-------|--------------|
| `escapeKeyActor` | `MleEscapeActor` | meant to end the title when the Escape key is pressed |
| `a0` | `SpinnerActor` | the teapot (`Mle3dRole` on `teaSet`), spun about its vertical axis in each frame |
| `a1` | `Mle3dCameraActor` | the camera (`Mle3dRole` on `teaSet`) |

* The Media Reference `teapot` (`Mle3dModelMediaRef`), whose Linux target is "_../media/teapot.iv_", relative to the "_src_" directory.

The texture of the teapot (`mandrill`) is tagged only for BRender and the Rehearsal Player, so the runtime title draws the teapot without it.

# Build the Moving Teapot Title

## Prerequisites

The Magic Lantern SDK must be installed in $MLE_ROOT: the Core libraries, the Runtime Engine, the loaders, the mastering tools (mle-core-dpp), and the parts (mle-parts: the Inventor Stage, the 3D Set and Role, the camera and escape actors and the model media reference). Coin, SoXt, Motif and Xt must be found (see [CMake Build Instructions](CMake-Build-Instructions)).

The workprint includes "_SpinnerActor.wpd_" from "_$MLE_ROOT/include/Titles/mtea/src_", which the `SpinnerActor` build installs. Build and install it first. From the "_mle-titles_" directory:
~~~~~
cmake -S Titles/mtea/build/linux -B build/mtea \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT;$COIN_ROOT;$SOXT_ROOT"
cmake --build build/mtea --parallel 4
cmake --install build/mtea
~~~~~

## Using CMake

The CMake project in "_Titles/mtea/linux_" masters the workprint in the "_gen_" directory of the build directory, and builds the title from the generated files. The source tree is not changed. From the "_mle-titles_" directory:
~~~~~
cmake -S Titles/mtea/linux -B build/mteaRuntime \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT;$COIN_ROOT;$SOXT_ROOT"
cmake --build build/mteaRuntime --parallel 4
cmake --install build/mteaRuntime
~~~~~

This installs "_mtea_" and "_mtea.dpp_" in "_$MLE_ROOT/bin/runtime_". A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) links the Debug libraries and parts (with the postfix `d`), which must be installed.

## Mastering the Title

CMake runs the mastering tools in "_Titles/mtea/src_", because the workprint names its media relative to that directory, with `MLE_WORKPRINTS` set to "_$MLE_ROOT/include_" and the output in the "_gen_" directory of the build directory. To run them by hand, from "_Titles/mtea/src_", with "_$MLE_ROOT/bin_" in your $PATH:
~~~~~
export MLE_WORKPRINTS=$MLE_ROOT/include
mkdir -p gen
gengroup -l -d gen linux:inventor mtea.dwp actorid.h groupid.h
genscene -l -d gen linux:inventor mtea.dwp sceneid.h
genmedia -l -d gen linux:inventor mtea.dwp mtea.BOM
gentables -d gen linux:inventor mtea.dwp
genppscript -d gen linux:inventor mtea.dwp mtea.dpp mtea.py mlchunk
gendpp -l -s gen -d gen linux:inventor mtea.dwp gen/mtea.py
~~~~~

The tools make these files:

| Tool | Files |
|------|-------|
| gengroup | `actorid.h`, `groupid.h`, `g0.chk` (the Group), `teaSet.chk` (the Set) |
| genscene | `sceneid.h`, `Scene1.chk` |
| genmedia | `mtea.BOM`, `teapot.chk` (the Media Reference) |
| gentables | `mltables.cxx` |
| genppscript | `mtea.py` |
| gendpp | `mtea.dpp` (the Digital Playprint), `mlchunk.h`, `mlchunk.cxx` |

The title is compiled from `mltables.cxx` and `mlchunk.cxx` with the program and the `SpinnerActor`.

# Execute the Moving Teapot Title

An X server is needed (use `xvfb-run` if there is none). After the title has been built and installed:
~~~~~
export LD_LIBRARY_PATH=$MLE_ROOT/lib/runtime:$MLE_ROOT/lib:$COIN_ROOT/lib:$SOXT_ROOT/lib
$MLE_ROOT/bin/runtime/mtea $MLE_ROOT/bin/runtime/mtea.dpp
~~~~~

The title opens a window of 640 by 480 pixels ("_Magic Lantern - Inventor Stage_") and shows a grey, lit teapot that spins. Closing the window ends the title, as with the Null Title. Run without a Digital Playprint, it prints its usage:
~~~~~
Syntax:  mtea <playprint>

         <playprint>    Digital Playprint generated from mtea.dwp

Function: Execute the mtea Magic Lantern title.

A spinning teapot is displayed.
~~~~~

The Digital Playprint keeps the absolute path of "_teapot.iv_" from the time it was mastered, so the source tree must stay where it was.

# Continuous Integration

[Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-ubuntu-24.04.yml) builds the `SpinnerActor` and then the runtime title, in Release and Debug, and installs them in its artifacts. The title has no tests yet. See [Continuous Integration](Continuous-Integration).
