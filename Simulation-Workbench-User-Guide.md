# Simulation Workbench User Guide

The **Simulation Workbench** is PipeFrame's desktop IDE for authoring 2D worlds, inspecting live entity/component data, visualizing physics and mesh debug layers, and hot-reloading C++20 simulation plugins without restarting the editor.

---

## 1. Workspace Layout

When a project is open, the Workbench organizes tools into four main regions:

1. **Top Transport & Project Toolbar:**
   - **Playback Transport (Top Center):** `PLAY` / `PAUSE`, `STEP` (advance exactly one `1/60 s` fixed tick), `RESET` (restore authored starting scene state), and speed multipliers (`1X`, `2X`, `4X`, `MAX`).
   - **Project & Scene Bar:** `SCENES` (switch `.pfscene` files), `NEW`, `OPEN`, `UNDO`, `REDO`, `SAVE`, `SAVE AS`, `EDITOR`, `ASSETS` (textures, materials, tilesets, maps, prefabs), `PANELS ON/OFF`, `BUILD & RELOAD`, `RELOAD`, `METRICS`, `PHYSICS ON/OFF`, and `MESH ON/OFF`.
   - **Viewport Camera Bar:** `MOVE`, `WORLD`, `CENTER`, `GRID ON/OFF`, grid spacing, `ORIGIN 0,0`, `MAP LOCKED`, and `FRAME`.
2. **Center 2D World Viewport:**
   - **Pan / Zoom:** Drag with middle-mouse (or camera tool) to pan; scroll the mouse wheel to zoom smoothly toward the cursor.
   - **Select & Drag:** Left-click entities to select and drag them in the scene (even while the simulation is playing); right-click to open the context menu (`Add Object`, `Delete Selected`, `Create Prefab`, `Save`).
3. **Right Dock — `HIERARCHY` & Data-Driven `INSPECTOR`:**
   - **`HIERARCHY`:** Lists every entity in the active scene. Click **`+`** to instantiate engine entities (`Playground`, `Environment Obstacle`) or custom project entities (`RoverEntity`, `LiDAR Sensor`, `Ant Colony`, `Food Source`), or generate new C++ source modules.
   - **`INSPECTOR`:** Automatically generates validated UI controls (numeric inputs with units/bounds, dropdown enums, booleans, vectors, asset pickers, and read-only live telemetry) from each attached component's C++ schema. Click **`+ ADD COMPONENT`** to attach additional components or **`REMOVE`** to detach them.
4. **Edge Drawers & Bottom Diagnostics Dock:**
   - Simulation plugins mount collapsible drawers along the left, right, or bottom edges of the viewport (such as `ROVER MISSION`, `DISCOVERED MINIMAP`, `FOOD / TOOLS`, and `SELECTED ANT`).
   - The bottom dock provides `CONSOLE` build/runtime diagnostics, `PROFILE` timing, and telemetry tabs.

---

## 2. Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `P` | Toggle **Play / Pause** |
| `.` *(Period)* | **Step** forward by exactly 1 fixed simulation tick (`1/60 s`) while paused |
| `S` | Toggle **MAX** simulation speed |
| `F6` | Cycle workspace / Zen mode (expands viewport while keeping transport controls) |
| `Tab` / `Shift+Tab` | Move keyboard focus across UI controls |
| `Esc` | Dismiss active context menu or modal dialog |

---

## 3. Authoring Scenes, Tilemaps & Assets

1. **Create or Select a Map Surface:**
   - Click **`+ → Playground`** in `HIERARCHY` to add a bounded authoring surface, then open **`ASSETS → Maps → New Map`** to create and bind a tilemap asset.
2. **Paint Walls & Terrain:**
   - Choose a tile (e.g., `Wall`) and a tool (`Brush`, `Line`, `Rectangle`, `Ruler`), then paint directly in the viewport.
   - Use **`Undo Map` / `Redo Map`** for stroke-level undo, **`Save Map`** to persist the tilemap asset, and **`SAVE`** on the top toolbar to save the `.pfscene` file.
3. **Assign Visual Assets (Textures & Materials):**
   - Drop `.png` textures into your project's `Assets/` directory — PipeFrame indexes project assets automatically without requiring a manual manifest.
   - Open **`ASSETS → Materials`** to create a material referencing your texture/tint, then bind that asset in the entity's **Inspector** (for example, on `Playground` or `SpriteRendererComponent`).
4. **Prefabs:**
   - Right-click any configured entity in the viewport and select **`CREATE PREFAB`**. Re-instantiate it anywhere via **`ASSETS → Prefabs → INSTANTIATE PREFAB`**.

---

## 4. Walkthrough: Using RoverLab

Launch RoverLab:
```sh
./cmake-build-release/apps/SimulationWorkbench/SimulationWorkbench \
  --project examples/RoverLab/project.pipeframe
```

1. **Choose a Scene (`SCENES`):**
   - **`Ultrasonic` / `LiDAR`:** Multi-room autonomous exploration and click-to-goal navigation (similar to a smart Roomba scanning an unknown home).
   - **`Microbot` / `MicrobotMedium` / `MicrobotHard`:** Classic Micromouse maze solving using 4 short-range infrared wall sensors.
2. **Explore & Route (`ROVER MISSION` & `DISCOVERED MINIMAP` Drawers):**
   - Press **`PLAY`**. Watch the rover scan walls in real time and expand its log-odds occupancy grid inside **`DISCOVERED MINIMAP`** (grey = free space, red = occupied wall, amber = uncertain, dark = unknown).
   - Toggle **`PHYSICS ON`** in the top toolbar to visualize live LiDAR/sonar rays and the rover's swept turning-safety envelope.
   - In `Ultrasonic` or `LiDAR`, click **`SELECT DESTINATION`** inside `ROVER MISSION`, then click any point in the room — the rover plans a safe, minimum-time path there using turn-cost **A\***.
   - Select **`RoverEntity`** in `HIERARCHY` to switch planners (`AStar`, `Dijkstra`, `BFS`, `DFS`, `FloodFill`, `RightHand`), mission modes, or sensor parameters live in the **Inspector**.
3. **Compare Runs (`BENCHMARK RESULTS` Drawer):**
   - Open `BENCHMARK RESULTS` to inspect saved `.pfbench` runs, filter by scene or planner, and export comparison CSV tables.

---

## 5. Walkthrough: Using AntSimulation

Launch AntSimulation:
```sh
./cmake-build-release/apps/SimulationWorkbench/SimulationWorkbench \
  --project examples/AntSimulation/project.pipeframe
```

1. **Run & Scale Speed:**
   - Press **`PLAY`**, then try **`2X`**, **`4X`**, or **`MAX`** on the transport bar to watch 1,000+ ants fan out from the colony, discover green food clusters, and reinforce glowing home/food pheromone highways.
2. **Interactive Painting (`FOOD / TOOLS` Left Drawer):**
   - Open **`FOOD / TOOLS`** on the left edge of the viewport to paint new food sources or obstacles live while the simulation runs, and watch the colony dynamically re-route toward shorter or richer paths.
3. **Inspect Individual Agents (`SELECTED ANT` Right Drawer):**
   - Click any ant in the world (or open **`SELECTED ANT`**) to lock the camera onto a single ant and inspect its live state, speed, carried food, and foraging timer.
4. **Inspect Engine Internals (`PHYSICS ON` & `MESH ON`):**
   - Toggle **`PHYSICS ON`** to see the spatial collision grid and circle colliders, or **`MESH ON`** to inspect PipeFrame's batched triangle-mesh rendering and zoom-dependent level-of-detail (`LOD`).
