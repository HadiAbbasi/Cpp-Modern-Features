<div align="center">

[🇺🇸 English](./reflection.md) | [🇮🇷 فارسی](../../fa/cpp26/reflection.md)

</div>

----

# Static Reflection (`^^` & `std::meta`) in C++26

Formally accepted into the **C++26** Working Draft through **P2996R5** ("Reflection for C++26") alongside **P1240R2** ("Scalable Reflection") and companion proposals, compile-time static reflection introduces **first-class program introspection and code generation** directly to the C++ Abstract Syntax Tree (AST).

Unlike runtime reflection engines found in languages like Java or C# (which incur dynamic metadata bloat, heap allocations, and virtual table indirections), C++26 Reflection is **100% compile-time, type-safe, and zero-runtime-cost**. It replaces decades of fragile macro tricks, external code generators (such as Qt's `moc`), and complex template metaprogramming (SFINAE/tag dispatching) with clean, standard compile-time algorithms evaluated inside `constexpr` functions.

```cpp
#include <experimental/meta>
#include <iostream>
#include <string_view>

struct SensorTelemetry {
    std::uint32_t sensor_id;
    float temperature;
    float pressure;
};

// Generic compile-time struct printer without macro or manual member listing
template <typename T>
void print_fields(const T& obj) {
    constexpr auto ctx = ^^T; // Reflect type representation into an info handle
    
    std::cout << std::meta::identifier_of(ctx) << " {\n";
    
    // Iterate over non-static data members at compile time
    template for (constexpr auto field : std::meta::nonstatic_data_members_of(ctx)) {
        std::cout << "  " << std::meta::identifier_of(field) 
                  << ": " << obj.[:field:] << '\n'; // Splicing access
    }
    
    std::cout << "}\n";
}

int main() {
    SensorTelemetry data{ 101, 36.6f, 1013.25f };
    print_fields(data);
}
```

---

## Table of Contents

