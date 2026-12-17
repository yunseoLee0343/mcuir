# Driver and Plugin Infrastructure — pinned source audit

## Source revisions

- LLVM/MLIR: 43574226b712f94de17f07392a64282ac8ddab23.
- ONNX-MLIR: 7c83c0353aa5a0b4e53eab8ed02a96eaa0fc3d51.
- [MlirOptMain.cpp](https://github.com/llvm/llvm-project/blob/43574226b712f94de17f07392a64282ac8ddab23/mlir/lib/Tools/mlir-opt/MlirOptMain.cpp)
- [MlirOptMain.h](https://github.com/llvm/llvm-project/blob/43574226b712f94de17f07392a64282ac8ddab23/mlir/include/mlir/Tools/mlir-opt/MlirOptMain.h)
- [PassPlugin.cpp](https://github.com/llvm/llvm-project/blob/43574226b712f94de17f07392a64282ac8ddab23/mlir/lib/Tools/Plugins/PassPlugin.cpp)
- [Unix DynamicLibrary.inc](https://github.com/llvm/llvm-project/blob/43574226b712f94de17f07392a64282ac8ddab23/llvm/lib/Support/Unix/DynamicLibrary.inc)
- [PassRegistry.cpp](https://github.com/llvm/llvm-project/blob/43574226b712f94de17f07392a64282ac8ddab23/mlir/lib/Pass/PassRegistry.cpp)
- [Pass.cpp](https://github.com/llvm/llvm-project/blob/43574226b712f94de17f07392a64282ac8ddab23/mlir/lib/Pass/Pass.cpp)
- [onnx-mlir-opt.cpp](https://github.com/onnx/onnx-mlir/blob/7c83c0353aa5a0b4e53eab8ed02a96eaa0fc3d51/src/Tools/onnx-mlir-opt/onnx-mlir-opt.cpp)

## 1. CLI registration versus CLI execution

MlirOptMainConfigCLOptions (L72) is a lazily constructed ManagedStatic singleton (L346). Most cl::opt options bind inherited configuration fields via ExternalStorage and cl::location. The cl::list of plugin paths (L204) instead has a callback (L282) that fires during command-line parsing, not while the singleton is constructed. The constructor creates the static PassPipelineCLParser (L296) and stores a deferred callback via setPassPipelineParser (L297). registerCLIOptions (L697) also installs context, printer, pass-manager and timing options. parseCLIOptions (L717) binds input and -o and parses argv. createFromCLOptions (L353) copies the configured base object.

## 2. PassPlugin::load and symbol identity

The loader opens the library permanently; Unix HandleSet::DLOpen calls dlopen with RTLD_LAZY | RTLD_GLOBAL. getAddressOfSymbol uses dlsym on that library handle. The C-linkage entry mlirGetPassPluginInfo returns an API version, name, version and a registration callback. Loader checks API version 1 and a nonnull callback. This is only the plugin entry protocol, not a general C++ ABI check. LLVM retains the library handle, allowing allocator functions and virtual methods to remain callable after the local PassPlugin wrapper expires.

registerPassRegistryCallbacks invokes the plugin function. PassRegistration uses registerPass(allocator). PassRegistry.cpp L149 creates a temporary pass, obtains argument and description, inserts a PassInfo and checks TypeID against existing entries. Host and plugin must use a coherent MLIR runtime/registry. Unconditionally linking duplicate static MLIR libraries into the plugin is not accepted. Inspect actual symbols and link commands before choosing final linkage.

## 3. Deferred pipeline construction

setPassPipelineParser (L358) installs a std::function callback; it does not parse or execute the pipeline at registration time. It captures the parser by reference; the upstream static parser remains alive. At invocation it adapts errors to MLIR diagnostics, calls addToPipeline, optionally dumps the pipeline, and returns LogicalResult.

PassPipelineCLParser stores --pass-pipeline as a string. addToPipeline (PassRegistry.cpp L1003) rejects mixing the textual pipeline and individual pass options, calls parsePassPipeline, and moves the resulting OpPassManager into the supplied manager's base subobject. TextualPipeline parses nested elements and options, resolves named pipelines first and then passes via the registry, constructs passes with their allocators and initializes options. Explicit nesting checks anchor compatibility. PassNameParser::initialize (L866) enumerates the registry for individual flags earlier; late plugins therefore use textual --pass-pipeline only initially.

## 4. IR parsing and execution

The stream overload of MlirOptMain (L748) splits the input as configured and creates a context per chunk via processBuffer (L643), using the provided DialectRegistry. It applies unregistered-dialect policy and diagnostic handlers. performActions (L501) temporarily disables threading, builds ParserConfig with verification enabled by default and attaches resource handlers. parseSourceFileForTool (mlir/include/mlir/Tools/ParseUtilities.h) selects parseSourceFile<ModuleOp> when implicit module insertion is enabled, otherwise parses without that wrapper. An OwningOpRef owns the IR; failure returns before pass execution. Threading is restored and remarks are configured.

L585 constructs a PassManager anchored at the parsed operation; enables verification, CLI instrumentation, timing and optional reproducer options. setupPassPipeline (L592) calls the stored callback if any. pm.run (L596) validates the anchor, loads dependent dialects, finalizes the pass list, initializes passes, constructs a ModuleAnalysisManager, and calls OpToOpPassAdaptor::runPipeline. Each pass executes against an eligible operation, invalidates nonpreserved analyses, verifies when applicable, and propagates failures. Accurate preservation is mandatory; verify-each can skip a pass that claims all analyses preserved in ordinary builds. After successful execution the driver prints IR or bytecode; the outer CLI overload retains the output file only on success. Diagnostic-test mode has its own expected-diagnostic success semantics.

## 5. ONNX host patch contract

ONNX driver L105 removes unrelated options, L107–114 registers dialects and passes, L122 creates its own parser, L125 parses command line, L132 initializes config, L150 configures passes, L155–175 installs the setup callback including DisposableGarbageCollector, and L189 calls the stream overload. It does not call upstream registerAndParseCLIOptions.

Add a categorized list option after option filtering and before parsing. After successful CLI parsing and before initCompilerConfig, iterate paths, load each plugin, consume/report errors with llvm::toString(plugin.takeError()) and return nonzero on failure; call registerPassRegistryCallbacks on success. Preserve the existing setup callback and ONNX instrumentation. Support textual pipelines, not dynamically added individual pass flags, in the first implementation. Source patch not yet implemented.

The [MLIROptLib CMake](https://github.com/llvm/llvm-project/blob/43574226b712f94de17f07392a64282ac8ddab23/mlir/lib/Tools/mlir-opt/CMakeLists.txt) links MLIRPluginsLib publicly. [mlir-opt CMake](https://github.com/llvm/llvm-project/blob/43574226b712f94de17f07392a64282ac8ddab23/mlir/tools/mlir-opt/CMakeLists.txt) uses SUPPORT_PLUGINS and export_executable_symbols_for_plugins. The ONNX executable CMake has no equivalent explicit export call. Audit the actual binary; for Linux an ENABLE_EXPORTS relink is a candidate, not a guarantee that every archive member is present or visible. Use generated ONNX headers from the exact build tree, matching ABI flags. No custom dialect plugin is required for the initial probes.

## 6. ABI and export audit

Run inside the existing Docker container (Host is Linux amd64, not ARM):

```sh
for host in mlir-opt onnx-mlir-opt; do
  path=$(command -v "$host")
  echo "$path"
  readelf -h "$path"
  readelf -d "$path"
  nm -D -C --defined-only "$path" | grep -E 'mlir::registerPass|mlir::Pass::|mlir::ONNXConvOp' || true
  "$host" --help | grep -E 'load-(pass|dialect)-plugin' || true
done
grep -E '^(BUILD_SHARED_LIBS|LLVM_ENABLE_PLUGINS|LLVM_EXPORT_SYMBOLS_FOR_PLUGINS|LLVM_ENABLE_PIC|LLVM_ENABLE_RTTI|LLVM_ENABLE_EH|CMAKE_CXX_COMPILER):' /opt/build/llvm/CMakeCache.txt
```

Compare actual compile and link commands (ninja -t commands or compile_commands.json if generated), compiler and stdlib ABI, exact revisions, RTTI/EH/build definitions and generated headers. After building our own trusted module, inspect readelf -h/-d, nm -D --defined-only for mlirGetPassPluginInfo, nm -D --undefined-only for imports, and ldd for shared dependencies. Undefined imports are not inherently errors: the host or dependencies must supply them. ldd alone cannot prove plugin resolution against the actual host. LD_BIND_NOW=1 forces eager binding when running the probe against the host. Check exact mangled symbols where necessary; use LD_DEBUG=bindings for diagnosing actual provider. Run probe with and without plugin; positive execution plus negative cases are the decisive evidence. API version mismatch, missing entry point, missing file, unknown pass and wrong anchor must be tested. Stock mlir-opt loader may log/ignore a request or fail; do not assume every loading failure alone gives nonzero. ONNX patch explicitly fails closed.

## 7. Intended CLI

```sh
mlir-opt input.mlir --load-pass-plugin=./libMCUIRMLIRPasses.so \
  --pass-pipeline='builtin.module(mcuir-probe)' --verify-each -o output.mlir

onnx-mlir-opt input-onnx.mlir --load-pass-plugin=./libMCUIRONNXPasses.so \
  --pass-pipeline='builtin.module(mcuir-onnx-probe)' --verify-each -o output.mlir
```

These commands depend on unimplemented plugin targets and the ONNX patch. Source review is complete for the stated path; binary and execution results are pending.
