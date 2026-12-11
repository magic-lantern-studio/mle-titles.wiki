GitHub Actions is used to perform continuous integration for the mle-titles project. The two builds run on each push to `master`, and can also be started by hand. Three more workflows (unit tests, sanitizers and coverage) run after a successful Ubuntu build.

## Ubuntu 24.04 LTS 64-bit

<a href="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-ubuntu-24.04.yml/badge.svg" alt="Build (Ubuntu 24.04)"></a>

[Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-ubuntu-24.04.yml) builds the Linux titles with CMake, in Release and Debug. It downloads the newest builds of mle-parts (which include the Core libraries, the Runtime Engine, the mastering tools, all the parts, Coin and SoXt) and mle-loaders (which includes the ATK). It builds simage from the `magiclantern` branch of [magic-lantern-studio/simage](https://github.com/magic-lantern-studio/simage), with images only, and caches it until the branch changes: Coin loads it when a title runs, to read image files such as the texture of the mtea teapot. It then builds and installs, in this order:

1. The LabelWidget actor and role of the HelloWorld title (`Titles/helloWorld/rehearsal/build/linux/LabelWidget`).
2. The HelloCube actor, role, set and stage (`Titles/helloCube/rehearsal/build/linux`).
3. The HelloCube program (`Titles/helloCube/rehearsal/build/linux/HelloCube`), which plays the HelloCube title from its workprint. It is linked with the cube stage, set and role, so it is built after them.
4. The HelloWorld title (`Titles/helloWorld/rehearsal/build/linux/HelloWorld`).
5. The Null runtime title (`Titles/null/linux/null`), whose sources and Digital Playprint are made by the mastering tools.
6. The runtime variant of the [Test Title](Test-Title-for-Linux-Platform) (`Titles/test/linux/testTitle`), a title with actors, roles and a set, whose workprint is mastered like that of the Null title.
7. The rehearsal variant of the Test Title (`Titles/test/linux/testTitle/rehearsal`), the modules that the Rehearsal Player loads.
8. The `SpinnerActor` of the mtea title (`Titles/mtea/build/linux`), the module that the Rehearsal Player loads to play the [Moving Teapot Title](Moving-Teapot-Title-for-Rehearsal-Player), and its workprints.
9. The mtea runtime title (`Titles/mtea/linux`): its workprint (`Titles/mtea/src/mtea.dwp`) is mastered for the tags `linux:inventor`, and the program shows the spinning teapot from the Digital Playprint. It is built after the `SpinnerActor`, whose workprints the mastering needs.

Artifacts: `mle-titles-ubuntu-24.04-Release` and `mle-titles-ubuntu-24.04-Debug`, each holding the installed tree.

The workflow builds the titles; the unit tests run in a workflow of their own (below). It then runs the installed mtea runtime title for five seconds under Xvfb, with simage and `COIN_DEBUG_DL=1`. The step fails unless Coin loads simage (`"libsimage.so" success`), reports no error or warning about a texture, and the title is still running when it is stopped. The colours of the texture are not checked. The mtea title has no unit tests.

## Unit Tests (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/unit-tests-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/unit-tests-ubuntu-24.04.yml/badge.svg" alt="Unit Tests (Ubuntu 24.04)"></a>

[Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/unit-tests-ubuntu-24.04.yml) runs after a successful Ubuntu build, and can also be started by hand. For Release and Debug:

1. It downloads the `mle-titles-ubuntu-24.04-<type>` artifact of the build that started it (of the newest build, when started by hand), the `mle-players-ubuntu-24.04-<type>` artifact of mle-players, which has the rehearsal player, and the Coin and SoXt of the newest mle-parts build.
2. It builds the tests in `Titles/test/linux/titleTest` with CMake.
3. It runs them with `ctest` under a virtual X server (`xvfb-run`).

The tests run the programs as a user does, with a time limit, and check their output, their exit status and their window. There are 79 tests, in three groups of programs:

* The titles: the Null title (the player playing `null.dwp`, the mastering tools on the workprint and on workprints that are missing or have an error, and the Null program on its Digital Playprint: its window, usage and error messages, closing the window, and its use of the processor), the HelloWorld title (the program and the player: the window, the label that it shows, closing the window, waiting for events), and the HelloCube title (the player: the cube that it shows, its size and color, closing the window, waiting for events; the program: the cube that it shows, closing the window, and workprints that are missing or have an error).
* The Test Title, in both variants: the mastering of its workprint, and the records of the actors, roles and set that the Runtime Engine and the Rehearsal Player make as they play it; and, in the runtime variant, that the loop of the title goes on playing frames, runs the sensors of Coin in each frame and handles an event at once while it plays.
* The parts, built from their sources into test programs: the LabelWidget actor and role, and the HelloCube actor, role, set and stage. See [CMake Build Instructions](CMake-Build-Instructions) to build the titles you test.

## Sanitizers (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/sanitizers-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/sanitizers-ubuntu-24.04.yml/badge.svg" alt="Sanitizers (Ubuntu 24.04)"></a>

[Sanitizers (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/sanitizers-ubuntu-24.04.yml) runs after a successful Ubuntu build, and can also be started by hand. It downloads the Debug artifacts, as the unit tests do, and then builds with AddressSanitizer and UndefinedBehaviorSanitizer (`-fsanitize=address,undefined`): the Rehearsal Player (from a checkout of mle-players, because the modules that it loads need the sanitizer runtime in the program), the titles and the Test Title, and the unit tests. It runs the unit tests under a virtual X server with the sanitizers on.

A memory error, undefined behavior or a leak of Magic Lantern code fails the job. Only Magic Lantern code is checked: the leaks of Coin, SoXt, X11 and the other libraries that are not Magic Lantern's are left out by `Titles/test/linux/titleTest/lsan.supp`. The vptr check is off, because a module of the player refers to the type information of other modules that it is not linked with.

## Coverage (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/coverage-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/coverage-ubuntu-24.04.yml/badge.svg" alt="Coverage (Ubuntu 24.04)"></a>

[Coverage (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/coverage-ubuntu-24.04.yml) runs after a successful Ubuntu build, and can also be started by hand. It builds the titles, the Test Title and the unit tests with gcov instrumentation (`--coverage`), runs the unit tests, and reports the line coverage of the sources of the titles and parts with `Titles/test/linux/titleTest/coverageReport.py`. A source that is built into several programs is reported once, and a line is covered when any of the programs ran it. The sources of the tests and the files that the mastering tools generate are not reported.

The report is in the summary of the run and in the artifact `mle-titles-coverage`. Nothing fails on the numbers. A program that is killed (a title that a test ends when its time is over) does not write its counts, so lines that only it runs are not counted.

### Coverage results

The line coverage of the sources of the titles and parts, from the run of 11 December 2026 (commit 8610400, 79 tests): 86.2% of 985 lines. The mtea title is not in the report: it has no tests.

| Source | Lines | Covered |
|--------|------:|--------:|
| helloCube: `CubeActor.cpp` | 82 | 93.9% |
| helloCube: `CubeRole.cpp` | 41 | 90.2% |
| helloCube: `CubeSet.cpp` | 75 | 93.3% |
| helloCube: `CubeStage.cpp` | 110 | 88.2% |
| helloCube: headers (4 files) | 9 | 100.0% |
| HelloCube program: `helloCube.cpp` | 39 | 61.5% |
| HelloCube program: `title.cpp` | 57 | 77.2% |
| HelloCube program: `callback.cpp` | 3 | 0.0% |
| helloWorld: `helloWorld.cpp` | 39 | 87.2% |
| helloWorld: `title.cpp` | 84 | 83.3% |
| helloWorld: `callback.cpp` | 3 | 0.0% |
| LabelWidget: `LabelWidgetActor.cpp` | 72 | 94.4% |
| LabelWidget: `LabelWidgetRole.cpp` | 53 | 94.3% |
| LabelWidget: `LabelWidgetActor.h` | 3 | 100.0% |
| null: `main.cpp` | 36 | 91.7% |
| null: `title.cpp` | 82 | 78.0% |
| null: `callback.cpp` | 3 | 0.0% |
| Test Title: `TestTitleActor.cpp` | 32 | 71.9% |
| Test Title: `TestTitleRole.cpp` | 19 | 78.9% |
| Test Title: `TestTitleSet.cpp` | 9 | 100.0% |
| Test Title: `TestTitle.h` | 13 | 100.0% |
| Test Title: `main.cpp` | 36 | 86.1% |
| Test Title: `title.cpp` | 82 | 95.1% |
| Test Title: `callback.cpp` | 3 | 0.0% |
| **Total** | **985** | **86.2%** |

The `callback.cpp` files of the titles are not covered: no test makes the event callbacks run. The Test Title is covered less than the other titles because part of its actor (the Digital Workprint flavour that the Rehearsal Player uses for editing) is not exercised. The Test Title has its own copy of the program of the Null title (`main.cpp`, `title.cpp` and `callback.cpp`), so the runs of the Test Title no longer count toward the Null title's sources, whose lines are covered only by the tests of the Null program. The numbers of a run vary a little with the paths that the tests take; the latest report is in the summary of the newest Coverage run.

To run the sanitizers or the coverage on your own system, follow the steps of the workflow files in `.github/workflows`, with the build commands of [CMake Build Instructions](CMake-Build-Instructions) and `-DCMAKE_CXX_FLAGS` set to the flags above.

## Windows (Visual Studio 2022)

<a href="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-windows-msvc17.yml"><img src="https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-windows-msvc17.yml/badge.svg" alt="Build (Windows, Visual Studio 2022)"></a>

[Continuous Integration Build (Windows, Visual Studio 2022)](https://github.com/magic-lantern-studio/mle-titles/actions/workflows/continuous-integration-windows-msvc17.yml) builds the `SpinnerActor` of the mtea title with its Visual Studio 2022 project, against the newest Windows build of mle-parts (which includes Coin and SoWin). Only the Release configuration is built. The other projects of the solution need the Brender SDK or are missing sources, and are not built.

To build the titles on your own system, see [CMake Build Instructions](CMake-Build-Instructions).
