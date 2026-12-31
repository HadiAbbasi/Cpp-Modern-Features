<div align="center">

[🇺🇸 English](./atomic-improvements.md) | [🇮🇷 فارسی](../../fa/cpp26/atomic-improvements.md)

</div>

---

# **Atomic and Concurrency Library Improvements in C++26**

## **Introduction**

The `Atomic` library is one of the most important components of C++ for implementing multithreaded applications. It provides facilities that allow multiple threads to access shared data without introducing data races, while respecting the rules of memory ordering.

C++20 introduced several important concurrency features, including `std::atomic_ref` and `atomic::wait/notify`. However, some limitations remained in atomic operations, hardware-level optimizations, floating-point computations, and the use of atomic operations in parallel algorithms.

C++26 introduces a collection of improvements in this area, focusing on several key aspects:

- Adding atomic operations for computing minimum and maximum values.
- Improving support for atomic operations on floating-point types.
- Introducing atomic reduction operations for more efficient parallel computations.
- Extending the capabilities of `std::atomic_ref`.
- Providing broader `constexpr` support for atomic operations.
- Improving support for cv-qualified types in atomic and atomic reference facilities.
- Deprecating `std::memory_order::consume`.
- Enabling more effective use of atomic operations in algorithms with execution policies.

This article examines these changes from the perspectives of design, the memory model, implementation, and performance.

## **Overview of Atomic Improvements in Previous Standards**

To better understand the new capabilities, we first need to review the facilities available in the atomic library before C++26.

### **Introduction to std::atomic**

The `std::atomic` class has been available since C++11 and provides a way to perform atomic operations on a variable.

An atomic operation is an operation that appears indivisible to other threads.

For example, suppose multiple threads need to increment a shared counter.

The following approach is not thread-safe:

```cpp
int counter = 0;

void increment() {
    ++counter;
}
```

If multiple threads execute this function concurrently, a data race may occur.

The solution is to use an atomic variable:

```cpp
#include <atomic>

std::atomic<int> counter{0};

void increment() {
    counter.fetch_add(1, std::memory_order_relaxed);
}
```

In this example, the counter increment is performed atomically.

### **Introduction to Read-Modify-Write Operations**

One of the most important capabilities of `std::atomic` is the Read-Modify-Write (RMW) operation.

An RMW operation observes the current value of a variable and then atomically applies the requested modification.

Some of the operations available before C++26 include:

| Operation                 | Purpose                                   |
| ------------------------- | ----------------------------------------- |
| `fetch_add`               | Increment a value                         |
| `fetch_sub`               | Decrement a value                         |
| `fetch_and`               | Perform a bitwise AND                     |
| `fetch_or`                | Perform a bitwise OR                      |
| `fetch_xor`               | Perform a bitwise XOR                     |
| `exchange`                | Replace a value                           |
| `compare_exchange_weak`   | Compare and replace                       |
| `compare_exchange_strong` | Compare and replace with strong semantics |

An important detail is that `fetch_*` operations return the previous value of the atomic variable.

For example:

```cpp
#include <atomic>
#include <iostream>

int main() {
    std::atomic<int> value{10};

    int oldValue = value.fetch_add(5);

    std::cout << oldValue << '\n'; // 10
    std::cout << value.load() << '\n'; // 15
}
```

In this example, the previous value, `10`, is returned, and the new value becomes `15`.

This behavior is essential in many algorithms. However, some parallel algorithms do not need the previous value at all. One of the important goals of C++26 is to optimize precisely these scenarios.

## **New Atomic Minimum and Maximum Operations**

One of the important additions in C++26 is the introduction of `fetch_min` and `fetch_max`.

This functionality originates from the standardization proposal [P0493R5](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p0493r5.pdf?utm_source=chatgpt.com).

### **Problems with Previous Approaches**

Suppose multiple threads are concurrently calculating the maximum value of a dataset, and the result must be stored in a shared variable.

Before C++26, this usually required a loop using `compare_exchange_weak`.

For example:

```cpp
#include <atomic>
#include <algorithm>

void updateMaximum(std::atomic<int>& maximum, int value) {
    int current = maximum.load(std::memory_order_relaxed);

    while (current < value &&
           !maximum.compare_exchange_weak(
               current,
               value,
               std::memory_order_relaxed,
               std::memory_order_relaxed)) {
    }
}
```

This function updates the maximum value when the new value is greater than the current value.

The problem with this approach is that the programmer must implement the Compare-And-Swap logic manually.

Furthermore, when multiple threads modify the variable concurrently, the loop may need to execute several times.

### **Introduction to fetch_min and fetch_max**

C++26 introduces two new operations for this purpose:

- `fetch_min`
- `fetch_max`

These operations atomically update the variable with the smaller or larger value, respectively.

Example:

```cpp
#include <atomic>
#include <iostream>

int main() {
    std::atomic<int> minimum{100};
    std::atomic<int> maximum{0};

    minimum.fetch_min(25);
    maximum.fetch_max(75);

    std::cout << minimum.load() << '\n'; // 25
    std::cout << maximum.load() << '\n'; // 75
}
```

In this example:

- The `minimum` value changes only when the new value is smaller.
- The `maximum` value changes only when the new value is larger.

An important detail is that both operations return the previous value of the atomic variable.

### **Practical Applications**

These operations are particularly useful in algorithms where multiple threads need to update a shared minimum or maximum value.

Some important applications include:

- Calculating minimum and maximum values in large datasets.
- Tracking the minimum response time of a service.
- Calculating the highest score in a scoring system.
- Maintaining the highest priority of a job.
- Calculating bounds in graphics engines.
- Parallel search algorithms.
- High-performance computing algorithms.

