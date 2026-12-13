# Setup and Build

## Prerequisites

- **CMake 3.21+**
- **C++20 compiler:** GCC 11+, Clang 16+, or Apple Clang (Xcode 16)
- Zero third-party libraries (Ubuntu: `build-essential cmake`; macOS: `xcode-select --install` and `brew install cmake`)

## Build & Run Commands

```sh
git clone https://github.com/sumoward/learn-cpp.git
cd learn-cpp
cmake --preset default
cmake --build --preset default
ctest --preset default
./build/fireworks
```

### Fireworks CLI Options

- `./build/fireworks` — animates in colour for 120 ticks (`Ctrl-C` to stop early)
- `./build/fireworks --seed 7 --frames 400 --width 100` — custom seed, frame count, and terminal width
- `./build/fireworks --plain` — prints only the final frame (deterministic across platforms for tests and CI)

### CMake Presets (`CMakePresets.json`)

| Preset | Build Dir | Purpose |
| --- | --- | --- |
| `default` | `build/` | `RelWithDebInfo` optimised build with debug info |
| `debug` | `build/debug/` | Unoptimised `Debug` build |
| `asan` | `build/asan/` | `Debug` + `LEARN_CPP_SANITIZE=ON` (ASan + UBSan with leak detection) |

```sh
cmake --preset asan && cmake --build --preset asan && ctest --preset asan
```

## Continuous Integration

`.github/workflows/ci.yml` compiles every target with `-Wall -Wextra -Wpedantic -Wshadow -Werror` and tests across:
1. **GCC** and **Clang** on Linux
2. **Apple Clang** on macOS
3. **AddressSanitizer & UndefinedBehaviorSanitizer**, including verifying that the deliberate bug in `examples/dangling.cpp` is caught
