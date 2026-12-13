Welcome to the learn-cpp wiki!
# Learn C++: a fireworks show on a tiny ECS — Wiki

Welcome to the documentation Wiki for **Learn C++** ("Day 3 of the language-a-day series"), a dependency-free **C++20** project that builds a small **entity component system (ECS)** and drives a seeded, deterministic terminal fireworks show alongside 10 progressive lessons.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — exploring RAII, move semantics, templates, sparse-set data layouts, zero-cost abstractions, and sanitizers.

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — CMake 3.21+ and C++20 compiler prerequisites (GCC 11+, Clang 16+, Apple Clang), presets (`default`, `debug`, `asan`), running `./build/fireworks`, and CI matrix
- **[Topics and Structure](Topics-and-Structure)** — ECS registry & sparse-set diagram, `include/ecs/`, `include/fireworks/`, `src/`, `examples/`, `lessons/`, and `tests/`
- **[Learning Notes](Learning-Notes)** — All 10 guided lessons (`01-values.md`–`10-zero-cost.md`), how the ECS works, and teaching-ECS boundaries
- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Cross-compiler GCC 13 `-Warray-bounds`, floating-point FMA contraction (`-ffp-contract=off`), and deterministic golden-frame testing when AI agents write C++

## What Was Explored Here

- Splitting objects into generational entity handles (`entity.hpp`), packed contiguous `SparseSet<T>` component pools (`sparse_set.hpp`), and variadic template `registry.view<Components...>()` loops (`registry.hpp`)
- Driving four systems (launch, physics, lifetime/burst, cull) plus an ANSI terminal renderer with deterministic seeded output across platforms
- Compiling every target with `-Wall -Wextra -Wpedantic -Wshadow -Werror`, 35 unit tests, a 2,000-tick leak check, and AddressSanitizer/UBSan verification
