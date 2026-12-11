The HelloCube title is an application that displays a green cube.
It does not use the default Magic Lantern SDK stage and set (MleIvStage,
Mle3dSet): it has its own, and its role is built on the SDK's Mle3dRole.
The title provides an example how to write an application from scratch,
targeting an Open Inventor platform and reading the title contents from
a Magic Lantern Digital Workprint ("_Titles/helloCube/rehearsal/workprints/HelloCube.dwp_").

The HelloCube includes the following part implementations:
* CubeStage - an Open Inventor stage
* CubeSet - a 3D set managing the Open Inventor scene graph
* CubeRole - a 3D role used to render the Open Inventor cube
* CubeActor - a actor defining the cube's behavior

The title is played by the HelloCube program (`helloCube`), which is linked with the stage, set and role, or by the Rehearsal Player, which loads them as modules.

>[!Note]
> This is not a mastered title (with Digital Playprint). It is a title that can use the Digital Workprint directly.

## Table of Contents

* [Build the Hello Cube Title](#build-the-hello-cube-title)
  * [Build Instructions for Linux Platform](#build-instructions-for-linux-platform)
    * [Using CMake](#using-cmake)
  * [Build Instructions for Qt Platform](#build-instructions-for-qt-platform)
* [Execute the Hello Cube Title](#execute-the-hello-cube-title)
  * [Execute from CLI](#execute-from-cli)
  * [Execute from Eclipse IDE](#execute-from-eclipse-ide)
* [Unit Tests](#unit-tests)
* [Continuous Integration](#continuous-integration)

# Build the Hello Cube Title

These instructions are used to build the Hello Cube demo.

## Build Instructions for Linux Platform

First build the Magic Lantern SDK for the Linux platform (see [SDK Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform)).

To build the Hello Cube demo artifacts for the Linux platform, go to _$MLE_HOME/build/linux_ and run:
~~~~~
make -f Makefile.titles helloCube_install
make -f Makefile.titles helloCubeProgram_install
~~~~~

The first builds and installs the CubeStage, CubeSet, CubeRole and CubeActor modules in the _$MLE_ROOT/lib/rehearsal_ directory. The second builds and installs the HelloCube program as _$MLE_ROOT/bin/rehearsal/helloCube_; it is linked with the stage, set and role, so `helloCubeProgram_install` installs them first. Both are built with CMake, in Release and Debug; the Debug modules have the postfix `d` (_CubeStaged.so_). `make -f Makefile.titles install` builds all the Linux titles, these included, and `helloCube_uninstall` and `helloCubeProgram_uninstall` remove what they installed.

### Using CMake

The Makefile runs two CMake projects, which can also be built by hand. Coin, SoXt, Motif and Xt must be found (see [CMake Build Instructions](CMake-Build-Instructions)). From the "_mle-titles_" directory:
~~~~~
cmake -S Titles/helloCube/rehearsal/build/linux -B build/helloCube \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT;$COIN_ROOT;$SOXT_ROOT"
cmake --build build/helloCube --parallel 4
cmake --install build/helloCube

cmake -S Titles/helloCube/rehearsal/build/linux/HelloCube -B build/helloCubeProgram \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT;$COIN_ROOT;$SOXT_ROOT"
cmake --build build/helloCubeProgram --parallel 4
cmake --install build/helloCubeProgram
~~~~~

The program needs the Core libraries, the Runtime Engine and the loaders in $MLE_ROOT, the parts that the cube role and stage use (the Inventor stage, the 3D and 2D sets and roles, and the media references, from mle-parts), and the cube stage, set and role.

## Build Instructions for Qt Platform

First build the Magic Lantern SDK for the Qt platform (see [SDK Build Environment for Qt Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Qt-Linux-Platform))

Second, build the Cube title components. There are four QtCreator projects, one for each component:

* CubeStage - _$MLE_HOME/Titles/helloCube/qt/stages/CubeStage/CubeStage.pro_
* CubeSet - _$MLE_HOME/Titles/helloCube/qt/sets/CubeSet/CubeSet.pro_
* CubeRole - _$MLE_HOME/Titles/helloCube/qt/roles/CubeRole/CubeRole.pro_
* CubeActor - _$MLE_HOME/Titles/helloCube/qt/actors/CubeActor/CubeActor.pro_

These projects can be built and installed by changing your directory to _$MLE_HOME/build/linux_. Run "**make -f Makefile.qt \<component\>**" where \<component\> is 

* CubeStage_install - Installs CubeStage in _$MLE_ROOT/lib/mle/qt/inventor_
* CubeSet_install - Installs CubeSet in _$MLE_ROOT/lib/mle/qt/inventor_
* CubeRole_install - Installs CubeRole in _$MLE_ROOT/lib/mle/qt/inventor_
* CubeActor_install - Installs CubeActor in _$MLE_ROOT/lib/mle/qt/inventor_

Third, build the helloCube title. Go to _$MLE_HOME/build/linux_. Run "**make -f Makefile.qt helloCube**.

>
> [!NOTE]
> This third step will also build and install the title components. So, technically, you don't need to execute the second step above.
>

# Execute the Hello Cube Title

## Linux Platform (not using Qt)

There are two ways to execute the Hello Cube title, either from the Linux command shell or using the Eclipse IDE.

### Execute from CLI

To run from a command shell:
~~~~~
export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib:$COIN_ROOT/lib:$SOXT_ROOT/lib
export MLE_WORKPRINTS=$MLE_ROOT/include
cd $MLE_HOME/Titles/helloCube/rehearsal
$MLE_ROOT/bin/rehearsal/helloCube workprints/HelloCube.dwp
~~~~~

You should see a green cube in a window of 640 by 480 pixels ("_Magic Lantern - Inventor Stage_"). Closing the window ends the title. The workprint is named relative to the current directory: run the program from _$MLE_HOME/Titles/helloCube/rehearsal_, or give the full path of _HelloCube.dwp_. If the workprint cannot be loaded (it is missing, or has an error), the program prints "_helloCube ERROR: cannot load the Digital Workprint ..._" and exits with the status 1.

The Rehearsal Player plays the same workprint, loading the cube modules from _$MLE_ROOT/lib/rehearsal_:
~~~~~
$MLE_ROOT/bin/rehearsal/player workprints/HelloCube.dwp
~~~~~

#### Title Options

The command line options are:

~~~~~
Syntax:   helloCube [-v] <workprint>

          -v           Be verbose
          <workprint>  Digital Workprint for title

Function: Execute the helloCube Magic Lantern title.
~~~~~

### Execute from Eclipse IDE

To execute the title from the Eclipse IDE, you must first create a Run Configuration.

TBD

## Execute from QtCreator Run UI

TBD

# Unit Tests

The unit tests of the title are in "_Titles/test/linux/titleTest_" of mle-titles, with the other tests of the titles: "_testCube.cxx_" tests the classes of the title, and "_testHelloCube.cxx_" runs the title. There are 31 of them:

| Tests | Number | What they check |
|-------|-------:|-----------------|
| `CubeActorTest` | 8 | the `CubeActor` starts as a green unit cube at the origin; its properties are read back as they are set, and a property that is not known changes nothing; its `CubeRole` starts red and with its cube; `init` puts the properties in the scene graph, and new values or an edit of a property change it; a geometry or color with fewer than three values is left out |
| `CubeSetTest` | 8 | the `CubeSet` is added to the stage and leaves it when it is deleted; the camera is perspective until the switch is changed, and the headlight follows it; a Role attached to the Set, or to another Role, is in the right place of its scene graph; the position is a property, and a property that is not known changes nothing |
| `CubeStageTest` | 5 | the `CubeStage` has its window on the display and gives its platform data; the size is a property; the events are left to the viewer; the stage renders its Sets |
| `HelloCube` | 6 | the Rehearsal Player plays "_HelloCube.dwp_": it shows a green cube that does not fill the 640 by 480 window, a bigger cube shows more pixels, and the color of the workprint is the color of the cube; closing the window ends the player; the player waits for events instead of spinning; it fails on a workprint that names a Stage that does not exist |
| `HelloCubeProgram` | 4 | the `helloCube` program shows the cube and plays until it is stopped; it fails on a workprint that does not exist and on one with an error; closing the window ends it |

They run the installed player and program and the cube modules, so the SDK (Makefile.cmake) and the titles (Makefile.titles) must be installed in $MLE_ROOT, and they need a display. They are built and run with _Makefile.tests_, from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests titles-test_check_release
~~~~

which builds and installs the Test Title, builds the tests, and runs all of them (use `titles-test_check` for Release and Debug). To run only the Hello Cube tests, run ctest in the build directory:
~~~~
$ cd $MLE_HOME/Titles/test/linux/titleTest_release
$ ctest -R "CubeActorTest|CubeSetTest|CubeStageTest|HelloCube" --output-on-failure
~~~~

Under Xvfb, prefix the ctest command with `xvfb-run -a -s "-screen 0 1280x1024x24"` (_Makefile.tests_ does this when `xvfb-run` is installed). Run the tests one at a time, as ctest does by default: the ones that take a picture of the window share the display. See [Unit Testing for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform) for the dependencies and the CMake commands to build the tests by hand, and [Continuous Integration](Continuous-Integration#coverage-results) for how much of the title the tests cover.

# Continuous Integration

[Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-ubuntu-24.04.yml) builds the cube modules and then the HelloCube program, in Release and Debug. The unit tests run both the Rehearsal Player and the program on the workprint: the cube that they show and closing the window; for the program, workprints that are missing or have an error; for the player, the size and color of the cube and that it waits for events instead of spinning. See [Continuous Integration](Continuous-Integration).