1. [Architectural Motivation: Why Static Reflection?](#1-architectural-motivation-why-static-reflection)
2. [Core Primitives & Grammar](#2-core-primitives--grammar)
   - [The Reflection Operator: `^^`](#the-reflection-operator-)
   - [The Meta-Object Handle: `std::meta::info`](#the-meta-object-handle-stdmetainfo)
   - [The Splicer Operator: `[: ... :]`](#the-splicer-operator--)
   - [Compile-Time Expansion: `template for`](#compile-time-expansion-template-for)
3. [The `<experimental/meta>` Metaprogramming API](#3-the-experimentalmeta-metaprogramming-api)
   - [Type & Entity Introspection Functions](#type--entity-introspection-functions)
   - [Member Extraction & Layout Inspection](#member-extraction--layout-inspection)
   - [Enumeration & Name Mapping](#enumeration--name-mapping)
4. [Compile-Time Code Generation & Splice Mechanics](#4-compile-time-code-generation--splice-mechanics)
   - [Splicing as Types: `typename [: ... :]`](#splicing-as-types-typename----)
   - [Splicing as Expressions: `[: ... :]`](#splicing-as-expressions----)
   - [Splicing Member Access: `object.[:field:]`](#splicing-member-access-objectfield)
5. [In-Depth Comparison: Reflection vs. Legacy Metaprogramming](#5-in-depth-comparison-reflection-vs-legacy-metaprogramming)
   - [Reflection vs. Boost.Hana / Boost.Describe](#reflection-vs-boosthana--boostdescribe)
   - [Reflection vs. External Preprocessors (Qt `moc`, Protocol Buffers)](#reflection-vs-external-preprocessors-qt-moc-protocol-buffers)
   - [Reflection vs. SFINAE / C++20 Concepts](#reflection-vs-sfinae--c20-concepts)
6. [Hardware & Low-Latency Systems Applications](#6-hardware--low-latency-systems-applications)
   - [A. Zero-Cost Binary Serialization for Memory-Mapped Registers](#a-zero-cost-binary-serialization-for-memory-mapped-registers)
   - [B. Automated High-Performance Struct-of-Arrays (SoA) Conversion](#b-automated-high-performance-struct-of-arrays-soa-conversion)
7. [Compilation Traps, Compiler Limits, and Invariants](#7-compilation-traps-compiler-limits-and-invariants)
8. [Contributors](#8-contributors)

---

## 1. Architectural Motivation: Why Static Reflection?

Historically, C++ lacked the ability to programmatically answer trivial structural questions about user-defined types:
- *How many members does this `struct` have?*
- *What are the string names of all values in this `enum class`?*
- *Does class `T` contain a member named `process()` with a specific signature?*

To overcome this, systems resorted to three brittle workarounds:
1. **The Preprocessor / X-Macros**: High maintenance burden, illegible compiler errors, broken tooling and auto-completion.
2. **External Pre-compilers (Qt `moc`, Protobuf, Thrift)**: Split builds, secondary IDL languages, complex build dependency graphs.
3. **Template Hackery (SFINAE, `std::tuple`, Boost.PFR)**: Massive compile-time explosion, slow linking, compiler memory exhausts, and fragile structured-binding hacks limited to aggregate types.

```text
+-----------------------------------------------------------------------------------------+
|                              Reflection Evolution in C++                                |
+-----------------------------------------------------------------------------------------+
| C++98 / 03: RTTI (typeid, dynamic_cast) ──> Heavy runtime cost, vtables, no member lists|
| C++11 / 14: constexpr, SFINAE, type_traits ──> Detection idioms, slow compilation       |
| C++20:      Concepts, [[nodiscard]], source_location ──> Constrained templates, no layout|
| C++26:      P2996 Static Reflection (^^, info, [: :]) ──> Full AST queries, zero runtime|
+-----------------------------------------------------------------------------------------+
```

C++26 Static Reflection treats code as compile-time data using ordinary `constexpr` values without generating any runtime overhead.

---

## 2. Core Primitives & Grammar

Static reflection in C++26 is founded on three distinct syntax pillars: **Reflect (`^^`)**, **Hold (`info`)**, and **Splice (`[: :]`)**.

```text
                   Reflect Operator: ^^
            [ Source Entity: int / MyStruct / var ]
                            │
                            │  (Produces an opaque AST token)
                            ▼
                  std::meta::info Handle
                            │
                            │  (Inspected via constexpr functions)
                            ▼
                    Splicer: [: handle :]
             [ Back into Concrete C++ Code / AST ]
```

### The Reflection Operator: `^^`
The prefix unary operator `^^` (referred to as the "reflexpr" operator) reifies a program entity—such as a type, namespace, function, member variable, or enumerator—into a compile-time value.

```cpp
constexpr auto type_meta   = ^^int;
constexpr auto struct_meta = ^^SensorTelemetry;
constexpr auto member_meta = ^^SensorTelemetry::temperature;
```

### The Meta-Object Handle: `std::meta::info`
The type yielded by `^^` is `std::meta::info`. It is a built-in, lightweight scalar value that represents an opaque handle to an AST node inside the compiler:
- It can be stored in `constexpr` variables.
- It can be passed as a function parameter to `constexpr` functions.
- It can be returned from `constexpr` functions.
- It supports equality (`==`, `!=`) comparison.

```cpp
#include <experimental/meta>

constexpr bool is_same_entity(std::meta::info a, std::meta::info b) {
    return a == b;
}
```

### The Splicer Operator: `[: ... :]`
Reflection is bidirectional. While `^^` converts an AST entity into a compile-time `std::meta::info` value, the **splicer operator** `[: expr :]` takes a compile-time `std::meta::info` expression and **injects it back into the program AST as active code**.

```cpp
constexpr std::meta::info chosen_type = ^^double;

// Splicing a type
typename [: chosen_type :] pi = 3.14159; // Resolves to: double pi = 3.14159;

// Splicing an expression
constexpr auto field = ^^SensorTelemetry::temperature;
SensorTelemetry s{ 1, 24.5f, 1000.0f };
s.[:field:] = 26.8f; // Resolves to: s.temperature = 26.8f;
```

### Compile-Time Expansion: `template for`
To iterate over member collections returned by reflection APIs, C++26 introduces compile-time loop unrolling via `template for`:

```cpp
// Instantiates the loop body for every reflected entity in the range
template for (constexpr std::meta::info member : std::meta::nonstatic_data_members_of(^^SensorTelemetry)) {
    // Each iteration executes with a distinct constant expression 'member'
}
```

Unlike a runtime `for` loop, `template for` unrolls entirely at compile time, allowing different types to be accessed in every unrolled block.

---

## 3. The `<experimental/meta>` Metaprogramming API

The standard meta library provides purely `constexpr` functions that accept and return `std::meta::info` and standard containers like `std::vector<std::meta::info>` or `std::string_view`.

### Type & Entity Introspection Functions
```cpp
#include <experimental/meta>

constexpr std::meta::info entity = ^^SensorTelemetry;

// Queries on entities
constexpr std::string_view name = std::meta::identifier_of(entity); // "SensorTelemetry"
constexpr bool is_class         = std::meta::is_class(entity);       // true
constexpr bool is_complete      = std::meta::is_complete_type(entity); // true
constexpr std::size_t size      = std::meta::size_of(entity);        // sizeof(SensorTelemetry)
constexpr std::size_t align     = std::meta::alignment_of(entity);   // alignof(SensorTelemetry)
```

### Member Extraction & Layout Inspection
```cpp
struct PacketHeader {
    std::uint16_t sync;
    std::uint32_t sequence;
    std::uint8_t  flags;
};

constexpr auto members = std::meta::nonstatic_data_members_of(^^PacketHeader);
// members is a constexpr container containing info for sync, sequence, and flags.

constexpr auto first_member = members[0];
constexpr auto field_name = std::meta::identifier_of(first_member); // "sync"
constexpr auto field_type = std::meta::type_of(first_member);       // ^^std::uint16_t
constexpr auto field_off  = std::meta::offset_of(first_member);     // byte offset in struct
```

### Enumeration & Name Mapping
Static reflection cleanly eliminates external tools for converting enum values to strings:

```cpp
enum class MachineState : uint8_t {
    Booting,
    Operational,
    Faulted,
    Offline
};

template <typename E>
    requires std::is_enum_v<E>
constexpr std::string_view enum_to_string(E value) {
    template for (constexpr auto e : std::meta::enumerators_of(^^E)) {
        if (value == [:e:]) {
            return std::meta::identifier_of(e);
        }
    }
    return "<unknown>";
}

static_assert(enum_to_string(MachineState::Operational) == "Operational");
```

---

## 4. Compile-Time Code Generation & Splice Mechanics

### Splicing as Types: `typename [: ... :]`
When an `info` represents a type entity, it can be materialized wherever a type identifier is expected by prefixing the splice with `typename`:

```cpp
template <std::meta::info TypeHandle>
struct AlignedStorage {
    alignas(typename [: TypeHandle :]) std::byte storage[sizeof(typename [: TypeHandle :])];
};

AlignedStorage<^^double> aligned_buf; // Backed by sizeof(double) and alignof(double)
```

### Splicing as Expressions: `[: ... :]`
When an `info` represents a variable, function, or enumerator, the splice operator resolves into an lvalue or rvalue expression:

```cpp
constexpr auto max_fn = ^^std::max<int>;
int result = [: max_fn :](10, 20); // Calls std::max<int>(10, 20)
```

### Splicing Member Access: `object.[:field:]`
When `field` is an `info` referring to a class member, splicing it via member-access syntax accesses that exact member on the object instance:

```cpp
struct Coordinate { int x; int y; };

void reset_coord(Coordinate& c) {
    template for (constexpr auto member : std::meta::nonstatic_data_members_of(^^Coordinate)) {
        c.[:member:] = 0; // Expands to c.x = 0; c.y = 0;
    }
}
```

---

## 5. In-Depth Comparison: Reflection vs. Legacy Metaprogramming

```text
+-----------------------------------------------------------------------------------------+
|                                Metaprogramming Comparison                               |
+-----------------------------------------------------------------------------------------+
| Metric                 | SFINAE / type_traits | Boost.PFR / Hana   | C++26 Reflection    |
+------------------------+----------------------+--------------------+--------------------+
| Language Mechanism     | Template deduction   | Structured binding | Native AST query   |
| Compilation Overhead   | Extremely High       | Very High          | Minimal            |
| Access Private Members | No                   | No                 | Controlled context |
| Member Names as String | Impossible           | Impossible         | Native API         |
| Enum Introspection     | External Macros Only | Macro registration | Fully Native       |
| Non-aggregate Types    | Complex boilerplate  | Unsupported        | Fully Supported    |
| Diagnostics Quality    | Hundreds of errors   | Highly cryptic     | Clean syntax trace |
+------------------------+----------------------+--------------------+--------------------+
```

### Reflection vs. Boost.Hana / Boost.Describe
Libraries like `Boost.Describe` require developers to annotate their classes manually:
```cpp
// Legacy Boost.Describe: Manual, redundant, and error-prone
BOOST_DESCRIBE_STRUCT(Point, (), (x, y, z))
```
C++26 Reflection inspects the unmodified `struct Point { float x, y, z; };` directly without external macros or intrusive instrumentation.

### Reflection vs. External Preprocessors (Qt `moc`, Protocol Buffers)
Qt's `moc` parser reads header files in a separate pre-compilation step to generate metadata tables. With C++26 Reflection, signals, slots, dynamic properties, and JSON serializers can be synthesized **inside standard C++ translation units** during the primary compilation phase, discarding external preprocessor toolchains entirely.

### Reflection vs. SFINAE / C++20 Concepts
C++20 Concepts validate *constraints* ("does type `T` satisfy interface `X`?"). However, Concepts cannot inspect internal fields, iterate members, or synthesize code. Reflection compliments Concepts by allowing constraints based on internal structure:

```cpp
template <typename T>
concept HasSingleIdentifier = requires {
    requires std::meta::nonstatic_data_members_of(^^T).size() == 1;
};
```

---

## 6. Hardware & Low-Latency Systems Applications

### A. Zero-Cost Binary Serialization for Memory-Mapped Registers
In telemetry and high-frequency trading (HFT) feeds, encoding a heterogeneous struct into a raw byte stream must compile down to a tight sequence of memory copies or SIMD stores with zero function calls:

```cpp
#include <experimental/meta>
#include <cstring>
#include <cstdint>
#include <span>

template <typename T>
std::size_t serialize_pod(const T& source, std::span<std::byte> dest) {
    constexpr auto members = std::meta::nonstatic_data_members_of(^^T);
    std::size_t offset = 0;

    template for (constexpr auto field : members) {
        using FieldType = typename [: std::meta::type_of(field) :];
        constexpr std::size_t field_size = sizeof(FieldType);

        if (offset + field_size <= dest.size()) {
            std::memcpy(dest.data() + offset, &source.[:field:], field_size);
            offset += field_size;
        }
    }
    return offset;
}
```

Because the member offsets and types are evaluated at compile time, the optimizer unrolls the loop completely, producing flat vector store instructions.

---

### B. Automated High-Performance Struct-of-Arrays (SoA) Conversion
To maximize SIMD vectorization throughput, performance-critical loops often require transforming an Array-of-Structures (AoS) into a Struct-of-Arrays (SoA). Static reflection automates this transformation generically:

```cpp
#include <experimental/meta>
#include <vector>

template <typename StructT, std::size_t N>
struct StructOfArrays {
    // Reflectively declare an array for each member present in StructT
    template for (constexpr auto member : std::meta::nonstatic_data_members_of(^^StructT)) {
        typename [: std::meta::type_of(member) :] [: std::meta::identifier_of(member) :][N];
    }
};

struct Particle {
    float x, y, z;
    float vx, vy, vz;
};

// Generates an optimal structure containing 6 contiguous float[1024] arrays:
StructOfArrays<Particle, 1024> particle_simd_buffers;
```

---

## 7. Compilation Traps, Compiler Limits, and Invariants

### 1. Incomplete Type Introspection
Reflecting an incomplete type is permitted (yielding an `info` handle), but querying properties that depend on class layout will trigger a hard compiler error:

```cpp
struct ForwardDeclared;

constexpr auto h = ^^ForwardDeclared; // OK: Handle acquired
// constexpr auto sz = std::meta::size_of(h); // COMPILE ERROR: ForwardDeclared is incomplete!
```

### 2. Splice Context Validity
Splicing an entity into an invalid grammatical context is rejected immediately by the parser:
- Splicing an `info` representing a **type** into an **expression context** (without `typename` or appropriate syntax) is invalid.
- Splicing a **member variable** without an associated instance object (`object.[:member:]`) is invalid.

```cpp
struct Demo { int val; };
constexpr auto m = ^^Demo::val;

// Demo d;
// [: m :] = 5; // COMPILE ERROR: Member 'val' requires an object instance expression!
// d.[: m :] = 5; // OK
```

### 3. constexpr Evaluation Memory Limits
Reflecting over enormous classes with thousands of generated fields or recursing deeply in meta-functions can stress compiler `constexpr` evaluation steps. Compilers offer flags to increase these thresholds (e.g., `-fconstexpr-ops-limit` or `-fconstexpr-depth`).

---

## 8. Contributors

| GitHub | LinkedIn | Email | Site | Telegram |
|---|---|---|---|---|
| [Ordikhani](https://github.com/Ordikhani) | | [Ordikhani](mailto:ordikhanifateme@gmail.com) | | [Ordikhani](https://t.me/OrdikhaniFateme) |