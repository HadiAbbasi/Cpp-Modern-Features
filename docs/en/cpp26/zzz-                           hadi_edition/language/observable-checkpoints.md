<div align="center">

[🇺🇸 English](./observable-checkpoints.md) | [🇮🇷 فارسی](../../fa/cpp26/observable-checkpoints.md)

</div>

---

# **Observable Checkpoints in C++26**

## **Introduction**

The memory model and optimization rules in C++ allow implementations to transform programs based on assumptions derived from the language rules. One of the most important assumptions is that executing a path containing **Undefined Behavior (UB)** does not necessarily impose the usual behavioral constraints on the program. Consequently, if a compiler can determine that a particular execution path eventually reaches UB, it may eliminate or reorder even checks or operations that appear to precede that path.

This behavior is sometimes metaphorically described as **time-travel optimization**: the optimizer uses future UB to change earlier program behavior. The proposal **P1494R5 — Partial program correctness** introduces the concept of **observable checkpoints** into the abstract execution model to limit some of these effects. At the library level, the `std::observable_checkpoint` function provides an explicit way to establish such a checkpoint.

This feature is standardized in C++26. However, it should not be confused with `atomic_thread_fence`, a mutex, a hardware memory barrier, or a general-purpose mechanism for preventing code elimination.

## **Understanding Observable Checkpoints**

### **The Problem This Concept Solves**

Consider a function that first reports an error and then performs an operation that causes UB if the input is invalid:

```cpp
#include <cstdio>

void increment(int* ptr)
{
    if (ptr == nullptr)
        std::fputs("Null pointer!\n", stderr);

    ++*ptr;
}
```

From a programmer's perspective, the natural expectation is that if `nullptr` is received, the error message will be printed before the program encounters a problem. However, dereferencing a null pointer causes UB, and the implementation may therefore conclude that any execution reaching this dereference is not subject to the usual behavioral constraints. Consequently, without an appropriate checkpoint, the standard does not require the error message to be observable before the effects of the UB. P1494R5 discusses this problem using a similar example.

### **The Behavioral Model and Defined Prefix**

In the proposed model, certain events in program execution are called **observable checkpoints**. For each operation that causes UB, a set of preceding operations that are appropriately positioned relative to a checkpoint forms part of the execution's **defined prefix**.

In practical terms, if operation `O` occurs before checkpoint `C`, and an operation that causes UB, `U`, occurs afterward, the observable effects of the portion preceding `C` cannot simply be ignored because of the future occurrence of `U`. The implementation must preserve the observable behavior associated with the defined prefix. However, if the selected execution contains UB, additional arbitrary observable behavior may occur afterward.

This guarantee does not absolutely guarantee that the entire program is correct up to the point of UB. Its precise definition depends on ordering relationships and the standard's abstract execution model. It should not be reduced to the simplistic rule that "everything before this line must execute."

### **Understanding Epochs**

P1494 uses the concept of an **epoch** to provide an intuitive explanation of checkpoints. Program execution can be viewed as a sequence of sections separated by checkpoints. If an epoch completes without UB, its observable behavior must be preserved. UB in a subsequent epoch does not, by itself, authorize the removal of observable behavior from the preceding epoch.

The end of an epoch does not mean that the program has terminated, nor does it automatically perform operations such as flushing input or output streams. Furthermore, subsequent UB may cause the previous result to become unobservable through external effects, such as reopening the same output file. To ensure that data is actually received by an external environment, mechanisms such as piping output to an independent logging process may be necessary.

## **Language and Library Support**

### **Language-Level Support**

An **observable checkpoint** is a semantic concept in the language's abstract execution model, not a new grammar construct or keyword. The standard specifies which events qualify as checkpoints and how these events affect implementation requirements in the presence of UB.

In addition to the explicit library function, P1494R5 introduces implicit checkpoints for certain library input/output operations. Therefore, for the operations covered by the proposal, programmers do not need to manually insert a checkpoint after every I/O operation. The scope of this behavior must be understood according to the standard wording and the specific library operations it identifies. Not every function that a programmer considers an I/O operation automatically qualifies as a checkpoint.

### **The std::observable_checkpoint Library Function**

The function standardized in C++26 is declared in the following header:

```cpp
#include <utility>

namespace std {
    void observable_checkpoint() noexcept;
}
```

