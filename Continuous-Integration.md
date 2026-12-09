GitHub Actions is used to perform continuous integration for the mle-titles project. The two builds run on each push to `master`, and can also be started by hand.

## Ubuntu 24.04 LTS 64-bit

<a href="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-ubuntu-24.04.yml/badge.svg" alt="Build (Ubuntu 24.04)"></a>

[Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-ubuntu-24.04.yml) builds the Linux titles with CMake, in Release and Debug. It downloads the newest builds of mle-parts (which include the Core libraries, the Runtime Engine, the mastering tools, all the parts, Coin and SoXt) and mle-loaders (which includes the ATK), and then builds and installs, in this order:

1. The LabelWidget actor and role of the HelloWorld title (`Titles/helloWorld/rehearsal/build/linux/LabelWidget`).
2. The HelloCube actor, role, set and stage (`Titles/helloCube/rehearsal/build/linux`).
3. The HelloWorld title (`Titles/helloWorld/rehearsal/build/linux/HelloWorld`).
4. The Null runtime title (`Titles/null/linux/null`), whose sources and Digital Playprint are made by the mastering tools.

Artifacts: `mle-titles-ubuntu-24.04-Release` and `mle-titles-ubuntu-24.04-Debug`, each holding the installed tree.

The workflow only builds the titles; the unit tests run in a workflow of their own (below).

## Unit Tests (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/unit-tests-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/unit-tests-ubuntu-24.04.yml/badge.svg" alt="Unit Tests (Ubuntu 24.04)"></a>

[Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/unit-tests-ubuntu-24.04.yml) runs after a successful Ubuntu build, and can also be started by hand. For Release and Debug:

1. It downloads the `mle-titles-ubuntu-24.04-<type>` artifact of the build that started it (of the newest build, when started by hand), the `mle-players-ubuntu-24.04-<type>` artifact of mle-players, which has the rehearsal player, and the Coin and SoXt of the newest mle-parts build.
2. It builds the tests in `Titles/test/linux/titleTest` with CMake.
3. It runs them with `ctest` under a virtual X server (`xvfb-run`).

The tests run the programs as a user does, with a time limit, and check their output, their exit status and their window. They cover the Null title: the player playing `null.dwp`, the mastering tools on the workprint (and on workprints that are missing or have an error), and the Null program on its Digital Playprint (its window, its usage and error messages, closing the window, and its use of the processor). See [CMake Build Instructions](CMake-Build-Instructions) to build the titles you test.

## Windows (Visual Studio 2022)

<a href="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-windows-msvc17.yml"><img src="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-windows-msvc17.yml/badge.svg" alt="Build (Windows, Visual Studio 2022)"></a>

[Continuous Integration Build (Windows, Visual Studio 2022)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-windows-msvc17.yml) builds the `SpinnerActor` of the mtea title with its Visual Studio 2022 project, against the newest Windows build of mle-parts (which includes Coin and SoWin). Only the Release configuration is built. The other projects of the solution need the Brender SDK or are missing sources, and are not built.

To build the titles on your own system, see [CMake Build Instructions](CMake-Build-Instructions).
