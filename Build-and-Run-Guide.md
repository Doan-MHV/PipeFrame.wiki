# Build and Run Guide

This guide walks step-by-step through installing prerequisites, compiling **PipeFrame** from source, running the interactive **Simulation Workbench** desktop editor, executing headless benchmarks, and verifying the codebase with **CTest**.

---

## 1. Prerequisites

Development and automated verification primarily target **macOS** (Apple Silicon `arm64` or Intel `x86_64`), with Linux CMake/Ninja support.

Ensure the following tools are installed:
- **C++20 Compiler:** Apple Clang 15+ (`xcode-select --install`) or GCC/Clang with full C++20 support
- **CMake:** `3.25` or newer (`brew install cmake`)
- **Ninja:** Fast build generator (`brew install ninja`)
- **vcpkg:** C++ package manager used to build `sfml` (`3.1+`) and `nativefiledialog-extended` (`git clone https://github.com/microsoft/vcpkg.git`)

### Setting `VCPKG_ROOT`

Bootstrap `vcpkg` once if you have not already done so, and export `VCPKG_ROOT`:

```sh
git clone https://github.com/microsoft/vcpkg.git ~/.local/share/vcpkg
~/.local/share/vcpkg/bootstrap-vcpkg.sh
export VCPKG_ROOT="$HOME/.local/share/vcpkg"
```

> **macOS Dynamic Linking Note:** PipeFrame's root `CMakeLists.txt` automatically selects the `arm64-osx-dynamic` (or `x64-osx-dynamic`) vcpkg triplet on macOS. Dynamic linking ensures the `SimulationWorkbench` host executable and hot-reloaded project `.dylib` plugins share a single SFML Objective-C/Cocoa runtime cleanly without duplicate-symbol crashes.

---

## 2. Building PipeFrame

Clone the repository and run CMake from the repository root:

```sh
git clone https://github.com/Doan-MHV/PipeFrame.git
cd PipeFrame

# Configure Release build in ./cmake-build-release
cmake --preset release -DCMAKE_TOOLCHAIN_FILE="$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"

# Build the desktop editor and both reference simulation plugins
cmake --build --preset release --target SimulationWorkbench RoverLabRuntime AntSimulationRuntime
```

### Key Build Outputs

| Target | Output Path | Purpose |
| :--- | :--- | :--- |
| `SimulationWorkbench` | `cmake-build-release/apps/SimulationWorkbench/SimulationWorkbench` | Desktop editor & simulation host |
| `RoverLabRuntime` | `examples/RoverLab/Build/Release/RoverLabRuntime.dylib` | Hot-reloadable RoverLab plugin |
| `AntSimulationRuntime` | `examples/AntSimulation/Build/Release/AntSimulationRuntime.dylib` | Hot-reloadable AntSimulation plugin |

*(For debugging with symbols and assertions enabled, substitute `--preset debug` and `cmake-build-debug`.)*

---

## 3. Running PipeFrame Simulations

### Option A: Launch Directly Into a Project (Recommended)

Open **RoverLab** directly in the Simulation Workbench:

```sh
./cmake-build-release/apps/SimulationWorkbench/SimulationWorkbench \
  --project examples/RoverLab/project.pipeframe
```

Open **AntSimulation** directly in the Simulation Workbench:

```sh
./cmake-build-release/apps/SimulationWorkbench/SimulationWorkbench \
  --project examples/AntSimulation/project.pipeframe
```

### Option B: Launch the Workbench Project Browser

Run `SimulationWorkbench` with no command-line flags:

```sh
./cmake-build-release/apps/SimulationWorkbench/SimulationWorkbench
```

From the top toolbar:
1. Click **OPEN** and select any `project.pipeframe` manifest (for example, `examples/RoverLab/project.pipeframe`, `examples/AntSimulation/project.pipeframe`, or `examples/BasicSimulation/project.pipeframe`), **or** click **NEW** to scaffold a brand-new project in an empty folder.
2. Click **SCENES** in the top-left toolbar to switch between authored scenes (e.g., `Ultrasonic`, `LiDAR`, `Microbot`, `MicrobotMedium`, `MicrobotHard` in RoverLab, or `Main` in AntSimulation).
3. Click **PLAY** (or press `P`) to start the deterministic 60 Hz simulation.

For a full tour of every toolbar button, Inspector control, brush, and mission drawer, continue to the **[Simulation Workbench User Guide](https://github.com/Doan-MHV/PipeFrame/wiki/Simulation-Workbench-User-Guide)**.

---

## 4. Running Headless Benchmarks

Both flagship simulations provide headless CLI benchmark runners for repeatable performance and algorithm evaluation without opening a GUI window.

### RoverLab Multi-Stage Planner Benchmark (`JSONL` / `CSV`)

```sh
cmake --build --preset release --target RoverLabBenchmark RoverLabRuntime

./cmake-build-release/examples/RoverLab/RoverLabBenchmark \
  --plan examples/RoverLab/Benchmarks/baseline.pfbench \
  --output /tmp/roverlab-baseline-01
```

Available `.pfbench` plans in `examples/RoverLab/Benchmarks/`:
- `baseline.pfbench` — Standard room exploration and destination routing baseline
- `algorithms.pfbench` — Compares `AStar`, `Dijkstra`, `BFS`, `DFS`, `FloodFill`, and `RightHand`
- `microbot-difficulty.pfbench` — Evaluates Micromouse maze solving across `Microbot`, `MicrobotMedium`, and `MicrobotHard`
- `noise.pfbench` — Evaluates mapping & planning robustness under sensor noise profiles

### AntSimulation Headless Performance Benchmark

```sh
cmake --build --preset release --target AntBenchmark
./cmake-build-release/benchmarks/AntBenchmark/AntBenchmark
```

---

## 5. Running the Automated Test Suite (`CTest`)

PipeFrame includes **105+ automated `CTest` targets** verifying ECS component pools, `.pfscene` serialization, Undo/Redo history, headless UI interactions, collision depenetration, serial-vs-parallel determinism, and RoverLab planners.

```sh
# Build all test targets in Release mode
cmake --build --preset release

# Execute the full CTest verification suite
ctest --test-dir cmake-build-release --output-on-failure
```

To run a single test target by regex (for example, UI acceptance or Ant collision tests):

```sh
ctest --test-dir cmake-build-release -R WorkbenchUIAcceptance --output-on-failure
ctest --test-dir cmake-build-release -R ContactSolver --output-on-failure
```