Calling this function establishes an observable checkpoint. It has no return value, is `noexcept`, and its semantic effect is to establish a checkpoint. It is not intended to print data, flush memory, or acquire a lock.

The original name of this function in P1494R5, revision R5, was `std::observable`. The proposal **P3641R0 — Rename std::observable to std::observable_checkpoint, and add a feature-test macro** changed the name to `std::observable_checkpoint` to make the function's purpose clearer, reduce potential conflicts with future naming conventions, and avoid confusion with the Observer design pattern. This change, together with the addition of a feature-test macro, was accepted in June 2025.

### **Feature-Test Macro and Support Detection**

The following macro is provided to detect library support for this feature:

```cpp
__cpp_lib_observable_checkpoint
```

Its standardized value for C++26 is `202506L`. The feature is provided in `<utility>`, and P3641 also considers support for freestanding implementations.

A portable usage example:

```cpp
#include <utility>
#include <version>

#if defined(__cpp_lib_observable_checkpoint) && \
    __cpp_lib_observable_checkpoint >= 202506L

void report_before_risky_operation()
{
    // Perform diagnostic output here.
    std::observable_checkpoint();

    // A potentially undefined operation may follow.
}

#else

void report_before_risky_operation()
{
    // Use a fallback appropriate for this implementation.
}

#endif
```

Check the feature-test macro rather than relying solely on the value of `__cplusplus`, because library support may be independent of language-mode support or the compiler's default configuration. Also, enabling the `-std=c++26` option does not, by itself, guarantee that the installed Standard Library implementation provides this function.

## **Practical Applications**

### **Preserving Error Reporting Before Risky Operations**

One direct application is recording or sending an error message before continuing along an execution path that may eventually reach UB:

```cpp
#include <cstdio>
#include <utility>

struct Device
{
    void shutdown()
    {
        // Shut down the device.
    }
};

void shutdown(Device* device)
{
    if (device == nullptr)
        std::fputs("Device pointer is null\n", stderr);

    std::observable_checkpoint();

    device->shutdown();
}
```

If `device` is null, calling `shutdown` results in UB. However, the checkpoint helps prevent observable behavior preceding that operation, such as the error message, from being eliminated solely because of the subsequent UB. The checkpoint itself does not validate the pointer or prevent UB.

In real-world code, it is generally better to stop execution after reporting an error by using `return`, an exception, or an appropriate error-handling mechanism. A checkpoint is not a substitute for correct control flow. It is useful in situations where execution may intentionally or necessarily continue.

### **Preserving Diagnostic Behavior While Allowing Optimization**

Sometimes the goal is to preserve an earlier error report while still allowing the compiler to use valid assumptions after the checkpoint. Consider the following example:

```cpp
#include <cstdio>
#include <utility>

void process(int* ptr)
{
    if (ptr == nullptr)
        std::fputs("Invalid input\n", stderr);

    std::observable_checkpoint();

    // The following dereference has undefined behavior if ptr is null.
    *ptr = 42;
}
```

After the checkpoint, the compiler may use the subsequent dereference to assume that a defined continuation of execution is incompatible with `ptr == nullptr`. At the same time, the checkpoint prevents the earlier error report from being eliminated solely on the basis of future UB.

This combination captures the primary motivation behind the proposal: preserving part of the program's diagnostic behavior without completely sacrificing important optimization opportunities.

### **Performance Measurement and Benchmarking**

In benchmarking code, it is important to distinguish between a semantic boundary in the language model and a timing or hardware boundary. `std::observable_checkpoint` is designed to prevent time-travel optimization related to UB. It does not guarantee that pure computations preceding it will necessarily execute, that computation results will be written to memory, that registers will be flushed, or that CPU instructions will execute in a particular order.

Therefore, the following pattern is not, by itself, a reliable solution for preventing benchmark computations from being eliminated:

```cpp
#include <utility>

int compute()
{
    return 42;
}

int main()
{
    const int result = compute();
    std::observable_checkpoint();
}
```

If `result` has no observable effect, the mere presence of a checkpoint does not necessarily prevent the computation from being eliminated.

For benchmarking, the computation result must actually be consumed through a valid execution path. Established benchmarking techniques, such as `DoNotOptimize` and `ClobberMemory` mechanisms provided by relevant benchmarking frameworks, should be used with an understanding of their precise contracts. `volatile` is not a suitable general-purpose replacement for this purpose either.

