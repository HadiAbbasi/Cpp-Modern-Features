<div align="center">

[🇺🇸 English](./modules-improvements.md) | [🇮🇷 فارسی](../../fa/cpp26/modules-improvements.md)

</div>

---

# **Modules and Translation-Unit Improvements in C++26**

## **Introduction**

The Modules system is one of the most significant architectural changes introduced in C++20. Its primary goal is to gradually replace the traditional `Header Files` and `#include` model with a more structured mechanism for publishing and reusing declarations.

Despite the important advantages of Modules, the initial version of this feature had limitations that made practical adoption difficult in large projects, Build systems, and development infrastructure. Some of these problems were related to Module dependency discovery, Preprocessor restrictions, and interactions between Modules and the Global Module.

C++26 introduces a collection of improvements intended to address these issues. Three important proposals in this area are:

- **P3034R1 – Module Declarations Shouldn’t be Macros:** Prevents macros from being used to generate Module and Partition names.
- **P3868R1 – Allow&#x20;**`#line`**&#x20;before module declarations:** Allows `#line` directives before Module Declarations to improve compatibility with Preprocessing and Build tools.
- **P3618R0 – Allow attaching main to the global module:** Enables the `main` function to be explicitly attached to the Global Module even when it is defined in a Module Unit.

These changes are not merely syntactic improvements. They affect Build System design, project file organization, dependency management, testing infrastructure, and compatibility with existing code.

An important point is that these proposals do not introduce new capabilities intended to completely replace the Header system. Their focus is on improving the existing Modules model and making it easier to implement and use.

## **The Role of Modules in C++ Architecture**

### **Understanding Translation Units**

In C++, a compiler typically transforms source code into a `Translation Unit` after performing the Preprocessing phase.

In the traditional model, Header files are included in other files using the `#include` directive. As a result, the contents of a Header file are processed again in every Translation Unit that includes it.

For example:

```cpp
// math.hpp

#pragma once

int add(int a, int b);
```

```cpp
// main.cpp

#include "math.hpp"

int main() {
    return add(10, 20);
}
```

Despite its simplicity, this model has several problems:

- Repeated processing of Headers across multiple Translation Units.
- Strong dependencies on Include Order.
- Unintended propagation of Macros.
- Increased Preprocessing time.
- Difficult management of indirect dependencies.
- No explicit boundary between the public Interface and implementation details.

### **Introducing Module Units**

The Modules feature introduced in C++20 allows developers to define a Module with a specific name.

For example:

```cpp
// math.cppm

export module math;

export int add(int a, int b) {
    return a + b;
}
```

And its usage:

```cpp
// main.cpp

import math;

int main() {
    return add(10, 20);
}
```

In this model, instead of directly including file contents, consumers Import the Module.

The compiler manages the information required to use a Module through a format called a `Compiled Module Interface` or an equivalent implementation-specific mechanism.

Unlike ordinary source files, these interface artifacts are generally not written directly by developers, and their formats are not portable across different compilers.

### **Types of Module Units**

The Modules model includes several types of Translation Units. Understanding their differences is essential for understanding the C++26 improvements discussed in this document.

| Type                          | Purpose                                                       |
| ----------------------------- | ------------------------------------------------------------- |
| Primary Module Interface Unit | Defines the main Interface of a Module                        |
| Module Interface Partition    | Defines part of an Interface that can be exported             |
| Module Implementation Unit    | Implements the internal details of a Module                   |
| Module Partition              | A part of a Named Module identified by a Partition Identifier |

For example, a Module can be organized as follows:

```cpp
// math.cppm

export module math;

export int add(int a, int b);
```

```cpp
// math-impl.cpp

module math;

int add(int a, int b) {
    return a + b;
}
```

In this example, the first file is the primary Interface, while the second is an Implementation Unit belonging to the same Module.

Note that `module math;` does not define a new, independent Module. Instead, it attaches the file to the existing `math` Module.

### **Understanding the Global Module and Named Modules**

In C++20, the distinction between the Global Module and Named Modules is particularly important.

The **Global Module** is where ordinary declarations that are not attached to any Named Module reside.

In contrast, a **Named Module** is a named unit whose declarations are managed by the Module System.

For example:

```cpp
module;

#include <string>
#include <vector>

export module data;

export class Data {
public:
    std::string name;
    std::vector<int> values;
};
```

In this structure:

- `module;` begins the Global Module Fragment.
- Headers are processed inside the Global Module Fragment.
- `export module data;` begins the Named Module.
- The `Data` class is attached to the Named Module and is part of its public Interface because it is exported.

This distinction is important for the improvements discussed in this document, particularly when working with Header Units and `extern "C++"`.

## **Module Declaration Improvements**

### **Introducing P3034R1 and Disallowing Macros in Module Names**

Module Declarations Shouldn’t be Macros · March 2024

