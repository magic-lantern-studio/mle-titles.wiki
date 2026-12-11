The Moving Teapot Title is a smoke test for Magic Lantern. This page discusses how to build the title and run it using the Magic Lantern Rehearsal Player. To master the title and run it with the Runtime Engine on Linux instead, see [Moving Teapot Title for Linux Platform](Moving-Teapot-Title-for-Linux-Platform), which also describes the workprint.

## Table of Contents
* [Build the Moving Teapot Title](#build-the-moving-teapot-title)
  * [Build Instructions for Linux Platform](#build-instructions-for-linux-platform)
  * [Build Instructions for Windows Platform](#build-instructions-for-windows-platform)
  * [Build Instructions for Qt Platform](#build-instructions-for-qt-platform)
* [Execute the Moving Teapot Title](#execute-the-moving-teapot-title)
  * [Execution Instructions for Linux Platform](#execution-instructions-for-linux-platform)
  * [Execution Instructions for Windows Platform](#execution-instructions-for-windows-platform)
  * [Execution Instructions for Qt Platform](#execution-instructions-for-qt-platform)
  * [Execution Instructions for Eclipse IDE](#execution-instructions-for-eclipse-ide)
* [Unit Tests](#unit-tests)
* [Continuous Integration](#continuous-integration)

# Build the Moving Teapot Title

These instructions are used to build the Moving Teapot demo for the Rehearsal Player. 

## Build Instructions for Linux Platform

  1. First build the Magic Lantern SDK for the Linux platform (see [SDK Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform)).
  2. To build the Moving Teapot demo artifacts for the Linux platform, go to _$MLE_HOME/build/linux_. Run "**make -f Makefile.titles mtea_install**". This builds the SpinnerActor with CMake ("_Titles/mtea/build/linux_"), in Release and Debug, and installs it in the _$MLE_ROOT/lib/rehearsal_ directory (_SpinnerActor.so_; the Debug module has the postfix `d`), its header in _$MLE_ROOT/include/mle_, and the workprints that _mtea.dwp_ includes (_SpinnerActor.wpd_ and _SpinnerActor.wpa_) in _$MLE_ROOT/include/Titles/mtea/src_. "**make -f Makefile.titles mtea_uninstall**" removes them. To build it with CMake by hand, see [Moving Teapot Title for Linux Platform](Moving-Teapot-Title-for-Linux-Platform#prerequisites).

The Rehearsal Player ("_$MLE_ROOT/bin/rehearsal/player_") is built and installed with mle-players, and the parts that the workprint uses (the Inventor Stage, the 3D Set and Role, the camera and escape actors, and the model and texture media references) with mle-parts. The texture of the teapot needs simage, which Coin loads when the title runs (see [Prerequisites](Moving-Teapot-Title-for-Linux-Platform#prerequisites)); without it, the teapot is drawn without its texture.

## Build Instructions for Windows Platform

  1. Use _$MLE_HOME\Titles\mtea\build\msvc15\mtea.sln_ to build the Moving Teapot demo using Visual Studio 2017. The Rehearsal Player only requires the SpinnerActor component to be built since we will not be executing a mastered title. 
  2. Building the Moving Teapot Title for the Rehearsal Player does not involve mastering the title. A Digital Playprint, as discussed in _"$MLE_HOME\Titles\mtea\src\Readme.txt"_, is not required. The Rehearsal Player uses the Digital Workprint directly. 

## Build Instructions for Qt Platform

  1. First build the Magic Lantern SDK for the Qt platform (see [SDK Build Environment for Qt Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Qt-Linux-Platform))
  2. In addition to [Coin v4.0.0](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Linux) and [SoQt v1.6.0](https://github.com/magic-lantern-studio/soqt/wiki/SoQt-1.6.0-Build-Environment-for-Linux), you will need to build and install [simage v1.8.0](https://github.com/magic-lantern-studio/simage/wiki/simage-1.8.0-Build-Instructions-for-Linux)
  3. To build the Moving Teapot demo artifacts for the Qt platform, use _$MLE_HOME/Titles/mtea/build/qt/SpinnerActor/SpinnerActor.pro_. This will build the SpinnerActor DSO.

# Execute the Moving Teapot Title

## Execution Instructions for Linux Platform

An X server is needed (use `xvfb-run` if there is none). To run from a command shell:
~~~~~
export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib:$COIN_ROOT/lib:$SOXT_ROOT/lib:$SIMAGE_ROOT/lib
export MLE_WORKPRINTS=$MLE_ROOT/include
cd $MLE_HOME/Titles/mtea/src
$MLE_ROOT/bin/rehearsal/player mtea.dwp
~~~~~

You should see a rotating teapot with an SGI texture map, in a window of 640 by 480 pixels ("_Magic Lantern - Inventor Stage_"). Closing the window ends the player. Run the player from "_Titles/mtea/src_": the workprint names the teapot and its texture relative to that directory. To check that Coin finds simage, set `COIN_DEBUG_DL=1`, as on the [Linux Platform](Moving-Teapot-Title-for-Linux-Platform#execute-the-moving-teapot-title) page.

If the player stops with "_symbol lookup error: ... SpinnerActor.so: undefined symbol: _ZN12MleScheduler10insertFunc..._", the player is a Debug build and the module a Release one: the Debug Runtime Engine has a different `MleScheduler::insertFunc`. Use the Release player.

## Execution Instructions for Windows Platform

To run from a command shell: 

  1. Make sure that _$MLE_HOME\bin_ and _$MLE_HOME\bin\rehearsal_ are in your PATH 
  2. cd _$MLE_HOME\Titles\mtea\src_
  3. run _"player mtea.dwp"_
  4. you should see a rotating teapot with an SGI texture map

## Execution Instructions for Qt Platform

To run from a command shell:

  1. export LD_LIBRARY_PATH=$MLE_ROOT/lib:$MLE_ROOT/lib/mle/rehearsal:$MLE_ROOT/lib/mle/qt/rehearsal:/usr/local/lib
  2. cd _$MLE_HOME/Titles/mtea/src_
  3. run _"mleplayer mtea.dwp"_
  4. you should see a rotating teapot with an SGI texture map

## Execution Instructions for Eclipse IDE

It is possible to execute the mtea Title from the Eclipse IDE. To do so you will need to create a "Run Configuration". The following images show how to configure the various panels in the Eclipse UI.

### Eclipse Run Configuration - Main Panel

![Run Conficuration Main Panel](https://github.com/magic-lantern-studio/mle-titles/blob/master/Titles/mtea/doc/Mtea_Title_Rehearsal_Player_Eclipse_Run_Configuration_v1.png)

### Eclipse Run Configuration - Arguments Panel

![Run Configuration Arguments Panel](https://github.com/magic-lantern-studio/mle-titles/blob/master/Titles/mtea/doc/Mtea_Title_Rehearsal_Player_Ecipse_Run_Configuration_v2.png)

### Eclipse Run Configuration - Environment Panel

![Run Configuration Environment Panel](https://github.com/magic-lantern-studio/mle-titles/blob/master/Titles/mtea/doc/Mtea_Title_Rehearsal_Player_Eclipse_Run_Configuration_v3.png)

# Unit Tests

The Moving Teapot Title has no unit tests yet: the tests of the titles ("_Titles/test/linux/titleTest_", built and run with _Makefile.tests_) play the workprints of the [Null Title](Null-Title-for-Rehearsal-Player#unit-tests), the HelloWorld title and the HelloCube title with the Rehearsal Player, but not this one. Nothing in the continuous integration plays it either; only the build of the SpinnerActor is checked.

To check the title by hand, play it for five seconds. With the title built and installed as in [Build Instructions for Linux Platform](#build-instructions-for-linux-platform), and the player running in "_$MLE_HOME/Titles/mtea/src_" (use `xvfb-run -a -s "-screen 0 1280x1024x24"` before `timeout` when there is no display):
~~~~
$ export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib:$COIN_ROOT/lib:$SOXT_ROOT/lib:$SIMAGE_ROOT/lib
$ export MLE_WORKPRINTS=$MLE_ROOT/include
$ cd $MLE_HOME/Titles/mtea/src
$ COIN_DEBUG_DL=1 timeout 5 $MLE_ROOT/bin/rehearsal/player mtea.dwp > mtea.log 2>&1; echo $?
124
$ grep -c '"libsimage.so" success' mtea.log
1
$ grep -ciE "Coin (error|warning).*texture|DWP input error" mtea.log
0
~~~~

The status 124 means that the player was still running when `timeout` stopped it; the other two lines show that Coin loaded simage and that there was no texture or workprint error. The player must be the Release one when the SpinnerActor is a Release module (see the troubleshooting note under [Execution Instructions for Linux Platform](#execution-instructions-for-linux-platform)).

# Continuous Integration

[Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-ubuntu-24.04.yml) builds the SpinnerActor, in Release and Debug, and installs it in its artifacts. No test plays the workprint with the Rehearsal Player yet. See [Continuous Integration](Continuous-Integration).
