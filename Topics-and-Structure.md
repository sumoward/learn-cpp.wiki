# Topics and Structure

## ECS Architecture

```mermaid
flowchart LR
    ENT["Entity Handle (slot + generation)"] --> REG["Registry"]
    REG --> P1["SparseSet<Position> (dense + data)"]
    REG --> P2["SparseSet<Velocity> (dense + data)"]
    REG --> P3["SparseSet<Rocket / Spark / Lifetime>"]
    REG -->|view&lt;Position, Velocity&gt;()| SYS["Systems: launch → physics → lifetime → cull"]
    SYS --> REND["Terminal Renderer (RAII guard)"]
```

## Directory & File Breakdown

| Path | Responsibility |
| --- | --- |
| `include/ecs/entity.hpp` | Generational entity handle (`slot` index + `generation` counter) |
| `include/ecs/sparse_set.hpp` | Contiguous `std::vector`-backed `SparseSet<T>` with O(1) add, lookup, and swap-and-pop remove |
| `include/ecs/registry.hpp` | Owns entities and type-erased component pools; builds variadic template `view<Components...>()` iterators |
| `include/fireworks/` | `vec2.hpp`, deterministic `random.hpp`, and show components (`fireworks.hpp`) |
| `src/fireworks.cpp` | Four simulation systems (launch, physics, lifetime/burst, cull) and frame renderer |
| `src/main.cpp` | CLI argument parsing and RAII terminal guard |
| `lessons/01-values.md` – `10-zero-cost.md` | 10 progressive C++20 language and ECS lessons |
| `examples/*.cpp` | 11 runnable programs (`values`, `classes`, `raii`, `ownership`, `templates`, `stl`, `entities`, `sparse-set`, `registry`, `zero-cost`, `dangling`) |
| `tests/` | Zero-dependency 80-line test harness (`check.hpp`) + 35 unit tests (`test_sparse_set`, `test_registry`, `test_view`, `test_vec2`, `test_fireworks`) and a 2,000-tick entity-leak check |
| `CMakeLists.txt` & `CMakePresets.json` | Targets, strict compiler warnings, and `default` / `debug` / `asan` presets |
