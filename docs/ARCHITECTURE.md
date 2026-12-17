# Architecture

## Reuse boundary

MCUIR is an out-of-tree extension, not a fork of LLVM. The existing stm32-polyhedral-compiler repository provides the pinned Docker toolchain and original workload. MCUIR owns the driver patch, pass plugins, semantic checks, optimization policy, and tests. The separation is a proposed project contract; no generated model artifacts or upstream libraries are copied here.

## Staged execution

```
ONNX file -> onnx-mlir (registered ONNX IR)
  -> onnx-mlir-opt + MCUIRONNXPasses.so (P00/P01)
  -> verified integer TOSA boundary
  -> mlir-opt + MCUIRMLIRPasses.so (P02 onward)
  -> Linalg/Affine/SCF -> bufferization -> LLVM -> Cortex-M7
```

TOSA handoff prohibits unresolved ONNX-specific operations, types and attributes. Unsupported or FP32 boundaries must be made explicit and cannot be claimed as supported integer scope. Use upstream TOSA-to-Linalg, structured transformations, bufferization and LLVM lowering wherever possible. Preserve shape, quantization, padding and rounding contracts.

## Infrastructure layers

| Layer | Existing mechanism | MCUIR responsibility |
| --- | --- | --- |
| Driver | MlirOptMain; onnx-mlir-opt main | Add ONNX plugin input and registration before pipeline setup |
| Loader | PassPlugin, DynamicLibrary | Build two Linux host modules; verify ABI and dynamic linkage |
| Parser | PassPipelineCLParser, TextualPipeline | Explicit textual pipeline only initially |
| Registry | PassRegistration, PassPipelineRegistration | Unique mcuir-* names, probe then real passes |
| Execution | PassManager, OpPassManager, OpToOpPassAdaptor | Anchor, dependent dialects, failure, preservation contracts |

## Roadmap

ENV-03 infrastructure; ENV-04 smoke tests; ENV-05/06 checker and registered original ONNX export. P00 candidate ledger; P01 integer TOSA; P02 structured Linalg and numerical/bufferization baseline. P03 dependence and schedule legality; P04 memory-constrained tiling/fusion; P05 bufferization and physical planning; P06/P07 target lowering and firmware; P08 measurement. Do not start P03 before P00-P02 correctness gate. No custom allocator or external solver before a demonstrated requirement.

## Planned files

CMakeLists.txt, cmake/Toolchain.cmake, patches/onnx-mlir/0001-enable-pass-plugins.patch, include/mcuir/Passes.h, lib/Passes/ProbePass.cpp, lib/Plugins/{MLIRPlugin,ONNXPlugin}.cpp, scripts/audit-toolchain.sh, scripts/build.ps1, scripts/test.ps1, tests/infrastructure/. Names are design proposals, not implemented files.
