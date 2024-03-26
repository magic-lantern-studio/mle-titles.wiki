The Hello World Title is a smoke test for Magic Lantern. This page discusses how to build the title and run it using the Magic Lantern Rehearsal Player.

## Table of Contents
* [Build the Moving Teapot Title](#build-the-moving-teapot-title)
  * [Build Instructions for Linux Platform](#build-instructions-for-linux-platform)
  * [Build Instructions for Windows Platform](#build-instructions-for-windows-platform)
  * [Build Instructions for Qt Platform](#build-instructions-for-qt-platform)
* [Execute the Moving Teapot Title](#execute-the-moving-teapot-title)
  * [Execution Instructions for Linux Platform](#execution-instructions-for-linux-platform)
  * [Execution Instructions for Windows Platform](#execution-instructions-for-windows-platform)
  * [Execution Instructions for Qt Platform](#execution-instructions-for-qt-platform)

# Build the Hello World Title

These instructions are used to build the Hello World demo for the Rehearsal Player. 

## Build Instructions for Linux Platform

  1. First build the Magic Lantern SDK for the Linux platform (see [SDK Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform)).
  2. To build the Hello World demo artifacts for the Linux platform, go to _$MLE_HOME/build/linux_. Run "**make -f Makefile.titles helloworld_install**". This will build and install the LabelWidget component to the _$MLE_ROOT/lib/mle/rehearsal_ directory.

## Build Instructions for Windows Platform

TBD

## Build Instructions for Qt Platform

TBD

# Execute the Moving Teapot Title

## Execution Instructions for Linux Platform

To run from a command shell:

  1. export LD_LIBRARY_PATH=$MLE_ROOT/lib:$MLE_ROOT/lib/mle/rehearsal:/usr/local/lib
  2. cd _$MLE_HOME/Titles/helloWorld/rehearsal_
  3. run _"player workprints/HelloWorld.dwp"_
  4. you should see the text "Hello World!".

## Execution Instructions for Windows Platform

TBD

## Execution Instructions for Qt Platform

TBD