### **Type Restrictions**

The P0493R5 proposal introduces `fetch_min` and `fetch_max` for integral and pointer atomic types.

For integral types, the new value is compared with the current value.

For pointers, comparisons must follow the applicable pointer ordering rules. Arbitrary pointer comparisons should not be assumed to provide a valid strict weak ordering.

These operations should also not be confused with `std::min` and `std::max`, which are general-purpose functions that can work with user-defined types.

For custom types, a dedicated implementation based on Compare-And-Swap may still be necessary.

## **Atomic Operations for Floating-Point Types**

One important area of atomic development is support for minimum and maximum operations on floating-point types.

This subject is addressed by proposal [P3008R6](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3008r6?utm_source=chatgpt.com).

At first glance, adding `fetch_min` and `fetch_max` for `float` and `double` might seem straightforward.

However, floating-point types have two important characteristics that make the design of these operations more complicated:

- The existence of NaN.
- The existence of signed zero.

### **The NaN Problem in Floating-Point Comparisons**

In floating-point arithmetic, NaN stands for Not a Number.

One of the important characteristics of NaN is that comparisons involving it do not behave like ordinary numeric comparisons.

For example:

```cpp
#include <cmath>
#include <iostream>

int main() {
    float value = NAN;

    std::cout << (value < 10.0f) << '\n';  // 0
    std::cout << (value > 10.0f) << '\n';  // 0
    std::cout << (value == 10.0f) << '\n'; // 0
}
```

Therefore, minimum and maximum operations cannot be defined without specifying their exact semantics when NaN is involved.

### **The Signed Zero Problem**

Floating-point arithmetic has two representations of zero:

- `+0.0`
- `-0.0`

From the perspective of ordinary comparison, these two values are equal:

```cpp
+0.0 == -0.0
```

However, they are not identical in their internal representation or in the behavior of certain mathematical operations.

For example:

```cpp
#include <cmath>
#include <iostream>

int main() {
    double positiveZero = +0.0;
    double negativeZero = -0.0;

    std::cout << std::signbit(positiveZero) << '\n'; // 0
    std::cout << std::signbit(negativeZero) << '\n'; // 1
}
```

Therefore, a minimum or maximum operation must specify how these two values are handled.

### **Introduction to Floating-Point Min/Max Operations in C++26**

Proposal P3008R6 introduces the following operations for atomic floating-point types:

- `fetch_min`
- `fetch_max`
- `fetch_fminimum`
- `fetch_fmaximum`
- `fetch_fminimum_num`
- `fetch_fmaximum_num`

These operations are available for `std::atomic` and `std::atomic_ref`.

Their differences concern how they handle NaN and signed zero.

### **Understanding fetch_min and fetch_max**

The ordinary `fetch_min` and `fetch_max` operations have their own floating-point semantics and should not be assumed to behave identically to `std::min` and `std::max`.

When NaN is involved, the resulting stored value is unspecified: it may be NaN or another numeric value.

Additionally, implementations are recommended to treat `-0` as smaller than `+0`.

This behavior is not sufficient for algorithms that depend on precise NaN or signed-zero selection.

### **Understanding fetch_fminimum and fetch_fmaximum**

These two operations follow the semantics defined by IEEE 754 and the corresponding C23 functions.

Under this model:

- If either operand is NaN, the result is NaN.
- `-0` is considered smaller than `+0` for minimum.
- `+0` is considered greater than `-0` for maximum.

### **Understanding fetch_fminimum_num and fetch_fmaximum_num**

These operations are designed for scenarios where NaN should be treated as missing data.

This means that if one operand is NaN and the other is a valid number, the numeric value is selected.

For example:

| First Operand | Second Operand | fminimum | fminimum_num |
| ------------- | -------------- | -------- | ------------ |
| 10            | 20             | 10       | 10           |
| NaN           | 20             | NaN      | 20           |
| 20            | NaN            | NaN      | 20           |
| NaN           | NaN            | NaN      | NaN          |

### **Comparing Floating-Point Operations**

| Operation            | NaN Behavior                                      | Signed Zero Behavior           |
| -------------------- | ------------------------------------------------- | ------------------------------ |
| `fetch_min`          | Stored result is unspecified when NaN is involved | Recommended to treat `-0 < +0` |
| `fetch_max`          | Stored result is unspecified when NaN is involved | Recommended to treat `+0 > -0` |
| `fetch_fminimum`     | Propagates NaN                                    | `-0 < +0`                      |
| `fetch_fmaximum`     | Propagates NaN                                    | `+0 > -0`                      |
| `fetch_fminimum_num` | Selects the numeric operand                       | `-0 < +0`                      |
| `fetch_fmaximum_num` | Selects the numeric operand                       | `+0 > -0`                      |

An important detail is that signaling NaN and NaN payloads also have their own limitations. This table should not be interpreted as guaranteeing identical behavior for every IEEE 754 detail across all implementations.

### **Example of Atomic Floating-Point Operations**

```cpp
#include <atomic>
#include <iostream>
#include <limits>

int main() {
    std::atomic<double> minimum{100.0};
    std::atomic<double> maximum{0.0};

    minimum.fetch_fminimum(25.5);
    maximum.fetch_fmaximum(75.5);

    std::cout << minimum.load() << '\n';
    std::cout << maximum.load() << '\n';
}
```

In this example, `fetch_fminimum` and `fetch_fmaximum` are used to explicitly select IEEE 754-related semantics.

