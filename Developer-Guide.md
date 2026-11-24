# Developer Guide

This **Developer Guide** explains PipeFrame's **C++20 architecture**, its **ECS Data-Driven Design**, and how developers create or extend simulation plugins, components, entities, batch systems, custom UI drawers, and automated tests.

---

## 1. Architectural Principles

PipeFrame is built around three core software engineering principles:

1. **Strict Engine / Plugin Separation:**
   - `PipeFrame::Engine` (`engine/`) provides reusable ECS storage, `ComponentSchema` metadata, `EnvironmentQueries` (raycasts, circle sweeps, tilemap collisions), declarative UI (`ViewPanel`), `.pfscene` serialization, and the SFML 3 rendering/windowing backend.
   - `SimulationWorkbench` (`apps/SimulationWorkbench/`) is the desktop editor and plugin host. It contains zero hardcoded `RoverLab` or `AntSimulation` game logic.
   - Each simulation (`examples/RoverLab`, `examples/AntSimulation`, `examples/BasicSimulation`) compiles into a self-contained dynamic library (`.dylib` / `.so`) implementing `SceneProjectRuntime`, loaded and hot-reloaded at runtime with ABI version checking.
2. **Data-Oriented ECS for Performance:**
   - **Entities** are lightweight integer IDs (`pipeframe::ecs::Entity`) — never heavy base classes with deep OOP inheritance trees.
   - **Components** are plain C++20 data structs stored in contiguous pools so Systems iterate over only the exact fields needed per frame (maximizing CPU cache locality).
   - **Systems** execute all simulation, physics, and rendering logic in deterministic phases.
3. **Data-Driven Design for Live Authoring:**
   - Each component declares its metadata once via `Schema()` / `BuildSchema()`. That single schema automatically drives the **Inspector UI**, **field validation**, **Undo/Redo history**, and **`.pfscene` JSON serialization** without custom editor UI code.

---

## 2. Repository & Project Directory Layout

### Repository Root

```text
PipeFrame/
├── engine/                       Shared C++20 ECS engine, UI framework & SFML backend
│   └── include/PipeFrame/
│       ├── Components/           Built-in components (Transform2D, KinematicBody2D, Tilemap...)
│       ├── ECS/                  Entity IDs, contiguous component pools & scene lifecycle
│       ├── Environment/          Raycast, overlap & swept-circle queries (EnvironmentQueries)
│       ├── Project/              ComponentSchema, EntityType, ProjectDefinition, SceneProjectRuntime
│       ├── UI/                   Declarative Flutter-inspired C++ UI (View, ViewPanel, Viewport)
│       └── World/                Ordered SimulationWorld, PhysicsWorld & RenderingWorld bases
├── apps/SimulationWorkbench/     Desktop editor, Inspector, tilemap/prefab tools & plugin loader
├── examples/
│   ├── RoverLab/                 Autonomous robotics mapping, planning & benchmark suite
│   ├── AntSimulation/            1,000+ agent colony foraging & pheromone simulation
│   └── BasicSimulation/          Minimal starter simulation project
└── benchmarks/AntBenchmark/      Headless performance benchmark runner
```

### Anatomy of a PipeFrame Simulation Project

Every simulation project follows a consistent structure:

```text
MyProject/
├── project.pipeframe             JSON project manifest (name, plugin target, startup scene)
├── CMakeLists.txt                Builds <MyProject>Runtime dynamic plugin & CTest targets
├── Assets/                       Auto-indexed textures, materials, tilesets, maps & prefabs
├── Scenes/                       Authored .pfscene JSON scene files
├── Source/
│   ├── Components/               Pure C++20 data structs + BuildSchema() / Schema()
│   ├── Entities/                 EntityType archetypes composing default components
│   ├── Behaviours/               Optional per-entity FixedUpdate behaviours
│   ├── Editor/                   Custom ViewPanel UI drawers & BrushTool implementations
│   ├── World/
│   │   ├── Simulation/           60 Hz fixed-step systems (sensors, AI, planners, grids)
│   │   ├── Physics/              Kinematics, odometry & custom contact solvers
│   │   └── Rendering/            Batched VertexArray / mesh rendering & debug overlays
│   └── Integration/              ProjectDefinition registration & SceneProjectRuntime entry point
└── Tests/                        Headless CTest unit, conformance & parity tests
```

---

## 3. Step-by-Step: Creating or Extending a Simulation

### Step 1: Create a Project

1. Launch `SimulationWorkbench`, click **`NEW`**, and select an empty directory.
2. PipeFrame scaffolds `project.pipeframe`, `CMakeLists.txt`, `Assets/`, `Scenes/`, `Source/`, and `Tests/`.
3. Click **`BUILD & RELOAD`** in the toolbar so the editor compiles and loads your new runtime plugin.

*(You can also generate boilerplate headers directly from the `HIERARCHY` **`+`** source-generation menu, which automatically updates `Source/Integration/GeneratedRegistration.h`.)*

