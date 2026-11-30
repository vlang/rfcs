# RasmShader Language Specification (Draft)

- **Language:** RasmShader (Rasm)
- **Source extension:** `.rasm`
- **Proposed language version:** `1.0-draft`
- **Status:** Draft; not yet a stable compatibility promise
- **Normative alignment:** This specification is synchronized with RasmAra's
  canonical `LANGUAGE_SPEC.md` and decision record `DECISIONS.md` (artifact
  schema 2, language tier `tier1`). The V-side integration RFC
  `039-heterogeneous-compute.md` intentionally contains no shader-language
  semantics.
- **Related RFC:** [RasmShader Language Definition and Portable Shader Frontend](./000-rasmshader-language.md)
- **Canonical downstream compiler:** Slang

## 1. Conformance language

The words **MUST**, **MUST NOT**, **REQUIRED**, **SHOULD**, **SHOULD NOT**, and **MAY** are to be interpreted as normative requirements when written in uppercase.

This document defines the proposed Rasm language. A compiler may implement an explicitly named subset, but it MUST report that subset and MUST NOT claim full Rasm 1.0 conformance unless it passes the relevant conformance tests.

A program can be:

1. **Lexically valid:** its tokens follow the lexical rules.
2. **Syntactically valid:** its tokens form a program under the grammar.
3. **Semantically valid:** names, types, stages, resources, and control flow satisfy this specification.
4. **Target-compatible:** its required capabilities are supported by the selected compilation target.
5. **Executable:** the compiled artifact can be loaded and run by a compatible runtime/device.

These are distinct states. A program being valid Rasm does not guarantee that every backend or device can execute it.

## 2. Language identity and design principles

Rasm is a small, statically typed language for graphics and compute shader code. It is V-flavored, but it is not a V subset and does not inherit V's host runtime, memory model, module system, or exact semantics unless explicitly specified here.

Rasm is designed around these principles:

- Small, readable syntax.
- Explicit numeric conversions.
- Static types and predictable data layout.
- No general-purpose runtime or hidden host services.
- Explicit shader stages, resources, and capabilities.
- A portable core with separately declared optional features.
- A canonical lowering to Slang instead of a Rasm-owned hardware backend.

Rasm is not intended to be a general-purpose application language. Host application logic, device discovery, memory allocation, queue management, and dispatch orchestration belong to the host API.

## 3. Source files and compilation units

A Rasm source file uses the `.rasm` extension and is UTF-8 encoded. A source file is a compilation unit. A project may compile one or more units into a program/module.

The language version is selected by compiler configuration or an optional version declaration. The exact version-declaration syntax remains open; the compiler MUST report the language version used for each compilation.

The compiler MUST preserve source file names and locations for diagnostics after lowering.

## 4. Lexical structure

### 4.1 Character set

Identifiers and keywords use ASCII letters and underscore. Source text is UTF-8 so comments and diagnostic text may contain Unicode, but identifiers in the initial language profile are ASCII-only.

### 4.2 Whitespace and line endings

Spaces, tabs, and line breaks separate tokens. Line breaks are significant as statement separators when a statement can end and the following token begins a new statement. A semicolon (`;`) MAY be used as an explicit statement separator. Newlines inside parentheses, brackets, or after a continuation operator do not terminate the current expression.

A formatter SHOULD normalize indentation and line endings, but whitespace MUST NOT change expression meaning except where it separates tokens or terminates a statement.

### 4.3 Comments

Rasm supports:

```rasm
// line comment

/* block comment */
```

Block comments do not nest in the initial profile. Documentation comments are not part of the initial language contract.

### 4.4 Identifiers

An identifier begins with an ASCII letter or `_`, followed by ASCII letters, digits, or `_`.

Identifiers are case-sensitive. An identifier MUST NOT be identical to a reserved keyword.

### 4.5 Keywords

The initial reserved keyword set is:

```text
fn struct enum let mut const pub import export var
if else for in while match break continue return discard
true false
```

Built-in type names are reserved in type position and cannot be shadowed by declarations.

### 4.6 Numeric literals

The portable profile supports:

- Decimal integer literals: `0`, `42`, `1024`.
- Hexadecimal integer literals: `0x2A`.
- Decimal floating-point literals: `0.5`, `1.0`, `1e-3`.

Underscores MAY be used between digits for readability, but not at the beginning/end of a literal or next to a base prefix or decimal point.

Integer literals have an inferred integer type from the expected type when unambiguous; otherwise they default to `i32` if representable. Floating-point literals default to `f32`. A literal that cannot be represented by the selected type is a compile-time error. Explicit constructors/casts are preferred when the intended type is not obvious.

### 4.7 Attributes

Attributes begin with `@` and have the form:

```rasm
@name
@name(argument, ...)
```

Attributes may apply to declarations, entry points, fields, parameters, or resources as defined by each attribute. Unknown attributes MUST be rejected unless the compiler explicitly recognizes them as an extension in the selected profile. Attribute ordering MUST NOT change semantics unless an attribute definition explicitly says otherwise.

## 5. Grammar overview

The following EBNF defines the proposed core syntax. It is intentionally compact; semantic restrictions and stage-specific rules are specified in later sections.

