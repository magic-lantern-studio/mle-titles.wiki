The HelloCube title is an application that displays a green cube.
It is a standalone application in that it does not use the default
Magic Lantern SDK parts; such as the MleIvStage, Mle3dSet, Mle3dRole,
etc. Instead, the title provides an example how to write an application
from scratch, targeting an Open Inventor platform and reading the
title contents from a Magic Lantern Digital Workprint.

The HelloCube includes the following part implementations:
* CubeStage - an Open Inventor stage
* CubeSet - a 3D set managing the Open Inventor scene graph
* CubeRole - a 3D role used to render the Open Inventor cube
* CubeActor - a actor defining the cube's behavior

## Table of Contents

* [Build the Hello Cube Title](#build-the-hello-cube-title)
  * [Build Instructions for Linux Platform](#build-instructions-for-linux-platform)
  * [Build Instructions for Qt Platform](#build-instructions-for-qt-platform)
* [Execute the Hello Cube Title](#execute-the-hello-cube-title)
  * [Execute from CLI](#execute-from-cli)
  * [Execute from Eclipse IDE](#execute-from-eclipse-ide)

# Build the Hello Cube Title

These instructions are used to build the Hello Cube demo.

## Build Instructions for Linux Platform

First build the Magic Lantern SDK for the Linux platform (see [SDK Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform)).

To build the Hello Cube demo artifacts for the Linux platform, go to _$MLE_HOME/build/linux_. Run "**make -f Makefile.titles hellocube_install**". This will build and install the CubeStage, CubeSet, CubeRole and CubeActor components to the _$MLE_ROOT/lib/mle/inventor_ directory.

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

* export LD_LIBRARY_PATH=$MLE_ROOT/lib:$MLE_ROOT/lib/mle/inventor:/usr/local/lib
* export MLE_WORKPRINTS=$MLE_ROOT/include
* cd $MLE_HOME/Titles/helloCube/rehearsal
* run "./build/linux/HelloCube/src/helloCube workprints/HelloCube.dwp"
* you should see a green cube in a window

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