### **Input and Output Operations**

In P1494R5, certain library I/O operations implicitly act as checkpoints. For example, the proposed wording covers the delivery of data to the host environment for writing to a file. It also specifies that, on interactive devices, a prompt should be delivered before the program waits for input. Whether a device is interactive is implementation-defined.

This does not mean that every stream is flushed on every function call. The end of an epoch also does not automatically invoke `std::fflush` or `std::flush`. If immediate output delivery is required, the appropriate flushing operation must be used, taking the buffering contracts of the library and the execution environment into account.

## **Relationship to Concurrency and Memory**

### **Differences from Synchronization and Memory Ordering**

Calling `std::observable_checkpoint` does not, by itself, establish any **synchronizes-with** relationship, perform an atomic operation, or create a new **happens-before** relationship between threads. Consequently, this function is not a replacement for `std::atomic_thread_fence`, mutexes, semaphores, or other synchronization primitives.

For example, the following code is not made safe by using checkpoints:

```cpp
#include <utility>

int shared_value = 0;

void writer()
{
    shared_value = 10;
    std::observable_checkpoint();
}

void reader()
{
    std::observable_checkpoint();
    int value = shared_value;
}
```

If `writer` and `reader` execute concurrently without appropriate synchronization, conflicting accesses to the non-atomic variable can still result in a data race and, consequently, UB. The checkpoint does not eliminate this race.

### **Multithreaded Boundaries**

In multithreaded programs, checkpoint boundaries themselves must not be confused with ordering between threads. According to the explanation in P1494R5, ordinary synchronization is still required for the observable behavior of one thread at a checkpoint to be taken into account by a checkpoint established by another thread.

Furthermore, UB caused by a data race involves all participating threads. Placing a checkpoint in one thread cannot limit the effects of a data race.

### **Differences from volatile**

Accesses through `volatile` have their own observability rules in the standard model. However, `volatile` is not a general solution to the problem discussed here. P1494R5 explains that adding a volatile read can preserve that particular access, but does not necessarily prevent preceding behavior from being eliminated or reordered in the presence of future UB.

During the P1494 review process, a proposal to make all volatile accesses implicit checkpoints was considered, but consensus for this change was not reached. Therefore, programmers must not assume that every volatile access is an observable checkpoint in C++26.

## **Limitations and Common Misconceptions**

### **What the Function Does Not Guarantee**

- It does not eliminate, detect, or handle UB.
- It does not guarantee that the program will continue executing normally after the checkpoint.
- It does not automatically turn previous operations into I/O operations or introduce new side effects.
- It is not a replacement for flushing streams or delivering data to the operating system.
- It is not a general-purpose compiler barrier for all optimizations.
- It does not guarantee that local variables will be stored in memory or that register values will become visible to a debugger.
- It does not prevent data races or establish synchronization between threads.
- It does not guarantee that an empty loop without forward progress becomes permissible or reliable merely because a checkpoint exists elsewhere.

### **Operation Ordering and Side Effects**

The presence of a checkpoint does not mean that all source-level statements preceding it must execute in exactly their apparent source order. The standard's guarantee concerns **observable behavior** and the defined prefix, not machine-code structure or the compiler's internal execution details.

If an operation has no observable effect, merely placing it before a checkpoint does not necessarily make it immune to elimination.

### **Performance Impact**

A compiler may model a checkpoint as an intrinsic or through an internal mechanism. P1494R5 notes that a compiler can treat it as a potential point of execution termination to prevent the optimizer from removing it. However, after optimization, the code generator may produce no corresponding machine instruction.

Nevertheless, the precise impact on optimization opportunities depends on the implementation and the placement of checkpoints. Introducing many checkpoints without a semantic need may constrain analysis and optimization. Therefore, they should be placed only at boundaries where preserving observable behavior before UB is genuinely necessary.

## **Comparison with Related Mechanisms**