```ebnf
program             = { top_level_decl } ;

top_level_decl      = { attribute } ( function_decl
                                     | struct_decl
                                     | enum_decl
                                     | const_decl
                                     | resource_decl
                                     | import_decl
                                     | export_import_decl ) ;

attribute           = "@" identifier [ "(" [ argument_list ] ")" ] ;
argument_list       = expression { "," expression } [ "," ] ;

function_decl       = [ "pub" ] "fn" identifier "(" [ parameter_list ] ")"
                      [ "->" { attribute } type ] block ;
parameter_list      = parameter { "," parameter } [ "," ] ;
parameter           = { attribute } identifier ":" type ;

struct_decl         = [ "pub" ] "struct" identifier "{" [ field_list ] "}" ;
field_list          = field_decl { field_sep field_decl } [ field_sep ] ;
field_sep           = ";" | line_break ;
field_decl          = { attribute } identifier ":" type ;

enum_decl           = [ "pub" ] "enum" identifier "{" enum_variant_list "}" ;
enum_variant_list   = enum_variant { "," enum_variant } [ "," ] ;
enum_variant        = identifier [ "(" type_list ")" ] ;
type_list           = type { "," type } [ "," ] ;

const_decl          = [ "pub" ] "const" identifier ":" type "=" expression ;
resource_decl       = "var" [ "<" resource_space [ "," access_mode ] ">" ]
                      identifier ":" type ;
resource_space      = "uniform" | "storage" | "handle" | "workgroup" ;
access_mode         = "read" | "write" | "read_write" ;

import_decl         = "import" module_path [ "as" identifier ] ;
export_import_decl  = "export" "import" module_path [ "as" identifier ] ;
module_path         = identifier { "." identifier } ;

block               = "{" statement_list "}" ;
statement_list      = { statement statement_terminator } [ statement ] ;
statement_terminator = line_break | ";" ;
statement           = variable_decl | assignment | expression_stmt
                    | if_stmt | for_stmt | while_stmt | match_stmt
                    | return_stmt | break_stmt | continue_stmt
                    | discard_stmt | block ;

variable_decl       = ( "let" | "mut" ) identifier [ ":" type ] [ "=" expression ] ;
assignment          = postfix_expr assignment_op expression ;
assignment_op       = "=" | "+=" | "-=" | "*=" | "/=" | "%=" ;
expression_stmt     = expression ;
if_stmt             = "if" expression block [ "else" ( block | if_stmt ) ] ;
for_stmt            = "for" identifier "in" range_expr block ;
while_stmt          = "while" expression block ;
match_stmt          = "match" expression "{" match_arm { "," match_arm } [ "," ] "}" ;
match_arm           = pattern [ "if" expression ] "=>" ( expression | block ) ;
return_stmt         = "return" [ expression ] ;
break_stmt          = "break" ;
continue_stmt       = "continue" ;
discard_stmt        = "discard" ;

range_expr          = expression ( ".." | "..=" ) expression ;
pattern             = "_" | literal | enum_pattern ;
enum_pattern        = identifier "." identifier [ "(" [ pattern_list ] ")" ] ;
pattern_list        = pattern { "," pattern } [ "," ] ;

type                = scalar_type | vector_type | matrix_type | array_type
                    | texture_type | atomic_type | "sampler" | named_type
                    | "void" ;
scalar_type         = "bool" | "i32" | "u32" | "f32" | "i64" | "u64" | "f64" | "f16" ;
vector_type         = "vec" ( "2" | "3" | "4" ) "<" scalar_type ">" ;
matrix_type         = "mat" ( "2" | "3" | "4" ) "<" float_type ">" ;
float_type          = "f32" | "f16" | "f64" ;
array_type          = "array" "<" type [ "," integer_literal ] ">" ;
texture_type        = "texture2d" "<" scalar_type ">" ;
atomic_type         = "atomic" "<" ( "i32" | "u32" ) ">" ;
named_type          = identifier ;

expression          = logical_or_expr ;
logical_or_expr     = logical_and_expr { "||" logical_and_expr } ;
logical_and_expr    = comparison_expr { "&&" comparison_expr } ;
comparison_expr     = bitwise_or_expr [ ( "==" | "!=" | "<" | "<=" | ">" | ">=" ) bitwise_or_expr ] ;
bitwise_or_expr     = bitwise_xor_expr { "|" bitwise_xor_expr } ;
bitwise_xor_expr    = bitwise_and_expr { "^" bitwise_and_expr } ;
bitwise_and_expr    = shift_expr { "&" shift_expr } ;
shift_expr          = additive_expr { ( "<<" | ">>" ) additive_expr } ;
additive_expr       = multiplicative_expr { ( "+" | "-" ) multiplicative_expr } ;
multiplicative_expr = unary_expr { ( "*" | "/" | "%" ) unary_expr } ;
unary_expr          = ( "!" | "-" | "~" ) unary_expr | postfix_expr ;
postfix_expr        = primary_expr { call_suffix | field_suffix | index_suffix } ;
call_suffix         = "(" [ argument_list ] ")" ;
field_suffix        = "." identifier ;
index_suffix        = "[" expression "]" ;
primary_expr        = identifier | literal | "(" expression ")"
                    | constructor_expr | struct_literal | array_literal ;
constructor_expr    = type "(" [ argument_list ] ")" ;
struct_literal      = identifier "{" [ field_initializer { "," field_initializer } [ "," ] ] "}" ;
field_initializer   = identifier ":" expression ;
array_literal       = "[" [ argument_list ] "]" ;
literal             = integer_literal | float_literal | "true" | "false" ;
integer_literal     = decimal_integer | hexadecimal_integer ;
decimal_integer    = digit { digit | "_" digit } ;
hexadecimal_integer = "0x" hex_digit { hex_digit | "_" hex_digit } ;
float_literal      = decimal_digits "." decimal_digits [ exponent ]
                   | decimal_digits exponent ;
exponent           = ( "e" | "E" ) [ "+" | "-" ] decimal_digits ;
decimal_digits     = digit { digit | "_" digit } ;
digit              = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
hex_digit          = digit | "a" | "b" | "c" | "d" | "e" | "f" | "A" | "B" | "C" | "D" | "E" | "F" ;
identifier         = ( letter | "_" ) { letter | digit | "_" } ;
letter             = "a".."z" | "A".."Z" ;
```

In the EBNF, `line_break` is a lexer token representing a physical line break that is not inside a continued expression. A newline terminates a statement when the preceding token can end a statement and the following token cannot continue the same expression. A semicolon may always be used as an explicit separator. A statement terminator is required between adjacent statements, but is optional immediately before a closing brace. The grammar is not sufficient to determine whether a program is valid. For example, attributes have stage-specific placement rules, resource declarations have binding requirements, and expressions are type-checked. Those requirements are normative below.

## 6. Declarations and visibility

### 6.1 Functions

A function declaration has an explicit name, typed parameters, an optional return type, and a body. Parameters may carry stage-interface attributes when the function is an entry point:

```rasm
fn saturate(x: f32) -> f32 {
    if x < 0.0 {
        return 0.0
    }
    if x > 1.0 {
        return 1.0
    }
    return x
}
```

Functions without a return type return `void` and MUST NOT return a value. Functions with a return type MUST return a value on every reachable control-flow path.

Function overloading is not part of the initial profile. Two functions in the same module MUST NOT have the same name.

