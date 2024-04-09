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

# Build the Hello Cube Title

These instructions are used to build the Hello Cube demo.

## Build Instructions for Linux Platform

First build the Magic Lantern SDK for the Linux platform (see [SDK Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform)).
To build the Hello Cube demo artifacts for the Linux platform, go to _$MLE_HOME/build/linux_. Run "**make -f Makefile.titles hellocube_install**". This will build and install the CubeStage, CubeSet, CubeRole and CubeActor components to the _$MLE_ROOT/lib/mle/inventor_ directory.

# Execute the Hello Cube Title

## Execute from CLI

## Execute from Eclipse IDE