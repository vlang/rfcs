- Topic Name: `heterogeneous_compute`
- Start Date: 2026-11-27
- RFC PR: [vlang/rfcs#39](https://github.com/vlang/rfcs/pull/39)
- V Issue: TBD

# Summary

This RFC proposes an optional, backend-independent integration model for heterogeneous compute in V. V remains the host language: it discovers devices, owns and transfers resources, builds compute pipelines, submits work, and synchronizes execution through ordinary V APIs. Device programs are authored in existing shader languages and compiled by their own toolchains rather than by extending V syntax or adding a GPU-specific subset of the V language.

The proposal accepts two shader source languages:

1. **Slang (`.slang`)**: the primary shader language and compiler path, covering portable and target-specific needs with one mature toolchain.
2. **WGSL (`.wgsl`)**: the standardized WebGPU shading language, accepted as a portable source for projects that target WebGPU or a WGSL-consuming toolchain.

No new shader language is introduced. Both sources produce device artifacts plus versioned reflection metadata consumed by a V-side runtime. An optional project manifest, provisionally named `.vcompute`, describes shader sources, entry points, build variants, target profiles, and compiler settings. It is a build description, not another shader language.

Tensor-graph accelerators such as TPU are explicitly separate from thread-oriented GPU kernels. They may later be integrated through a graph-oriented API and a representation/runtime such as StableHLO and OpenXLA, but they are not part of the initial GPU integration contract.

The design must not require changes to ordinary V syntax, a V-native `gpu_kernel` declaration, a V-owned GPU IR, or mandatory dependencies on Slang, WGSL tooling, CUDA, LLVM, MLIR, or a vendor SDK. All accelerator tooling remains optional for ordinary V programs.

# Motivation

V programs can already call native libraries and foreign APIs. That is sufficient for using existing GPU runtimes, but it leaves application authors to assemble shader compilation, reflection, resource binding, device memory, queue submission, and synchronization conventions themselves. A coherent integration layer can improve the experience without turning V into a shader language or coupling the language to one accelerator vendor.

A design that embeds GPU kernels directly in V has significant costs:

- The V compiler would need a second execution model, device-specific type checking, a kernel call-graph checker, and one or more new device code generators.
- A GPU kernel cannot use the full V runtime. A restricted V subset would have to be designed, documented, tested, and maintained across multiple backends.
- Reusing V syntax would not remove the need to model GPU-specific resources, address spaces, workgroups, barriers, atomics, and target capabilities.
- Adding a dedicated GPU IR would expand the compiler's scope even though mature shader languages and compilers already exist.

Dedicated shader languages have already solved much of this problem. Slang provides a modern shader language, compiler, multi-target support, and reflection APIs. WGSL provides a standardized portable language for WebGPU. V does not need to define another shader language in order to integrate device execution.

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
- Use existing shader languages: Slang as the primary source and WGSL as the portable WebGPU source.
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
- Implementing a new shader language or a new GPU backend inside the V compiler; device code uses existing languages such as Slang or WGSL.
- Requiring Slang or WGSL tooling for projects that do not use shader programs.
- Replacing Vulkan, WebGPU, CUDA, HIP, Metal, Direct3D, OpenCL, or their native APIs.
- Guaranteeing identical features, performance, precision, or scheduling behavior across backends.
- Defining a complete graphics/rendering API. Existing graphics libraries may use the same shader integration and runtime contracts.
- Standardizing a machine-learning framework or a complete tensor operator set.
- Requiring TPU, XLA, CUDA, HIP, LLVM, or MLIR support in the first implementation.

# Guide-level explanation

## 1. The programming model

A V application contains ordinary V host code and separate shader source files. The host code owns application logic and controls when work is submitted. Shader files contain device entry points and device-side computation.

The initial supported source choices are:

- `.slang` for the primary Slang path.
- `.wgsl` for direct WebGPU shading language sources.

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
            vector_add.slang
            advanced_reduction.slang
            portable_blit.wgsl
```

The `.vcompute` manifest is optional. It is useful when a project has multiple shaders, entry points, targets, variants, or compiler options. A project with a single shader may be able to rely on V build configuration or an explicit source-loading API instead.

## 2. Illustrative manifest

The following is illustrative TOML. The exact filename, syntax, and field names are open for review; this RFC does not require a new general-purpose package manager or shader language.

```toml
version = 1

[[program]]
name = "vector_add"
source = "kernels/vector_add.slang"
entries = ["vector_add"]
targets = ["spirv"]

[[program]]
name = "advanced_reduction"
source = "kernels/advanced_reduction.slang"
entries = ["reduce_sum"]
targets = ["spirv", "wgsl"]

[[program]]
name = "portable_blit"
source = "kernels/portable_blit.wgsl"
entries = ["main"]
targets = ["wgsl"]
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

## 4. Choosing a shader source language

Slang is the primary path. It is a full-featured shader language with a mature compiler, multiple code-generation targets, and a reflection API. It is the right default when the project needs native targets, advanced language features, or target-specific control.

WGSL is the portable path. It is the standardized shading language of WebGPU and the natural source for projects that already target WebGPU or a WGSL-consuming toolchain. It is deliberately narrower than Slang and does not express every native GPU capability, so it does not replace Slang for native backends.

Both source choices must integrate with the same V-side resource and pipeline concepts where the selected runtime backend can represent the compiled artifact. A shared host API does not imply that every shader can target every backend.

## 5. Tensor accelerators are a separate model

Thread-oriented GPU compute and tensor-graph accelerators should not be forced into one kernel language. GPU compute typically exposes explicit workgroups, resource bindings, and dispatch. TPU-class execution commonly consumes a tensor program or computation graph that is compiled for a target runtime.

A future V tensor API may use a graph representation and a toolchain such as StableHLO/OpenXLA/PJRT. That work should be designed in a follow-up RFC after the GPU runtime and shader integration are evaluated. The initial API must not label an XLA graph as a GPU kernel or require tensor runtimes for ordinary GPU programs.

# Reference-level explanation

## 1. Architectural boundaries

The implementation should separate five responsibilities:

1. **V host API**: resource ownership, buffer allocation, data transfers, command recording, pipeline creation, dispatch, synchronization, and error reporting.
2. **Shader frontends**: Slang and WGSL source compilation. These are not part of the V language parser.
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

## 3. Slang frontend

Slang is both a shader language and a compiler toolchain. It is the primary source path.

The integration may use:

- The `slangc` command-line compiler for ahead-of-time artifact generation where its outputs and options are sufficient.
- The Slang compilation API when the build tool needs programmatic control over sessions, targets, modules, entry points, or reflection.
- A small optional helper executable or binding layer if needed to isolate the Slang SDK from the V compiler and runtime.

The implementation must not assume that invoking `slangc` alone automatically makes all reflection data available to V. Slang's reflection workflow is exposed through its compilation API (`IComponentType::getLayout()` and the entry-point layout types); the exact mechanism for producing V-consumable metadata must be selected and tested. It may use the Slang API directly or a dedicated helper that emits the common metadata format.

Target and feature support is version-dependent. Slang can emit HLSL, SPIR-V/GLSL, Metal, WGSL, CUDA, and CPU code, but the maturity of each target differs and changes between releases. In particular, WGSL output from Slang should be treated as experimental until its status is independently verified. A frontend must report the exact Slang version and selected target profile. Experimental or incomplete targets must not be advertised as stable merely because Slang can emit some form of source or intermediate output for them.

## 4. WGSL frontend

WGSL is the shading language of WebGPU and is standardized by the W3C. Accepting `.wgsl` sources is not an extension to the language: it lets projects that already author portable WebGPU shaders reuse the same host API and metadata contract.

A WGSL frontend must:

- Parse and validate the module against the WGSL specification.
- Extract entry points, stages, workgroup size, and resource bindings.
- Produce a target artifact for the WebGPU path, or for another target only through an explicitly tested translation toolchain.
- Report the validator/translator identity and version together with the selected target profile.
- Preserve source locations in diagnostics.

WGSL reflection must come from the toolchain used for validation or translation. Whether that is the WebGPU implementation itself, a standalone WGSL translator, or a helper process is an implementation choice that must be documented and tested. The frontend must not silently drop bindings that the source declares.

WGSL's feature model is deliberately constrained. Shaders that rely on native-only capabilities must be rejected for the WebGPU profile with a capability diagnostic rather than compiled into something with different semantics.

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

The implementation must not conflate these axes. For example, Slang may produce SPIR-V and a Vulkan backend may load that SPIR-V. Another build may produce WGSL from Slang, or accept WGSL directly, and use a WebGPU backend. A WGSL source may also be translated to another target only when that path is explicitly tested.

A backend must expose capabilities and limits, including (where applicable): workgroup dimensions, workgroup memory, supported numeric types, atomic operations, subgroup features, timestamp support, texture/storage formats, and optional specialized instructions.

Capabilities must be queryable. A program's declared requirements must be checked before dispatch. The runtime must report unsupported capabilities rather than silently pretending that a feature is available. Emulation is allowed only where semantics are preserved, documented, and acceptable to the caller.

The initial implementation should prioritize one portable end-to-end path instead of claiming many partially functional backends. `wgpu-native`/WebGPU is a candidate because it offers a native C-facing integration and portable WGSL execution. A Vulkan/SPIR-V path is another candidate for more direct native control. The RFC intentionally leaves the first backend choice open pending a prototype and maintainer feedback.

Native CUDA, HIP, Vulkan, and Metal integrations may be added incrementally. Their availability must be based on tested runtime behavior, not merely successful compilation or source generation.

## 9. Build integration and `.vcompute`

The build integration is responsible for:

- Discovering optional frontend/compiler tools.
- Selecting the frontend from the source extension (`.slang` or `.wgsl`) or an explicit manifest field.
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

## 11. Diagnostics and tooling

Diagnostics should preserve source-language identity and source locations through the compilation pipeline. A diagnostic should indicate whether it originated in:

- Slang compilation.
- WGSL validation or translation.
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

## 12. Testing and conformance

Testing should be split into independently testable layers:

1. **Build tests**: tool discovery, deterministic invocation, caching, dependency tracking, and cross-compilation.
2. **Frontend tests**: valid/invalid Slang and WGSL programs, and source-location diagnostics.
3. **Metadata tests**: stable schema, reflection correctness, layout, resource access, and target requirements.
4. **Host API tests**: allocation, copies, command recording, event ordering, error paths, and resource lifetime, using mocks or a software backend where appropriate.
5. **Backend tests**: pipeline creation, dispatch, synchronization, and readback on each claimed backend.
6. **Hardware tests**: real-device execution for every backend advertised as hardware-supported.
7. **Numerical tests**: comparison against a trusted CPU implementation with explicitly documented precision tolerances.
8. **Performance tests**: measured transfer and dispatch costs, with hardware, driver, compiler, and runtime versions reported.

At minimum, the first compute milestone should include vector addition, a reduction, and a simple image/buffer transform, with both successful output checks and negative tests for invalid bindings and unsupported features.

# Drawbacks

- Users must learn or maintain a shader language for device code. This is intentional, but it means shader authoring is not pure V.
- External shader compilers add toolchain installation, versioning, packaging, and CI complexity.
- Supporting two source languages means two frontends to test, document, and keep consistent in diagnostics and reflection.
- Slang's target support and feature maturity vary by backend and release. A frontend that compiles does not guarantee that a given runtime can execute the output, and Slang's WGSL output is not yet stable.
- WGSL is deliberately narrower than native GPU models, so portable shaders may need a different implementation than a native-target shader.
- Reflection and ABI metadata form a compatibility boundary that must be versioned and tested carefully.
- A shared runtime API can hide important differences between devices if it is designed as a lowest-common-denominator abstraction.
- A manifest file may become unnecessary configuration if its scope is not kept small and optional.
- This proposal does not provide automatic CPU/GPU offloading or automatic data movement; programmers remain responsible for explicit transfers and dispatch.
- Tensor/TPU support remains a separate and substantial project.

# Rationale and alternatives

## Why external shader languages instead of V-native kernels?

A V-native kernel model would require a device subset, new compiler analysis, a kernel call-graph checker, a device IR or direct code generators, and ongoing semantic coordination across targets. That cost is not justified when mature shader languages and compilers already exist. Keeping device code external also avoids adding GPU-specific syntax or limitations to the V language itself.

## Why Slang as the primary language?

Slang is a mature, actively developed shader language with generics, interfaces, modules, multiple code-generation targets, and a reflection API exposed through its compilation interface. It covers portable and advanced needs in one toolchain, so V does not have to define, implement, or maintain a shader language of its own. Its compilation API can also provide the structured reflection metadata that the host integration needs.

## Why accept WGSL as a second source?

WGSL is the standardized shading language of WebGPU and the natural source for the portable WebGPU path. Accepting it costs no language design: the language is specified by the W3C and implemented by multiple toolchains. It gives users a path that does not require the Slang toolchain and keeps the WebGPU backend honest about what it can execute. It is narrower than Slang, so Slang remains the primary path for native targets.

## Why not a custom VCompute language or `.vcompute` as the language?

A new shader language would duplicate existing language and compiler work. `.vcompute` should be a manifest/build description only; shader code remains in `.slang` or `.wgsl` files.

## Why not rely only on foreign-function bindings?

Bindings remain useful for low-level interop, but bindings alone do not provide a common artifact format, reflection contract, build integration, or host-side validation of shader resources. The proposed integration may use native APIs internally without making every application manage them directly.

## Why not make WebGPU the permanent abstraction ceiling?

WebGPU/WGSL is a valuable portable baseline, but some native GPU features and hardware-specific capabilities are not expressible through that model. WebGPU may be the first end-to-end backend, but the architecture must allow Vulkan, CUDA, HIP, Metal, and other backends to expose optional capabilities without pretending they are universally available.

## Why keep tensor/TPU separate?

Tensor compilers consume graph-level operations and apply optimizations that are fundamentally different from compiling an explicitly dispatched shader kernel. Reusing the same API for both would either overcomplicate the kernel API or constrain the tensor model. Shared device/runtime concepts may be reused where their semantics genuinely match.

## What if no RFC is accepted?

V applications can continue to use native bindings, and graphics/compute libraries can continue to manage their own shader compilation and runtime integration. The cost is a fragmented ecosystem with repeated build, metadata, binding, and error-handling work across libraries.

# Prior art

- **Slang**: shader language and compiler with multiple code-generation targets, a compilation API, and reflection support. It is the proposed primary source language. See the [Slang User's Guide](https://docs.shader-slang.org/en/stable/external/slang/docs/user-guide/index.html), [Compilation API](https://docs.shader-slang.org/en/latest/compilation-api.html), and [Reflection API](https://docs.shader-slang.org/en/stable/external/slang/docs/user-guide/09-reflection.html).
- **WGSL and WebGPU**: a portable shader language and host API suitable for a portable baseline, with a deliberately constrained feature model. WGSL is the proposed second source language. See the [WGSL specification](https://www.w3.org/TR/WGSL/) and [WebGPU specification](https://www.w3.org/TR/webgpu/).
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
4. Should `.vcompute` be a standalone optional manifest, a section in `v.mod`, or a build-system feature that does not introduce a new file format?
5. What serialization format and compatibility policy should be used for common reflection metadata?
6. Should the first implementation support only offline compilation, or should it also expose an explicit runtime compilation mode?
7. How should Slang reflection be obtained and packaged: direct use of the Slang compilation API, a helper process, or generated metadata during build?
8. How should WGSL reflection be obtained, and which WGSL validator/translator should be the baseline?
9. Should WGSL sources be limited to the WebGPU backend, or translated to other targets when an explicitly tested path exists?
10. Which Slang version and target profiles should be the baseline for the initial implementation?
11. Which host/device data types and struct layouts should be part of the initial ABI contract?
12. How should typed resource bindings be generated or checked without requiring V's compiler to understand shader-language syntax?
13. What should the initial portable capability profile guarantee?
14. How should target-specific extensions be exposed while keeping portable code readable?
15. What CI hardware, software backends, or emulation tools are acceptable for support claims?
16. Should tensor graph execution be specified in a separate RFC after this proposal is accepted or after a GPU prototype exists?

# Future possibilities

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