| Mechanism                    | Primary Purpose                                            | Synchronization Guarantee                           | Relationship to Future UB                                                                                   |
| ---------------------------- | ---------------------------------------------------------- | --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `std::observable_checkpoint` | Establishes an observable checkpoint in the language model | None                                                | Limits the effect of subsequent UB on the observable behavior of the defined prefix                         |
| `std::atomic_thread_fence`   | Establishes ordering constraints for atomic operations     | Depends on atomic operations and memory model rules | Not intended to preserve diagnostic behavior before UB                                                      |
| `volatile`                   | Models volatile accesses according to language rules       | None                                                | Not a replacement for checkpoints                                                                           |
| `std::mutex`                 | Protects shared data and establishes synchronization       | Yes, according to the mutex contract                | Does not prevent unrelated UB or logical errors                                                             |
| `std::fflush`                | Flushes C output buffers to the host environment           | Not a synchronization primitive                     | Data delivery operations are related to the implicit checkpoints specified by the standard in certain cases |

## **Implementation and Portability Considerations**

### **Compiler and Standard Library Support**

Support for C++26 features may become available at different rates across compilers and Standard Library implementations. For portable usage, enable the appropriate language mode and check the feature-test macro. If the macro is not defined, do not assume that the function is available merely because of the compiler version.

At the time of writing, the libc++ feature-test macro table reports this feature-test macro as `unimplemented`. In contrast, libstdc++ development-branch changes for implementing the library portions of P1494 and P3641 have been recorded. This information is version-dependent and may change in subsequent releases. Check the documentation for the installed version and verify its support with a test program.

### **Using the Feature in Portable Libraries**

If a library must also compile with older Standard Library implementations, place the function call behind a compatibility layer. The fallback should claim only capabilities that are actually guaranteed by the older implementation.

An empty function with the same name may make compilation possible, but it does not add the semantic guarantee of an observable checkpoint to an older implementation.

### **API Design**

In public APIs, it is generally unnecessary to require consumers to insert checkpoints at every call site. It is better to use them in the layer that owns diagnostic behavior and risky operations.

In code involving contracts, error handlers, or error reporting, carefully choose checkpoint placement so that the expected behavior is preserved before potentially invalid execution continues.

## **Additional Example**

### **Recording a Diagnostic Before an Invalid Access**

The following example explicitly demonstrates the intended behavior:

```cpp
#include <cstdio>
#include <utility>

int read_value(const int* ptr)
{
    if (ptr == nullptr)
    {
        std::fputs("read_value: null pointer\n", stderr);
        std::observable_checkpoint();
    }

    return *ptr;
}
```

In this example, the checkpoint is placed immediately after the error report. If the pointer is null, the subsequent dereference causes UB. However, the report preceding the checkpoint should not be eliminated solely because of the subsequent UB.

A better API would generally handle the error by returning `std::expected`, throwing an exception, or using another clearly defined mechanism, thereby avoiding the invalid dereference. This example demonstrates only the semantic purpose of a checkpoint, not a recommended function-design pattern.

## **Summary**

**Observable checkpoints** are part of the C++26 semantic model and limit the effect of future UB on the observable behavior of previously defined portions of execution. The `std::observable_checkpoint` function, provided in `<utility>`, offers an explicit way to establish this boundary and can be detected through the feature-test macro `__cpp_lib_observable_checkpoint == 202506L`.

Its primary application is preserving behavior such as error reporting before an operation that may cause UB, without completely eliminating optimization opportunities after the checkpoint.

In contrast, this function is neither a general-purpose benchmarking tool nor a memory barrier, and it is not a replacement for synchronization or proper error handling. Effective use requires understanding the distinctions between observable behavior, inter-thread execution ordering, side effects, and UB.

## **References and Related Papers**

- [P1494R5 — Partial program correctness](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2025/p1494r5.html?utm_source=chatgpt.com): The original proposal covering observable checkpoints, defined prefixes, epochs, and the motivation for preventing time-travel optimization.
- [P3641R0 — Rename std::observable to std::observable_checkpoint, and add a feature-test macro](https://wg21.org/mailing/2025-03/p3641r0/?utm_source=chatgpt.com): The proposal to rename the function and introduce a feature-test macro.
- [cppreference — std::observable_checkpoint](https://en.cppreference.com/w/cpp/utility/observable_checkpoint?utm_source=chatgpt.com): A reference covering the function signature, standard version, and feature-test macro value.
- [libc++ Feature Test Macro Table](https://libcxx.llvm.org/FeatureTestMacroTable.html?utm_source=chatgpt.com): The implementation status of feature-test macros in libc++.
- [GCC implementation discussion](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=119060\&utm_source=chatgpt.com): Tracking the libstdc++ library implementation of P1494 and P3641.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>