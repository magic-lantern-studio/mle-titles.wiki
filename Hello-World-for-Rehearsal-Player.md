The Hello World Title is a smoke test for Magic Lantern. This page discusses how to build the title and run it using the Magic Lantern Rehearsal Player. To run it with the HelloWorld program instead, see [Hello World for Linux Platform](Hello-World-for-Linux-Platform), which also describes the workprint and the parts of the title.

## Table of Contents
* [Build the Hello World Title](#build-the-hello-world-title)
  * [Build Instructions for Linux Platform](#build-instructions-for-linux-platform)
  * [Build Instructions for Windows Platform](#build-instructions-for-windows-platform)
  * [Build Instructions for Qt Platform](#build-instructions-for-qt-platform)
* [Execute the Hello World Title](#execute-the-hello-world-title)
  * [Execution Instructions for Linux Platform](#execution-instructions-for-linux-platform)
  * [Execution Instructions for Windows Platform](#execution-instructions-for-windows-platform)
  * [Execution Instructions for Qt Platform](#execution-instructions-for-qt-platform)
* [Unit Tests](#unit-tests)
* [Continuous Integration](#continuous-integration)

# Build the Hello World Title

These instructions are used to build the Hello World demo for the Rehearsal Player. 

## Build Instructions for Linux Platform

  1. First build the Magic Lantern SDK for the Linux platform (see [SDK Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform)).
  2. To build the Hello World demo artifacts for the Linux platform, go to _$MLE_HOME/build/linux_. Run "**make -f Makefile.titles helloWorld_install**". This builds the LabelWidget actor and role with CMake, in Release and Debug, and installs them in the _$MLE_ROOT/lib/rehearsal_ directory (_LabelWidgetActor.so_ and _LabelWidgetRole.so_; the Debug modules have the postfix `d`), and their headers in _$MLE_ROOT/include/mle_. "**make -f Makefile.titles helloWorld_uninstall**" removes them.

The Rehearsal Player (_$MLE_ROOT/bin/rehearsal/player_) is built and installed with mle-players. To build the actor and role with CMake by hand, see [Hello World for Linux Platform](Hello-World-for-Linux-Platform#using-cmake).

## Build Instructions for Windows Platform

TBD

## Build Instructions for Qt Platform

TBD

# Execute the Hello World Title

## Execution Instructions for Linux Platform

To run from a command shell:
~~~~~
export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib:$COIN_ROOT/lib:$SOXT_ROOT/lib
export MLE_WORKPRINTS=$MLE_ROOT/include
cd $MLE_HOME/Titles/helloWorld/rehearsal
$MLE_ROOT/bin/rehearsal/player workprints/HelloWorld.dwp
~~~~~

You should see the text "Hello World!" in a window of 640 by 480 pixels ("_Magic Lantern - Inventor Stage_"). Closing the window ends the player. The player loads the LabelWidget actor and role from _$MLE_ROOT/lib/rehearsal_, and the workprint includes the 3D Set workprint of mle-parts from $MLE_WORKPRINTS. The workprint is named relative to the current directory: run the player from _$MLE_HOME/Titles/helloWorld/rehearsal_, or give the full path of _HelloWorld.dwp_.

## Execution Instructions for Windows Platform

TBD

## Execution Instructions for Qt Platform

TBD

# Unit Tests

The unit tests of the title are in "_Titles/test/linux/titleTest_" of mle-titles, with the other tests of the titles. Two of them play the workprint with the Rehearsal Player, and 13 test the `LabelWidgetActor` and `LabelWidgetRole` modules that the player loads:

| Test | What it checks |
|------|----------------|
| `HelloWorld.ThePlayerShowsTheLabel` | the player plays "_HelloWorld.dwp_" until it is stopped: it shows a window of 640 by 480 pixels, with a picture that is not blank (the text on its background) and no DWP input error |
| `HelloWorldEnding.ThePlayerEndsWhenTheWindowIsClosed` | closing the window ends the player, with status 0 |
| `LabelWidgetTest` (13) | the actor starts with its defaults; its properties (`id`, `position` and `text`, which may be empty) are read back as they are set, and a property that is not known changes nothing; the role starts with a default label, is attached to its actor, and ignores an attribute that is not known; `init` puts the properties in the scene graph, and a new text or position changes it; an edit of the text or the position reaches the role; the role keeps an empty label when it has no text |

The tests of the program that runs the title with the Runtime Engine are on [Hello World for Linux Platform](Hello-World-for-Linux-Platform#unit-tests).

The tests run the installed player and modules, so the SDK (Makefile.cmake) and the titles (Makefile.titles) must be installed in $MLE_ROOT, and they need a display. They are built and run with _Makefile.tests_, from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests titles-test_check_release
~~~~

which builds and installs the Test Title, builds the tests, and runs all of them (use `titles-test_check` for Release and Debug). To run only these tests, run ctest in the build directory:
~~~~
$ cd $MLE_HOME/Titles/test/linux/titleTest_release
$ ctest -R "LabelWidgetTest|HelloWorld\.ThePlayer|HelloWorldEnding\.ThePlayer" --output-on-failure
~~~~

Under Xvfb, prefix the ctest command with `xvfb-run -a -s "-screen 0 1280x1024x24"` (_Makefile.tests_ does this when `xvfb-run` is installed). The player must be of the same build type as the modules (a Debug player loads the Debug modules). See [Unit Testing for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform) for the dependencies and the CMake commands to build the tests by hand, and [Continuous Integration](Continuous-Integration#coverage-results) for how much of the title the tests cover.

# Continuous Integration

[Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-ubuntu-24.04.yml) builds the LabelWidget actor and role in Release and Debug. The unit tests play the workprint with the Rehearsal Player (the label that it shows, closing the window) and test the actor and role themselves. See [Continuous Integration](Continuous-Integration).