- Topic Name: `heterogeneous_compute`
- Start Date: 2026-11-27
- RFC PR: [vlang/rfcs#39](https://github.com/vlang/rfcs/pull/39)
- V Issue: TBD

# Summary

This RFC proposes an optional, backend-independent integration model for heterogeneous compute in V. V remains the host language: it discovers devices, owns and transfers resources, builds compute pipelines, submits work, and synchronizes execution through ordinary V APIs. Device programs are authored in dedicated shader languages and compiled by their own toolchains rather than by extending V syntax or adding a GPU-specific subset of the V language.

The proposal defines two complementary shader frontends:

1. **RasmShader (`.rasm`)**: a small, statically typed, V-flavored shader language intended to be the approachable and portable default for common graphics and compute workloads. RasmShader is a frontend, not a new GPU backend. Its canonical lowering target is Slang, with direct lowering to a portable target such as WGSL allowed for a demonstrably equivalent subset.
2. **Slang (`.slang`)**: an advanced, full-featured shader language and compiler path for users who need richer language features, specialized GPU capabilities, or direct control over target-specific compilation.

The RasmShader language itself is defined separately in [the RasmShader Language Definition RFC](000-rasmshader-language.md) and its [companion specification](000-rasmshader-language-spec.md). This RFC defines only the V-side integration contract.

Both frontends produce device artifacts plus versioned reflection metadata consumed by a V-side runtime. An optional project manifest, provisionally named `.vcompute`, describes shader sources, entry points, build variants, target profiles, and compiler settings. It is a build description, not another shader language.

Tensor-graph accelerators such as TPU are explicitly separate from thread-oriented GPU kernels. They may later be integrated through a graph-oriented API and a representation/runtime such as StableHLO and OpenXLA, but they are not part of the initial GPU integration contract.

The design must not require changes to ordinary V syntax, a V-native `gpu_kernel` declaration, a V-owned GPU IR, or mandatory dependencies on Slang, RasmShader, CUDA, LLVM, MLIR, or a vendor SDK. All accelerator tooling remains optional for ordinary V programs.

# Motivation

V programs can already call native libraries and foreign APIs. That is sufficient for using existing GPU runtimes, but it leaves application authors to assemble shader compilation, reflection, resource binding, device memory, queue submission, and synchronization conventions themselves. A coherent integration layer can improve the experience without turning V into a shader language or coupling the language to one accelerator vendor.

A design that embeds GPU kernels directly in V has significant costs:

- The V compiler would need a second execution model, device-specific type checking, a kernel call-graph checker, and one or more new device code generators.
- A GPU kernel cannot use the full V runtime. A restricted V subset would have to be designed, documented, tested, and maintained across multiple backends.
- Reusing V syntax would not remove the need to model GPU-specific resources, address spaces, workgroups, barriers, atomics, and target capabilities.
- Adding a dedicated GPU IR would expand the compiler's scope even though mature shader languages and compilers already exist.

Dedicated shader languages have already solved much of this problem. Slang provides a modern shader language, compiler, target support, and reflection APIs. RasmShader proposes a smaller V-flavored surface that can lower to Slang, preserving Slang's downstream compiler ecosystem while providing a simpler entry point for common use cases.

The V-side problem is therefore primarily one of **integration and contracts**, not inventing another shader backend:

- How does a V build discover and invoke shader frontends?
- How are shader entry points, resource layouts, parameter types, and target requirements communicated to V?
- How does V validate host-side bindings against compiled shader metadata?
- How are device buffers, queues, pipelines, events, and failures represented?
- How can users select portable or target-specific functionality without pretending all devices have identical capabilities?
- How can the feature remain optional and avoid changing the compilation path for programs that do not use it?

## Goals

- Define an optional V-facing integration model for GPU compute workloads.
- Keep V as the host language and avoid introducing GPU-specific declarations into ordinary V source files.
- Support separate shader source files and external shader compilers.
- Treat RasmShader and Slang as complementary frontends rather than competing backends.
- Define a versioned, frontend-neutral reflection/metadata contract for host-side validation and pipeline creation.
- Make device memory, transfers, dispatch, and synchronization explicit.
- Allow multiple runtime backends while exposing their non-uniform capabilities honestly.
- Prefer deterministic ahead-of-time shader compilation, without forbidding explicit runtime compilation where it is useful.
- Keep shader compilers, GPU SDKs, and device runtimes optional and isolated from ordinary V builds.
- Leave room for tensor/graph accelerators through a separate programming model.

## Non-goals

This RFC does not propose:

- Adding a `gpu_kernel` attribute or another GPU-specific declaration to the V language.
- Making V functions directly compilable as GPU kernels.
- Defining a device-compatible subset of V.
- Implementing a new shader language or a new GPU backend inside the V compiler.
- Requiring Slang or RasmShader for projects that do not use shader programs.
- Replacing Vulkan, WebGPU, CUDA, HIP, Metal, Direct3D, OpenCL, or their native APIs.
- Guaranteeing identical features, performance, precision, or scheduling behavior across backends.
- Defining a complete graphics/rendering API. Existing graphics libraries may use the same shader integration and runtime contracts.
- Standardizing a machine-learning framework or a complete tensor operator set.
- Requiring TPU, XLA, CUDA, HIP, LLVM, or MLIR support in the first implementation.

# Guide-level explanation

## 1. The programming model

A V application contains ordinary V host code and separate shader source files. The host code owns application logic and controls when work is submitted. Shader files contain device entry points and device-side computation.

The initial supported source choices are:

- `.rasm` for the simpler RasmShader frontend.
- `.slang` for direct Slang authoring.

The source language is selected by the file type or an explicit manifest declaration. The application does not need to know how the source is lowered internally. Both sources are compiled into target-specific artifacts and a common metadata format.

A typical project might look like this:

```text
my_project/
    v.mod
    src/
        main.v
    compute/
        project.vcompute
        kernels/
            vector_add.rasm
            advanced_reduction.slang
```

The `.vcompute` manifest is optional. It is useful when a project has multiple shaders, entry points, targets, variants, or compiler options. A project with a single shader may be able to rely on V build configuration or an explicit source-loading API instead.

## 2. Illustrative manifest

The following is illustrative TOML. The exact filename, syntax, and field names are open for review; this RFC does not require a new general-purpose package manager or shader language.

```toml
version = 1

[compute]
default_frontend = "rasm"

[[program]]
name = "vector_add"
source = "kernels/vector_add.rasm"
entries = ["vector_add"]
targets = ["wgsl"]

[[program]]
name = "advanced_reduction"
source = "kernels/advanced_reduction.slang"
entries = ["reduce_sum"]
targets = ["spirv"]
```

The manifest describes build inputs and intended outputs. It does not replace the source-language syntax, runtime API, or V module system.

## 3. Host-side use

V code loads a compiled program or pipeline artifact, allocates resources, binds them, and dispatches work. This is illustrative API pseudocode, not a finalized public API:

```v
import compute

fn main() {
    mut device := compute.Device.default()!

    mut input_a := device.buffer[f32](1024)!
    mut input_b := device.buffer[f32](1024)!
    mut result := device.buffer[f32](1024)!

    device.upload(mut input_a, host_a)!
    device.upload(mut input_b, host_b)!

    program := compute.Program.from_artifact(
        'build/compute/vector_add',
    )!

    pipeline := device.compute_pipeline(
        program.entry('vector_add')!,
    )!

    mut commands := device.command_buffer()
    commands.begin_compute_pass()!
    commands.set_pipeline(pipeline)!
    commands.bind_buffer('a', input_a)!
    commands.bind_buffer('b', input_b)!
    commands.bind_buffer('result', result)!
    commands.dispatch([4, 1, 1])!
    commands.end_compute_pass()!

    event := device.submit(commands)!
    event.wait()!

    host_result := device.download[f32](result)!
}
```

The API should make resource ownership and synchronization visible. It must not silently copy arbitrary host values to device memory or globally synchronize after every operation.

The host API may support named bindings, reflected binding indices, or generated typed binding wrappers. The implementation should prefer compile-time or build-time validation when metadata is available, while retaining runtime validation for dynamically selected programs and devices.

## 4. Choosing RasmShader or Slang

RasmShader is intended for the common case: a compact, statically typed, V-flavored language with a deliberately limited feature set and predictable portability. It should remain smaller than Slang. Its purpose is not to reproduce every Slang feature.

Slang is the advanced path. Users can author `.slang` files directly when they need features outside the RasmShader profile, vendor-specific capabilities, advanced type-system facilities, specialized shader stages, or Slang's own compiler and reflection ecosystem.

Both source choices must integrate with the same V-side resource and pipeline concepts where the selected runtime backend can represent the compiled artifact. A shared host API does not imply that every shader can target every backend.

## 5. RasmShader's relationship to Slang

RasmShader should be treated as a frontend, not as a new backend or a replacement for Slang's optimizer and target ecosystem.

The preferred compilation path is:

```text
.rasm source
    -> RasmShader frontend
    -> validated RasmShader representation
    -> Slang source or Slang compiler input
    -> Slang compiler
    -> target artifact
    -> V compute metadata
```

For a restricted subset, a direct lowering path to WGSL may be used as an optimization or bootstrap path, but only if it is covered by conformance tests proving semantic equivalence with the canonical lowering path. Direct WGSL generation must not become a second independently evolving semantics for RasmShader.

RasmShader is currently specified and prototyped in the RasmAra project. This RFC does not make the whole RasmAra library a dependency of V, nor does it assume that every RasmShader feature in its specification is already implemented. If RasmShader is adopted as a supported frontend, its compiler must be independently reusable, versioned, testable, and distributable without requiring the RasmAra rendering library.

## 6. Tensor accelerators are a separate model

Thread-oriented GPU compute and tensor-graph accelerators should not be forced into one kernel language. GPU compute typically exposes explicit workgroups, resource bindings, and dispatch. TPU-class execution commonly consumes a tensor program or computation graph that is compiled for a target runtime.

A future V tensor API may use a graph representation and a toolchain such as StableHLO/OpenXLA/PJRT. That work should be designed in a follow-up RFC after the GPU runtime and shader integration are evaluated. The initial API must not label an XLA graph as a GPU kernel or require tensor runtimes for ordinary GPU programs.

# Reference-level explanation

## 1. Architectural boundaries

The implementation should separate five responsibilities:

1. **V host API**: resource ownership, buffer allocation, data transfers, command recording, pipeline creation, dispatch, synchronization, and error reporting.
2. **Shader frontends**: RasmShader and Slang source parsing/compilation. These are not part of the V language parser.
3. **Build integration**: tool discovery, compiler invocation, target selection, dependency tracking, caching, and packaging of device artifacts.
4. **Reflection and ABI metadata**: a versioned frontend-neutral representation of entry points, resource bindings, data layouts, workgroup requirements, and required capabilities.
5. **Runtime backends**: execution APIs such as WebGPU/wgpu, Vulkan, CUDA, HIP, or Metal, selected and linked independently where practical.

The V compiler should not parse shader bodies, type-check shader-language expressions, lower them through the V AST, or own a universal GPU IR in the initial design. It may understand build declarations or module metadata needed to invoke the appropriate external toolchain, but shader-language semantics remain the responsibility of the corresponding frontend.

## 2. Shader frontend contract

A frontend must be able to provide the following information for each compiled program:

- Source language and frontend/compiler identity and version.
- One or more entry points, with their names and execution stages.
- Target artifact format and target profile/version.
- Resource declarations, resource classes, binding groups/sets, binding indices, and access modes.
- Uniform/constant data layouts, field offsets, sizes, and alignment where applicable.
- Entry-point parameters and result/interface metadata where applicable.
- Compute workgroup size or equivalent dispatch constraints.
- Required optional features/capabilities and relevant device limits.
- Compile diagnostics, including source file and line/column where available.

The frontend contract should not require every compiler to expose the same source-language features. It requires enough metadata for V to validate and bind the resulting artifact safely.

## 3. RasmShader frontend

RasmShader is the simple frontend candidate. Its current language design is documented by the RasmAra `SPEC.md`, section 4. The design includes a V-flavored syntax, explicit conversions, scalar/vector/matrix/array types, structs, enums, attributes for shader stages and resource bindings, and a restricted Tier 1 model. Direct Slang authoring is the advanced tier.

The RasmAra specification includes `@compute`, `@builtin`, `@group`, and `@binding` in its planned attribute model. However, the current implementation status must be distinguished from the intended language design. The RasmAra roadmap reports a Tier 1 lexer/parser/type-checker and lowering to WGSL and HLSL-like Slang for a limited subset; loops, `match`, textures, and modules are still listed as incomplete. Therefore this RFC does not assume that a production-ready RasmShader compute profile already exists.

Before RasmShader can be considered a supported V compute frontend, its specification and implementation need a defined compute profile, including at least:

- A compute entry-point stage.
- Workgroup-size declaration and validation.
- Builtins for global invocation ID, local invocation ID, workgroup ID, and other agreed execution indices.
- Storage-buffer declarations with explicit read/write access.
- Uniform/constant resources and resource-binding rules.
- Workgroup/shared memory where supported by the selected portable profile.
- Atomic operations and barriers with defined scope and memory semantics.
- A clear mapping of shader data types and struct layouts to the selected target ABI.
- Capability requirements for features that are not part of the portable baseline.
- Diagnostics for unsupported language features and backend capability mismatches.

These requirements should be developed in the RasmShader project and reviewed there. This V RFC defines what V integration needs from the frontend; it does not attempt to freeze all RasmShader syntax or govern its independent release process.

The initial RasmShader profile should prefer explicit, fixed-width numeric types, explicit conversions, statically knowable layouts, and a limited control-flow model. It should not grow merely to match Slang feature-for-feature. More advanced needs should use Slang directly.

## 4. Slang frontend

Slang is both a shader language and a compiler toolchain. It is the advanced source path and the preferred canonical lowering target for RasmShader.

The integration may use:

- The `slangc` command-line compiler for ahead-of-time artifact generation where its outputs and options are sufficient.
- The Slang compilation API when the build tool needs programmatic control over sessions, targets, modules, entry points, or reflection.
- A small optional helper executable or binding layer if needed to isolate the Slang SDK from the V compiler and runtime.

The implementation must not assume that invoking `slangc` alone automatically makes all reflection data available to V. Slang's reflection workflow is exposed through its compilation API; the exact mechanism for producing V-consumable metadata must be selected and tested. It may use the Slang API directly or a dedicated helper that emits the common metadata format.

Target and feature support is version-dependent. A frontend must report the exact Slang version and selected target profile. Experimental or incomplete targets must not be advertised as stable merely because Slang can emit some form of source or intermediate output for them.

## 5. Common artifact and reflection metadata

A compiled program should consist of one or more target-specific artifacts plus a sidecar metadata document or equivalent embedded metadata. The metadata format must be versioned independently from the V compiler and individual frontend versions.

An illustrative artifact layout is:

```text
build/compute/
    vector_add/
        program.vmeta
        wgsl/
            vector_add.wgsl
        spirv/
            vector_add.spv
```

The exact file extensions and layout are implementation details. The logical metadata should contain:

```text
ComputeProgramMetadata
    schema_version
    source
        language
        compiler
        compiler_version
        source_hash
    targets[]
        format
        profile
        artifact_path
        artifact_hash
    entry_points[]
        name
        stage
        workgroup_size
        resources[]
            name
            kind
            access
            group_or_set
            binding
            element_type
            array_shape
            minimum_size
            layout
        required_capabilities[]
```

This is a conceptual schema, not a prescribed serialization format. JSON, a compact binary representation, or a format already used by the build system may be evaluated. Metadata must be deterministic and validated against its schema version.

The runtime must reject incompatible metadata versions, missing artifacts, mismatched target formats, invalid bindings, and host resource layouts that do not match the compiled program. Where source-level type information is available, generated or compiler-checked binding wrappers are preferable to unchecked string-based binding calls.

The common metadata is not a universal shader IR. It describes the compiled interface needed by the host; it does not attempt to represent shader instructions or normalize all frontends' semantics.

## 6. Host/device ABI and resource binding

V host values and shader values do not automatically share a binary layout. The integration must define a conservative ABI for data crossing the host/device boundary.

The initial contract should cover:

- Fixed-width scalar numeric types and booleans, with explicit representation rules.
- Fixed-size arrays and structs composed only of ABI-supported fields.
- Struct alignment, padding, field offsets, and total size.
- Resource handles that are distinct from ordinary host pointers.
- Explicit storage access modes such as read-only, write-only, and read-write.
- Explicit uniform/constant data and storage resources.
- Validation of resource type, binding index, access mode, and minimum buffer size.

Arbitrary V structs must not be assumed to match shader layouts. Types that cross the boundary should be checked against reflected metadata at build time where possible, or validated at pipeline creation. If automatic layout generation is introduced, the generated representation must be deterministic and visible to the user.

V pointers, references, strings, maps, interfaces, and runtime-managed objects must not be passed to a shader as if they were device pointers or packed data. Backend-specific interop may expose unsafe operations, but those operations must be explicit and documented.

## 7. Runtime model

The V-facing runtime should provide concepts equivalent to:

- `Device`: a logical or physical device, with identity and queried capabilities.
- `Buffer[T]` or an equivalent typed resource handle: device-accessible storage with explicit size and usage.
- `Texture` and `Sampler` where needed by compute or shared graphics APIs.
- `Program`: compiled artifacts and metadata for one or more entry points.
- `ComputePipeline`: a program entry point plus validated target-specific state.
- `CommandBuffer` or `Queue`: ordered work submission.
- `Event`/`Fence`/`Semaphore`: completion and dependency tracking.
- Explicit upload/download/copy operations.

The exact API may live in `vlib` or in an independently versioned package. That boundary is unresolved and should be decided with V maintainers. This RFC proposes the semantic contract, not an immediate commitment to a specific module path or complete graphics API.

Runtime behavior must be explicit:

- Upload and download operations must be visible in source code.
- Dispatch must specify the logical work extent and any target-specific workgroup configuration required by the selected API.
- Operations submitted to the same queue must have documented ordering guarantees.
- Cross-queue dependencies must use explicit synchronization primitives.
- Waiting for a specific event must not imply an undocumented global device synchronization.
- Resource destruction must not invalidate resources still used by queued work. The implementation should use ownership/lifetime mechanisms where practical and runtime validation otherwise.
- Errors from unavailable devices, unsupported features, allocation, compilation, invalid binding, dispatch, and execution must be reported through V error handling conventions.

The public abstraction should not pretend that CUDA grids/blocks, Vulkan dispatch, and WebGPU workgroups have identical scheduling or memory semantics. It may provide common logical dimensions while exposing backend-specific limits and extensions explicitly.

## 8. Backend model and capability reporting

A runtime backend implements the host-side resource and submission contract for a particular execution API. A shader frontend emits artifacts accepted by one or more backends. These are separate axes:

- **Frontend** answers: what language is the shader written in, and how is it compiled?
- **Artifact target** answers: what compiled representation is produced?
- **Runtime backend** answers: how is the artifact loaded and executed on a device?

The implementation must not conflate these axes. For example, RasmShader may lower to Slang, Slang may produce SPIR-V, and a Vulkan backend may load that SPIR-V. Another build may produce WGSL and use a WebGPU backend.

A backend must expose capabilities and limits, including (where applicable): workgroup dimensions, workgroup memory, supported numeric types, atomic operations, subgroup features, timestamp support, texture/storage formats, and optional specialized instructions.

Capabilities must be queryable. A program's declared requirements must be checked before dispatch. The runtime must report unsupported capabilities rather than silently pretending that a feature is available. Emulation is allowed only where semantics are preserved, documented, and acceptable to the caller.

The initial implementation should prioritize one portable end-to-end path instead of claiming many partially functional backends. `wgpu-native`/WebGPU is a candidate because it offers a native C-facing integration and portable WGSL execution. A Vulkan/SPIR-V path is another candidate for more direct native control. The RFC intentionally leaves the first backend choice open pending a prototype and maintainer feedback.

Native CUDA, HIP, Vulkan, and Metal integrations may be added incrementally. Their availability must be based on tested runtime behavior, not merely successful compilation or source generation.

## 9. Build integration and `.vcompute`

The build integration is responsible for:

- Discovering optional frontend/compiler tools.
- Selecting the frontend from the source extension or an explicit manifest field.
- Passing explicit target profiles, defines, include paths, and compiler options.
- Tracking shader sources, imported modules, compiler versions, target profiles, and options as build dependencies.
- Producing target artifacts and versioned metadata.
- Caching artifacts using all relevant inputs, including source hashes, compiler versions, target versions, and options.
- Supporting cross-compilation when the target compiler is installed, without requiring the target device to be physically present at build time.
- Packaging only the artifacts required by the selected deployment targets.

The default should be offline/ahead-of-time compilation. Runtime compilation or JIT may be supported as an explicit development or deployment mode, not as an implicit requirement.

The optional `.vcompute` manifest should not become a mandatory project file. Its final syntax and relationship to `v.mod` or future V build configuration require review. The build should remain usable for a single shader without forcing users to maintain a manifest.

Ordinary V builds must not search for, download, or link shader compilers or GPU runtimes unless the project requests compute functionality. Optional dependencies should be opt-in and failure messages should identify the missing tool and the action required.

## 10. Separation from tensor/graph execution

A tensor graph is not simply a shader module with different names. It has graph-level semantics, shape specialization, operation legality, layout and precision constraints, and a compilation pipeline that may perform fusion and target-specific scheduling.

A future tensor subsystem may define:

- Typed tensor values and shapes.
- Graph construction and graph compilation.
- Shape and dtype constraints.
- A graph-level intermediate representation.
- Lowering to StableHLO or another agreed portable graph representation.
- Runtime integration through OpenXLA/PJRT or another target-specific runtime.

That subsystem may share device discovery, allocation, synchronization, and result handling with the GPU runtime when the semantics align. It must not be forced through the shader metadata schema or shader pipeline model. TPU support should be handled by a separate follow-up RFC.

## 11. Relationship to RasmAra

RasmAra is a V graphics/game library whose current specification describes Slang as its primary shader toolchain and RasmShader as a simpler frontend that lowers to Slang, with an optional direct WGSL path for a trivial subset. Its `ROADMAP.md` reports a Tier 1 RasmShader compiler prototype that lowers a limited subset to WGSL and HLSL-like Slang; the roadmap also lists loops, `match`, textures, and modules as incomplete at the time this RFC was prepared.

This is relevant prior work, not a dependency decision. The V ecosystem should not require users to install the RasmAra graphics library in order to compile RasmShader. If the community wants RasmShader as a supported frontend, the compiler should be packaged and versioned independently or exposed through a stable standalone tool/library interface. The compiler's governance, release cadence, and compatibility policy must be explicit before it becomes a required part of any V distribution.

The runtime integration should also avoid duplicating graphics APIs already provided by libraries such as RasmAra. A common compute contract can be used by multiple libraries, while each library remains free to expose a higher-level rendering or simulation API.

## 12. Diagnostics and tooling

Diagnostics should preserve source-language identity and source locations through the compilation pipeline. A diagnostic should indicate whether it originated in:

- RasmShader parsing or type checking.
- Slang compilation.
- Target lowering or validation.
- Reflection/metadata generation.
- V host-side ABI or resource validation.
- Runtime device creation, allocation, binding, dispatch, or execution.

The build should show the actual compiler and target versions used. Debug builds may support shader hot reload, but hot reload is not a requirement for the initial stable contract.

A backend or frontend must not be called fully supported solely because it can emit source or compile an artifact. Support levels should distinguish at least:

- Source parsing/type-checking.
- Target artifact generation.
- Reflection/metadata generation.
- Runtime pipeline creation.
- Execution on a software or emulated device.
- Execution verified on real hardware.

## 13. Testing and conformance

Testing should be split into independently testable layers:

1. **Build tests**: tool discovery, deterministic invocation, caching, dependency tracking, and cross-compilation.
2. **Frontend tests**: valid/invalid RasmShader programs, supported Slang programs, and source-location diagnostics.
3. **Metadata tests**: stable schema, reflection correctness, layout, resource access, and target requirements.
4. **Host API tests**: allocation, copies, command recording, event ordering, error paths, and resource lifetime, using mocks or a software backend where appropriate.
5. **Backend tests**: pipeline creation, dispatch, synchronization, and readback on each claimed backend.
6. **Hardware tests**: real-device execution for every backend advertised as hardware-supported.
7. **Numerical tests**: comparison against a trusted CPU implementation with explicitly documented precision tolerances.
8. **Performance tests**: measured transfer and dispatch costs, with hardware, driver, compiler, and runtime versions reported.

At minimum, the first compute milestone should include vector addition, a reduction, and a simple image/buffer transform, with both successful output checks and negative tests for invalid bindings and unsupported features.

# Drawbacks

- Users must learn or maintain another language for device code. This is intentional, but it means shader authoring is not pure V.
- External shader compilers add toolchain installation, versioning, packaging, and CI complexity.
- RasmShader is an additional language project whose implementation and specification must be maintained. Its V-like syntax does not make it free to implement.
- Slang's target support and feature maturity vary by backend and release. A frontend that compiles does not guarantee that a given runtime can execute the output.
- Reflection and ABI metadata form a compatibility boundary that must be versioned and tested carefully.
- A shared runtime API can hide important differences between devices if it is designed as a lowest-common-denominator abstraction.
- Maintaining both a simple frontend and an advanced frontend increases documentation and testing requirements.
- A manifest file may become unnecessary configuration if its scope is not kept small and optional.
- This proposal does not provide automatic CPU/GPU offloading or automatic data movement; programmers remain responsible for explicit transfers and dispatch.
- Tensor/TPU support remains a separate and substantial project.

# Rationale and alternatives

## Why external shader languages instead of V-native kernels?

A V-native kernel model would require a device subset, new compiler analysis, a kernel call-graph checker, a device IR or direct code generators, and ongoing semantic coordination across targets. That cost is not justified when mature shader languages and compilers already exist. Keeping device code external also avoids adding GPU-specific syntax or limitations to the V language itself.

## Why both RasmShader and Slang?

They serve different audiences and should not be treated as mutually exclusive:

- RasmShader offers a small, statically typed, V-flavored language for common portable shader tasks.
- Slang offers a richer language and direct access to advanced compiler features and target-specific capabilities.

RasmShader should lower to Slang rather than reimplementing optimization and target code generation. Direct lowering to WGSL may be retained for a small subset only when it is tested against the canonical lowering path.

If RasmShader cannot reach an independently maintainable compiler and a sufficiently complete compute profile, V should still be able to proceed with Slang-only integration. The architecture must not block the runtime on RasmShader's maturity.

## Why not Slang only?

Slang-only is the simplest initial integration and is a valid fallback. It does not provide the smaller, V-flavored frontend that RasmShader is designed to offer. Supporting RasmShader as an optional frontend can improve approachability without changing the V compiler, provided it remains independently versioned and does not become a mandatory dependency.

## Why not RasmShader only?

A deliberately small language cannot reasonably expose every feature of an advanced shader compiler. Users need an escape hatch for advanced features, specialized stages, and backend-specific capabilities. Slang is that escape hatch and also the canonical lowering target for RasmShader.

## Why not a custom VCompute language or `.vcompute` as the language?

A new shader language would duplicate existing language and compiler work. `.vcompute` should be a manifest/build description only; shader code remains in `.rasm` or `.slang` files.

## Why not rely only on foreign-function bindings?

Bindings remain useful for low-level interop, but bindings alone do not provide a common artifact format, reflection contract, build integration, or host-side validation of shader resources. The proposed integration may use native APIs internally without making every application manage them directly.

## Why not make WebGPU the permanent abstraction ceiling?

WebGPU/WGSL is a valuable portable baseline, but some native GPU features and hardware-specific capabilities are not expressible through that model. WebGPU may be the first end-to-end backend, but the architecture must allow Vulkan, CUDA, HIP, Metal, and other backends to expose optional capabilities without pretending they are universally available.

## Why keep tensor/TPU separate?

Tensor compilers consume graph-level operations and apply optimizations that are fundamentally different from compiling an explicitly dispatched shader kernel. Reusing the same API for both would either overcomplicate the kernel API or constrain the tensor model. Shared device/runtime concepts may be reused where their semantics genuinely match.

## What if no RFC is accepted?

V applications can continue to use native bindings, and libraries such as RasmAra can continue to manage their own shader compilation and runtime integration. The cost is a fragmented ecosystem with repeated build, metadata, binding, and error-handling work across libraries.

# Prior art

- **Slang**: shader language and compiler with multiple code-generation targets, a compilation API, and reflection support. It is the proposed advanced frontend and canonical lowering target for RasmShader. See the [Slang User's Guide](https://docs.shader-slang.org/en/stable/external/slang/docs/user-guide/index.html), [Compilation API](https://docs.shader-slang.org/en/latest/compilation-api.html), and [Reflection API](https://docs.shader-slang.org/en/stable/external/slang/docs/user-guide/09-reflection.html).
- **RasmShader / RasmAra**: a V-flavored shader language design and prototype. Its specification explicitly chooses a frontend that lowers to Slang, with direct WGSL lowering considered for a trivial subset. The current state and limitations should be tracked from the [RasmAra SPEC](https://github.com/mahdirir/RasmAra/blob/master/SPEC.md), [ROADMAP](https://github.com/mahdirir/RasmAra/blob/master/ROADMAP.md), and [USAGE](https://github.com/mahdirir/RasmAra/blob/master/USAGE.md).
- **WGSL and WebGPU**: a portable shader language and host API suitable for a portable baseline, with a deliberately constrained feature model. See the [WGSL specification](https://www.w3.org/TR/WGSL/) and [WebGPU specification](https://www.w3.org/TR/webgpu/).
- **wgpu-native**: a native implementation of the WebGPU API with a C-facing integration path that may reduce the effort of an initial V runtime backend. See [wgpu-native](https://github.com/gfx-rs/wgpu-native).
- **CUDA and HIP**: native GPU programming platforms that demonstrate explicit device execution, memory management, and vendor-specific capabilities. See the [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/) and [HIP documentation](https://rocm.docs.amd.com/projects/HIP/en/latest/).
- **Vulkan and SPIR-V**: lower-level graphics/compute APIs and an intermediate binary format that provide control beyond a portable WebGPU profile. See [Vulkan](https://www.khronos.org/vulkan/) and [SPIR-V](https://www.khronos.org/spir/).
- **SYCL**: a heterogeneous programming model that provides useful precedent for separating host and device execution and querying capabilities. See [Khronos SYCL](https://www.khronos.org/sycl/).
- **Triton and CubeCL**: examples of higher-level kernel authoring and multi-backend kernel compilation. They are useful references but are not proposed dependencies.
- **OpenXLA, StableHLO, and PJRT**: prior art for a future tensor-graph and TPU-oriented model. See [OpenXLA](https://openxla.org/), [StableHLO](https://openxla.org/stablehlo), and [PJRT](https://openxla.org/xla/pjrt).

# Unresolved questions

1. Should the stable host API be part of `vlib`, or should the RFC define only an integration contract that independent V packages can implement?
2. What is the smallest useful stable runtime abstraction shared by WebGPU and native APIs without hiding important differences?
3. Should the first backend be `wgpu-native`/WebGPU, Vulkan/SPIR-V, or a deliberately narrow Slang-only prototype against an existing runtime?
4. What exact RasmShader compute features and ABI rules are required before it can be called a supported compute frontend?
5. Should RasmShader be an officially recommended frontend, an optional community frontend, or remain external until its compiler has an independent release and governance model?
6. What is the appropriate ownership and maintenance boundary between the RasmShader compiler and the RasmAra project?
7. Should `.vcompute` be a standalone optional manifest, a section in `v.mod`, or a build-system feature that does not introduce a new file format?
8. What serialization format and compatibility policy should be used for common reflection metadata?
9. Should the first implementation support only offline compilation, or should it also expose an explicit runtime compilation mode?
10. How should Slang reflection be obtained and packaged: direct use of the Slang compilation API, a helper process, or generated metadata during build?
11. Which host/device data types and struct layouts should be part of the initial ABI contract?
12. How should typed resource bindings be generated or checked without requiring V's compiler to understand shader-language syntax?
13. What should the initial portable capability profile guarantee?
14. How should target-specific extensions be exposed while keeping portable code readable?
15. What CI hardware, software backends, or emulation tools are acceptable for support claims?
16. Should tensor graph execution be specified in a separate RFC after this proposal is accepted or after a GPU prototype exists?

# Future possibilities

- A stable, independently versioned RasmShader compiler distribution.
- Generated V binding wrappers based on shader reflection metadata.
- Shader hot reload in development builds.
- Build caching and reproducible shader artifact bundles.
- Native Vulkan/SPIR-V, CUDA, HIP, Metal, and Direct3D integrations.
- Profiling, capture, debugging, and source-level shader diagnostics.
- Subgroup operations, specialized matrix instructions, asynchronous copies, and other optional device features.
- Multi-device dispatch and peer-to-peer transfers.
- A CPU/software backend for testing and non-GPU execution where appropriate.
- A separate tensor/graph RFC based on StableHLO/OpenXLA/PJRT for GPUs, TPUs, and other tensor accelerators.
- Optional higher-level libraries for BLAS, FFT, image processing, simulation, and machine learning.

These are possible follow-up directions, not commitments of the initial proposal.
