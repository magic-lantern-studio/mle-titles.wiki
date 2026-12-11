The Hello World Title shows the text "Hello World!" on the 3D Set of an Inventor Stage. This page discusses how to build the HelloWorld program and run it on the Linux Platform. The program plays the title from its Digital Workprint, as the Rehearsal Player does; to play the title with the Rehearsal Player instead, see [Hello World for Rehearsal Player](Hello-World-for-Rehearsal-Player).

The title is in the "_Titles/helloWorld/rehearsal_" directory of mle-titles.

>[!Note]
> This is not a mastered title (with Digital Playprint). It is a title that can use the Digital Workprint directly.

## Table of Contents
* [The Title](#the-title)
  * [Digital Workprint](#digital-workprint)
* [Build the Hello World Title](#build-the-hello-world-title)
  * [Prerequisites](#prerequisites)
  * [Using the Makefile](#using-the-makefile)
  * [Using CMake](#using-cmake)
* [Execute the Hello World Title](#execute-the-hello-world-title)
  * [Title Options](#title-options)
  * [Execute with the Rehearsal Player](#execute-with-the-rehearsal-player)
* [Unit Tests](#unit-tests)
* [Continuous Integration](#continuous-integration)

# The Title

| File | Contents |
|------|----------|
| `workprints/HelloWorld.dwp` | the Digital Workprint |
| `build/linux/LabelWidget/LabelWidgetActor/LabelWidgetActor.cpp` | the `LabelWidgetActor`, which holds the text of the label and where it is drawn |
| `build/linux/LabelWidget/LabelWidgetRole/LabelWidgetRole.cpp` | the `LabelWidgetRole`, built on the SDK's `Mle3dRole`, which draws the text with Open Inventor (an `SoText2` in Times-Roman, 24 points) |
| `build/linux/LabelWidget/include` | the headers of the actor and role |
| `build/linux/LabelWidget/CMakeLists.txt` | builds the actor and role as modules for the program and the Rehearsal Player |
| `build/linux/HelloWorld/src/helloWorld.cpp`, `title.cpp`, `callback.cpp` | the program: it loads the workprint and runs the title loop |
| `build/linux/HelloWorld/CMakeLists.txt` | builds the program |

The program creates the Inventor Stage itself, loads the workprint and its first scene, and runs the loop of the title. Its loop handles the X events and Xt timers as soon as they come, plays a frame (the scheduled phases), and waits until the next frame is due, at 60 frames a second. The actor and role are not linked with the program: they are loaded from "_$MLE_ROOT/lib/rehearsal_" when the workprint names them.

## Digital Workprint

The workprint has:

* The Stage `MyStage` (`MleIvStage`, the Inventor Stage, a window of 640 by 480 pixels) with the 3D Set `3dSet` (`Mle3dSet`). It includes "_Parts/sets/workprints/MleIv3dSet.wpf_" from $MLE_WORKPRINTS, which the mle-parts install.
* The Scene `scene1` with the Group `group1`, of one Actor, `label` (`LabelWidgetActor`, with the role `LabelWidgetRole` on `3dSet`), and its properties:

| Property | Type | Value |
|----------|------|-------|
| `id` | `string` | `LabelWidget` |
| `position` | `MlVector2` | `0.5 0.5` |
| `text` | `string` | `Hello World!` |

# Build the Hello World Title

## Prerequisites

The Magic Lantern SDK must be installed in $MLE_ROOT: the Core libraries, the Runtime Engine and the loaders (in "_$MLE_ROOT/lib/rehearsal_"), and the parts (mle-parts: the Inventor Stage, the 3D and 2D Sets and Roles, and the media references, which the program is linked with). Coin, SoXt, FreeImage, Motif and Xt must be found (see [CMake Build Instructions](CMake-Build-Instructions)).

## Using the Makefile

Go to "_$MLE_HOME/build/linux_" and run:
~~~~~
make -f Makefile.titles helloWorld_install
make -f Makefile.titles helloWorldProgram_install
~~~~~

The first builds and installs the `LabelWidgetActor` and `LabelWidgetRole` modules in "_$MLE_ROOT/lib/rehearsal_", and their headers in "_$MLE_ROOT/include/mle_". The second builds and installs the program as "_$MLE_ROOT/bin/rehearsal/helloWorld_". Both are built with CMake, in Release and Debug; the Debug modules have the postfix `d` (_LabelWidgetActord.so_). `make -f Makefile.titles install` builds all the Linux titles, these included, and `helloWorld_uninstall` and `helloWorldProgram_uninstall` remove what they installed.

## Using CMake

The Makefile runs two CMake projects, which can also be built by hand. From the "_mle-titles_" directory:
~~~~~
cmake -S Titles/helloWorld/rehearsal/build/linux/LabelWidget -B build/labelWidget \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT;$COIN_ROOT;$SOXT_ROOT"
cmake --build build/labelWidget --parallel 4
cmake --install build/labelWidget

cmake -S Titles/helloWorld/rehearsal/build/linux/HelloWorld -B build/helloWorld \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT;$COIN_ROOT;$SOXT_ROOT"
cmake --build build/helloWorld --parallel 4
cmake --install build/helloWorld
~~~~~

A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) links the Debug libraries and parts (with the postfix `d`), which must be installed.

# Execute the Hello World Title

An X server is needed (use `xvfb-run` if there is none). After the title has been built and installed:
~~~~~
export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib:$COIN_ROOT/lib:$SOXT_ROOT/lib
export MLE_WORKPRINTS=$MLE_ROOT/include
cd $MLE_HOME/Titles/helloWorld/rehearsal
$MLE_ROOT/bin/rehearsal/helloWorld workprints/HelloWorld.dwp
~~~~~

The title opens a window of 640 by 480 pixels ("_Magic Lantern - Inventor Stage_") and shows the text "Hello World!". Closing the window ends the title. The workprint is named relative to the current directory: run the program from "_$MLE_HOME/Titles/helloWorld/rehearsal_", or give the full path of "_HelloWorld.dwp_". If the workprint cannot be loaded (it is missing, or has an error), the program prints "_helloWorld ERROR: cannot load the Digital Workprint ..._" and exits with the status 1.

To show another text, copy the workprint and change the `text` property of the actor.

## Title Options

Run without a workprint, the program prints its usage and exits with the status 1:
~~~~~
Syntax:   helloWorld [-v] <workprint>

          -v           Be verbose
          <workprint>  Digital Workprint for title

Function: Execute the helloWorld Magic Lantern title.
~~~~~

## Execute with the Rehearsal Player

The Rehearsal Player plays the same workprint, loading the actor and role from "_$MLE_ROOT/lib/rehearsal_":
~~~~~
$MLE_ROOT/bin/rehearsal/player workprints/HelloWorld.dwp
~~~~~

# Unit Tests

The unit tests of the title are in "_Titles/test/linux/titleTest_" of mle-titles, with the other tests of the titles: "_testLabelWidget.cxx_" tests the actor and role of the title, and "_testHelloWorld.cxx_" runs the title. There are 25 of them:

| Tests | Number | What they check |
|-------|-------:|-----------------|
| `LabelWidgetTest` | 13 | the `LabelWidgetActor` starts with its defaults; its properties (`id`, `position` and `text`, which may be empty) are read back as they are set, and a property that is not known changes nothing; the `LabelWidgetRole` starts with a default label, is attached to its actor, and ignores an attribute that is not known; `init` puts the properties in the scene graph, and a new text or position changes it; an edit of the text or the position reaches the role; the role keeps an empty label when it has no text |
| `HelloWorld` | 3 | the program and the Rehearsal Player show the label: a window of 640 by 480 pixels whose picture is not blank, with no DWP input error, that plays until it is stopped; a different text in the workprint changes the picture, and the same workprint gives the same picture |
| `HelloWorldCommandLine` | 6 | the program prints its usage without a workprint, with two, and for an option that is not known; it accepts the `-v` option; it fails on a workprint that does not exist and on one with an error |
| `HelloWorldEnding` | 3 | closing the window ends the program, and the player; the program waits for events instead of spinning (it uses little of the processor) |

They run the installed program, player and modules, so the SDK (Makefile.cmake) and the titles (Makefile.titles) must be installed in $MLE_ROOT, and they need a display. They are built and run with _Makefile.tests_, from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests titles-test_check_release
~~~~

which builds and installs the Test Title, builds the tests, and runs all of them (use `titles-test_check` for Release and Debug). To run only the Hello World tests, run ctest in the build directory:
~~~~
$ cd $MLE_HOME/Titles/test/linux/titleTest_release
$ ctest -R "LabelWidgetTest|HelloWorld" --output-on-failure
~~~~

Under Xvfb, prefix the ctest command with `xvfb-run -a -s "-screen 0 1280x1024x24"` (_Makefile.tests_ does this when `xvfb-run` is installed). Run the tests one at a time, as ctest does by default: the ones that take a picture of the window share the display. See [Unit Testing for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform) for the dependencies and the CMake commands to build the tests by hand, and [Continuous Integration](Continuous-Integration#coverage-results) for how much of the title the tests cover.

# Continuous Integration

[Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-ubuntu-24.04.yml) builds the `LabelWidget` actor and role and the HelloWorld program, in Release and Debug. The unit tests run the program and the Rehearsal Player on the workprint (the label that they show, a different text, closing the window), the program's command line (its usage, the `-v` option, and workprints that are missing or have an error) and its use of the processor, and test the actor and role themselves. See [Continuous Integration](Continuous-Integration).