### **When Should Each Operation Be Used?**

- If you are working with ordinary numeric values and do not require special NaN handling, the regular `fetch_min` and `fetch_max` operations may be appropriate.
- If NaN must propagate through the computation, use `fetch_fminimum` and `fetch_fmaximum`.
- If NaN represents invalid or missing data, use `fetch_fminimum_num` and `fetch_fmaximum_num`.

## **Atomic Reduction Operations in C++26**

One of the most important concurrency improvements in C++26 is the introduction of atomic reduction operations.

This functionality is presented in proposal [P3111R8](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3111r8.html?utm_source=chatgpt.com).

To understand the importance of this change, we first need to examine a common problem in parallel programming.

### **Problems with fetch Operations in Parallel Algorithms**

Suppose multiple threads are building a Histogram.

Each thread receives a portion of the data and must increment the count associated with each bucket.

One possible approach is to use `fetch_add`:

```cpp
#include <atomic>
#include <vector>

int main() {
    constexpr int BucketCount = 100;

    std::vector<std::atomic<int>> buckets(BucketCount);

    for (auto& bucket : buckets) {
        bucket.store(0);
    }

    buckets[10].fetch_add(1, std::memory_order_relaxed);
    buckets[20].fetch_add(1, std::memory_order_relaxed);
    buckets[10].fetch_add(1, std::memory_order_relaxed);
}
```

In this example, the previous value of each bucket is returned, even though the program does not need it.

In large-scale algorithms, this can prevent the hardware from taking advantage of certain optimization opportunities.

### **The Underlying Hardware Problem**

Many processors and GPU architectures support atomic operations that modify memory without returning its previous value.

These operations are commonly associated with names such as Atomic Reduction or Atomic Operation Without Return.

For example, NVIDIA PTX provides instructions for atomic reduction.

ARM and x86-64 architectures also provide hardware capabilities for certain atomic operations.

However, `fetch_add` is an atomic Read-Modify-Write operation whose Read component is also observable in the memory model.

This can introduce restrictions related to synchronization and performance.

### **Introduction to store_add**

C++26 introduces a new operation called `store_add`.

This operation atomically adds a value to the current value of an atomic variable without returning the previous value to the caller.

Example:

```cpp
#include <atomic>

int main() {
    std::atomic<int> counter{0};

    counter.store_add(5);
    counter.store_add(10);

    return counter.load();
}
```

The final counter value will be 15.

The important difference is that, unlike `fetch_add`, `store_add` is an atomic Modify-Write operation and does not count as a Read.

Therefore, it should not simply be considered a faster version of `fetch_add`; its memory-model semantics are also different.

### **Introduction to Other Reduction Operations**

C++26 introduces a collection of new operations:

| Operation   | Purpose                 |
| ----------- | ----------------------- |
| `store_add` | Add a value             |
| `store_sub` | Subtract a value        |
| `store_and` | Perform a bitwise AND   |
| `store_or`  | Perform a bitwise OR    |
| `store_xor` | Perform a bitwise XOR   |
| `store_min` | Store the minimum value |
| `store_max` | Store the maximum value |

These operations are intended for `std::atomic` and `std::atomic_ref`.

They also support the corresponding overloads for specifying memory ordering.

### **Differences Between fetch_add and store_add**

This is one of the most important design considerations in C++26 atomic operations.

| Feature                                | fetch_add                                 | store_add                 |
| -------------------------------------- | ----------------------------------------- | ------------------------- |
| Atomically modifies the value          | Yes                                       | Yes                       |
| Returns the previous value             | Yes                                       | No                        |
| Read in the memory model               | Yes                                       | No                        |
| Participates in an Acquire Sequence    | Yes, when the required conditions are met | No                        |
| Participates in a Release Sequence     | Yes                                       | Yes                       |
| Suitable for hardware Atomic Reduction | Depends on optimization                   | Designed for this purpose |

An important detail is that `store_add` is not an ordinary Read-Modify-Write operation whose result is simply discarded.

From the perspective of the standard, it is an atomic Modify-Write operation. Its semantics should not be treated as identical to those of `fetch_add` when the returned value is ignored.

### **Memory Ordering Differences**

The reduction operations in C++26 support the following memory ordering options:

- `memory_order_relaxed`
- `memory_order_release`
- `memory_order_seq_cst`

However, `memory_order_acquire` and `memory_order_acq_rel` cannot be used with these operations.

The reason is that atomic reduction operations do not count as Reads in the memory model.

Since Acquire ordering applies to Read operations, it cannot be directly used with a Modify-Write operation that does not perform a Read.

Example:

```cpp
#include <atomic>

int main() {
    std::atomic<int> counter{0};

    counter.store_add(1, std::memory_order_relaxed);

    counter.store_add(1, std::memory_order_release);

    counter.store_add(1, std::memory_order_seq_cst);
}
```

### **An Important Advantage of Atomic Reduction for Floating-Point Types**

One interesting aspect of P3111R8 is its support for floating-point reduction.

In floating-point arithmetic, associativity does not always hold.

For example:

\\[ (a+b)+c \neq a+(b+c) \\]

Because of the limited precision of floating-point representation, the order of operations can affect the final result.

With `fetch_add`, operations must be performed according to the current atomic value, and their order cannot be freely rearranged.

However, atomic reduction allows the implementation to use Tree Reduction under the specified conditions.

For example:

```cpp
#include <atomic>

int main() {
    std::atomic<float> result{10.0f};

    result.store_add(2.0f, std::memory_order_relaxed);
    result.store_add(3.0f, std::memory_order_relaxed);

    return 0;
}
```

