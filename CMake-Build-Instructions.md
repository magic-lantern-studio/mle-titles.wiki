This page describes how to build and install the Magic Lantern example titles (`mle-titles`) on Linux using CMake, and how to run them. The Windows, Qt, Java, Android, DirectX and GTK variants are not covered here.

There are six CMake projects (the last two are those of the [Test Title](Test-Title-for-Linux-Platform)):

| Project | Builds | Installed in |
|---------|--------|--------------|
| `Titles/helloWorld/rehearsal/build/linux/LabelWidget` | the `LabelWidgetActor` and `LabelWidgetRole` modules | `$MLE_ROOT/lib/rehearsal` (headers in `include/mle`) |
| `Titles/helloCube/rehearsal/build/linux` | the `CubeActor`, `CubeRole`, `CubeSet` and `CubeStage` modules | `$MLE_ROOT/lib/rehearsal` |
| `Titles/helloWorld/rehearsal/build/linux/HelloWorld` | the `helloWorld` program | `$MLE_ROOT/bin/rehearsal` |
| `Titles/null/linux/null` | the `null` program and its Digital Playprint `null.dpp` | `$MLE_ROOT/bin/runtime` |
| `Titles/test/linux/testTitle` | the runtime `testTitle` program and its Digital Playprint `testTitle.dpp` | `$MLE_ROOT/bin/runtime` |
| `Titles/test/linux/testTitle/rehearsal` | the `TestActor`, `TestRole` and `TestSet` modules | `$MLE_ROOT/lib/rehearsal` |

The modules are loaded by class name by the Rehearsal Player or by the `helloWorld` program, from a Digital Workprint. They are not linked with the Magic Lantern libraries; the program that loads them resolves their symbols. `CubeActor` is linked to `CubeRole`, which it calls.

## Prerequisites

### Magic Lantern components

Build and install these into `$MLE_ROOT` first:

1. `mle-core-util`, `mle-core-math`, `mle-core-dwp`, `mle-core-dpp` (which has the mastering tools `gengroup`, `genscene`, `genmedia`, `gentables`, `genppscript` and `gendpp`) and `mle-core-mlert` (the Core).
2. `mle-parts`, in the rehearsal and runtime variants. The workprint set files must be installed in `$MLE_ROOT/include/Parts/sets/workprints`: `MleIv2dSet.wpf` for Null, `MleIv3dSet.wpf` for HelloWorld and HelloCube.
3. `mle-atk` and `mle-loaders`, for the Rehearsal Player.
4. `mle-players`, which has the Rehearsal Player (`$MLE_ROOT/bin/rehearsal/player`).

See the CMake build instructions of each: [mle-parts](https://github.com/magic-lantern-studio/mle-parts/wiki/CMake-Build-Instructions), [mle-atk](https://github.com/magic-lantern-studio/mle-atk/wiki/CMake-Build-Instructions), [mle-loaders](https://github.com/magic-lantern-studio/mle-loaders/wiki/CMake-Build-Instructions) and [mle-players](https://github.com/magic-lantern-studio/mle-players/wiki/CMake-Build-Instructions).

### Coin, SoXt and FreeImage

The titles use Coin and SoXt (the Magic Lantern forks, branch `magiclantern`). Instructions to build them are on the [mle-parts CMake build page](https://github.com/magic-lantern-studio/mle-parts/wiki/CMake-Build-Instructions). Give their install locations to the build in `CMAKE_PREFIX_PATH`; if they are in `/usr/local`, nothing more is needed.

### Environment

`MLE_ROOT` is the Magic Lantern installation directory. If it is not set, the builds use `/opt/MagicLantern`.

```bash
export MLE_ROOT=/opt/MagicLantern
```

Pass the same location as `CMAKE_INSTALL_PREFIX`.

### Tools and packages (Ubuntu 24.04)

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake freeglut3-dev libfreeimage-dev \
    libx11-dev libxt-dev libxmu-dev libxi-dev libxpm-dev libmotif-dev \
    python3-dev zlib1g-dev
```

HelloCube needs CMake 3.13 or later; the other projects need 3.10.

## Building

Build the parts first, then the titles. From the `mle-titles` directory:

```bash
for t in helloWorld/rehearsal/build/linux/LabelWidget:labelWidget \
         helloCube/rehearsal/build/linux:helloCube \
         helloWorld/rehearsal/build/linux/HelloWorld:helloWorld \
         null/linux/null:null \
         test/linux/testTitle:testTitle \
         test/linux/testTitle/rehearsal:testTitleRehearsal; do
  cmake -S Titles/${t%%:*} -B build/${t##*:} -G "Unix Makefiles" \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
      -DCMAKE_PREFIX_PATH="$MLE_ROOT;$HOME/coin_install;$HOME/soxt_install"
  cmake --build build/${t##*:} --parallel 4
  cmake --install build/${t##*:}
done
```

Change the Coin and SoXt locations to where you installed them. A configure step stops with an error that names the missing file if a header, a mastering tool or a workprint set file is not installed.

### Debug builds

Use `-DCMAKE_BUILD_TYPE=Debug`. A Debug build defines `MLE_DEBUG` and names the modules with the suffix `d` (`CubeStaged.so`), so install the Debug versions of the Magic Lantern components first. Release and Debug can be installed side by side, except for the programs, which have the same name.

## The set files in the workprints

The workprints include the set definitions of the parts as `$MLE_WORKPRINTS/Parts/sets/workprints/<set>.wpf`. Set `MLE_WORKPRINTS=$MLE_ROOT/include` when you run the player or a mastering tool by hand. The Null CMake project sets it for the mastering tools itself.

## Running the titles

They need an X server (use `xvfb-run` when there is none).

```bash
export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib:$HOME/coin_install/lib:$HOME/soxt_install/lib
export MLE_WORKPRINTS=$MLE_ROOT/include

# Rehearsal: the player plays a Digital Workprint.
$MLE_ROOT/bin/rehearsal/player Titles/helloWorld/rehearsal/workprints/HelloWorld.dwp
$MLE_ROOT/bin/rehearsal/player Titles/helloCube/rehearsal/workprints/HelloCube.dwp
$MLE_ROOT/bin/rehearsal/player Titles/null/rehearsal/workprints/null.dwp

# Runtime: the Null program plays its Digital Playprint.
$MLE_ROOT/bin/runtime/null $MLE_ROOT/bin/runtime/null.dpp
```

The Null and HelloWorld titles do not yet end when their window is closed; stop them with Ctrl+C.

See the pages of the titles for what each shows: [Hello World](Hello-World-for-Rehearsal-Player), [Hello Cube](Hello-Cube-for-Linux-Platform), [Null (Rehearsal Player)](Null-Title-for-Rehearsal-Player) and [Null (Linux)](Null-Title-for-Linux-Platform).

## Uninstalling

The LabelWidget and HelloCube projects have an `uninstall` target that removes what their install step added, from the `install_manifest.txt` of the build directory:

```bash
cmake --build build/helloCube --target uninstall
```
