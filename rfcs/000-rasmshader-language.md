# RFC 0001: RasmShader Language Definition and Portable Shader Frontend

- **Status:** Draft
- **Created:** 2026-11-30
- **Authors:** RasmAra maintainers / community
- **Target repository:** [mahdirir/RasmAra](https://github.com/mahdirir/RasmAra)
- **Related documents:** `SPEC.md` §4, `ROADMAP.md`, `USAGE.md`
- **Related proposal:** [V Heterogeneous Compute Integration and Shader Frontends](https://github.com/vlang/rfcs/pull/39)
- **Companion specification:** [`000-rasmshader-language-spec.md`](./000-rasmshader-language-spec.md)

## 1. Summary

This RFC proposes to define **RasmShader**, referred to as **Rasm** in prose and using the `.rasm` file extension, as a small, statically typed, V-flavored shader language and a portable frontend for existing shader compiler infrastructure.

Rasm is not intended to be a new GPU backend, a replacement for Slang, or a general-purpose programming language. Its purpose is to provide a deliberately small and readable language for common graphics and compute shaders, while delegating target code generation, optimization, and advanced hardware integration to established compiler infrastructure.

The canonical compilation path is:

```text
.rasm source
    -> Rasm lexer / parser / semantic checker
    -> typed Rasm representation
    -> Slang source or Slang compiler input
    -> Slang compiler
    -> target artifact
    -> reflection / interface metadata
```

A direct WGSL lowering path may exist for a restricted, tested subset. It must remain semantically equivalent to the canonical Slang path and must not become a separate language definition.

The RFC establishes the language's goals, semantic boundaries, core syntax, type system, shader-stage model, resource model, portability rules, compiler contract, and evolution process. The detailed normative language proposal is in [`000-rasmshader-language-spec.md`](./000-rasmshader-language-spec.md).

## 2. Motivation

RasmAra's current `SPEC.md` §4 already makes the central architectural decision: do not invent a backend; create a frontend that lowers to Slang. It describes a simple RasmShader tier and a direct Slang tier. The repository's `GOAL.md` also identifies RasmShader as a V-flavored frontend lowering to Slang.

The current description is a useful direction but is not yet a complete language specification. It lists syntax, types, statements, attributes, and a sample vertex/fragment shader, but leaves important questions open:

- What exactly is the grammar and how are declarations terminated?
- Which language features are normative, optional, experimental, or merely planned?
- What are the precise type, conversion, mutability, and control-flow rules?
- What does `@compute` mean, and which builtins and memory operations are available?
- How are resources, address spaces, access modes, and bindings represented?
- What data layout and host/device ABI can applications rely on?
- What does portability mean when targets have different feature sets?
- What is the relationship between Rasm, Slang, WGSL, RasmAra, and consumers outside RasmAra?
- How can compiler implementations prove that different lowering paths preserve the same semantics?

These gaps make it difficult to use Rasm as a shared frontend for RasmAra and other projects, including the proposed V compute integration. A standalone, versioned language specification is needed before Rasm is treated as a stable dependency.

## 3. Goals

Rasm MUST:

1. Be small, statically typed, explicit, and readable.
2. Use a V-flavored syntax without claiming to be a V subset or inheriting V runtime semantics.
3. Be designed for shader and device code, not general-purpose host programming.
4. Have precisely defined lexical, syntactic, typing, control-flow, resource, and execution-stage semantics.
5. Avoid implicit numeric conversions.
6. Avoid raw pointers and arbitrary host-language features in the portable core.
7. Make shader stages, resource bindings, builtins, and optional capabilities explicit.
8. Have a canonical lowering path to Slang rather than maintaining a second optimizing backend.
9. Produce deterministic diagnostics and reflection/interface metadata.
10. Be independently usable from RasmAra, including by V compute libraries and other host languages.
11. Keep target-specific features explicit and capability-gated.
12. Evolve through a versioned specification and conformance tests.

## 4. Non-goals

Rasm is not intended to:

- Replace Slang or reproduce all of its language features.
- Replace WGSL, GLSL, HLSL, CUDA C++, or any vendor shader language.
- Define a driver API, device runtime, window system, render graph, or host-side graphics API.
- Provide general-purpose operating-system, file, network, thread, or process functionality.
- Expose arbitrary pointers, function pointers, dynamic dispatch, runtime reflection, exceptions, or dynamic allocation in the portable core.
- Guarantee that every Rasm program can run on every GPU or backend.
- Define tensor graph compilation for TPU-class devices. That is a separate programming model.
- Require RasmAra as a runtime or compiler dependency.

## 5. Terminology and identity

- **RasmShader / Rasm:** the language specified by this RFC.
- **`.rasm`:** the source file extension.
- **Rasm compiler:** the frontend implementation that parses, type-checks, and lowers Rasm.
- **Slang:** the canonical downstream shader language/compiler integration used for target compilation.
- **Rasm program:** a compilation unit or module containing declarations and one or more shader entry points.
- **Entry point:** a function annotated for a shader stage such as `@vertex`, `@fragment`, or `@compute`.
- **Resource:** a shader-visible object such as a uniform buffer, storage buffer, texture, or sampler.
- **Portable Core:** the set of language features required to have defined semantics independent of optional target capabilities.
- **Capability:** an optional target feature that a program may explicitly require.

Rasm is a language, while RasmAra is a graphics/game library written in V. The names are related but the language must not be owned semantically by the RasmAra runtime. RasmAra may be the first implementation and primary consumer, but other consumers must be able to use the compiler without importing the RasmAra library.

## 6. Design decisions

### 6.1 Rasm is a frontend, not a backend

The Rasm compiler owns source-language semantics and diagnostics. Slang owns downstream target compilation and optimization. Rasm should not grow a separate collection of vendor-specific code generators.

The canonical lowering path should target Slang. The implementation may emit Slang source, use a supported Slang programmatic interface, or use a generated intermediate input accepted by Slang. The choice is an implementation detail as long as observable semantics and diagnostics are preserved.

### 6.2 Rasm remains intentionally smaller than Slang

Rasm should not accumulate every feature available in Slang. Advanced users can write `.slang` files directly. Rasm's value is a compact and predictable language for common work, not feature parity with its downstream compiler.

Features that do not fit Rasm's portability or simplicity goals should remain available through direct Slang rather than being copied into Rasm without a compelling use case.

### 6.3 Direct WGSL emission is optional

The compiler may emit WGSL directly for a restricted subset, for example to bootstrap or avoid an unnecessary compiler stage on a portable target. This path is not authoritative. The Slang path defines the canonical lowering semantics.

A direct WGSL path MUST pass the same semantic conformance corpus as the canonical path. If the two paths cannot preserve semantics for a construct, the compiler must reject that construct for direct WGSL emission or route it through Slang. It must not silently change behavior.

### 6.4 Shader source stays separate from host code

Rasm source lives in `.rasm` files. It is not embedded in V source and is not parsed by the V compiler. Host applications interact with compiled programs through the host runtime and reflection metadata.

### 6.5 Language portability and backend portability are different

A Rasm program can be syntactically valid and semantically well-typed while requiring a capability unavailable on a particular device. Compilation validity does not guarantee execution support on every target. The compiler and runtime must report this distinction clearly.

## 7. Proposed language profile

The initial stable language version should define the following components:

| Area | Portable Core proposal |
|---|---|
| Scalar types | `bool`, `i32`, `u32`, `f32` |
| Extended scalar types | `i64`, `u64`, `f64` only with explicit capability support; not required by the baseline |
| Composite types | vectors, matrices, fixed-size arrays, structs, enums |
| Functions | free functions, typed parameters, explicit return types |
| Variables | immutable `let`, mutable `mut`, definite-assignment checking |
| Control flow | `if`, `else`, `for`, `while`, `match`, `break`, `continue`, `return` |
| Conversions | explicit numeric casts; no implicit numeric conversions |
| Shader stages | vertex, fragment, compute |
| Resources | uniform buffers, storage buffers, textures, samplers |
| Attributes | stage, builtin, location, group, binding, workgroup size, capability requirements |
| Pointers | not in Portable Core |
| Dynamic allocation | not in Portable Core |
| Modules | explicit imports/exports, after module rules are standardized |
| Recursion | prohibited in Portable Core |

The companion specification defines the proposed syntax and semantics in more detail. The exact v1.0 boundary must be confirmed against the implementation and conformance suite before the RFC is accepted as stable.

## 8. Shader stages

The language should define three initial entry-point stages:

- `@vertex`: processes vertex inputs and produces vertex-stage outputs.
- `@fragment`: processes interpolated fragment inputs and produces fragment outputs.
- `@compute`: performs explicitly dispatched work using workgroup execution and compute resources.

Entry points are ordinary Rasm functions with a stage attribute. Stage-specific input/output rules are validated by the Rasm semantic checker.

Rasm v1.0 should not standardize mesh, task, tessellation, geometry, or ray-tracing stages. These may be considered later as optional capabilities or follow-up RFCs.

## 9. Compute model

Compute is part of the intended language design, but the current RasmAra implementation status must not be confused with the full specification. The current `ROADMAP.md` and `USAGE.md` describe a Tier-1 prototype that handles a limited language subset; they do not establish complete compute-stage, storage-resource, workgroup-memory, barrier, or atomic support.

Before `@compute` is considered stable, the language must define:

- `@workgroup_size(x, y, z)` and validation rules.
- Builtins for global invocation ID, local invocation ID, workgroup ID, number of workgroups, and local invocation index.
- Storage-buffer declaration and read/write access modes.
- Workgroup/local shared memory declaration and lifetime.
- Atomic types and operations, including allowed memory scopes and ordering.
- Workgroup barriers and their uniform-control-flow requirements.
- Dispatch and resource-binding compatibility with host APIs.
- Capability requirements for operations that are not portable to all targets.

The Rasm compiler must reject invalid barrier placement and unsupported memory operations where it can determine them statically. Runtime-dependent constraints must be recorded in reflection metadata for host-side validation.

## 10. Type system and data layout

Rasm should use a deliberately small static type system. Numeric types are explicit, vector and matrix dimensions are part of the type, arrays have defined element types and sizes, and struct layouts must be deterministic for data crossing the host/device boundary.

No implicit numeric conversions are permitted. Constructors and explicit casts must be used when converting numeric types. The language specification must distinguish logical booleans from host-shareable data representations and define which types are valid in externally visible buffers and stage interfaces.

The ABI must not rely on the host compiler's default struct layout. Rasm must define scalar size/alignment, vector alignment, matrix storage order/stride, array stride, struct member offsets, and any explicit layout attributes. A host application must be able to validate or generate matching data layouts from reflection metadata.

## 11. Modules and compilation units

The language is expected to support `import`, `export`, and `pub`, but module resolution, visibility, cycle handling, and compilation-unit semantics must be specified before those constructs become stable. The first implementation may keep modules disabled while the module system is designed; it must not accept partially working import semantics as stable.

## 12. Compiler architecture and output

A conforming Rasm compiler should have these logical phases:

1. Lexing and source mapping.
2. Parsing into a source AST.
3. Name resolution and module validation.
4. Type checking and semantic validation.
5. Shader-stage and resource-interface validation.
6. Lowering to the canonical Slang representation.
7. Invocation of Slang or an explicitly supported Slang API.
8. Reflection extraction and metadata emission.

The compiler must preserve source locations through lowering wherever possible. Errors should identify the original `.rasm` file and line/column, not only a generated Slang line.

Rasm compiler output should include the target artifact and a versioned metadata sidecar describing entry points, resource bindings, layouts, workgroup size, required capabilities, compiler identity, and target profile. The metadata schema should be independent of RasmAra and suitable for other host runtimes.

## 13. Compatibility and versioning

Rasm needs an explicit language version separate from the RasmAra library version and the Slang compiler version.

- A compiler must declare the Rasm language version it accepts.
- A source file or build configuration may declare a minimum language version when needed.
- Changes to syntax or semantics that can invalidate previously valid programs require a language-version change and migration notes.
- Optional capabilities must not silently change the meaning of Portable Core constructs.
- Reflection metadata must carry its own schema version.
- The Slang compiler version and target profile must be recorded in build artifacts.

The project should publish a conformance suite for every stable language release. Compiler implementations may advertise partial support only by naming the exact profile and features they implement.

## 14. Implementation phases

The implementation should distinguish language specification from compiler maturity. The following phases are proposed:

### Phase A: Core language contract

- Finalize lexical and grammar rules.
- Define scalar, vector, matrix, array, struct, and enum semantics.
- Define variable mutability, definite assignment, expressions, conversions, and control flow.
- Produce parser and type-checker conformance tests.

### Phase B: Graphics entry points

- Stabilize vertex and fragment stages.
- Define stage IO, builtins, locations, interpolation, and output validation.
- Define resource bindings, uniform data, textures, and samplers.
- Verify lowering and reflection through Slang.

### Phase C: Compute profile

- Stabilize `@compute`, workgroup size, compute builtins, storage buffers, and workgroup memory.
- Define atomics, barriers, and synchronization constraints.
- Add compute conformance tests and real-device verification.

### Phase D: Modules and tooling

- Implement module imports/exports and deterministic dependency resolution.
- Add formatter, diagnostics, CLI, editor support, and language-server integration as appropriate.
- Publish compiler independently from RasmAra.

### Phase E: Optional extensions

- Evaluate subgroup operations, additional numeric types, texture formats, specialization constants, and advanced shader stages.
- Each extension must define capability requirements and conformance tests.

The phases are not a promise that every item must be delivered in one release. They establish dependency order and prevent an incomplete feature from being advertised as stable.

## 15. Drawbacks

- Rasm introduces another language and compiler that must be specified, tested, documented, and maintained.
- Lowering to Slang creates a dependency on Slang's compiler and compatibility behavior.
- A deliberately small language may not satisfy advanced shader authors, who will need direct Slang.
- Keeping a direct WGSL path semantically equivalent adds testing and maintenance work.
- Stable data layout and reflection contracts require careful design and compatibility management.
- A complete compute memory model is non-trivial and should not be rushed into the first graphics-oriented implementation.

## 16. Alternatives considered

### Slang only

This minimizes language implementation work and remains a valid fallback. It does not provide the small, V-flavored authoring experience that motivates Rasm.

### Rasm as a complete replacement for Slang

Rejected. Reimplementing optimizers, target lowering, and vendor-specific capabilities would duplicate a large compiler ecosystem and contradict the project's stated goal.

### Rasm as a syntax-only macro layer

Rejected. A simple text substitution system would not provide reliable type checking, stage validation, source diagnostics, or stable reflection. Rasm needs a real frontend with defined semantics.

### Rasm embedded in V source

Rejected. Shader code should remain in `.rasm` files and be compiled independently. This avoids changes to the V parser and keeps shader toolchains optional.

### Direct WGSL as the only output

Rejected as the canonical architecture because RasmAra's stated design uses Slang to retain access to multiple targets. Direct WGSL remains an optional optimization for a proven subset.

## 17. Acceptance criteria

This RFC should not be marked accepted solely because the current prototype parses a few examples. Acceptance should require agreement on:

- The language's goals and non-goals.
- A normative grammar and deterministic lexical rules.
- Type and conversion semantics.
- Mutability, definite assignment, control-flow, and function-call rules.
- Stage interface and resource-binding rules.
- A defined host/device layout contract.
- The canonical Slang lowering boundary and rules for any direct WGSL path.
- Language and metadata versioning.
- A conformance-test strategy and explicit feature maturity labels.

A stable Rasm 1.0 release additionally requires the implementation to pass the conformance suite for every feature advertised as stable.

## 18. References

- [RasmAra repository](https://github.com/mahdirir/RasmAra)
- [RasmAra SPEC.md, §4 Shader language](https://github.com/mahdirir/RasmAra/blob/master/SPEC.md#4-shader-language---rasmshader-rs)
- [RasmAra GOAL.md](https://github.com/mahdirir/RasmAra/blob/master/GOAL.md)
- [RasmAra ROADMAP.md](https://github.com/mahdirir/RasmAra/blob/master/ROADMAP.md)
- [RasmAra USAGE.md](https://github.com/mahdirir/RasmAra/blob/master/USAGE.md)
- [Slang documentation](https://docs.shader-slang.org/en/stable/)
- [WGSL specification](https://www.w3.org/TR/WGSL/)
- [V Heterogeneous Compute Integration RFC](https://github.com/vlang/rfcs/pull/39) (related integration proposal; not a dependency of the Rasm language specification)