---

### Step 2: Define a Data-Driven Component (`Source/Components/`)

Components hold **pure data** plus a static `Schema()` (or `BuildSchema()` when inheriting from `pipeframe::Component<T>`).

- `.Editable(...)` exposes a validated, editable control in the Inspector and serializes the field to `.pfscene`.
- `.ReadOnly(...)` displays live runtime telemetry in the Inspector without allowing manual edits or overwriting authored defaults on `Reset`.
- `.Validate(...)` enforces cross-field domain invariants before an edit is accepted.

```cpp
// Source/Components/ProbeSettings.h
#pragma once
#include <PipeFrame/Project/ComponentSchema.h>

struct ProbeSettings {
  float speed{20.0f};
  float range{80.0f};
  float stopDistance{6.0f};
  pipeframe::Vector2f direction{1.0f, 0.0f};

  // Runtime telemetry (read-only in Inspector)
  float nearestHit{-1.0f};
  bool blocked{false};

  static auto Schema() {
    using namespace pipeframe;
    return ComponentSchema<ProbeSettings>("project.ProbeSettings", "Probe Settings")
      .Editable({.key = "speed", .displayName = "Speed", .kind = PropertyKind::Number,
                 .defaultValue = 20.0, .minimum = 0.0, .maximum = 200.0, .unit = "m/s"},
                &ProbeSettings::speed)
      .Editable({.key = "range", .displayName = "Ray Range", .kind = PropertyKind::Number,
                 .defaultValue = 80.0, .minimum = 1.0, .maximum = 1000.0, .unit = "m"},
                &ProbeSettings::range)
      .Editable({.key = "stopDistance", .displayName = "Stop Distance", .kind = PropertyKind::Number,
                 .defaultValue = 6.0, .minimum = 0.0, .maximum = 1000.0, .unit = "m"},
                &ProbeSettings::stopDistance)
      .Editable({.key = "direction", .displayName = "Direction", .kind = PropertyKind::Vector2,
                 .defaultValue = Vector2f{1.0f, 0.0f}},
                &ProbeSettings::direction)
      .ReadOnly({.key = "nearestHit", .displayName = "Nearest Hit", .kind = PropertyKind::Number,
                 .defaultValue = -1.0},
                &ProbeSettings::nearestHit)
      .ReadOnly({.key = "blocked", .displayName = "Blocked", .kind = PropertyKind::Boolean,
                 .defaultValue = false},
                &ProbeSettings::blocked)
      .Validate("Stop distance must not exceed ray range and direction must be non-zero",
                [](const ProbeSettings& s) {
                  return s.stopDistance <= s.range && (s.direction.x != 0.0f || s.direction.y != 0.0f);
                });
  }
};
```

Supported `PropertyKind` UI controls include `Boolean`, `Integer`, `Number`, `String`, `Enum` (via `.enumOptions = {...}`), `Vector2`, `Color`, `AssetReference`, and `ObjectReference`.

---

### Step 3: Compose an Entity Archetype (`Source/Entities/`)

An `EntityType` defines which default components are attached when a user creates that entity from the Workbench **`+`** menu:

```cpp
// Source/Entities/ProbeEntity.h
#pragma once
#include <PipeFrame/Components/KinematicBody2DComponent.h>
#include <PipeFrame/Components/Transform2DComponent.h>
#include <PipeFrame/Project/EntityType.h>
#include "../Components/ProbeSettings.h"

class ProbeEntity final : public pipeframe::EntityType {
protected:
  void Build(pipeframe::ecs::World& world, pipeframe::ecs::Entity entity) const override {
    world.Add<pipeframe::Transform2DComponent>(entity);
    world.Add<pipeframe::KinematicBody2DComponent>(entity);
    world.Add<ProbeSettings>(entity);
  }
};
```

---

### Step 4: Write Simulation Logic — Batch Systems vs. Behaviours

PipeFrame supports two complementary ways to write deterministic 60 Hz logic:

#### Pattern A: Batch ECS Systems (Recommended for High-Agent or Multi-Phase Simulations)

Systems query contiguous component pools directly via `scene.Components().Each< Components... >(...)` so only entities possessing **all** requested components are processed:

```cpp
// Scans ONLY entities that have BOTH LidarSensorComponent and Transform2DComponent
class LidarSensorSystem final : public pipeframe::FixedUpdateSystem<void> {
public:
  explicit LidarSensorSystem(pipeframe::ecs::Scene& scene) : scene(scene) {}

  void Update(float dt) override {
    scene.Components().Each<LidarSensorComponent, pipeframe::Transform2DComponent>(
      [&](pipeframe::ecs::Entity id) {
        auto obj = scene.GetObject(id);
        auto& sensor = *obj.GetComponent<LidarSensorComponent>();
        const auto& pose = *obj.GetComponent<pipeframe::Transform2DComponent>();
        // Cast rays against EnvironmentQueries and update occupancy state...
      });
  }

private:
  pipeframe::ecs::Scene& scene;
};
```

