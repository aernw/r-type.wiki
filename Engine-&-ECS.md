This page mirrors [`libs/engine/README.md`](https://github.com/aernw1/r-type-mirror/blob/main/libs/engine/README.md) with a wiki-friendly summary.

## Engine Core

- `Engine` coordinates modules, plugins, and the ECS registry.
- `ModuleLoader` handles dynamic `.so/.dylib/.dll` plugins.
- `Logger` offers leveled logging (Debug → Critical).

## Module System

1. Implement `IModule` (name, priority, Initialize/Shutdown/Update).
2. Export `CreateModule` / `DestroyModule` for plugins.
3. Register modules via `engine->RegisterModule()` or load dynamically with `LoadPlugin()`.

## ECS Registry

- Entities are `uint32_t` IDs (`Entity`, `NULL_ENTITY`).
- Components are plain structs in `ECS/Component.hpp`.
- Systems inherit `ISystem` and operate on `Registry`.

Common API calls:

```cpp
Entity e = registry.CreateEntity();
registry.AddComponent(e, Position{100, 200});
auto& pos = registry.GetComponent<Position>(e);
registry.RemoveComponent<Velocity>(e);
registry.DestroyEntity(e);
```

## Systems

- Register systems: `engine->RegisterSystem(std::make_unique<MovementSystem>());`
- Update loop: `engine->UpdateSystems(deltaTime);`