# AI & Agent Lessons Learned (C++)

This page records what we learned about working with AI and autonomous coding agents while building **Learn C++** (`sumoward/learn-cpp`, Day 3 of the language-a-day series).

## How AI & Agents Interacted with C++

- **One local compiler is not enough for C++:** The agent built and verified the full ECS, fireworks simulation, and 35 tests cleanly on its local Linux environment — yet GitHub Actions CI immediately surfaced two genuine cross-compiler issues that only showed up under different compilers and optimization pipelines.
- **Strict warning flags + sanitizers turn subtle C++ footguns into actionable feedback:** Compiling with `-Wall -Wextra -Wpedantic -Wshadow -Werror` plus an `asan` CMake preset (ASan + UBSan) let the agent verify RAII lifetimes, template instantiations, and memory safety automatically, including proving that `examples/dangling.cpp` fails under sanitizers as intended.
- **Deterministic headless modes are essential for visual apps:** Because an autonomous agent cannot watch a live terminal animation in CI, exposing `--plain` and a fixed `--seed` allowed golden-frame snapshot testing across Linux and macOS.

## What CI & Automated Review Caught

PR #1 hit two classic C++ portability lessons during CI before merging cleanly:

1. **GCC 13 `-Warray-bounds` warning:** Triggered on CI under GCC 13 with optimizations enabled even though local builds passed. Tightening the bounds/indexing resolved it cleanly without suppressing warnings.
2. **Cross-compiler floating-point determinism (FMA contraction):** Golden-frame tests diverged across compilers/architectures because some targets contracted `a * b + c` into a single fused multiply-add (FMA) instruction with different rounding. Passing **`-ffp-contract=off`** restored bit-identical simulation output across GCC, Clang, and Apple Clang.

## Practical Takeaways

- **Always run a multi-compiler CI matrix for C++:** Testing across GCC, Clang, and Apple Clang (and both `libstdc++` and `libc++`) catches real standard-library, warning, and floating-point differences that single-compiler agent runs miss.
- **Control floating-point contraction for deterministic tests:** Whenever an AI agent writes golden-output tests for physics or graphics code in C++, disable FMA contraction (`-ffp-contract=off`) and use a deterministic cross-platform PRNG rather than `std::mt19937` + `std::uniform_real_distribution` (whose distribution formulas vary across standard libraries).
- **Document what wasn't verified locally:** macOS CI passed remotely, while live interactive terminal animation wasn't visually watched by the agent — explicitly recording that verification boundary keeps human review focused on the right things.