Under this model, the implementation may combine the two operations into a single operation using the value `5.0f`.

Instead of:

\\[ (10+2)+3 \\]

it may use:

\\[ 10+(2+3) \\]

This capability is important for GPUs and HPC algorithms because it enables computations to be performed using Tree Reduction.

However, due to the change in floating-point evaluation order, the result may differ from that of sequential execution.

If the exact operation order matters, `fetch_add` should be used.

### **Practical Applications of Atomic Reduction**

This functionality is useful in many parallel algorithms:

- Histogram construction.
- Image processing.
- Matrix and tensor computations.
- Finite Element Analysis.
- Large-scale data processing.
- GPU computations.
- Parallel accumulation.
- High-performance computing.

## **Interaction Between Atomic Reduction and Execution Policy**

One of the most important applications of P3111R8 is improving the interaction between atomic operations and parallel algorithms.

To understand this, we first need to examine the standard execution policies.

### **Introduction to Execution Policies**

Since C++17, the Parallel Algorithms library has provided several execution policies that control how algorithms are executed.

The most important ones are:

| Execution Policy            | Description                        |
| --------------------------- | ---------------------------------- |
| `std::execution::seq`       | Sequential execution               |
| `std::execution::par`       | Parallel execution                 |
| `std::execution::unseq`     | Unsequenced execution              |
| `std::execution::par_unseq` | Parallel and unsequenced execution |

An important difference between `par_unseq` and `par` is that `par_unseq` allows both parallel execution and unsequenced execution, including opportunities for vectorization.

### **Problems with fetch_add in par_unseq**

Suppose we want to increment an atomic variable using `std::for_each`.

```cpp
#include <algorithm>
#include <atomic>
#include <execution>
#include <vector>

int main() {
    std::vector<int> values(10000, 1);

    std::atomic<int> counter{0};

    std::for_each(
        std::execution::par_unseq,
        values.begin(),
        values.end(),
        [&](int value) {
            counter.fetch_add(
                value,
                std::memory_order_relaxed
            );
        }
    );
}
```

Even though `fetch_add` is an atomic operation, using it in this context is not permitted.

The reason is that an atomic operation involving a Read can participate in synchronization relationships in the memory model.

Such synchronization may conflict with the restrictions associated with unsequenced execution and vectorization.

Therefore, the fact that an operation is atomic does not automatically make it valid for use with `par_unseq`.

### **The New Approach in C++26**

In C++26, lock-free atomic Modify-Write operations are suitable for use in element access functions of parallel algorithms with the `unseq` and `par_unseq` execution policies.

Therefore, the previous example can be rewritten as follows:

```cpp
#include <algorithm>
#include <atomic>
#include <execution>
#include <vector>

int main() {
    std::vector<int> values(10000, 1);

    std::atomic<int> counter{0};

    std::for_each(
        std::execution::par_unseq,
        values.begin(),
        values.end(),
        [&](int value) {
            counter.store_add(
                value,
                std::memory_order_relaxed
            );
        }
    );
}
```

In this example, `store_add` is used instead of `fetch_add`.

This operation:

- Modifies the atomic variable.
- Does not return the previous value.
- Does not perform a Read in the memory model.
- Is suitable for this type of unsequenced execution when it is lock-free.

### **Why Does Lock-Free Behavior Matter?**

If an implementation uses an internal lock for an atomic operation, executing it in an unsequenced environment may introduce forward-progress problems or deadlocks.

For this reason, the standard gives special importance to lock-free operations in this context.

The following functions can be used to check whether an atomic type is lock-free:

```cpp
#include <atomic>
#include <iostream>

int main() {
    std::atomic<int> counter{0};

    std::cout << counter.is_lock_free() << '\n';
    std::cout << std::atomic<int>::is_always_lock_free << '\n';
}
```

The difference between these two is:

- `is_lock_free()` checks whether the particular atomic object is lock-free at runtime.
- `is_always_lock_free` indicates whether the atomic type is always lock-free on the current implementation.

An important point is that lock-free behavior should not be assumed solely based on the data type.

## **Improvements to std::atomic_ref**

Another important C++26 change concerns `std::atomic_ref`.

This feature was first introduced in C++20. Its purpose is to provide atomic access to an existing object without requiring the object to be declared as `std::atomic` initially.

### **Limitations of atomic_ref Before C++26**

Suppose a legacy library uses an ordinary variable:

```cpp
int counter = 0;
```

Now imagine that we want to provide atomic access to this variable without changing its type.

We can use `std::atomic_ref`:

```cpp
#include <atomic>

int main() {
    int counter = 0;

    std::atomic_ref<int> atomicCounter{counter};

    atomicCounter.fetch_add(1);
}
```

In this example, `atomic_ref` creates a reference to the existing object and performs atomic operations on that same object.

However, there was an important limitation.

Unlike `std::atomic`, there was no direct API for obtaining the address of the underlying object through `atomic_ref`.

### **Introduction to std::atomic_ref::address()**

