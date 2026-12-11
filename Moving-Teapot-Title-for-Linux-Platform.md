The Moving Teapot Title (mtea) shows a teapot that spins on the 3D Set of an Inventor Stage. This page discusses how to master the title, build it and run it with the Magic Lantern Runtime Engine on the Linux Platform. To play the same title with the Rehearsal Player instead, see [Moving Teapot Title for Rehearsal Player](Moving-Teapot-Title-for-Rehearsal-Player).

The runtime title is in the "_Titles/mtea/linux_" directory of mle-titles. It is mastered from the same Digital Workprint as the rehearsal title, "_Titles/mtea/src/mtea.dwp_", for the tags `linux:inventor`.

## Table of Contents
* [The Title](#the-title)
  * [Digital Workprint](#digital-workprint)
* [Build the Moving Teapot Title](#build-the-moving-teapot-title)
  * [Prerequisites](#prerequisites)
  * [Using the Makefile](#using-the-makefile)
  * [Using CMake](#using-cmake)
  * [Mastering the Title](#mastering-the-title)
* [Execute the Moving Teapot Title](#execute-the-moving-teapot-title)
* [Unit Tests](#unit-tests)
* [Continuous Integration](#continuous-integration)

# The Title

| File | Contents |
|------|----------|
| `src/mtea.dwp` | the Digital Workprint, shared with the Rehearsal Player and the BRender title |
| `src/spinnera.cxx`, `src/spinnera.h` | the `SpinnerActor`, which turns its model a little in each frame |
| `media/teapot.iv` | the teapot model, in Open Inventor format |
| `media/mandrill.rgb` | the texture of the teapot, an SGI RGB image that the model names |
| `linux/CMakeLists.txt` | masters the workprint and builds the runtime title |
| `linux/src/main.cpp`, `title.cpp`, `callback.cpp` | the program: it loads the Digital Playprint and runs the title loop |
| `build/linux/CMakeLists.txt` | the `SpinnerActor` module for the Rehearsal Player, and its workprints |

The program, with the `SpinnerActor` compiled in, started from that of the [Null Title](Null-Title-for-Linux-Platform), but the title has its own copy in "_linux/src_": a change to the Null Title's program does not reach it. Its loop handles the X events and Xt timers as soon as they come, plays a frame (the scheduled phases), draws the Stage, and waits until the next frame is due, at 60 frames a second.

## Digital Workprint

The workprint has items for several platforms, chosen by their tags. For `linux:inventor`, the mastering tools take:

* The Stage `inventor` (`MleIvStage`, the Inventor Stage, a window of 640 by 480 pixels) with the 3D Set `teaSet` (`Mle3dSet`, the Inventor 3D Set, which has a headlight that follows the camera).
* The Scene `Scene1` with the Group `g0`, of three Actors:

| Actor | Class | What it does |
|-------|-------|--------------|
| `escapeKeyActor` | `MleEscapeActor` | meant to end the title when the Escape key is pressed |
| `a0` | `SpinnerActor` | the teapot (`Mle3dRole` on `teaSet`), spun about its vertical axis in each frame |
| `a1` | `Mle3dCameraActor` | the camera (`Mle3dRole` on `teaSet`) |

* The Media Reference `teapot` (`Mle3dModelMediaRef`), whose Linux target is "_../media/teapot.iv_", relative to the "_src_" directory.

The texture Media Reference (`mandrill`) is tagged only for BRender and the Rehearsal Player, so the runtime title does not load it. The teapot is textured all the same: "_teapot.iv_" has a `Texture2` node that names "_../media/mandrill.rgb_", and Coin reads that file when it loads the model. Coin reads image files with simage (see [Prerequisites](#prerequisites)); without simage, the teapot is drawn without its texture.

# Build the Moving Teapot Title

## Prerequisites

The Magic Lantern SDK must be installed in $MLE_ROOT: the Core libraries, the Runtime Engine, the loaders, the mastering tools (mle-core-dpp), and the parts (mle-parts: the Inventor Stage, the 3D Set and Role, the camera and escape actors and the model media reference). Coin, SoXt, Motif and Xt must be found (see [CMake Build Instructions](CMake-Build-Instructions)).

The texture of the teapot needs simage. Coin does not link with simage: it loads "_libsimage.so_" when the title runs, so simage is needed to run the title, not to build it. Use the `magiclantern` branch of the Magic Lantern fork, [magic-lantern-studio/simage](https://github.com/magic-lantern-studio/simage), which also builds with giflib 5.2.2 (the version in Ubuntu 24.04). The image libraries it uses must be installed first (on Ubuntu, `libgif-dev`, `libjpeg-dev`, `libpng-dev`, `libtiff-dev` and `zlib1g-dev`). For example, to build it with images only, without the sound formats:
~~~~~
git clone -b magiclantern https://github.com/magic-lantern-studio/simage.git
cmake -S simage -B simage_build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$SIMAGE_ROOT \
    -DSIMAGE_BUILD_EXAMPLES=OFF -DSIMAGE_BUILD_TESTS=OFF \
    -DSIMAGE_LIBSNDFILE_SUPPORT=OFF -DSIMAGE_OGGVORBIS_SUPPORT=OFF
cmake --build simage_build --parallel 4
cmake --install simage_build
~~~~~

Installed in "_/usr/local_" (the default prefix), run `sudo ldconfig` afterwards; installed elsewhere, add "_$SIMAGE_ROOT/lib_" to $LD_LIBRARY_PATH when the title is run.

The workprint includes "_SpinnerActor.wpd_" from "_$MLE_ROOT/include/Titles/mtea/src_", which the `SpinnerActor` build installs. Build and install it first (the Makefile below does this for you). From the "_mle-titles_" directory:
~~~~~
cmake -S Titles/mtea/build/linux -B build/mtea \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT;$COIN_ROOT;$SOXT_ROOT"
cmake --build build/mtea --parallel 4
cmake --install build/mtea
~~~~~

## Using the Makefile

Go to "_$MLE_HOME/build/linux_" (mle-core-env) and run:
~~~~~
make -f Makefile.titles mteaRuntime_install
~~~~~

This builds and installs the `SpinnerActor` module and its workprints first (the `mtea_install` targets, in "_Titles/mtea/build/mtea_debug_" and "_mtea_release_"), then masters the workprint and builds the runtime title, in "_Titles/mtea/mteaRuntime_debug_" and "_mteaRuntime_release_". Both are built in Debug and then Release; the Release title is installed last, so it is the one in "_$MLE_ROOT/bin/runtime_". `make -f Makefile.titles mteaRuntime_uninstall` removes the title, and `mtea_uninstall` the `SpinnerActor` module and its workprints; `mteaRuntime_clean` and `mteaRuntime_clobber` clean or remove the build directories. `make -f Makefile.titles install` builds all the Linux titles, this one included. simage is not built by the Makefile: install it as above.

## Using CMake

The CMake project in "_Titles/mtea/linux_" masters the workprint in the "_gen_" directory of the build directory, and builds the title from the generated files. The source tree is not changed. From the "_mle-titles_" directory:
~~~~~
cmake -S Titles/mtea/linux -B build/mteaRuntime \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT;$COIN_ROOT;$SOXT_ROOT"
cmake --build build/mteaRuntime --parallel 4
cmake --install build/mteaRuntime
~~~~~

This installs "_mtea_" and "_mtea.dpp_" in "_$MLE_ROOT/bin/runtime_". A Debug build (`-DCMAKE_BUILD_TYPE=Debug`) links the Debug libraries and parts (with the postfix `d`), which must be installed.

## Mastering the Title

CMake runs the mastering tools in "_Titles/mtea/src_", because the workprint names its media relative to that directory, with `MLE_WORKPRINTS` set to "_$MLE_ROOT/include_" and the output in the "_gen_" directory of the build directory. To run them by hand, from "_Titles/mtea/src_", with "_$MLE_ROOT/bin_" in your $PATH:
~~~~~
export MLE_WORKPRINTS=$MLE_ROOT/include
mkdir -p gen
gengroup -l -d gen linux:inventor mtea.dwp actorid.h groupid.h
genscene -l -d gen linux:inventor mtea.dwp sceneid.h
genmedia -l -d gen linux:inventor mtea.dwp mtea.BOM
gentables -d gen linux:inventor mtea.dwp
genppscript -d gen linux:inventor mtea.dwp mtea.dpp mtea.py mlchunk
gendpp -l -s gen -d gen linux:inventor mtea.dwp gen/mtea.py
~~~~~

The tools make these files:

| Tool | Files |
|------|-------|
| gengroup | `actorid.h`, `groupid.h`, `g0.chk` (the Group), `teaSet.chk` (the Set) |
| genscene | `sceneid.h`, `Scene1.chk` |
| genmedia | `mtea.BOM`, `teapot.chk` (the Media Reference) |
| gentables | `mltables.cxx` |
| genppscript | `mtea.py` |
| gendpp | `mtea.dpp` (the Digital Playprint), `mlchunk.h`, `mlchunk.cxx` |

The title is compiled from `mltables.cxx` and `mlchunk.cxx` with the program and the `SpinnerActor`.

# Execute the Moving Teapot Title

An X server is needed (use `xvfb-run` if there is none). After the title has been built and installed:
~~~~~
export LD_LIBRARY_PATH=$MLE_ROOT/lib/runtime:$MLE_ROOT/lib:$COIN_ROOT/lib:$SOXT_ROOT/lib:$SIMAGE_ROOT/lib
$MLE_ROOT/bin/runtime/mtea $MLE_ROOT/bin/runtime/mtea.dpp
~~~~~

The title opens a window of 640 by 480 pixels ("_Magic Lantern - Inventor Stage_") and shows a lit, textured teapot that spins. Closing the window ends the title, as with the Null Title. Run without a Digital Playprint, it prints its usage:
~~~~~
Syntax:  mtea <playprint>

         <playprint>    Digital Playprint generated from mtea.dwp

Function: Execute the mtea Magic Lantern title.

A spinning teapot is displayed.
~~~~~

The Digital Playprint keeps the absolute path of "_teapot.iv_" from the time it was mastered, so the source tree must stay where it was. The texture is found relative to "_teapot.iv_".

To check that Coin finds simage, set `COIN_DEBUG_DL=1`: Coin then prints the libraries it tries to load, and `"libsimage.so" success` when it has loaded simage. Under Xvfb, with Mesa's software OpenGL, the colours of the texture can be drawn wrongly, in stripes of red, green and blue; on a display with hardware OpenGL, the texture looks right.

# Unit Tests

The Moving Teapot Title has no unit tests yet: the tests of the titles ("_Titles/test/linux/titleTest_", built and run with _Makefile.tests_) cover the [Null Title](Null-Title-for-Linux-Platform#unit-tests), the HelloWorld title, the HelloCube title and the Test Title, but not this one.

What checks it is a smoke test in the continuous integration build. After the title and simage are installed, it runs the title for five seconds under Xvfb and checks that:

* the title is still running when it is stopped (`timeout` ends it with the status 124),
* Coin loaded simage (`"libsimage.so" success` in the output of `COIN_DEBUG_DL=1`), and
* Coin reported no error or warning about the texture.

To run the same check by hand, with the title installed as in [Execute the Moving Teapot Title](#execute-the-moving-teapot-title) (use `xvfb-run -a -s "-screen 0 1280x1024x24"` before `timeout` when there is no display):
~~~~
$ export LD_LIBRARY_PATH=$MLE_ROOT/lib/runtime:$MLE_ROOT/lib:$COIN_ROOT/lib:$SOXT_ROOT/lib:$SIMAGE_ROOT/lib
$ COIN_DEBUG_DL=1 timeout 5 $MLE_ROOT/bin/runtime/mtea $MLE_ROOT/bin/runtime/mtea.dpp > mtea.log 2>&1; echo $?
124
$ grep -c '"libsimage.so" success' mtea.log
1
$ grep -ciE "Coin (error|warning).*texture" mtea.log
0
~~~~

# Continuous Integration

[Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-ubuntu-24.04.yml) builds the `SpinnerActor` and then the runtime title, in Release and Debug, and installs them in its artifacts. It also builds simage from the `magiclantern` branch of the fork and runs the installed title for five seconds under Xvfb: Coin must load simage, report no texture error, and the title must still be running when it is stopped. The title has no unit tests yet. See [Continuous Integration](Continuous-Integration).