Parameters are immutable local bindings. The initial language does not support parameter-level `mut`; mutation of device resources is expressed through resource access modes and supported store operations. Parameter attributes such as `@builtin(...)` and `@location(...)` are permitted only on entry-point parameters and are checked against the selected stage. User-defined generic functions and generic types are not part of Rasm 1.0; parameterized built-in types such as `vec3<f32>` and `array<f32, 16>` are language-defined constructors, not user generics.

### 6.2 Structs

Struct fields are explicitly typed. Field order is significant for layout unless a future explicit layout attribute says otherwise.

```rasm
struct Vertex {
    position: vec3<f32>;
    normal: vec3<f32>;
    uv: vec2<f32>;
}
```

Structs are value types. Recursive struct definitions are prohibited. Structs used in resource layouts or stage interfaces MUST satisfy the ABI rules in Section 14.

### 6.3 Enums

Enums define a closed set of named variants:

```rasm
enum LightKind {
    directional,
    point,
    spot,
}
```

Payload enums MAY be supported by the language core, but they MUST NOT be used in externally visible resource layouts or stage interfaces unless an explicit representation is defined. The initial portable ABI should support fieldless enums only, with an explicitly defined integer representation.

### 6.4 Constants

A `const` declaration is immutable and evaluated at compile time. Its initializer MUST be a constant expression. Constant expressions may use literals, other constants, supported constructors, and pure constant operators. They MUST NOT depend on runtime inputs, device resources, or function calls not explicitly defined as constant-evaluable.

### 6.5 Visibility

Declarations are private to their module by default. `pub` makes a declaration visible to importing modules. The exact module search path and package resolution rules must be defined by the compiler/build integration. Import cycles are prohibited in the initial module model.

## 7. Variables, mutability, and initialization

`let` declares an immutable binding. `mut` declares a mutable binding.

```rasm
let scale: f32 = 0.5
mut total: f32 = 0.0
total += scale
```

A declaration MAY omit its initializer only when its type is explicit and the compiler can prove that it is assigned before every read and before every control-flow exit that requires its value. Reading an uninitialized value is a compile-time error.

Bindings cannot be shadowed within the same lexical scope. Inner scopes may declare a new binding with the same name only if the language version explicitly permits shadowing; the proposed v1.0 profile prohibits shadowing to keep diagnostics simple and predictable.

Mutation of a `let` binding is a compile-time error. Assignments MUST preserve the binding's declared type; implicit numeric conversion is never performed.

## 8. Types

### 8.1 Scalar types

Portable Core types:

| Type | Meaning | Required support |
|---|---|---|
| `bool` | logical boolean | Yes |
| `i32` | signed 32-bit integer | Yes |
| `u32` | unsigned 32-bit integer | Yes |
| `f32` | IEEE-754 binary32-like floating point | Yes |

Extended types:

| Type | Meaning | Status |
|---|---|---|
| `i64`, `u64` | 64-bit integers | Capability-gated |
| `f64` | 64-bit floating point | Capability-gated |
| `f16` | 16-bit floating point | Capability-gated; exact semantics to be specified before stabilization |

The initial portable profile MUST NOT require 64-bit integer or floating-point support. A program using an extended type must declare its requirement or be rejected for a target profile that cannot support it.

### 8.2 Vectors

Vectors contain two, three, or four elements of an allowed scalar type:

```rasm
vec2<f32>
vec3<f32>
vec4<u32>
```

Vector constructors accept either the required number of scalar components or compatible vectors whose component count sums to the target size. Component types MUST match exactly unless an explicit conversion is performed.

Swizzles may be considered as a future extension. The initial profile should prefer explicit component access (`v.x`, `v.y`, `v.z`, `v.w`) until read/write swizzle rules are specified.

### 8.3 Matrices

Matrices are column-major collections of column vectors. The proposed notation is:

```rasm
mat2<f32>
mat3<f32>
mat4<f32>
```

Only square matrices are required by the initial profile. Non-square matrices may be introduced later with explicit dimension notation. The following rules are normative and MUST NOT be delegated to Slang or WGSL overload resolution:

- A `matN<f32>` is N column vectors; `m[i]` returns column `i` (`vecN<f32>`) and `m[i][j]` selects row `j` of that column.
- `matN<f32>(s)` creates a diagonal (scaled identity) matrix: diagonal entries `s`, all others `0.0`. It does not fill every component.
- `matN<f32>(c0, ..., c(N-1))` takes columns in order. The scalar-component form `matN<f32>(v0, ..., v(N*N-1))` is column-major: column 0's rows first, then column 1, and so on. Wrong counts, wrong types and mixed forms are compile-time errors.
- Column-vector convention: for `A = [c0 ... c(N-1)]` and `v = (v0..v(N-1))`, `A * v = Σ_k c_k * v[k]`. Example `A = [[1,2],[3,4]]` (columns `(1,3)` and `(2,4)`), `v = (5,6)`: `A * v = (17, 39)`.
- `v * A` treats `v` as a row vector: `(v*A)[j] = Σ_k v[k] * A[k][j]`; with the same values `(5,6)*A = (23, 34)`.
- `(A*B)[k] = A * B[k]`; addition/subtraction and equality are componentwise; `s*A`, `A*s`, `A/s` scale every component; `transpose(A)[i][j] = A[j][i]`. No implicit transpose exists.
- Physical layout is specified separately in Section 17; logical column-major does not by itself define bytes.

### 8.4 Arrays

Fixed-size arrays use:

```rasm
array<f32, 64>
```

The element type and length are part of the array type. The length MUST be a positive compile-time constant. Arrays are value types when local and may also appear in supported resource layouts.

A runtime-sized array is permitted only as the top-level type of a storage resource or in the final member of a storage-buffer struct, if the selected resource profile supports it. Runtime-sized arrays are not ordinary local variables or function return values.

### 8.5 Textures and samplers

The initial graphics profile should define at least:

```rasm
texture2d<f32>
sampler
```

The initial Portable Core defines `texture2d<T>` as a sampled 2D texture where `T` is one of the supported sample scalar types. It also defines `sampler` as a separate opaque resource type. The minimum sampling operations are `texture_sample(texture, sampler, uv)`, `texture_sample_level(texture, sampler, uv, level)`, `texture_load(texture, coordinates, mip_level)`, and `texture_dimensions(texture, mip_level)`. For `texture2d<T>`, normalized sample coordinates are `vec2<f32>`, load coordinates are `vec2<i32>`, and sampling/loading returns `vec4<T>` where supported by the texture's sample type. Storage textures, explicit formats, access modes, array/cube textures, and depth-comparison samplers are optional extensions and must be specified separately before they can be considered portable.

