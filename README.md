<div align="center">

# ggml-sr

**A ggml fork tuned for [SR.cpp](https://github.com/jonathanbola14/SR.cpp) image upscaling.**

[![Upstream](https://img.shields.io/badge/upstream-ggml--org%2Fggml-blue)](https://github.com/ggml-org/ggml)
[![Consumer](https://img.shields.io/badge/consumer-SR.cpp-green)](https://github.com/jonathanbola14/SR.cpp)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

</div>

## What is this?

`ggml-sr` is [Jonathan](https://github.com/jonathanbola14)'s fork of
[ggml](https://github.com/ggml-org/ggml), the tensor library behind
[SR.cpp](https://github.com/jonathanbola14/SR.cpp). The SR-specific ops and Vulkan
kernels live here so `SR.cpp` can consume ggml as a submodule without giving up
upstream updates.

## Branch model

| Branch | Role |
|---|---|
| **`sr.cpp`** (default) | SR.cpp customizations on a pinned upstream base |
| `master` | Clean mirror of `ggml-org/ggml`; never rewritten |

The current base is `da8e2a54` (upstream ggml 0.27.0).

## SR.cpp customizations

- **Custom ops** — `GGML_OP_PRELU`, `GGML_OP_AFFINE` and `GGML_UNARY_OP_MISH`,
  with CPU forwards, MISH backward and Vulkan dispatches.
- **Vulkan kernels** — depthwise vec4 conv (`conv2d_dw4`), direct conv2d
  (opt-in with `GGML_VK_CONV2D_DIRECT=1`) and broadcast-bias epilogues for
  `mul_mm` and `conv2d_mm`.
- **CMake portability** — `PROJECT_SOURCE_DIR` instead of `CMAKE_SOURCE_DIR`,
  so the tree configures both standalone and embedded in a parent project.

## Using it

As a submodule of SR.cpp:

```bash
git clone --recurse-submodules https://github.com/jonathanbola14/SR.cpp.git
```

Standalone:

```bash
cmake -S . -B build
cmake --build build -j"$(nproc)"
```

## Updating from upstream

```bash
git fetch upstream
git switch sr.cpp
git rebase <upstream-commit>
# resolve conflicts, keeping the SR.cpp customizations
# validate against SR.cpp before pushing
git push origin sr.cpp
```

Then bump the submodule pointer in SR.cpp. The full procedure lives in
[`docs/guides/ggml-fork.md`](https://github.com/jonathanbola14/SR.cpp/blob/main/docs/guides/ggml-fork.md).

## License

MIT, same as upstream ggml. See [`LICENSE`](LICENSE) and the upstream project for the
original copyright notices.
