The Null Title is a smoke test for Magic Lantern. The Null Title exercises a minimal Digital Workprint containing a Stage, a 2D Set and an empty Scene. This page discusses how to build the title and run it using the Magic Lantern Rehearsal Player.

## Table of Contents
* [Build the Null Title](#build-the-null-title)
* [Execute the Null Title](#execute-the-null-title)
  * [Execution Instructions for Linux Platform](#execution-instructions-for-linux-platform)
  * [Execution Instructions for Qt Platform](#execution-instructions-for-qt-platform)
  * [Execution Instructions for Windows Platform](#execution-instructions-for-windows-platform)
    * [Troubleshooting in Windows](#troubleshooting-in-windows)
  * [Execution Instructions for Eclipse IDE](#execution-instructions-for-eclipse-ide)

# Build the Null Title

These instructions are used to build the Null demo for the Rehearsal Player. 

  1. Building the Null Title for the Rehearsal Player does not involve mastering the title. The Rehearsal Player uses the Digital Workprint directly. Also, the Null Title does not require any additional Actors in order to execute.

# Execute the Null Title

## Execution Instructions for Linux Platform

To run from a command shell: 

  1. export LD_LIBRARY_PATH=$MLE_ROOT/lib/mle/rehearsal:$MLE_ROOT/lib:/usr/local/lib
  2. cd _$MLE_HOME/Titles/null/rehearsal_
  3. run _"player workprints/null.dwp"_
  4. you should see a black screen in a window (the Inventor Stage).

### Troubleshooting

If you see the following DWP error:

>
> DWP input error: error opening included file $MLE_WORKPRINTS/Parts/sets/workprints/MleIv2dSet.wpf at line 2 of ./workprints/null.dwp
>

Then set MLE_WORKPRINTS to "export MLE_WORKPRINTS=/opt/MagicLantern/include/"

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