Texture arrays, cube textures, multisampled textures, depth textures, and storage texture formats should be added only with explicit target/capability rules.

### 8.6 Void

`void` is used only as a function result type where needed. It is not a variable, field, or array element type.

## 9. Conversions and operators

### 9.1 Explicit conversions

There are no implicit numeric conversions. Conversion is explicit:

```rasm
let index: u32 = u32(i)
let value: f32 = f32(index)
```

A conversion that can lose precision, change signedness, or truncate a fractional component must remain explicit. The compiler may diagnose a statically known out-of-range constant conversion.

### 9.2 Operators

The portable core should define:

- Arithmetic: `+`, `-`, `*`, `/`, `%`.
- Comparisons: `==`, `!=`, `<`, `<=`, `>`, `>=`.
- Logical: `!`, `&&`, `||` for booleans.
- Bitwise integer operations: `&`, `|`, `^`, `~`, `<<`, `>>`.
- Assignment: `=`, `+=`, `-=`, `*=`, `/=`, `%=` where the operation is valid for the type.

`&&` and `||` use short-circuit evaluation. The language MUST NOT add `++` or `--`; explicit assignment is preferred.

Operator precedence and associativity must be defined in the final grammar appendix and covered by parser tests. Mixed-type arithmetic is invalid unless the programmer explicitly converts an operand.

### 9.3 Numeric behavior

The specification must define integer overflow, division by zero, shifts outside the operand width, NaN behavior, and floating-point contraction. For v1.0, the proposed rules are:

- Unsigned integer arithmetic wraps modulo the type width.
- Signed integer overflow is invalid program behavior; compilers SHOULD diagnose constant overflow and MAY instrument it in validation builds.
- Division or remainder by zero is invalid program behavior; compilers SHOULD diagnose statically known cases.
- Shift counts must be less than the integer bit width; invalid counts are invalid program behavior.
- Floating-point operations follow the target's IEEE-754-compatible behavior where available; cross-device bit-for-bit identity is not guaranteed.
- Fused operations and reassociation that can change results must be controlled by an explicit fast-math option or attribute, not silently enabled in the portable profile.

The exact numeric contract is a blocking item for a stable 1.0 release and must be backed by cross-target tests.

## 10. Expressions and constructors

Expressions include literals, variable references, field access, array indexing, function calls, type constructors, unary operators, binary operators, and explicit casts.

Constructors use the type name:

```rasm
let p: vec3<f32> = vec3<f32>(1.0, 2.0, 3.0)
let m: mat4<f32> = mat4<f32>(1.0)
```

Struct construction uses named fields in the proposed v1.0 profile:

```rasm
let v: Vertex = Vertex {
    position: vec3<f32>(0.0, 1.0, 0.0),
    normal: vec3<f32>(0.0, 0.0, 1.0),
    uv: vec2<f32>(0.5, 0.5),
}
```

The compiler MUST validate that all required fields are initialized exactly once. The syntax shown above is the proposed normative form for v1.0; positional struct construction is not included in the initial profile.

Array indexing is zero-based. The compiler MUST diagnose statically provable out-of-bounds accesses. **Dynamic indices MUST be guarded by the compiler, not left to every shader author**: when a range cannot be proven, an out-of-range read yields the element type's zero value and an out-of-range write is discarded. A simple indexed initializer should be lowered to a zero-valued slot plus an `if` so the invalid load is not executed; an index nested in a larger expression may use a `select` guard whose discarded load is confined by target robustness, with a source-level warning in validation builds. Writes use an `if` around the memory operation. A check MAY be removed only when the compiler proves the access in range; validation builds MAY add instrumentation where the target permits it, but instrumentation MUST NOT introduce a barrier-diverging early exit. Portable shader code MUST NOT rely on target-specific behavior for out-of-bounds access: WGSL permits an invalid load to return the value of *any* bound-buffer location and warns that out-of-bounds access invalidates uniformity analysis, so target robustness alone does not satisfy this contract. User-written guards remain valid and useful for algorithmic correctness and performance, but are not a language requirement.

## 11. Control flow

### 11.1 Conditional statements

```rasm
mut color: vec4<f32> = vec4<f32>(0.0)
if enabled {
    color = vec4<f32>(1.0)
} else {
    color = vec4<f32>(0.0)
}
```

The condition must have type `bool`. There is no implicit truthiness conversion.

### 11.2 Loops

The proposed range syntax is half-open by default:

```rasm
for i in 0..count {
    // i includes 0 and excludes count
}
```

An inclusive range uses `..=`:

```rasm
for i in 0..=last {
    // i includes last
}
```

`while` loops use boolean conditions. Loop bounds need not always be compile-time constants, but a target may impose restrictions. The compiler must expose target/compiler diagnostics when a loop cannot be lowered to a requested profile.

### 11.3 Match

`match` is exhaustive over enums and supports a wildcard `_` where appropriate:

```rasm
match kind {
    LightKind.directional => { /* ... */ },
    LightKind.point => { /* ... */ },
    LightKind.spot => { /* ... */ },
}
```

The proposed enum-pattern syntax is qualified as `EnumName.variant`. Non-exhaustive matches are compile-time errors unless a wildcard arm covers the remaining cases.

### 11.4 Return, break, and continue

`return` exits the current function. `break` and `continue` are valid only inside loops. A function with a non-void return type must return on every reachable path.

### 11.5 Recursion

Recursive calls are prohibited in Portable Core. The compiler must detect direct and indirect recursion in the call graph. A future profile may allow bounded or target-specific recursion only through an explicit capability proposal.

## 12. Functions and call rules

Rasm supports ordinary statically resolved function calls. Functions may call other functions in the same module or imported modules when module support is enabled.

Function pointers, closures, dynamic dispatch, interfaces, virtual methods, and runtime function values are not part of Portable Core.

The compiler must validate the transitive call graph reachable from each entry point. A function that uses an operation unavailable in the selected stage or target must not be reachable from an incompatible entry point.

## 13. Shader stages and entry points

