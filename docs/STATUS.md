# Status — 2026-12-17

| Item | State | Evidence |
| --- | --- | --- |
| ENV-00/01 | source-reviewed in predecessor repository | pinned toolchain, design and lock |
| ENV-02 | user-reported integrated build success | LLVM 24.0.0git, ONNX-MLIR 0.5.1, ARM/Thumb/X86 registered; complete manifests/replay not verified |
| ENV-03-A | source-reviewed; binary audit pending | DRIVER.md contains exact revisions and commands |
| ENV-03-B/C | pending | out-of-tree CMake, MLIR probe |
| ENV-03-D/E | pending | minimal ONNX driver patch, typed ONNX probe |
| ENV-03-F/G/H | pending | pipeline registration, positive/negative execution tests, reproducible workflow |
| ENV-04/05/06 | pending | smoke tests, checker, registered export |
| P00–P08 | pending | P00–P02 gate before P03 |

## Next action

Run binary audit inside the existing Linux Docker image, then build and execute a minimal MLIR plugin. Audit both hosts independently. Do not assert that a successful toolchain build implies ABI compatibility. If the ONNX host is missing exports, relink only the necessary target using a reproducible patch; do not silently change pins.

## Gate

A probe must actually run within the host PassManager, emit a deterministic diagnostic and leave valid IR. ONNX probe must access typed registered ONNX operations. Missing plugin, incompatible entry version, unknown pass, incorrect anchor, explicit pass failure, invalid IR must be tested. Stock mlir-opt loader failure behavior must be observed rather than assumed to return nonzero in every invocation.

No code build, plugin execution, numerical comparison or firmware test was performed in MCUIR during the initial source review.