Proposal [P2835R7](https://wg21.link/P2835R7?utm_source=chatgpt.com) addresses this limitation.

C++26 introduces the following new member function to `std::atomic_ref`:

```cpp
constexpr T* address() const noexcept;
```

This function returns the address of the object referenced by `atomic_ref`.

Example:

```cpp
#include <atomic>
#include <cassert>

int main() {
    int counter = 0;

    std::atomic_ref<int> atomicCounter{counter};

    int* originalAddress = atomicCounter.address();

    assert(originalAddress == &counter);
}
```

In this example, the address of the original object can be obtained without maintaining a separate pointer.

### **Why Is This Feature Important?**

In certain architectures and high-performance systems, the exact address of data is important.

For example:

- Checking cache-line contention.
- Analyzing false sharing.
- Interacting with legacy pointer-based APIs.
- Working with shared memory.
- Interacting with external systems.
- Managing memory in low-level libraries.

In these situations, obtaining the actual object address can be useful.

### **Important Considerations About address()**

The existence of this member function does not mean that non-atomic access to the object becomes permitted.

As long as one or more live `atomic_ref` objects refer to an object, accesses to that object must be performed through the corresponding atomic references.

For example, the following code is invalid if the accesses are concurrent while at least one `atomic_ref` remains alive:

```cpp
#include <atomic>

int main() {
    int value = 10;

    std::atomic_ref<int> ref{value};

    int* address = ref.address();

    ref.store(20);

    // Invalid concurrent non-atomic access while ref is alive.
    int result = *address;

    return result;
}
```

Obtaining a pointer does not grant permission to bypass the memory model.

Alignment requirements must also be considered when using `std::atomic_ref`.

Each `atomic_ref` type has a `required_alignment` value, and the referenced object must satisfy its alignment requirements.

## **constexpr Support for Atomic Operations**

Another interesting C++26 improvement is broader `constexpr` support for `std::atomic` and `std::atomic_ref`.

This change is addressed by proposal [P3309R3](https://wg21.link/P3309R3?utm_source=chatgpt.com).

### **Previous Limitations**

Before this change, many atomic operations could not be used during constant evaluation.

For example, if a `constexpr` function needed an atomic counter, it could not easily reuse the same implementation for both runtime and compile-time execution.

This limitation meant that some algorithms required two separate implementations.

### **Improvements in C++26**

Proposal P3309R3 makes a significant portion of the `std::atomic` and `std::atomic_ref` member functions available for constant evaluation.

For example:

```cpp
#include <atomic>

constexpr int calculate() {
    std::atomic<int> counter{0};

    counter.fetch_add(10);
    counter.fetch_add(20);

    return counter.load();
}

static_assert(calculate() == 30);
```

In this example, the atomic operations are evaluated at compile time.

An important point is that this does not mean actual multiple threads are executed during compilation.

During constant evaluation, operations are evaluated sequentially.

### **Applications of constexpr Atomic Operations**

This capability is useful when developing generic libraries and modern data structures.

Some applications include:

- Implementing algorithms that can be used during both compile-time and runtime execution.
- Building persistent data structures.
- Developing generic libraries.
- Processing data with algorithms that support compile-time evaluation.
- Reusing thread-safe code in constant evaluation contexts.

### **Important Considerations**

`constexpr` support does not mean that every atomic capability can be executed at compile time.

For example, creating actual threads, synchronizing independent threads, and performing runtime-dependent operations remain subject to their respective limitations.

Furthermore, adding `constexpr` to a member function does not automatically make every related operation valid during constant evaluation.

## **Support for cv-Qualified Types in Atomic Operations**

Another important C++26 improvement concerns the use of `const` and `volatile` types with `std::atomic` and `std::atomic_ref`.

This subject is addressed by proposal [P3323R1](https://wg21.link/P3323R1?utm_source=chatgpt.com).

To understand its importance, we first need to distinguish between these two qualifiers:

```cpp
const int value = 10;
volatile int sharedValue = 20;
```

`const` specifies that the value cannot be modified through that object.

`volatile` expresses special requirements for accesses to memory and does not, by itself, provide any thread-safety guarantees.

### **std::atomic Restrictions**

In C++26, `std::atomic<T>` is intended for cv-unqualified types `T`.

Therefore, the following types are not appropriate:

```cpp
std::atomic<const int> value{10};
std::atomic<volatile int> anotherValue{20};
```

For volatile objects, the following form can be used:

```cpp
volatile std::atomic<int> value{10};
```

In this case, the atomic object itself is volatile, rather than its underlying value type.

### **volatile Support in atomic_ref**

One of the goals of P3323R1 is to provide better support for `volatile` with `std::atomic_ref`.

For example:

```cpp
#include <atomic>

int main() {
    volatile int sharedValue = 10;

    std::atomic_ref<volatile int> ref{sharedValue};

    int current = ref.load();

    return current;
}
```

Support for volatile types in this context has limitations and is subject to lock-free requirements.

More specifically, using volatile types in this area is associated with Lock-Free requirements.

### **const Support in atomic_ref**

Another change addressed by this proposal is defining the behavior of `atomic_ref<const T>`.

Since const data cannot be modified, write and Read-Modify-Write operations on such data are not meaningful.

Therefore, only atomic read operations are permitted for this type.

Example:

```cpp
#include <atomic>

int main() {
    const int value = 100;

    std::atomic_ref<const int> ref{value};

    int result = ref.load();

    return result;
}
```

In this example, reading is permitted, but operations such as `store` and `fetch_add` are not available for this type.

### **Important Considerations About cv-Qualified Types**

The differences between the following forms should be clearly understood:

| Type                            | Description                                     |
| ------------------------------- | ----------------------------------------------- |
| `std::atomic<int>`              | Ordinary atomic type                            |
| `volatile std::atomic<int>`     | Volatile atomic object                          |
| `std::atomic_ref<volatile int>` | Atomic reference to volatile data               |
| `std::atomic_ref<const int>`    | Atomic reference that supports read-only access |

P3323R1 is also a Defect Report-related correction. Therefore, some of its changes may be applied retroactively to previous standard versions.

## **Memory Ordering Improvements and the Deprecation of consume**

Another important C++26 change concerns `std::memory_order::consume`.

This change is presented in proposal [P3475R1](https://isocpp.org/files/papers/P3475R1.pdf?utm_source=chatgpt.com).

### **Overview of Memory Ordering**

In C++, atomic operations are not simply about preventing data races.

We must also specify how different operations are ordered relative to one another and when changes made by one thread become visible to another thread.

For this purpose, the standard provides several memory ordering options.

| Memory Ordering | Description                                                        |
| --------------- | ------------------------------------------------------------------ |
| `relaxed`       | Guarantees atomicity without establishing synchronization ordering |
| `consume`       | Orders operations through data dependencies                        |
| `acquire`       | Provides ordering guarantees for subsequent operations             |
| `release`       | Provides ordering guarantees for preceding operations              |
| `acq_rel`       | Combines Acquire and Release semantics                             |
| `seq_cst`       | Sequential Consistency                                             |

### **The Problem with memory_order_consume**

The original purpose of `memory_order_consume` was to provide weaker ordering guarantees than `memory_order_acquire`.

Under this model, only operations dependent on the value being read were required to respect the appropriate ordering.

This could be important for performance on architectures such as ARM and Power.

For example, suppose one thread publishes a pointer:

```cpp
#include <atomic>

struct Data {
    int value;
};

std::atomic<Data*> published{nullptr};
```

Under the Consume model, the receiving thread could read the pointer and then access the data through it.

The idea was that the data dependency would preserve the required ordering of memory accesses.

### **Why Was consume Unsuccessful?**

The main problem with `memory_order_consume` was the complexity of its semantics.

Defining dependencies in the standard proved extremely complicated, and correct usage depended on facilities such as:

- `std::kill_dependency`
- `[[carries_dependency]]`

This complexity made correct implementation difficult for compilers.

In practice, major compilers generally implemented `memory_order_consume` as `memory_order_acquire`.

As a result, the expected performance advantage was lost in many systems.

### **Changes in C++26**

Proposal P3475R1 pursues two main changes:

- Deprecating `memory_order_consume`.
- Defanging its semantics.

Defanging means changing the Consume memory-ordering model so that it effectively provides Acquire guarantees.

Therefore, developers should no longer rely on the expected performance benefits of data-dependency-based ordering through `memory_order_consume`.

### **Migrating from consume to acquire**

For new code, using `memory_order_acquire` directly is generally the better choice.

Example:

```cpp
#include <atomic>

struct Data {
    int value;
};

std::atomic<Data*> published{nullptr};

void producer() {
    static Data data{100};

    published.store(&data, std::memory_order_release);
}

void consumer() {
    Data* ptr = nullptr;

    while (!(ptr = published.load(std::memory_order_acquire))) {
    }

    int result = ptr->value;
}
```

In this example:

- The producer thread initializes the data.
- It then publishes the pointer using `memory_order_release`.
- The consumer thread receives the pointer using `memory_order_acquire`.
- If the Load reads the value published by the corresponding Store, operations preceding the Release become visible to the receiving thread.

### **Important Migration Considerations**

If an existing project uses `memory_order_consume`, replacing it with `memory_order_acquire` is generally a suitable choice.

However, this change should not be assumed to be performance-neutral in every situation.

On some architectures, Consume could provide weaker ordering requirements than Acquire.

On the other hand, because common implementations already treated Consume as Acquire, many projects may not experience any noticeable practical change.

Projects using `kill_dependency` or `carries_dependency` should also review their related dependencies.

## **Moving std::monostate to the utility Header**

One of the smaller C++26 changes is addressed by proposal [P0472R3](https://wg21.link/P0472R3?utm_source=chatgpt.com).

In previous standards, the `std::monostate` type was provided by the `<variant>` header.

This type was introduced for use with `std::variant` and represents an alternative that contains no data.

### **Introduction to std::monostate**

Suppose we want to define a variant with one alternative representing the absence of a value.

```cpp
#include <variant>
#include <string>

using Result = std::variant<std::monostate, int, std::string>;
```

In this example, `std::monostate` provides an empty alternative for the variant.

This type is commonly used in scenarios where an alternative without state is needed.

### **Changes in C++26**

In C++26, `std::monostate` is moved to the `<utility>` header.

Therefore, the new header can be included directly when using this type:

```cpp
#include <utility>
#include <variant>
#include <string>

using Result = std::variant<std::monostate, int, std::string>;
```

The purpose of this change is to place the type in a more general-purpose header because `std::monostate` is not necessarily limited to the concept of variants and can also be useful as an independent empty type.

An important point is that moving it to `<utility>` does not mean that `std::monostate` is no longer available for use with `<variant>`.

## **Understanding Lock-Free and Lock-Based Implementations**

One of the most important topics in concurrent system design is the difference between Lock-Free and Lock-Based implementations.

The existence of `std::atomic` does not guarantee that all its operations will be implemented without locks.

### **The Concept of Lock-Free**

A Lock-Free operation guarantees that, at the system-wide level, at least one thread can make progress.

This guarantee does not necessarily mean that every individual thread is guaranteed to make progress.

In contrast, Wait-Free provides a stronger guarantee: every thread can complete its operation within a bounded number of steps.

### **Lock-Free vs. Lock-Based**

| Feature                              | Lock-Free                         | Lock-Based               |
| ------------------------------------ | --------------------------------- | ------------------------ |
| Use of internal mutexes              | No                                | Usually yes              |
| Possibility of a blocked thread      | Restricted at the operation level | Yes                      |
| System-wide progress guarantee       | Yes                               | No                       |
| Individual thread progress guarantee | No                                | No                       |
| Hardware dependency                  | Usually high                      | Lower                    |
| Suitable for high contention         | Not necessarily                   | Depends on the situation |

### **Why Is Atomic Not Always Lock-Free?**

Some atomic types may not be natively supported by a particular architecture.

For example, an atomic operation on a large data type may require an internal lock.

In such cases, the operation remains atomic from the programmer's perspective, but its implementation is not necessarily lock-free.

### **Checking Lock-Free Behavior**

The following APIs can be used to check whether an atomic object is lock-free:

```cpp
#include <atomic>
#include <iostream>

int main() {
    std::atomic<long long> value{0};

    if (value.is_lock_free()) {
        std::cout << "Lock-free\n";
    } else {
        std::cout << "Not lock-free\n";
    }
}
```

An important detail is that the result of this check may depend on the architecture, ABI, and standard library implementation.

### **Relationship Between Lock-Free and Atomic Reduction**

In C++26, atomic reduction operations must be lock-free for use in certain unsequenced execution contexts.

This requirement helps prevent synchronization and forward-progress problems.

Therefore, when designing algorithms that use `par_unseq`, we must consider more than whether an operation is atomic.

## **Understanding Contention and Cache-Line Effects**

One of the major problems in multithreaded systems is contention over shared data.

Even when all operations are atomic and lock-free, application performance can still decrease significantly.

### **The Concept of Contention**

Suppose several threads need to increment the same shared atomic counter.

```cpp
std::atomic<int> counter{0};
```

Each thread must compete with the others for access to the same memory location.

In multiprocessor architectures, this may cause repeated transfers of cache-line ownership between different CPU cores.

This problem is known as Cache-Line Contention.

### **The Concept of False Sharing**

Sometimes two independent variables are located next to each other in memory but occupy the same cache line.

In this situation, even if threads operate on different variables, their modifications may cause repeated cache-line transfers between CPU cores.

This phenomenon is known as False Sharing.

Example:

```cpp
#include <atomic>

struct Counters {
    std::atomic<int> first{0};
    std::atomic<int> second{0};
};

Counters counters;
```

The `first` and `second` members may occupy the same cache line.

If two independent threads operate on these counters, false sharing may occur.

### **Using Padding as a Solution**

One possible solution is to separate the cache lines used by different counters.

Since C++17, `std::hardware_destructive_interference_size` can be used for this purpose.

```cpp
#include <atomic>
#include <new>

struct alignas(std::hardware_destructive_interference_size) PaddedCounter {
    std::atomic<int> value{0};
};

struct Counters {
    PaddedCounter first;
    PaddedCounter second;
};
```

In this example, each counter uses suitable alignment to reduce destructive cache-line interference.

However, this constant is an implementation-defined guideline for appropriate spacing and should not necessarily be assumed to equal the actual cache-line size on every hardware platform.

### **Local Reduction Instead of Shared Atomic Operations**

One effective way to reduce contention is to let each thread perform its calculations locally before transferring the result to a shared variable.

For example, instead of performing an atomic increment for every element:

1. Each thread calculates the number of its own elements.
2. It stores the result locally.
3. At the end, it adds the local result to the shared counter only once.

This approach reduces the number of atomic operations.

Atomic Reduction in C++26 can help optimize such algorithms further.

## **Important Considerations About Data Races and Memory Ordering**

Using atomic operations correctly is not limited to selecting an appropriate function.

When designing a concurrent algorithm, we must be able to reason about the relationships between operations performed by different threads.

### **The Difference Between Atomicity and Synchronization**

Atomicity guarantees that an operation on an atomic variable is performed indivisibly.

However, this property alone does not guarantee that other data accessed by one thread will become visible to another thread.

For example:

```cpp
#include <atomic>

int data = 0;
std::atomic<bool> ready{false};

void producer() {
    data = 100;

    ready.store(true, std::memory_order_relaxed);
}

void consumer() {
    while (!ready.load(std::memory_order_relaxed)) {
    }

    int result = data;
}
```

This code contains a data race.

The reason is that Relaxed operations do not establish the synchronization relationship required to protect access to `data`.

### **Correct Use of Release and Acquire**

A correct version is:

```cpp
#include <atomic>

int data = 0;
std::atomic<bool> ready{false};

void producer() {
    data = 100;

    ready.store(true, std::memory_order_release);
}

void consumer() {
    while (!ready.load(std::memory_order_acquire)) {
    }

    int result = data;
}
```

In this example:

- The producer thread writes the data first.
- It then publishes the ready state using Release.
- The consumer thread observes the ready state using Acquire.
- If the Load observes the value published by the corresponding Store, operations preceding the Release become visible to the receiving thread.

Therefore, accessing `data` no longer introduces a data race.

### **The Importance of Choosing the Appropriate Memory Ordering**

Using `memory_order_seq_cst` is the simplest starting point for designing many atomic algorithms.

However, in performance-critical algorithms, weaker ordering options such as Relaxed or combinations of Acquire and Release may be more appropriate.

The important point is that memory ordering should be selected based on a correctness argument for the algorithm, not merely to increase performance.

### **A Common Mistake When Using Relaxed**

Many programmers assume that Relaxed is always sufficient when working with a shared counter.

This assumption is correct only when the atomic operation is used exclusively to update that counter and no other synchronization depends on it.

If the atomic value is used to publish or receive other data, Acquire and Release may be necessary.

## **Comparison of New and Existing Features**

The main C++26 changes can be summarized as follows:

| Feature                        | Before C++26                                   | C++26 Improvement                             |
| ------------------------------ | ---------------------------------------------- | --------------------------------------------- |
| Atomic Minimum                 | Required a CAS loop or an alternative approach | `fetch_min`                                   |
| Atomic Maximum                 | Required a CAS loop or an alternative approach | `fetch_max`                                   |
| Floating-Point Min/Max         | No corresponding set of atomic operations      | Specialized Min/Max operations                |
| Atomic Reduction               | Limited to RMW operations that include a Read  | `store_*` operations                          |
| Object address in atomic_ref   | No direct API                                  | `address()`                                   |
| constexpr Atomic               | Significant limitations                        | Broader support                               |
| cv-qualified Atomic Types      | Restrictions and ambiguities                   | More clearly defined rules                    |
| memory_order_consume           | Complex semantics                              | Deprecated and defanged                       |
| std::monostate                 | Provided by `<variant>`                        | Moved to `<utility>`                          |
| Atomic operations in par_unseq | Restrictions on operations involving Reads     | Lock-Free Modify-Write operations can be used |

## **Important Considerations for Real-World Projects**

The new C++26 features provide developers with important concurrency capabilities. However, using them correctly requires attention to several considerations.

### **Choosing Operations Based on Their Semantics**

We should not select an operation based solely on its name.

For example:

- `fetch_add` is appropriate when the previous value is needed.
- `store_add` is appropriate when only the atomic value needs to be updated.
- `fetch_fminimum` is appropriate when IEEE 754 NaN behavior matters.
- `fetch_fminimum_num` is appropriate when NaN should be treated as missing data.

### **Paying Attention to Memory Ordering**

The new atomic operations still follow the rules of the memory model.

Therefore, introducing a new API does not eliminate the need to reason about synchronization.

### **Measuring Actual Performance**

We should not assume that `store_add` will be faster than `fetch_add` on every processor.

The main advantage of this feature is that it gives implementations the opportunity to use native hardware atomic reduction instructions on platforms that support them.

On other architectures, implementations may use different approaches.

### **Checking Compiler and Standard Library Support**

The existence of a feature in the standard does not necessarily mean that it is available in every compiler or standard library version.

Therefore, when using C++26 features, the following should be checked:

- Compiler version.
- Standard library version.
- Implementation status of the required feature.
- Relevant feature-test macros.
- Hardware support for the required operations.

The following resources can be used to check implementation support:

- [C++26 Compiler Support](https://en.cppreference.com/w/cpp/compiler_support/26?utm_source=chatgpt.com)
- [std::atomic Reference](https://en.cppreference.com/w/cpp/atomic/atomic?utm_source=chatgpt.com)
- [std::atomic_ref Reference](https://en.cppreference.com/w/cpp/atomic/atomic_ref?utm_source=chatgpt.com)

## **WG21 Standardization Proposals and References**

The changes discussed in this article are based on the following proposals:

| Proposal                                                    | Subject                                     |
| ----------------------------------------------------------- | ------------------------------------------- |
| [P0493R5](https://wg21.link/P0493R5?utm_source=chatgpt.com) | Atomic Minimum/Maximum                      |
| [P3008R6](https://wg21.link/P3008R6?utm_source=chatgpt.com) | Atomic Floating-Point Min/Max               |
| [P3111R8](https://wg21.link/P3111R8?utm_source=chatgpt.com) | Atomic Reduction Operations                 |
| [P2835R7](https://wg21.link/P2835R7?utm_source=chatgpt.com) | Expose std::atomic_ref's Object Address     |
| [P3309R3](https://wg21.link/P3309R3?utm_source=chatgpt.com) | Constexpr Atomic and Atomic Ref             |
| [P3323R1](https://wg21.link/P3323R1?utm_source=chatgpt.com) | cv-qualified Types in Atomic and Atomic Ref |
| [P3475R1](https://wg21.link/P3475R1?utm_source=chatgpt.com) | Defang and Deprecate memory_order::consume  |
| [P0472R3](https://wg21.link/P0472R3?utm_source=chatgpt.com) | Put std::monostate in utility               |

To understand the design details and the reasoning behind the semantics of each feature, reading the original proposals is recommended.

## **Conclusion**

C++26 introduces a collection of important improvements to the Atomic and Concurrency libraries.

The main changes can be divided into three categories:

**Improvements to Atomic Capabilities:**

- Introduction of `fetch_min` and `fetch_max`.
- Addition of specialized floating-point Min/Max operations.
- Introduction of `store_add`, `store_sub`, `store_and`, `store_or`, `store_xor`, `store_min`, and `store_max`.

**Improvements to Library Infrastructure and Capabilities:**

- Introduction of `std::atomic_ref::address()`.
- Extended `constexpr` support for atomic operations.
- Improvements to cv-qualified type support.
- Moving `std::monostate` to `<utility>`.

**Improvements to the Memory Model and Performance:**

- Deprecation and defanging of `memory_order::consume`.
- Enabling the use of lock-free atomic Modify-Write operations with `par_unseq` and `unseq`.
- Providing better opportunities to use hardware atomic reduction instructions.
- Improving the conditions for performing Tree Reduction in floating-point computations.

Overall, the primary goal of these changes is not simply to introduce a few new functions. Instead, they provide a standardized and more effective way to take advantage of modern hardware capabilities, particularly in multiprocessor systems, GPUs, and High Performance Computing algorithms.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>