### 13.1 Vertex stage

```rasm
struct VertexInput {
    @builtin(vertex_index) vertex_index: u32;
    @location(0) position: vec3<f32>;
    @location(1) normal: vec3<f32>;
}

struct VertexOutput {
    @builtin(position) position: vec4<f32>;
    @location(0) normal: vec3<f32>;
}

@vertex
fn vertex_main(input: VertexInput) -> VertexOutput {
    let output: VertexOutput = VertexOutput {
        position: vec4<f32>(input.position, 1.0),
        normal: input.normal,
    }
    return output
}
```

The vertex entry point must obey target stage-interface rules. Exactly one position output is required where the target API requires it. Locations must be unique within the relevant interface.

### 13.2 Fragment stage

```rasm
@fragment
fn fragment_main(input: VertexOutput) -> @location(0) vec4<f32> {
    return vec4<f32>(input.normal * 0.5 + 0.5, 1.0)
}
```

Fragment outputs must use valid target locations and output types. Interpolation behavior must be explicit or defined by a language default; the recommended default for floating-point user varyings is perspective-correct interpolation. Flat and centroid/sample interpolation should be attributes and may be capability-gated.

### 13.3 Compute stage

```rasm
struct Params {
    count: u32;
}

@group(0) @binding(0)
var<storage, read> input_a: array<f32>;

@group(0) @binding(1)
var<storage, read> input_b: array<f32>;

@group(0) @binding(2)
var<storage, read_write> output_data: array<f32>;

@group(0) @binding(3)
var<uniform> params: Params;

@compute
@workgroup_size(256, 1, 1)
fn vector_add(
    @builtin(global_invocation_id) gid: vec3<u32>,
) {
    let i: u32 = gid.x
    if i < params.count {
        output_data[i] = input_a[i] + input_b[i]
    }
}
```

This is the proposed compute syntax. It is not a claim that the current RasmAra prototype already implements all declarations or operations shown here.

The compiler must validate workgroup dimensions against language limits and selected target limits. The runtime must validate dispatch counts and resource sizes before submission where those values are known.

### 13.4 Entry point uniqueness

A module may contain multiple entry points. Each entry point must have a unique exported name within the compiled program. A pipeline selects one entry point and a compatible target profile.

## 14. Attributes and builtins

### 14.1 Core attributes

The initial attribute set should include:

| Attribute | Applies to | Meaning |
|---|---|---|
| `@vertex` | function | Vertex entry point |
| `@fragment` | function | Fragment entry point |
| `@compute` | function | Compute entry point |
| `@workgroup_size(x, y, z)` | compute function | Local workgroup dimensions |
| `@builtin(name)` | field or parameter | Builtin stage interface value |
| `@location(n)` | field or return value | User-defined stage interface location |
| `@group(n)` | resource | Resource group / descriptor set |
| `@binding(n)` | resource | Binding index |
| `@interpolate(mode)` | stage IO field | Interpolation mode |
| `@requires(feature)` | declaration | Required optional capability |
| `@align(n)` | struct field | Explicit minimum field alignment, if permitted by the selected layout |
| `@size(n)` | struct field | Explicit field storage size, if permitted by the selected layout |
| `@fast_math` | function | Opt-in relaxed floating-point transformations |

Unknown attributes are errors unless explicitly enabled as a compiler extension. Attribute arguments must be compile-time constants.

### 14.2 Builtins

The portable stage interface should define at least the following builtins, subject to exact target-stage availability:

| Builtin | Stage | Type |
|---|---|---|
| `position` | vertex output / fragment input | `vec4<f32>` |
| `vertex_index` | vertex input | `u32` |
| `instance_index` | vertex input | `u32` |
| `front_facing` | fragment input | `bool` |
| `frag_coord` | fragment input | `vec4<f32>` |
| `global_invocation_id` | compute input | `vec3<u32>` |
| `local_invocation_id` | compute input | `vec3<u32>` |
| `workgroup_id` | compute input | `vec3<u32>` |
| `num_workgroups` | compute input | `vec3<u32>` |
| `local_invocation_index` | compute input | `u32` |

The compiler must reject a builtin used in an incompatible stage. Additional builtins may be added through versioned extensions.

## 15. Resources and address spaces

### 15.1 Resource declarations

Resources are declared at module scope and have explicit bindings:

```rasm
@group(0) @binding(0)
var<uniform> camera: Camera;

@group(0) @binding(1)
var<storage, read> particles: array<Particle>;

@group(0) @binding(2)
var<storage, read_write> output_particles: array<Particle>;
```

A resource binding is identified by `(group, binding)`. Duplicate pairs in one program are compile-time errors. The host runtime uses reflection metadata to validate bound resources.

### 15.2 Resource spaces

The initial resource spaces are:

- `uniform`: read-only constant data supplied by the host.
- `storage`: buffer data with an explicit `read`, `write`, or `read_write` access mode.
- `handle`: opaque texture/sampler or target resource handles where appropriate.
- `workgroup`: storage shared by invocations in one compute workgroup; it is declared at module scope and is valid only for compute programs.

A resource space is not an ordinary pointer. The compiler controls how resources are lowered to the target language and backend.

### 15.3 Local and workgroup storage

Local function variables use private/function storage. Workgroup/shared memory is declared with `var<workgroup>` at module scope, using a fixed-size type. It has workgroup lifetime and is shared by invocations in the same workgroup only.

No dynamic allocation is permitted in Portable Core.

### 15.4 Aliasing and access

The compiler must preserve declared access modes. A read-only storage resource cannot be written through. The host runtime may bind the same underlying buffer to multiple resource declarations only if the selected backend and the declared access semantics permit it. Aliasing rules must be checked or documented; silently introducing write-after-read races is not allowed.

## 16. Compute execution and synchronization

### 16.1 Workgroups

A compute entry point declares a fixed workgroup size through `@workgroup_size(x, y, z)`. All dimensions must be positive compile-time integers. The product and each dimension must satisfy the selected target limits.

Global dispatch dimensions are supplied by the host runtime. Rasm does not define how many workgroups the host launches; it defines how each invocation identifies itself and accesses resources.

### 16.2 Workgroup memory

