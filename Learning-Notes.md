# Learning Notes

## The 10 Guided Lessons

| # | Lesson | Example Binary |
| --- | --- | --- |
| 1 | [Values, references and const](https://github.com/sumoward/learn-cpp/blob/master/lessons/01-values.md) | `./build/examples/values` |
| 2 | [Classes, invariants and operators](https://github.com/sumoward/learn-cpp/blob/master/lessons/02-classes.md) | `./build/examples/classes` |
| 3 | [RAII: destructors do the cleanup](https://github.com/sumoward/learn-cpp/blob/master/lessons/03-raii.md) | `./build/examples/raii` |
| 4 | [Move semantics and smart pointers](https://github.com/sumoward/learn-cpp/blob/master/lessons/04-ownership.md) | `./build/examples/ownership` |
| 5 | [Templates, concepts and constexpr](https://github.com/sumoward/learn-cpp/blob/master/lessons/05-templates.md) | `./build/examples/templates` |
| 6 | [The standard library and lambdas](https://github.com/sumoward/learn-cpp/blob/master/lessons/06-stl.md) | `./build/examples/stl` |
| 7 | [Entities as handles](https://github.com/sumoward/learn-cpp/blob/master/lessons/07-entities.md) | `./build/examples/entities` |
| 8 | [Sparse sets: packed components](https://github.com/sumoward/learn-cpp/blob/master/lessons/08-sparse-set.md) | `./build/examples/sparse-set` |
| 9 | [The registry: type erasure and views](https://github.com/sumoward/learn-cpp/blob/master/lessons/09-registry.md) | `./build/examples/registry` |
| 10 | [Zero cost, undefined behaviour and sanitizers](https://github.com/sumoward/learn-cpp/blob/master/lessons/10-zero-cost.md) | `./build/examples/zero-cost`, `./build/examples/dangling` |

Lessons 1–6 teach modern C++20 fundamentals through small standalone programs; Lessons 7–10 walk through the ECS in `include/ecs/` and the fireworks simulation in `src/fireworks.cpp`.

## Teaching-ECS Boundaries

- Single-threaded by design.
- Adding or removing a component while iterating a `registry.view<...>()` over that component invalidates the loop — systems collect affected entities first and apply structural changes afterward.
- `examples/dangling.cpp` intentionally triggers undefined behavior so you can watch `ctest --preset asan` catch it.
