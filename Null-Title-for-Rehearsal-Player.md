The Null Title is a smoke test for Magic Lantern. The Null Title exercises a minimal Digital Workprint containing a Stage, a 2D Set and an empty Scene. This page discusses how to build the title and run it using the Magic Lantern Rehearsal Player. To master the title and run it with the Runtime Engine instead, see [Null Title for Linux Platform](Null-Title-for-Linux-Platform).

## Table of Contents
* [Build the Null Title](#build-the-null-title)
* [Execute the Null Title](#execute-the-null-title)
  * [Execution Instructions for Linux Platform](#execution-instructions-for-linux-platform)
  * [Execution Instructions for Qt Platform](#execution-instructions-for-qt-platform)
  * [Execution Instructions for Windows Platform](#execution-instructions-for-windows-platform)
    * [Troubleshooting in Windows](#troubleshooting-in-windows)
  * [Execution Instructions for Eclipse IDE](#execution-instructions-for-eclipse-ide)
* [Unit Tests](#unit-tests)
* [Continuous Integration](#continuous-integration)

# Build the Null Title

These instructions are used to build the Null demo for the Rehearsal Player. 

Building the Null Title for the Rehearsal Player does not involve mastering the title. The Rehearsal Player uses the Digital Workprint directly. Also, the Null Title does not require any additional Actors in order to execute.

The workprint is "_Titles/null/rehearsal/workprints/null.dwp_": the Stage `MyStage` (`MleIvStage`) with the 2D Set `2dSet` (`Mle2dSet`, 640 by 480), and the Scene `scene1` with the empty Group `group1`. It includes "_$MLE_WORKPRINTS/Parts/sets/workprints/MleIv2dSet.wpf_", which mle-parts installs in "_$MLE_ROOT/include/Parts/sets/workprints_".

On Linux, nothing of the title itself is built. What it needs is installed with the SDK: the Rehearsal Player ("_$MLE_ROOT/bin/rehearsal/player_", from mle-players), the Inventor Stage and the 2D Set (mle-parts, in "_$MLE_ROOT/lib/rehearsal_"), and the 2D Set workprint (see [CMake Build Instructions](CMake-Build-Instructions)).

# Execute the Null Title

## Execution Instructions for Linux Platform

An X server is needed (use `xvfb-run` if there is none). To run from a command shell:
~~~~~
export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib:$COIN_ROOT/lib:$SOXT_ROOT/lib
export MLE_WORKPRINTS=$MLE_ROOT/include
cd $MLE_HOME/Titles/null/rehearsal
$MLE_ROOT/bin/rehearsal/player workprints/null.dwp
~~~~~

You should see a black window of 640 by 480 pixels ("_Magic Lantern - Inventor Stage_"), the empty Stage. Closing the window ends the player. The workprint is named relative to the current directory: run the player from "_$MLE_HOME/Titles/null/rehearsal_", or give the full path of "_null.dwp_".

### Troubleshooting

If you see the following DWP error, MLE_WORKPRINTS is not set, or does not name the directory where the Set workprints are installed:

>
> DWP input error: error opening included file $MLE_WORKPRINTS/Parts/sets/workprints/MleIv2dSet.wpf at line 2 of ./workprints/null.dwp
>

Set it to the "_include_" directory of $MLE_ROOT: `export MLE_WORKPRINTS=$MLE_ROOT/include` (for example _/opt/MagicLantern/include_).

If the player prints "_ERROR: workprints/null.dwp is not a valid workprint file._", the workprint was not found: the player is not running in "_$MLE_HOME/Titles/null/rehearsal_". Change to it, or give the full path of the workprint.

## Execution Instructions for Qt Platform

To run from a command shell: 

  1. export LD_LIBRARY_PATH=$MLE_ROOT/lib/mle/qt/rehearsal:$MLE_ROOT/lib/mle/rehearsal:$MLE_ROOT/lib:/usr/local/lib
  2. cd _$MLE_HOME/Titles/null/qt_
  3. run _"mleplayer workprints/null.dwp"_
  4. you should see a black screen in a window (the Inventor Stage).

### Troubleshooting

If you see the following DWP error:

>
> DWP input error: error opening included file $MLE_WORKPRINTS/workprints/MleQt2dSet.wpf at line 2 of ./workprints/null.dwp
>

Then set MLE_WORKPRINTS to "export MLE_WORKPRINTS=/opt/MagicLantern/include/"

## Execution Instructions for Windows Platform

To run from a command shell: 

  1. Make sure that %COINDIR%\bin, _%MLE_ROOT%\bin64_ and _%MLE_ROOT%\bin64\rehearsal_ are in your PATH 
  2. cd _%MLE_HOME%\Titles\null\rehearsal_
  3. run _"player workprints\null.dwp"_
  4. you should see a black screen in a window (the Inventor Stage). 

### Troubleshooting in Windows

#### DWP Input Error

If you see the following DWP error:

>
> DWP input error: error opening included file $MLE_WORKPRINTS/Parts/sets/workprints/MleIv2dSet.wpf at line 2 of ./workprints/null.dwp
>

Then set **MLE_WORKPRINTS** to "_export MLE_WORKPRINTS=$MLE_ROOT/include_"

#### Debugging in Visual Studio 2022

To use Visual Studio 2022 to debug the title, modify the "_Debugging_" dialog for the Rehearsal Player project. Reference the null title working directory and Digital Workprint. See the following figure:

![Properties Panel Debugging Configuration](https://github.com/magic-lantern-studio/mle-titles/blob/master/Titles/null/rehearsal/doc/Null_Title_Rehearsal_Player_VS2022_Debug_Configuration_v1.png)

## Execution Instructions for Eclipse IDE

It is possible to execute the Null Title from the Eclipse IDE. To do so you will need to create a "Run Configuration". The following images show how to configure the various panels in the Eclipse UI.

### Eclipse Run Configuration - Main Panel

![Main Panel Run Configuration](https://github.com/magic-lantern-studio/mle-titles/blob/master/Titles/null/rehearsal/doc/Null_Title_Rehearsal_Player_Eclispe_Run_Configuration_v1.png)

### Eclipse Run Configuration - Arguments Panel

![Arguments Panel Run Configuration](https://github.com/magic-lantern-studio/mle-titles/blob/master/Titles/null/rehearsal/doc/Null_Title_Rehearsal_Player_Eclipse_Run_Configuration_v2.png)

### Eclipse Run Configuration - Environment Panel

![Environment Panel Run Configuration](https://github.com/magic-lantern-studio/mle-titles/blob/master/Titles/null/rehearsal/doc/Null_Title_Rehearsal_Player_Eclipse_Run_Configuration_v3.png)

# Unit Tests

The unit tests of the title are in "_Titles/test/linux/titleTest/testNull.cxx_" of mle-titles, with the other tests of the titles:

| Test | What it checks |
|------|----------------|
| `NullRehearsal.PlaysTheWorkprint` | the Rehearsal Player plays "_null.dwp_" until it is stopped: it shows the window of the Stage, 640 by 480, with no DWP input error and no error message |
| `NullRehearsal.EndsWhenTheWindowIsClosed` | closing the window ends the player, with status 0 |

They run the installed player, so the SDK (Makefile.cmake), the titles (Makefile.titles) and the Test Title must be installed in $MLE_ROOT, and they need a display. They are built and run with _Makefile.tests_, from "_$MLE_HOME/build/linux_":
~~~~
$ make -f Makefile.tests titles-test_check_release
~~~~

which builds and installs the Test Title, builds the tests, and runs all of them (use `titles-test_check` for Release and Debug). To run only the Null tests, run ctest in the build directory:
~~~~
$ cd $MLE_HOME/Titles/test/linux/titleTest_release
$ ctest -R NullRehearsal --output-on-failure
~~~~

Under Xvfb, prefix the ctest command with `xvfb-run -a -s "-screen 0 1280x1024x24"` (_Makefile.tests_ does this when `xvfb-run` is installed). See [Unit Testing for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform) for the dependencies and the CMake commands to build the tests by hand.

# Continuous Integration

The unit tests of mle-titles play this workprint with the Rehearsal Player of mle-players (taken from the artifact of its own CI build): the player must show the window of the Stage, 640 by 480, with no workprint error, and keep it up until it is stopped, and closing the window must end it with status 0. See [Continuous Integration](Continuous-Integration).