Workgroup memory is declared at module scope with `var<workgroup>` and a fixed-size type, for example `var<workgroup> tile: array<f32, 256>;`. The resource declaration grammar permits this address space without a group/binding pair. It is shared only among invocations in one workgroup. Its initialization and visibility rules must be explicit. Programs must not assume that workgroup memory begins with zero unless an explicit initialization is performed.

### 16.3 Barriers

A workgroup barrier synchronizes invocations in the same workgroup. It must be reached uniformly by all active invocations in the workgroup according to the language's control-flow rules. A barrier placed in divergent control flow is invalid.

The memory visibility contract is now defined; a control-only barrier and a memory barrier are not conflated:

| Intrinsic | Execution scope | Memory semantics | Uniformity | WGSL mapping |
|---|---|---|---|---|
| `workgroup_barrier()` | workgroup | acquire-release visibility for workgroup memory | required | `workgroupBarrier()` |
| `storage_barrier()` | workgroup | acquire-release visibility for storage memory | required | `storageBarrier()` |
| `texture_barrier()` | workgroup | acquire-release visibility for handle memory | required | `textureBarrier()` (optional) |

Uniformity analysis is conservative: compile-time constants, `workgroup_id`,
`num_workgroups`, `workgroup_size` and uniform resource values are workgroup-uniform;
`local_invocation_id`, `global_invocation_id`, `local_invocation_index` and values
derived from them are invocation-varying. Arithmetic and comparisons are uniform
only if all operands are; bindings and function calls propagate; uncertain cases
are varying and a barrier in them is rejected. A `return`, `break` or `continue`
on a path that can skip a later barrier is rejected. Compiler-generated bounds
guards MUST NOT introduce such an exit: guard the individual memory operation.
No portable device-wide barrier exists inside a dispatch; cross-workgroup phases
require separate dispatches and host dependencies. A barrier is not an atomic and
an atomic is not a barrier.

### 16.4 Atomics

Atomic operations are available only on explicitly declared atomic-capable storage types, represented by `atomic<i32>` or `atomic<u32>`, and only for operations supported by the Portable Core profile. The minimum operation set should include load, store, exchange, compare-exchange, add, subtract, min, max, and bitwise operations where the target profile supports them.

The portable profile is now defined:

- Types are `atomic<i32>` and `atomic<u32>` only. Operations guaranteed by Portable Core are `atomic_load`, `atomic_store`, `atomic_exchange`, `atomic_compare_exchange`, `atomic_add`, `atomic_sub`, `atomic_min`, `atomic_max`, `atomic_and`, `atomic_or`, `atomic_xor`. Read-modify-write operations return the previous value. `atomic_compare_exchange` returns `(old_value, exchanged)` and MAY fail spuriously; `exchanged == true` guarantees the store occurred.
- Memory ordering is **relaxed only**. Atomicity is separate from ordering and from execution synchronization. Acquire, release, acq_rel and seq_cst names are NOT exposed by Portable Core; adding one requires a named capability and proof that every target advertising it implements the exact guarantee. Visibility comes from the barriers above. Scope is implied by address space (workgroup or storage); subgroup scope requires an optional capability. A device-scope atomic does not make arbitrary non-atomic memory visible.
- No compiler may lower an atomic operation to a non-atomic sequence or silently weaken an order. A target that cannot implement a requested guarantee MUST be rejected with a source diagnostic naming the missing capability; the requirement MUST be preserved in artifact metadata.
- WGSL maps these operations to `atomicLoad`, `atomicStore`, `atomicExchange`, `atomicCompareExchangeWeak`, `atomicAdd`, `atomicSub`, `atomicMin`, `atomicMax`, `atomicAnd`, `atomicOr`, `atomicXor`. WGSL atomics use Relaxed semantics and WGSL barriers use AcquireRelease semantics for their address spaces, which is the semantic intersection used here.

### 16.5 Barrier intrinsics

The proposed core intrinsic is `workgroup_barrier()`. It synchronizes participating invocations in one workgroup and provides the memory visibility guarantees explicitly defined by the Rasm memory model. The compiler must reject uses that occur in divergent control flow when uniform participation is required. Device-wide barriers are not part of Portable Core.

## 17. Data layout and host/device ABI

Rasm must define a stable layout for data crossing the host/device boundary. It must not rely on a host language's default struct layout or on undocumented backend defaults.

The final v1.0 layout rules must specify:

- Scalar size and alignment.
- Vector alignment and size, including `vec3` padding behavior.
- Matrix storage order and column stride.
- Array element stride and alignment.
- Struct member offsets, struct alignment, and final size.
- Enum representation where enums are permitted in resources.
- Which types are host-shareable and which are shader-local only.
- Resource-space-specific layout constraints, including any stricter uniform-buffer layout.

The layout algorithm is now normative and uses the WGSL host-shareable rules so the canonical Slang path and the restricted WGSL path agree. It MUST NOT depend on the host language's struct layout or an undocumented compiler default:

- Scalars `i32`, `u32`, `f32`: align 4, size 4. `atomic<T>`: align 4, size 4.
- `vec2<T>`: align 8, size 8; `vec3<T>`: align 16, size 12 (stride 16); `vec4<T>`: align 16, size 16.
- `matN<f32>` is N columns with column stride `roundUp(align(vecN), size(vecN))`: `mat2` stride 8 / size 16 / align 8; `mat3` stride 16 / size 48 / align 16; `mat4` stride 16 / size 64 / align 16.
- Array element stride is `roundUp(align(element), size(element))`; array align is element align and size is stride × N. In the `uniform` space, array align is `roundUp(16, element align)` and runtime-sized arrays are disallowed.
- Struct members start at `roundUp(offset, align(member))`; struct align is the maximum member align (rounded up to 16 in `uniform`); struct size is `roundUp(end, align)`. Nested arrays and structs compose recursively.
- `@align(n)` may only raise a member's alignment and `@size(n)` may only raise its occupied size; both MUST be validated against the space rules.
- `bool` is prohibited in host-shareable structs and stage interfaces. It remains a logical value in private/function storage. No fixed-width host representation is promised.

The canonical Slang invocation passes `-matrix-layout-column-major` explicitly because the Slang API default is row-major and the `slangc` CLI default is a legacy setting that may change. Reflected layouts MUST be validated against these rules.

## 18. Portability and capabilities

The language defines a Portable Core profile and optional capabilities. A program that uses only Portable Core constructs should compile for every target that advertises support for the profile, subject to resource and stage limits.