The proposal [P3034R1](https://wg21.link/P3034R1?utm_source=chatgpt.com) is an important improvement related to Module Dependency Discovery.

#### **The Problem with Using Macros in Module Declarations**

In the initial Modules design, it was possible to use a Macro to generate a Module name.

For example:

```cpp
// version.h

#define VERSION libv5
```

```cpp
// library.cppm

module;

#include "version.h"

export module VERSION;

export void process();
```

In this example, the Module name is determined through the `VERSION` Macro.

This behavior was valid from the Preprocessor's perspective, but it created a fundamental problem for Build Systems.

#### **Why Are Macros in Module Names a Problem?**

Suppose a project contains hundreds of Translation Units, each importing several Modules.

For successful compilation, the Build System must know:

- Which file defines each Module.
- Which files depend on one another.
- Which Modules must be compiled before others.
- Which compilation outputs must be regenerated when a file changes.

For example, when encountering the following directive:

```cpp
import creature;
```

The Build System must locate the file containing the following declaration:

```cpp
export module creature;
```

If Module names can be changed through Macros, the Build System cannot determine the actual Module name simply by examining the source text.

To discover the actual name, it may need to:

1. Process Preprocessor directives.
2. Examine included Headers.
3. Evaluate `#if` and `#ifdef` conditions.
4. Consider Macros defined through the Command Line.
5. Obtain Compiler settings to reproduce the Preprocessing result.

This process must happen before the complete Dependency Graph can be resolved.

As a result, even when the Compiler can perform compilation in parallel, Module discovery can become a bottleneck.

#### **The Main Change Introduced by P3034R1**

This proposal restricts the use of `object-like` Macros in Module Declarations.

More specifically, no Identifier forming a Module Name or Module Partition name may be defined as an `object-like macro` at the relevant point.

Therefore, the previous example is no longer valid:

```cpp
#define VERSION libv5

export module VERSION;
```

However, writing the Module name directly remains valid:

```cpp
export module libv5;
```

Partition names must also be written directly:

```cpp
export module graphics;
```

```cpp
module graphics:renderer;
```

```cpp
export module graphics:core;
```

In these examples, the Module and Partition names are specified without Macros.

#### **The Exact Scope of the Macro Restriction**

An important point is that P3034R1 does not generally prohibit Macros throughout the Module System.

The restriction specifically concerns the structure of Module Declarations.

Consider the following example:

```cpp
#define MODULE_NAME graphics
#define HEADER_NAME "config.hpp"

module;

#include HEADER_NAME

export module graphics;

#define DEFAULT_WIDTH 1280

export int default_width() {
    return DEFAULT_WIDTH;
}
```

This structure does not violate the restriction on Module names because:

- The Module name is written directly.
- The Header name is provided through a Macro in `#include`.
- The Macro defining a constant value is used elsewhere in the code.

In contrast, the following Macro cannot be used to generate a Module name:

```cpp
#define MODULE_NAME graphics

export module MODULE_NAME;
```

P3034R1 also provides exceptions for the following cases:

- Macros in `import declaration`.
- Macros in Attributes following a Module Declaration.

For example:

```cpp
#define MODULE_TO_IMPORT graphics
#define MODULE_ATTRIBUTE [[deprecated]]

export module graphics MODULE_ATTRIBUTE;

import MODULE_TO_IMPORT;
```

In this example, the Import and Attribute Macros do not conflict with the P3034R1 restriction.

However, these exceptions do not remove other syntactic or semantic requirements associated with Import declarations and Attributes.

#### **Important Notes About Object-Like and Function-Like Macros**

The P3034R1 restriction specifically refers to `object-like macro`.

Therefore, this change should not be interpreted as a general prohibition of every Macro throughout the entire Module Declaration.

For example:

```cpp
#define MODULE_NAME graphics
#define MAKE_MODULE(x) x

export module MODULE_NAME;
```

The definition of `MODULE_NAME` makes the Module Declaration invalid, even though another Macro named `MAKE_MODULE` is also defined.

The important criterion is not simply whether Macro Expansion produces a valid final name. The definition status of the Identifiers forming the Module name matters.

#### **Benefits of P3034R1 for Build Systems**

The most important benefit of this proposal is simpler `Module Discovery`.

**Previous model: Module name discovery**

Source File

Preprocessing and Header inspection

Macro Expansion and Module name discovery

Dependency Graph construction

**Simplified model with P3034R1**

Source File

Module Declaration inspection

Dependency Graph construction

This change allows Build Systems to identify Module and Partition names using a relatively simpler Parser, without requiring full Preprocessor execution for this particular step.

However, this does not eliminate Preprocessing from the Build process. Dependencies resulting from Headers, Macros, and compilation settings must still be managed at the appropriate stages.

#### **Impact on Incremental Builds and Build Caches**

In Incremental Build systems, the goal is to recompile only the parts of a project affected by changes.

In Cache-based systems, all inputs affecting compilation outputs must also be identified correctly.

If Module discovery requires extensive Preprocessing, the time needed to identify Dependencies increases.

This matters even when a compilation output already exists in the Cache, because the Build System must first be able to calculate Dependencies and Cache keys correctly.

With P3034R1, Module name discovery can be performed more independently and efficiently.

#### **Impact on Source Code Design**

For new projects, it is preferable to write Module names directly and keep them stable in Source Code.

Instead of changing Module names through Macros, use approaches such as:

- Selecting appropriate Source Files through Build Configuration.
- Using separate Modules for different Interface versions.
- Using Conditional Compilation for internal sections that do not violate Module Declaration restrictions.
- Managing Platform-specific differences in Implementation Units.

For example, instead of generating Module names through Macros:

```cpp
export module library_v1;
```

or:

```cpp
export module library_v2;
```

the Build System can select the appropriate file.

#### **Limitations and Migration Considerations**

This proposal introduces a source-incompatible change for some existing C++20 and C++23 code.

If a project uses Macros to generate Module or Partition names, its Source Code must be updated.

Recommended migration steps include:

- Keep Module names stable.
- Remove Macros used for Module names.
- Separate dependencies on Header-defined Macros from Module Declarations.
- Delegate Module discovery to Build tools.

### **Understanding P3868R1 and Allowing&#x20;**`#line`**&#x20;Before Module Declarations**

Allow #line before module declarations · October 2025

The proposal [P3868R1](https://wg21.link/P3868R1?utm_source=chatgpt.com) addresses a practical problem involving the interaction between Modules and Preprocessing tools.

At first glance, this change may seem small, but it is important for Build Systems, Compiler Caches, and Distributed Compilation.

#### **The Role of the #line Directive**

`#line` is an old Preprocessor feature in C++.

It changes the logical line number and file name used by the Compiler when generating diagnostics.

For example:

```cpp
#line 100 "generated.cpp"

int calculate() {
    return unknown_function();
}
```

In this example, the Compiler can use the name `generated.cpp` and the line numbers corresponding to the `#line` settings when reporting an error.

This feature is useful in:

- Code Generators.
- Standalone Preprocessors.
- Source Code generation tools.
- Distributed Compilation systems.
- Compilation Cache and input-reproduction tools.

#### **The Initial Modules Restriction**

In the original Modules design, restrictions were introduced concerning Preprocessor directives before Module Declarations to prevent ambiguity during Module Declaration discovery.

These restrictions are related to P1857R3 and the topic of `Modules Dependency Discovery`.

One consequence was that `#line` directives were also restricted from appearing in certain initial positions in a file.

For example:

```cpp
#line 1 "A.cppm"

export module a;
```

This structure was incompatible with the previous restriction.

#### **Problems for Build Tools**

Some Build tools and Compilation systems first Preprocess a Source File and then pass the Preprocessed output to the Compiler again.

In such situations, Preprocessor output typically contains `#line` directives or Compiler-specific Line Markers.

For example, a tool may generate output similar to the following:

```cpp
#line 1 "library.cppm"

export module library;
```

If the standard does not permit `#line` before a Module Declaration, the Compiler cannot process this output as a valid Module input.

This is particularly important for tools such as:

- [build2](https://build2.org/?utm_source=chatgpt.com) for Build management.
- [ccache](https://ccache.dev/?utm_source=chatgpt.com) for caching compilation results.
- [distcc](https://www.distcc.org/?utm_source=chatgpt.com) for Distributed Compilation.

#### **The Solution Introduced by P3868R1**

P3868R1 specifies that `#line` directives must be allowed to appear on any line of a Module File.

As a result, the following example becomes valid:

```cpp
#line 1 "library.cppm"

export module library;

export int get_value() {
    return 42;
}
```

This capability is not limited to the beginning of the file. The updated Preprocessing rules also permit Line Directives in other parts of a Module File.

#### **Changes to the Preprocessing Grammar**

The proposal modifies the Grammar for `module-file`.

In the proposed structure, optional Line Directives can appear before the optional Global Module Fragment:

```plaintext
module-file:
    line-directives? pp-global-module-fragment?
    pp-module group? pp-private-module-fragment?
```

Additionally, `line-directive` is introduced as an explicitly recognized structure in the Preprocessor Grammar.

The purpose of this change is to exempt `#line` from the general restrictions applicable to other Control Lines.

An important point is that P3868R1 does not introduce a general permission to place every Preprocessor directive before a Module Declaration. Its scope is specifically Line Directives.

#### **Practical Example: Code Generation**

Suppose a code-generation tool produces a Module Interface.

```cpp
// Generated source

#line 1 "generated/network.cppm"

export module network;

export namespace network {

    int connect();
}
```

In this structure, the code-generation tool can preserve the logical file and line information.

This is particularly useful when:

- Source Code is generated from Templates.
- The final code is transformed by other tools.
- Compiler errors must refer to the original logical source file.
- Preprocessor output is passed directly into the compilation stage.

#### **Differences Between P3868R1 and P3034R1**

These two proposals address different aspects of Dependency Discovery.

| Feature             | P3034R1                                              | P3868R1                                  |
| ------------------- | ---------------------------------------------------- | ---------------------------------------- |
| Subject             | Macro restrictions in Module names                   | `#line` directives                       |
| Goal                | Simplify Module Discovery                            | Improve Preprocessing compatibility      |
| Build System impact | Reduce Preprocessing requirements for name discovery | Prevent rejection of Preprocessed output |
| Source Code impact  | May invalidate existing code                         | Makes more source structures valid       |
| Primary use case    | Build Graphs and Caches                              | Code Generation and Build Pipelines      |

In practice, P3034R1 helps tools identify Modules more easily, while P3868R1 prevents the output of ordinary Preprocessing tools from becoming invalid merely because it contains Line Markers.

### **Understanding P3618R0 and Attaching main to the Global Module**

Allow attaching main to the global module · February 2025

The proposal [P3618R0](https://wg21.link/P3618R0?utm_source=chatgpt.com) is an important improvement involving the relationship between Named Modules and the Global Module.

It addresses a practical requirement in testing and accessing internal Module implementation details.

#### **Restrictions on the main Function in Earlier Versions**

In C++, `main` is the entry point of program execution.

Under the Modules model, `main` must belong to the Global Module, and placing it in a Named Module was subject to restrictions.

For example, the following code was invalid under the previous model:

```cpp
export module math;

int main() {
    return 0;
}
```

The importance of this restriction becomes clear when we want to test the internal implementation of a Module from within the same Translation Unit.

#### **The Problem of Unit Testing Named Modules**

Suppose a Module contains functions that are not exported:

```cpp
// math.cppm

export module math;

export int add(int a, int b);

int internal_calculation(int value) {
    return value * 2;
}

int add(int a, int b) {
    return internal_calculation(a) +
           internal_calculation(b);
}
```

The `internal_calculation` function is not part of the public Interface.

Therefore, an ordinary Translation Unit that imports the Module cannot directly access it.

To test this function, the test must be placed in the context of the same Named Module.

However, under the previous model, defining `main` in such a Translation Unit was not permitted.

This forced developers to use alternative approaches for testing internal Module functions.

For example:

- Moving tests into separate files and temporarily exporting internal APIs.
- Creating additional Test Hooks.
- Using Frameworks that require special designs for internal testing.
- Introducing more complicated testing structures.

#### **The Solution Introduced by P3618R0**

P3618R0 enables the use of `extern "C++"` to attach the `main` function to the Global Module.

For example:

```cpp
// math-test.cpp

module math;

extern "C++" int main() {
    return internal_calculation(21) == 42 ? 0 : 1;
}
```

In this example:

- The file is a Module Implementation Unit belonging to `math`.
- The `internal_calculation` function is attached to the Named Module.
- The `main` function is attached to the Global Module through `extern "C++"`.
- The `main` function can access the Module's internal declarations because it is defined in the same Module context.

This feature makes it possible to define a Test Entry Point within the same Module without exporting internal implementation details through the public Interface.

#### **The Role of extern "C++" in the Module System**

To understand this change, it is necessary to distinguish between Language Linkage and Module Attachment.

In C++23, the `extern "C++"` mechanism can be used in the Modules system to attach a declaration to the Global Module.

For example:

```cpp
export module library;

void internal_function();

extern "C++" void global_function();
```

In this structure:

- `internal_function` is attached to the Named Module.
- `global_function` is attached to the Global Module.

An important point is that `extern "C++"` in this context does more than specify ABI or symbol naming. It also affects Module Attachment.

P3618R0 makes this existing mechanism available for `main`.

#### **Why P3618R0 Instead of Implicitly Attaching main to the Global Module?**

Before this proposal, another approach had been discussed in P3422R1.

That proposal suggested implicitly attaching `main` to the Global Module when it was defined in a Named Module.

P3618R0 takes a different approach:

- Attachment to the Global Module must be explicit.
- An existing language mechanism is reused.
- No new implicit special behavior is introduced for `main`.
- The possibility of future development around Modular Main is preserved.

Therefore, this proposal does not introduce Modular Main.

**Modular Main** is a different concept in which each Module might have its own entry point. P3618R0 does not introduce such functionality.

#### **Restrictions on main Still Apply**

This proposal only makes it possible to use `C++` Language Linkage for `main`.

The fundamental restrictions on the `main` function remain unchanged.

For example, the following is still invalid:

```cpp
export module application;

extern "C++" inline int main() {
    return 0;
}
```

This is because `main` cannot be `inline`.

Similarly, defining `main` as `static`, `constexpr`, or `consteval` remains prohibited.

Additionally, `main` cannot be defined with a Language Linkage other than `C++`.

#### **Practical Use: Testing Internal Module Implementations**

The following example demonstrates an appropriate use case:

```cpp
// database.cppm

export module database;

namespace database::detail {

    int normalize_id(int id) {
        return id < 0 ? -id : id;
    }

}

export int process_id(int id) {
    return database::detail::normalize_id(id);
}
```

```cpp
// database-test.cpp

module database;

extern "C++" int main() {
    using database::detail::normalize_id;

    if (normalize_id(-10) != 10) {
        return 1;
    }

    if (normalize_id(20) != 20) {
        return 2;
    }

    return 0;
}
```

With this design:

- The public Interface exports only `process_id`.
- Internal implementation details remain within the Named Module.
- The test file is attached to the same Named Module.
- The program entry point is attached to the Global Module.

This approach is useful for small tests, low-level tests, and certain specialized Test Harnesses.

However, for large projects, using testing Frameworks and separating the Test Runner from the implementation is generally a better choice.

## **Preprocessor Boundaries Around Module Declarations**

### **Restrictions on Preprocessor Directives Before Module Declarations**

One of the most important differences between Modules and the traditional Header model is the set of restrictions on the initial structure of a Module File.

In an ordinary Translation Unit, Preprocessor directives can generally appear in almost any part of the file.

However, in a Module Unit, the placement of the Module Declaration is particularly important.

For example:

```cpp
#define BUILD_VERSION 2

export module application;

export int version() {
    return BUILD_VERSION;
}
```

In this structure, the Macro is defined after the Module Declaration and does not cause a problem.

However, when using Headers that must belong to the Global Module, the Global Module Fragment is generally required:

```cpp
module;

#include <string>
#include <vector>

export module application;

export class Application {
public:
    std::string name;
    std::vector<int> values;
};
```

In this example, `module;` begins the Global Module Fragment.

The `#include` directives are processed in this section, and the resulting declarations belong to the Global Module.

### **Understanding the Global Module Fragment**

The Global Module Fragment is an optional section at the beginning of a Module Unit that allows traditional Headers to be used.

Its general structure is:

```cpp
module;

#include <header_one>
#include <header_two>

export module my_module;

// Module purview starts here
```

This section is designed for situations where a Module needs to use existing Headers without attaching their declarations to the Named Module.

Note that the Global Module Fragment is not itself a Named Module.

Its presence also does not mean that declarations from the included Headers are exported.

### **Understanding Module Purview**

After the Module Declaration, the file enters a section called `Module Purview`.

For example:

```cpp
module;

#include <vector>

export module storage;

export class Storage {
public:
    std::vector<int> values;
};
```

In this example, the code following `export module storage;` belongs to the Module Purview.

This section contains declarations and permitted Module-related directives.

The primary distinction between the Global Module Fragment and Module Purview concerns Module Attachment and the management of declarations.

| Feature           | Global Module Fragment                    | Module Purview                            |
| ----------------- | ----------------------------------------- | ----------------------------------------- |
| Location          | Before the Module Declaration             | After the Module Declaration              |
| Purpose           | Compatibility with legacy Headers         | Defining the Interface and Implementation |
| Module Attachment | Global Module                             | Named Module                              |
| Use of `#include` | Permitted                                 | Subject to Modules-related restrictions   |
| Export            | Not directly part of the public Interface | Declarations can be exported              |

### **Preprocessing Boundaries and Their Importance**

One of the goals of the Modules design is to allow Compilers and Build Systems to identify Module structures without requiring full processing of all Headers.

This is particularly important in projects containing many Modules.

In the traditional model, `#include` can introduce substantial amounts of content into a Translation Unit and define numerous Macros.

If a Module Declaration is affected by these Macros, identifying the Module structure becomes dependent on Preprocessing.

P3034R1 removes this dependency for Module names and Partition names.

Meanwhile, P3868R1 allows Preprocessing tools to preserve the Line Markers they need in their output.

Together, these changes establish a clearer boundary between discovering Module structures and performing complete Preprocessor execution.

### **Differences Between Macros in Module Declarations and Import Declarations**

It is important to distinguish between the following two concepts:

```cpp
#define MODULE_NAME graphics

export module MODULE_NAME;
```

```cpp
#define MODULE_NAME graphics

import MODULE_NAME;
```

The first example conflicts with the P3034R1 restriction because the Module name is generated using an `object-like macro`.

The second example remains within the permitted scope because P3034R1 does not prohibit Macros in Import Declarations.

This distinction is important for developers who use Configuration Macros extensively in large projects.

However, extensive use of Macros to manage Imports can also reduce Source Code readability and analyzability.

## **Impact on Build Systems and Project Organization**

### **Changes to Module Dependency Discovery**

In projects based on Modules, the Build System must identify dependencies between Translation Units before compiling certain Translation Units.

For example:

```cpp
// math.cppm

export module math;

export int add(int a, int b);
```

```cpp
// graphics.cppm

export module graphics;

import math;

export int calculate();
```

```cpp
// main.cpp

import graphics;

int main() {
    return 0;
}
```

In this structure, the dependency relationship is:

**math.cppm**

Module: math

Dependency

**graphics.cppm**

Module: graphics

Dependency

**main.cpp**

Executable Translation Unit

The Build System must prepare `math` first, then compile `graphics`, and finally build the consuming Translation Unit.

This differs from the traditional Header model, where dependencies can generally be followed through Includes while compiling each Translation Unit.

### **The Role of P3034R1 in Dependency Graph Construction**

By removing Macros from Module names, the Build System can identify Module Declarations more easily.

For example:

```cpp
export module graphics;
```

The Module name is explicitly available without Macro Expansion.

This allows Build tools to implement an independent Module Discovery phase.

Such a phase can extract the list of Modules and their direct dependencies before parallel compilation begins.

### **The Role of P3868R1 in the Compilation Pipeline**

In a real-world Pipeline, Source Code may pass through several stages:

**Source Generator**

**Preprocessor**

**Generated Source + Line Directives**

**Compiler**

**Module Artifacts**

In such a Pipeline, the presence of `#line` at the beginning of a file is natural.

P3868R1 ensures that these outputs do not conflict with Module Declaration placement restrictions.

### **Recommended File Organization for Module-Based Projects**

For large projects, it is preferable to separate Interfaces and Implementations logically.

For example:

```plaintext
project/
├── modules/
│   ├── math.cppm
│   ├── math-impl.cpp
│   ├── graphics.cppm
│   └── graphics-impl.cpp
├── tests/
│   ├── math-test.cpp
│   └── graphics-test.cpp
└── src/
    └── main.cpp
```

In this structure:

- `.cppm` files are commonly used for Module Interfaces.
- `.cpp` files can be used as Implementation Units.
- Test files can be attached to their corresponding Modules when they need access to internal entities.
- The main executable file can remain independent of implementation details.

Note that extensions such as `.cppm` and `.ixx` are common conventions used by Compilers and Build Systems. The C++ standard does not mandate a specific file extension for Module Files.

### **Build Configuration Considerations**

In real-world projects, simply having Module Source Files is not sufficient for a successful Build.

The following aspects must be managed:

- Compilation order of Module Interfaces.
- Generation and discovery of Compiled Module Interfaces.
- Transfer of Module Artifact paths between Targets.
- Management of indirect Dependencies.
- Prevention of simultaneous use of incompatible Artifacts.
- Cleanup of outdated Artifacts after Compiler or Configuration changes.

It is also important to remember that Compiled Module Interface formats are generally Compiler-specific.

Therefore, an Artifact produced by one Compiler should not be transferred directly to another Compiler without an explicit compatibility guarantee.

## **Compatibility with Existing Modules and Header Units**

### **Compatibility with Existing Module Interface Units**

The proposals discussed here do not change the fundamental structure of Module Interface Units.

For example:

```cpp
export module networking;

export class Connection {
public:
    void connect();
};
```

This remains the standard pattern for defining the Interface of a Named Module.

If the Module name is written directly, P3034R1 does not affect it.

However, if the Module name is generated through an `object-like macro`, it must be updated.

### **Compatibility with Module Implementation Units**

Implementation Units can still use their conventional structure:

```cpp
// networking.cpp

module networking;

void Connection::connect() {
    // Implementation
}
```

In this structure, the Module Declaration directly specifies the Module name.

Therefore, no architectural change is required.

### **Compatibility with Module Partitions**

Module Partitions allow a Named Module to be divided into smaller components.

For example:

```cpp
// database-core.cppm

export module database:core;

export class DatabaseCore {
public:
    void initialize();
};
```

```cpp
// database.cppm

export module database;

export import :core;
```

In this structure, `database:core` is a Partition of the primary `database` Module.

The P3034R1 restriction also applies to Partition names.

Therefore, the name `core` must not be generated through an `object-like macro`.

An important point is that a Partition cannot be imported independently of its primary Named Module.

### **Interaction with the Global Module Fragment**

One of the most important uses of the Global Module Fragment is integrating legacy Headers into new Modules.

For example:

```cpp
module;

#include <string>
#include <memory>

export module user;

export class User {
public:
    std::string name;
    std::unique_ptr<int> data;
};
```

In this example, the Headers are included in the Global Module Fragment.

Therefore, their declarations are attached to the Global Module rather than the Named Module `user`.

This feature is important for gradually migrating existing projects.

### **Interaction with Header Units**

Header Units are a Modules feature introduced in C++20 that allows traditional Headers to be imported.

For example:

```cpp
import <vector>;

int main() {
    std::vector<int> values{1, 2, 3};
}
```

A Header Unit is different from a Named Module.

With a Named Module, developers explicitly define the Interface and its Export boundaries.

A Header Unit, on the other hand, uses an existing Header to produce an importable unit.

The following table illustrates the differences:

| Feature           | Named Module                                                   | Header Unit                                              |
| ----------------- | -------------------------------------------------------------- | -------------------------------------------------------- |
| Source            | Module Interface                                               | Header File                                              |
| Export definition | Explicit and Module-based                                      | Depends on Header structure                              |
| Macros            | Not automatically published through ordinary Module Interfaces | Header Unit Macros can be made available to the importer |
| Structure         | Has a Module name                                              | Based on a Header                                        |
| Purpose           | Designing new architectures                                    | Reusing existing Headers                                 |

### **Differences Between Header Units and the Global Module Fragment**

These two mechanisms should not be confused.

In a Global Module Fragment:

```cpp
module;

#include <vector>

export module collections;
```

The Header is included through traditional Preprocessing, and its declarations are attached to the Global Module.

With a Header Unit:

```cpp
import <vector>;
```

The Header is used as an importable unit.

This distinction affects Macro Visibility and Module Attachment.

### **Important Notes About Macros**

In a Global Module Fragment, Macros defined by included Headers can remain available for use in subsequent parts of the same Translation Unit.

Header Units behave differently, and their Macros can also become available in the importer's Preprocessor environment.

Therefore, developers should not assume that importing a Header Unit has exactly the same Macro behavior as importing a Named Module.

### **Using extern "C++" When Interacting with Headers**

In some situations, declarations from a legacy library must remain attached to the Global Module even when they are placed inside a Module Unit.

For example:

```cpp
export module compatibility;

extern "C++" {
    void legacy_function();
}
```

This approach can be useful for preserving Module Attachment and compatibility with existing code.

However, `extern "C++"` is not a general replacement for the Global Module Fragment or Header Units.

Each of these mechanisms serves a different purpose.

## **Migrating Existing Projects to C++26 Improvements**

### **Identifying Incompatible Code**

The first migration step is to inspect existing Module Declarations.

For example, the following patterns should be reviewed:

```cpp
#define MODULE_NAME core

export module MODULE_NAME;
```

```cpp
#define PARTITION_NAME implementation

module library:PARTITION_NAME;
```

These structures are incompatible with the P3034R1 restriction.

In contrast, the following structures do not violate this restriction:

```cpp
export module core;
```

```cpp
module library:implementation;
```

### **Replacing Module Name Macros**

The best approach is to define Module names directly in Source Files.

If a project uses different Module names for different Platforms, selecting the appropriate file should be delegated to the Build Configuration.

For example:

```plaintext
modules/
├── platform_windows.cppm
├── platform_linux.cppm
└── platform_generic.cppm
```

With this model, each file can have an explicit and stable Module name, and the Build System selects the appropriate file.

### **Reviewing Preprocessor Output**

If a project uses standalone Preprocessing tools, their output must be compatible with the Modules System.

In particular, the presence of `#line` at the beginning of a file should not be treated as a structural error, provided that the Compiler supports the relevant proposal.

### **Updating Test Harnesses**

If a project's internal tests are placed inside a Named Module, P3618R0 can be used to define a `main` function.

For example:

```cpp
module core;

extern "C++" int main() {
    return internal_test() ? 0 : 1;
}
```

This approach does not require exporting internal functions.

However, the test file must be included only in the corresponding test Target and must not accidentally become part of the main library Build.

### **Managing Compiler Versions**

When migrating to C++26, simply enabling the new language standard option is not sufficient.

Support for Modules and their related improvements may differ between Compiler versions.

A Compiler may support P3034R1 while still lacking complete support for P3868R1 or P3618R0.

Therefore, each capability should be checked and tested independently.

## **Compiler Support Status**

### **Evaluating Implementation Status**

Support for Modules has been developed gradually across different Compilers.

An important point is that support for C++20 Modules does not necessarily imply support for all subsequent improvements.

Three levels of support should be distinguished:

- Support for the original Modules feature in C++20.
- Support for improvements related to Module Dependency Discovery.
- Support for specific C++26 improvements.

### **Status of Major Compilers**

| Compiler    | Important Considerations                                                             |
| ----------- | ------------------------------------------------------------------------------------ |
| GCC         | Supports parts of Modules, with continued development of C++26 capabilities          |
| Clang       | Gradually implementing Modules improvements and C++26 features                       |
| MSVC        | Supports Modules through its own tooling and continues to develop newer capabilities |
| Apple Clang | Support depends on the specific version and corresponding LLVM changes               |

The following resources are useful for checking implementation status:

- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com) for checking standard feature support.
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com) for checking GCC support.
- [MSVC Language Conformance](https://learn.microsoft.com/en-us/cpp/overview/visual-cpp-language-conformance?utm_source=chatgpt.com) for checking MSVC implementation status.
- [Compiler Support on cppreference](https://cppreference.com/w/cpp/compiler_support?utm_source=chatgpt.com) for a general comparison of Compilers.

### **Important Notes About Feature Testing**

To verify actual support, it is preferable to test each feature independently.

For example, testing P3034R1:

```cpp
#define MODULE_NAME test_module

export module MODULE_NAME;
```

This structure is expected to be rejected by an implementation of the P3034R1 restriction.

Testing P3868R1:

```cpp
#line 1 "test.cppm"

export module test_module;
```

This structure is expected to be accepted by an implementation supporting P3868R1.

Testing P3618R0:

```cpp
export module test_module;

int internal_function() {
    return 42;
}

extern "C++" int main() {
    return internal_function() == 42 ? 0 : 1;
}
```

In an environment implementing P3618R0, this example should allow `main` to be defined in a Module Unit.

An important point is that complete evaluation should verify not only Syntax acceptance, but also Module Attachment behavior and actual program execution.

### **Choosing a Compiler for C++26 Projects**

For professional projects, required capabilities should be explicitly specified in the Build Configuration.

For example, simply selecting the C++26 language standard or an option such as `-std=c++2c` does not guarantee that all new Modules capabilities have been implemented in the Compiler version being used.

The following aspects should also be considered:

- Exact Compiler version.
- Implementation status of each WG21 Paper.
- Compiler compatibility with the Build System.
- Support for Module Mapper functionality.
- Management of Compiled Module Interfaces.
- Compiler behavior with Preprocessed input.
- Compatibility with Cache and Distributed Compilation tools.

## **Common Mistakes and Design Considerations**

### **Using Macros for Module Names**

A common mistake is assuming that because the Preprocessor can expand a Macro into a valid name, using that Macro in a Module Declaration must also be valid.

Under P3034R1, producing a valid result through Macro Expansion is not sufficient.

Module and Partition names must satisfy the new restrictions.

### **Misinterpreting P3868R1**

Allowing `#line` before a Module Declaration does not mean that every Preprocessor directive is allowed in that position.

This proposal only targets Line Directives.

Therefore, it should not be interpreted as permission to place `#include`, `#define`, or other Control Lines at the beginning of a file without following the Global Module Fragment rules.

### **Misusing extern "C++"**

It is important to understand that `extern "C++"` for `main` does not mean changing the ABI or introducing a new Modular Entry Point.

The purpose of P3618R0 is to explicitly attach `main` to the Global Module.

This capability also does not provide unrestricted access to the internal entities of a Module from every Translation Unit in the project.

Access to internal details still depends on Module Attachment rules and declaration visibility.

### **Confusing Named Modules with Header Units**

Named Modules and Header Units are two different mechanisms for code reuse.

A Header Unit should not be assumed to provide all the architectural benefits of a Named Module.

In particular, projects that rely heavily on Macros must carefully consider the differences in behavior between these mechanisms.

### **Assuming Complete Artifact Compatibility**

Compiled Module Interface files are generally tied to a specific Compiler and Configuration.

Therefore, directly transferring Module Artifacts between different Compiler versions or incompatible environments can cause errors.

It is preferable to store Module Artifacts in separate Build Directories that account for the Compiler, language standard version, and Configuration.

## **Final Comparison of the Three Proposals**

The three proposals discussed in this document address different problems in the Modules architecture.

| Feature              | P3034R1                                                    | P3868R1                               | P3618R0                                          |
| -------------------- | ---------------------------------------------------------- | ------------------------------------- | ------------------------------------------------ |
| Primary subject      | Module Declaration                                         | Preprocessor                          | Module Attachment                                |
| Key change           | Disallows object-like Macros in Module and Partition names | Allows `#line` in Module Files        | Explicitly attaches `main` to the Global Module  |
| Main goal            | Simplify Module Discovery                                  | Improve Preprocessing compatibility   | Facilitate internal Module testing               |
| Build System impact  | Improve dependency discovery                               | Improve Pipeline compatibility        | Simplify Test Targets                            |
| Source compatibility | Yes, for Macro-based code                                  | Primarily a compatibility improvement | Converts previously invalid code into valid code |

## **Practical Recommendations for Developers**

To use these improvements effectively, several architectural principles are recommended.

### **Designing Stable Module Names**

Write Module names directly in Source Code and delegate the selection of different versions to the Build Configuration.

### **Separating Interfaces and Implementations**

Keep public Interfaces as small as possible and place internal implementation details in Implementation Units.

### **Using the Global Module Fragment Deliberately**

Use the Global Module Fragment for compatibility with legacy Headers, but avoid introducing dependencies on Headers into new public Interfaces unless they are genuinely necessary.

### **Using Header Units Appropriately**

Header Units can be a suitable option for gradually migrating legacy libraries.

However, for new APIs and long-term architecture, Named Modules generally provide greater control over the public Interface.

### **Preserving Source Location Information**

If you use custom Code Generation or Preprocessing tools, use `#line` to preserve file and line information, and test the compatibility of their output with your target Compilers.

### **Testing Internal Module Implementations**

When direct testing of internal entities is required, P3618R0 can help design Test Harnesses without exporting test-only APIs.

## **Summary**

The Modules improvements in C++26 represent a move toward a more analyzable architecture that is more compatible with Build tools and more practical for large projects.

Each of the three proposals completes a different part of this effort:

- **P3034R1** simplifies Module name discovery and Dependency Graph construction by restricting Macros in Module Declarations.
- **P3868R1** improves the interaction between Modules, Preprocessors, Code Generators, and Build tools by allowing `#line` before Module Declarations.
- **P3618R0** simplifies testing internal Named Module entities by enabling explicit attachment of `main` to the Global Module.

The essential point is that these improvements do not replace the original Modules architecture introduced in C++20. Instead, they address limitations that became apparent through real-world use and integration with development tools.

For professional developers, the most important outcome is that Module design should be increasingly aligned with the requirements of Build Systems, Dependency Management, testability, and development tooling.

## **Standards and References**

For a detailed understanding of the proposals and their changes to the standard, the original WG21 documents are available.

### **Primary WG21 Papers**

- [**P3034R1 – Module Declarations Shouldn’t be Macros**](https://wg21.link/P3034R1?utm_source=chatgpt.com)

  A paper about restricting Macros in Module and Partition names and the resulting impact on Module Dependency Discovery.
- [**P3868R1 – Allow #line before module declarations**](https://wg21.link/P3868R1?utm_source=chatgpt.com)

  A paper about modifying the Preprocessing Grammar and improving `#line` compatibility with Module Declarations.
- [**P3618R0 – Allow attaching main to the global module**](https://wg21.link/P3618R0?utm_source=chatgpt.com)

  A paper about using `extern "C++"` to attach the `main` function to the Global Module.

### **Related Papers**

- [P1857R3 – Modules Dependency Discovery](https://wg21.link/P1857R3?utm_source=chatgpt.com): Background on Preprocessing restrictions and Module dependency discovery.
- [P3422R1 – Allow main function in named modules](https://wg21.link/P3422R1?utm_source=chatgpt.com): An alternative approach to placing `main` in a Module Unit.
- [P1203R0 – Modular main()](https://wg21.link/P1203R0?utm_source=chatgpt.com): Discussion of Modular Main and independent entry points for Modules.

### **Additional Resources**

- [cppreference – C++ Modules](https://en.cppreference.com/w/cpp/language/modules?utm_source=chatgpt.com): Reference for Module structures, Module Units, Partitions, and Imports.
- [WG21 – C++ Standards Committee](https://www.open-std.org/jtc1/sc22/wg21/?utm_source=chatgpt.com): Official documents and proposals from the C++ standardization committee.
- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com): Implementation status of standard features in Clang.
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com): GCC support status for different C++ standards.

Technical basis: WG21 proposals P3034R1, P3868R1, and P3618R0, together with related Modules documents for C++20 and C++23.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>