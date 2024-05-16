The Null Title is a smoke test for Magic Lantern. The Null Title exercises a minimal Digital Workprint containing a Stage, a 2D Set and an empty Scene. This page discusses how to build the title and run it using the Magic Lantern Rehearsal Player.

## Table of Contents
* [Build the Null Title](#build-the-null-title)
* [Execute the Null Title](#execute-the-null-title)
  * [Execution Instructions for Linux Platform](#execution-instructions-for-linux-platform)
  * [Execution Instructions for Windows Platform](#execution-instructions-for-windows-platform)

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

## Execution Instructions for Windows Platform

To run from a command shell: 

  1. Make sure that _$MLE_HOME\bin_ and _$MLE_HOME\bin\rehearsal_ are in your PATH 
  2. cd _$MLE_HOME\Titles\null\rehearsal_
  3. run _"player workprints/null.dwp"_
  4. you should see a black screen in a window (the Inventor Stage). 