Optional capabilities must be declared explicitly, for example:

```rasm
@requires(subgroups)
fn subgroup_reduce(...) -> f32 {
    // optional target capability
}
```

The exact feature names and syntax are versioned. The compiler must preserve capability requirements in reflection metadata. The host runtime must validate them against the selected device before pipeline creation or dispatch.

Capabilities are not silently inherited from Slang. Rasm defines its own stable feature names and semantic guarantees; the frontend maps those guarantees to the capabilities of the selected Slang target. A Slang-specific extension may be exposed separately, but it must be visibly non-portable.

A target may reject a program that is valid Rasm but requires unsupported capabilities. The compiler must not silently remove or emulate an operation with different semantics.

## 19. Memory safety and undefined/invalid behavior

The Portable Core excludes raw pointers and host pointers. Resource access is through declared resources and typed indexing. The compiler must diagnose statically provable invalid operations.

The stable specification must state the behavior of dynamic out-of-bounds accesses. The recommended policy is:

- Statically provable out-of-bounds accesses are compile-time errors.
- Dynamic accesses to fixed-size arrays and reflected resource lengths must be guarded by the frontend when an access cannot be proven in range: an out-of-range read yields the type's zero value and an out-of-range write is discarded.
- This safety behavior is part of Rasm semantics, not an accidental property of a backend. A compiler may optimize away a check only when it proves the access is in range.
- Validation builds should additionally report instrumented out-of-range accesses where the target permits it.
- Texture coordinates follow texture-operation semantics and must be specified separately; array bounds rules must not be assumed to define sampler behavior.

An index expression is evaluated with ordinary Rasm arithmetic first (unsigned arithmetic still wraps modulo the type width; signed overflow, division by zero and invalid shift counts remain invalid program behavior), and the resulting value is then range-checked against `[0, length)` **before** any byte-offset calculation. Negative signed indices are out of range and are never reinterpreted as large unsigned indices. No checked-offset operation is introduced and general unsigned arithmetic is not changed to solve indexing. Workgroup memory is not implicitly zero-initialized: a read before a proven write is erroneous execution, and a compiler MUST NOT invent an initialization. Resource lifetime and host synchronization are governed by the host runtime, not by Rasm source semantics.

## 20. Floating-point and determinism

Rasm's Portable Core should define types and operation intent, but it cannot promise bit-identical results across all hardware, drivers, compiler versions, and optimization modes.

The default profile should avoid explicitly requested fast-math transformations. A fast-math mode may permit reassociation, contraction, or relaxed NaN/Inf handling, but it must be opt-in and recorded in artifact metadata.

The stable specification must document precision caveats for `f16`, `f32`, and optional `f64`, including whether a target may use lower precision under any declared mode.

## 21. Core shader intrinsics

The language should expose a small, typed set of stage and resource operations. These are compiler-known intrinsics, not ordinary user-defined functions. The exact overload set is part of the language version.

Initial stage builtins are accessed through `@builtin(...)` on entry-point parameters or interface fields. Resource operations use named intrinsics rather than target-specific syntax. The initial texture intrinsic signatures are conceptually:

```rasm
texture_sample<T>(texture: texture2d<T>, state: sampler, uv: vec2<f32>) -> vec4<T>
texture_sample_level<T>(texture: texture2d<T>, state: sampler, uv: vec2<f32>, level: f32) -> vec4<T>
texture_load<T>(texture: texture2d<T>, coords: vec2<i32>, mip_level: i32) -> vec4<T>
texture_dimensions<T>(texture: texture2d<T>, mip_level: i32) -> vec2<u32>
```

The notation above describes signatures; user-defined generic functions are not implied. The compiler must reject an intrinsic used in a stage where it is not valid. `discard` is valid only in fragment-stage control flow. `workgroup_barrier()` is valid only in compute entry points and functions reachable from them, subject to uniform participation rules. Atomic operations are compiler-known intrinsics and must be defined with explicit memory scope and ordering before being included in a stable profile. Intrinsic names, signatures, overload selection, and target lowering must be covered by conformance tests.

## 22. Modules

The language design includes `import`, `pub`, and `export`, but these should not be considered stable until the following are defined:

- Module-to-file mapping.
- Search paths and package roots.
- Visibility and re-export semantics.
- Import cycles and dependency order.
- Name collision handling.
- Conditional compilation and target-specific module selection, if any.

The initial compiler may compile a single source file per program. If modules are implemented, they must be deterministic and independent of the current working directory except for explicitly configured search paths. `pub` is the canonical visibility marker for declarations; `export import` re-exports an imported module or symbol according to the eventual module-resolution rules.

## 23. Compiler requirements

A Rasm compiler implementation should provide:

- Lexer and parser with stable diagnostics.
- Name resolution and static type checking.
- Definite-assignment and control-flow validation.
- Stage and resource interface checking.
- Capability validation.
- Canonical Slang lowering.
- Optional direct WGSL lowering only for a tested subset.
- Reflection metadata generation.
- Source mapping through generated code.
- A command-line interface and/or library API.

A proposed CLI shape is:

```sh
rasmc check shader.rasm
rasmc compile shader.rasm --target slang --out build/shader
rasmc compile shader.rasm --target wgsl --out build/shader
rasmc reflect build/shader/program
```

The names and exact flags are not normative. The compiler API must be usable without importing RasmAra.

## 24. Reflection and metadata

Compilation output must expose a versioned metadata document describing:

- Rasm language version.
- Compiler identity and version.
- Source hashes and imported module hashes.
- Selected lowering path.
- Slang compiler version and target profile.
- Entry point names and stages.
- Workgroup dimensions for compute entry points.
- Resource group/binding, kind, access, type, layout, and minimum size.
- Stage input/output locations and builtins.
- Required optional capabilities.
- Target artifact format and artifact hash.

The metadata format is independent of RasmAra and must be consumable by other host runtimes. It must not be treated as a universal shader IR; it describes the compiled program interface, not shader instructions.

## 25. Diagnostics

Diagnostics should use a consistent form:

```text
path/to/shader.rasm:12:9: error[RS1024]: expected `vec3<f32>`, found `vec3<i32>`
```

A diagnostic should include:

