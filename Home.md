# PipeFrame Documentation & Developer Wiki

Welcome to the official documentation and **Developer Guide** for **PipeFrame** — a modular **C++20 Entity-Component-System (ECS)** simulation engine and desktop editor (**Simulation Workbench**) designed for deterministic 2D robotics and multi-agent swarm simulations.

---

## Quick Navigation

| Guide | Audience | What You Will Learn |
| :--- | :--- | :--- |
| **[1. Build and Run Guide](https://github.com/Doan-MHV/PipeFrame/wiki/Build-and-Run-Guide)** | Users & Evaluators | Prerequisites (`CMake`, `Ninja`, `vcpkg`), compiling `SimulationWorkbench` and runtime plugins, launching `RoverLab` & `AntSimulation`, running headless benchmarks, and executing the `105+` target `CTest` verification suite. |
| **[2. Simulation Workbench User Guide](https://github.com/Doan-MHV/PipeFrame/wiki/Simulation-Workbench-User-Guide)** | Users & Designers | Navigating the desktop editor: playback transport (`Play`, `Pause`, `Step`, `Reset`, `1X–MAX`), live C++ `Build & Reload`, viewport debug overlays (`PHYSICS`, `MESH`), Scene Hierarchy, Data-Driven Inspector, tilemap painting, and project drawers. |
| **[3. Developer Guide](https://github.com/Doan-MHV/PipeFrame/wiki/Developer-Guide)** | C++ Developers & Grading Faculty | PipeFrame's module architecture, ECS Data-Driven Design (`Component<T>`, `EntityType`, `Behaviour`, and `World` systems), hot-reloadable plugin lifecycle (`SceneProjectRuntime`), custom UI drawers (`ViewPanel`), custom brushes, and automated testing. |

---

## System Overview

PipeFrame separates the reusable **engine & desktop editor** from **domain-specific simulation plugins** compiled as dynamic runtime libraries (`.dylib` on macOS):

```text
+-----------------------------------------------------------------------+
|                 Simulation Workbench (Desktop Editor)                 |
|  Scene Hierarchy | Data-Driven Inspector | Tilemap & Prefab Tools     |
|  60 Hz Transport | Undo/Redo (.pfscene)  | Live C++ Build & Reload    |
+-----------------------------------+-----------------------------------+
                                    |  Plugin ABI (SceneProjectRuntime)
            +-----------------------+-----------------------+
            v                                               v
+-----------------------------------+   +-----------------------------------+
|     RoverLabRuntime (.dylib)      |   |   AntSimulationRuntime (.dylib)   |
| - LiDAR, Ultrasonic & IR Sensors  |   | - 1,000+ Foraging Colony Agents   |
| - Log-Odds Occupancy Grid Mapping |   | - Home & Food Pheromone Fields    |
| - Frontier & Swept A* Navigation  |   | - Spatial Grid & Wall Collisions  |
| - Micromouse Maze Solver          |   | - Batched Mesh & Zoom LOD         |
+-----------------------------------+   +-----------------------------------+
            |                                               |
            +-----------------------+-----------------------+
                                    v
+-----------------------------------------------------------------------+
|                       PipeFrame::Engine (C++20)                       |
|  ECS Component Pools & Queries | ComponentSchema | EnvironmentQueries |
|  Declarative UI (ViewPanel)    | Asset Database  | SFML 3 Backend     |
+-----------------------------------------------------------------------+
```

## Included Reference Simulations

1. **RoverLab (`examples/RoverLab`):** Works like an autonomous indoor robot (similar to a smart Roomba or Micromouse robot) that scans unknown rooms with simulated **360° LiDAR**, **ultrasonic sonar**, or **infrared** wall sensors, builds a live 2D occupancy map, and plans safe, optimal routes to pinpointed targets using **A\***, **Dijkstra**, **BFS**, **DFS**, **Flood-Fill**, and **Right-Hand** algorithms.
2. **AntSimulation (`examples/AntSimulation`):** Models emergent swarm pathfinding across **1,000+ agents**, where leading ants explore authored terrain, deposit home and food pheromone trails, and guide the colony onto the strongest, most popular routes while supporting live food/wall painting and per-agent telemetry inspection.

---

## Fastest Way to Try PipeFrame

If your build environment is already configured (see **[Build and Run Guide](https://github.com/Doan-MHV/PipeFrame/wiki/Build-and-Run-Guide)** for first-time setup):

```sh
# 1. Configure & build Release binaries
cmake --preset release -DCMAKE_TOOLCHAIN_FILE="$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build --preset release --target SimulationWorkbench RoverLabRuntime AntSimulationRuntime

# 2. Launch RoverLab or AntSimulation in the desktop editor
./cmake-build-release/apps/SimulationWorkbench/SimulationWorkbench --project examples/RoverLab/project.pipeframe
./cmake-build-release/apps/SimulationWorkbench/SimulationWorkbench --project examples/AntSimulation/project.pipeframe
```
