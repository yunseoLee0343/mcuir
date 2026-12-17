# MCUIR

An out-of-tree MLIR compiler extension for static, quantization-aware inference on STM32H743VIT6 (Cortex-M7). Initial workload: the original YOLOX-Nano 256 W8A8 QDQ ONNX model maintained in [stm32-polyhedral-compiler](https://github.com/yunseoLee0343/stm32-polyhedral-compiler).

## Scope

Reuse the pinned LLVM/MLIR and ONNX-MLIR toolchain, upstream dialects, transformations, pass infrastructure and target lowering. Implement only missing semantic checks, dependence-aware optimization policies and target memory constraints. CMSIS-NN is a reference rather than a generated-kernel dependency.

## Current phase

ENV-03: driver and plugin infrastructure. The user reported a successful integrated toolchain build; binary ABI, symbol export, plugin execution, reproducibility and numerical validation are not yet verified.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Status and gates](docs/STATUS.md)
- [Driver and plugin integration source audit](docs/infrastructure/DRIVER.md)

## Dependency contract

Use the existing Docker build tree and [toolchain.lock.yaml](https://github.com/yunseoLee0343/stm32-polyhedral-compiler/blob/main/toolchain.lock.yaml), not a newer system installation:

- LLVM/MLIR: `43574226b712f94de17f07392a64282ac8ddab23`
- ONNX-MLIR: `7c83c0353aa5a0b4e53eab8ed02a96eaa0fc3d51`

No LLVM source copy or rebuilding mandate. The ONNX-MLIR driver extension will be managed as a small patch. Production input must use registered dialects. P03 cannot begin before the P00–P02 correctness gate.

This initial repository contains design and source-review documentation only.