- Source file, line, and column.
- Severity and stable diagnostic code where feasible.
- Clear description of the problem.
- Relevant type/stage/resource context.
- A suggested correction where practical.

Errors reported by Slang should be mapped back to the originating Rasm source location when possible. Generated source line numbers alone are insufficient for a good Rasm diagnostic experience.

## 26. Testing and conformance

The project should maintain a conformance suite organized by language feature:

- Lexer and grammar tests.
- Type checking and conversion tests.
- Mutability and definite-assignment tests.
- Operator precedence and numeric semantics tests.
- Struct/vector/matrix/array layout tests.
- Stage interface and builtin validation tests.
- Resource binding and access-mode tests.
- Compute workgroup, barrier, and atomic tests.
- Capability rejection tests.
- Slang lowering and target-compilation tests.
- Direct WGSL equivalence tests, if direct WGSL output is supported.
- Reflection metadata golden tests.
- Negative tests for every prohibited construct.

Conformance MUST additionally cover: static and dynamic index cases including negative signed indices, compound assignments and the final partial workgroup where out-of-range invocations still reach barriers; every portable atomic operation with compare-exchange result semantics and aliasing/access-mode negatives; barriers in branches and helper calls plus rejection of early returns before barriers; non-symmetric matrices for constructors, indexing, `A*v`, `v*A`, `A*B`, transpose and ABI offsets/strides compared with an independent CPU reference. WGSL guards must be checked so an out-of-range access never becomes an early exit. Results MUST be reported by verification tier: frontend, emitter/golden, Slang compile, WGSL validator/runtime, software emulation and real hardware; an unavailable SDK or device is SKIP, not PASS. For any construct with multiple lowering paths, both paths must be compared against the same semantic tests.

## 27. Implementation status and maturity labels

The implementation status must be reported separately from this specification. Based on the RasmAra repository documents reviewed for this draft:

- `SPEC.md` defines a broader intended language design including vectors, matrices, arrays, structs, enums, explicit conversions, control flow, resources, shader-stage attributes, modules, and capability gating.
- `ROADMAP.md` dated 2026-11-28 reports a Tier-1 lexer/parser/type-checker and a limited lowering path to WGSL and HLSL-like Slang, while loops, `match`, textures, and modules remain incomplete.
- `USAGE.md` describes the currently supported subset as structs with WGSL attributes, vertex/fragment functions, `let`/`mut`, assignment, `return`, vector constructors, arithmetic/comparisons, braced `if`/`else`, and explicit casts. It says pointers, loops, and textures are not yet supported.
- The README's status text says Phase 0, which is inconsistent with the more detailed roadmap/usage status. Repository status documents should be reconciled so contributors and users have one accurate source of truth. The RasmAra repository now carries a canonical `LANGUAGE_SPEC.md` and `DECISIONS.md`; this companion specification is synchronized to them. Tier-1 implements the guarded bounds subset, column-major matrix lowering, relaxed atomics and barriers on both WGSL and canonical Slang paths, runtime-sized storage arrays on WGSL, and rejects capabilities it does not implement; it does not claim full Rasm 1.0 conformance.

These statements are a snapshot of repository documentation, not a claim that every listed feature was independently executed during preparation of this draft. Before release, the project should publish a machine-verifiable feature matrix generated from tests or maintained alongside the conformance suite.

## 28. Resolved decisions and remaining open questions

Resolved (semantic questions that change program results or binary layouts):

- **RESOLVED (2):** Matrix convention, constructors and multiplication are normative in Section 8.3: column-major columns, diagonal scalar constructor, column-major component order, `A*v = Σ c_k v[k]`, `v*A` row-vector form, explicit `(A*B)[k] = A*B[k]`.
- **RESOLVED (3):** The layout algorithm is normative in Section 17, including vec3 padding, matrix stride, array stride and `@align`/`@size` validation.
- **RESOLVED (4):** `bool` is prohibited in host-shareable structs and stage interfaces; no fixed-width host representation is promised.
- **RESOLVED (5):** Guarded zero-read/discard-write indexing is a compiler contract in Sections 10 and 19. The contradiction between program guards and compiler guards is gone: compiler-generated guards are required; user guards are optional. Guards target the individual operation, never an early exit before a barrier.
- **RESOLVED (6):** Integer overflow, division by zero, shifts and float contraction follow Section 9.3; index evaluation uses those rules before a separate range check.
- **RESOLVED (7, 8):** Portable Core has relaxed atomics with workgroup/storage scopes implied by address space; visibility comes from defined barriers. Stronger orders and subgroup scope are named capabilities, never silent weakenings.
- **RESOLVED (9):** Capability names (`slang_atomics`, `slang_sync`, `slang_matrix_components`, `atomic_cas_struct`, `atomic_order_strong`, `subgroup_scope`, `f16_matrix`, `f64_matrix`, `texture_storage`, `runtime_array`) and artifact schema version 2 are the metadata contract.

Still open (editorial, tooling, or requiring external validation):

- Newline-sensitive statement termination versus mandatory semicolons for formatter/editor determinism.
- Module/package resolution and whether modules are in 1.0.
- Texture sample types, formats, dimensions and sampler modes for the graphics profile.
- Specialization constants in 1.0.
- Standalone compiler distribution, API and versioning outside RasmAra.
- Cross-target efficiency validation of guarded indexing, and real-device compute conformance for the portable atomics/barriers profile.

A stable 1.0 specification MUST resolve all remaining semantic questions that can change program results or binary layouts. Purely editorial or tooling questions may be deferred.

## 29. References

- [RasmAra repository](https://github.com/mahdirir/RasmAra)
- [Current RasmAra SPEC.md](https://github.com/mahdirir/RasmAra/blob/master/SPEC.md#4-shader-language---rasmshader-rs)
- [RasmAra GOAL.md](https://github.com/mahdirir/RasmAra/blob/master/GOAL.md)
- [RasmAra ROADMAP.md](https://github.com/mahdirir/RasmAra/blob/master/ROADMAP.md)
- [RasmAra USAGE.md](https://github.com/mahdirir/RasmAra/blob/master/USAGE.md)
- [Slang documentation](https://docs.shader-slang.org/en/stable/)
- [Slang reflection guide](https://docs.shader-slang.org/en/stable/external/slang/docs/user-guide/09-reflection.html)
- [WGSL specification](https://www.w3.org/TR/WGSL/)