Larger projects (`RoverLab` and `AntSimulation`) organize systems into three clean sub-worlds inside `ProjectWorld`:
1. **`SimulationWorld` (`60 Hz` fixed-step):** Sensors, occupancy mapping, pheromone diffusion, path planners.
2. **`PhysicsWorld` (`60 Hz` fixed-step):** Wheel odometry, kinematic integration, spatial-grid contact solvers.
3. **`RenderingWorld` (variable display rate with pose interpolation):** Single-call batched `VertexArray` geometry, zoom-based LOD, and `PHYSICS` / `MESH` debug overlays.

#### Pattern B: `Behaviour` (Convenient for Simple Single-Entity Prototypes)

For lightweight prototypes, derive from `pipeframe::Behaviour` and override `FixedUpdate(float dt)`:

```cpp
class ProbeBehaviour final : public pipeframe::Behaviour {
  void FixedUpdate(float) override {
    auto* settings = GetComponent<ProbeSettings>();
    auto* pose     = GetComponent<pipeframe::Transform2DComponent>();
    auto* body     = GetComponent<pipeframe::KinematicBody2DComponent>();
    auto* queries  = GetService<pipeframe::EnvironmentQueries>();
    if (!settings || !pose || !body || !queries) return;

    const auto hit = queries->RaycastEnvironment(
      pose->position, settings->direction, settings->range, std::uint32_t(body->layerMask));
    settings->nearestHit = hit ? hit->distance : -1.0f;
    settings->blocked    = hit && hit->distance <= (settings->stopDistance + body->radius);
    body->velocity       = settings->blocked ? pipeframe::Vector2f{} : settings->direction * settings->speed;
  }
};
```

---

### Step 5: Add Custom Declarative UI Drawers (`Source/Editor/`)

Projects build custom interactive dashboards and edge drawers in pure C++ (no SFML boilerplate required) using `pipeframe::ui::ViewPanel`:

```cpp
#include <PipeFrame/UI/ViewPanel.h>

class TelemetryDrawer final : public pipeframe::ui::ViewPanel {
public:
  explicit TelemetryDrawer(ProjectWorld& world) : world(world) {}

protected:
  pipeframe::ui::View BuildView() override {
    using namespace pipeframe::ui;
    return views::Column("telemetry-root", {
      views::Text("status", "Active Agents: " + std::to_string(world.AgentCount())),
      views::Button("reset-stats", "CLEAR METRICS", [this] {
        world.ClearMetrics();
        RefreshView();
      }),
    }).Padding(12).Spacing(8);
  }

private:
  ProjectWorld& world;
};
```

---

### Step 6: Register Components, Entities & UI (`Source/Integration/`)

Wire everything together inside `CreateProjectDefinition()` so `SceneProjectRuntime` exposes your types and UI panels to the Workbench:

```cpp
inline auto CreateProjectDefinition() {
  pipeframe::ProjectDefinition<ProjectWorld> project;
  pipeframe_generated::Register(project);

  project.Components<ProbeSettings>();
  project.RegisterEntity<ProbeEntity>(
    {"project.ProbeEntity", "Probe", {}, {pipeframe::Transform2DComponentTypeId}});

  project.UI<TelemetryDrawer>({
    .title = "TELEMETRY",
    .size = {300, 220},
    .placement = pipeframe::ui::PanelPlacement::AtPercent(100, 20)
      .Anchor(pipeframe::ui::PanelAnchor::TopRight)
      .Offset(-16, 0),
    .drawer = true,
  });

  return project;
}
```

Click **`BUILD & RELOAD`** in the Simulation Workbench — PipeFrame compiles your updated plugin in the background, verifies the plugin ABI version, reloads your entities/schemas/drawers, and preserves your authored scene! *(If a C++ syntax error occurs, the Workbench keeps the last good runtime active and prints compiler diagnostics in the bottom `CONSOLE` panel.)*

---

## 4. Writing Automated Verification Tests (`Tests/`)

Every simulation module can be tested headlessly in `CTest` without opening a window by instantiating `SceneProjectRuntime` (or `ProjectWorld`) directly in C++:

1. Add a test executable in your project's `CMakeLists.txt`:
   ```cmake
   add_executable(MyProjectTests Tests/MyProjectTests.cpp)
   target_compile_features(MyProjectTests PRIVATE cxx_std_20)
   target_link_libraries(MyProjectTests PRIVATE PipeFrame::Engine)
   add_test(NAME MyProjectAcceptance COMMAND MyProjectTests)
   ```
2. Advance fixed `1.0f / 60.0f` steps deterministically and assert component telemetry, collision invariants, `.pfscene` round-trip serialization, or seed repeatability.
3. Run `ctest --test-dir cmake-build-release --output-on-failure` to verify all checks pass.
