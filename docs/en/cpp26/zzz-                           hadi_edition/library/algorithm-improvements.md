<div align="center">

[🇺🇸 English](./algorithm-improvements.md) | [🇮🇷 فارسی](../../fa/cpp26/algorithm-improvements.md)

</div>

---

# **Algorithm and Parallel Range Improvements in C++26**

## **Introduction**

C++26 introduces several important changes to the Standard Library in addition to new language features. These changes aim to improve the programming experience, increase algorithm flexibility, and expand parallel processing capabilities.

A significant portion of these improvements focuses on three areas:

- **Algorithm invocation improvements:** Support for using list-initialization directly in algorithm arguments, without explicitly specifying template parameter types in many cases.
- **Parallel Algorithms for Ranges:** The addition of execution policy support to Ranges algorithms, enabling parallel execution of operations that were previously available only in sequential form.
- **Algorithm Function Object corrections:** More consistent behavior for certain algorithms and callable objects in the Standard Library.

These changes are particularly important for developers working with large datasets, computational workloads, Ranges-based processing pipelines, and multicore architectures.

It is important to understand that the changes discussed here primarily affect the **Standard Library**, rather than introducing new Core Language features.

## **Algorithm Invocation Changes and List-initialization**

### **The Deduction Problem with Braced Initializers**

One of the longstanding limitations of template argument deduction in C++ is that, under normal circumstances, the compiler cannot determine the type of an argument solely from a braced initializer.

For example, consider the following structure:

```cpp
struct Point {
    int x;
    int y;
};

void print(Point p);

int main() {
    print({10, 20}); // OK
}
```

In this example, because the function parameter type is already known, the compiler can convert `{10, 20}` into a `Point` object.

However, the situation is different with function templates:

```cpp
template<typename T>
void print(T value);

int main() {
    print({10, 20}); // Error
}
```

Here, the compiler cannot deduce the type of `T` from `{10, 20}`.

This behavior is related to the rules of template argument deduction. A general braced initializer such as `{10, 20}` does not have a specific type that can be used to deduce `T`.

However, this limitation does not always apply. If a template parameter has a default type, a braced initializer can be used:

```cpp
template<typename T = Point>
void print(T value);

int main() {
    print({10, 20}); // OK
}
```

In this case, because the compiler cannot deduce `T`, it uses the default type, `Point`.

### **The P2248R8 Solution**

The proposal [P2248R8 – Enabling list-initialization for algorithms](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2248r8.html?utm_source=chatgpt.com) was introduced to address this limitation in several Standard Library functions.

The main idea is to provide suitable default types for template parameters corresponding to value-like arguments.

This allows the type of the relevant parameter to be determined from other template parameters, such as an iterator or range type.

For example, before this change, the following use of `std::find` was not possible:

```cpp
#include <algorithm>
#include <complex>
#include <vector>

int main() {
    std::vector<std::complex<double>> numbers{
        {1.0, 2.0},
        {3.0, 4.0}
    };

    auto it = std::find(
        numbers.begin(),
        numbers.end(),
        {1.0, 2.0}
    );
}
```

The reason for the error was that the type `T` in the previous signature of the algorithm `std::find` had to be deduced from the third argument. However, a braced initializer does not provide enough information for this deduction.

With the changes introduced by P2248R8, the type of `T` is obtained by default from the iterator's `value_type`:

```cpp
template<class InputIterator,
         class T = typename std::iterator_traits<InputIterator>::value_type>
constexpr InputIterator find(
    InputIterator first,
    InputIterator last,
    const T& value
);
```

The compiler can now determine the type of `T` from the iterator and convert `{1.0, 2.0}` into a `std::complex<double>`.

Consequently, the previous code can be used without explicitly specifying the `std::complex<double>` type.

### **The Impact on Ranges Algorithms**

This change is not limited to classic algorithms. The Ranges versions are also affected.

In Ranges algorithms, the situation is slightly more complex because parameters such as `Proj` and iterator-related constraints are also present in the template signatures.

For example, the conceptual signature of `std::ranges::find` after this change is:

```cpp
template<
    std::input_iterator I,
    std::sentinel_for<I> S,
    class Proj = std::identity,
    class T = std::projected_value_t<I, Proj>
>
requires std::indirect_binary_predicate<
    std::ranges::equal_to,
    std::projected<I, Proj>,
    const T*
>
constexpr I find(
    I first,
    S last,
    const T& value,
    Proj proj = {}
);
```

Two important points should be noted here:

- The type `T` is deduced by default from the type of the value obtained after applying the projection to the input elements.
- The order of template parameters has been changed to allow a default type to be specified for `T`.

The use of `projected_value_t` also helps ensure that the expected value type accounts for the projection, rather than always relying directly on the iterator's `value_type`.

For example:

```cpp
#include <algorithm>
#include <vector>

struct Point {
    int x;
    int y;
};

int main() {
    std::vector<Point> points{
        {10, 20},
        {30, 40},
        {50, 60}
    };

    auto it = std::ranges::find(
        points,
        {30, 40}
    );
}
```

In this example, the expected value type is determined from the input Range, eliminating the need to explicitly write `Point{30, 40}`.

### **Algorithms and Functions Affected by P2248R8**

The changes introduced by this proposal are not limited to `find`. Several other algorithms and Container-related functions also benefit from this capability.

The most important groups include:

| Category                 | Example Functions                               |
| ------------------------ | ----------------------------------------------- |
| Searching                | `find`, `find_if`, `lower_bound`, `upper_bound` |
| Counting                 | `count`, `count_if`                             |
| Pattern searching        | `search`, `search_n`                            |
| Replacement              | `replace`, `replace_if`                         |
| Copying with replacement | `replace_copy`, `replace_copy_if`               |
| Assignment               | `fill`, `fill_n`                                |
| Removal                  | `remove`, `remove_if`                           |
| Comparison               | `equal`, `mismatch`                             |
| Folding                  | `fold_left`, `fold_right`                       |
| Container Erasure        | `std::erase`, `std::erase_if`                   |

Note that this table presents important groups of affected functions rather than an exhaustive list of every modified signature.

### **Completing the Changes with P3217R0 and P3787R2**

After P2248R8 was adopted, it became apparent that two groups of related functions had been omitted from the original changes.

**P3217R0**

The proposal [P3217R0 – Adjoints to Enabling list-initialization for algorithms: find_last](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3217r0.html?utm_source=chatgpt.com) addresses this issue for the `std::ranges::find_last` family.

For example, this algorithm should also be able to determine the type of the searched value from the input Range:

```cpp
#include <algorithm>
#include <vector>

int main() {
    std::vector<int> values{1, 2, 3, 2, 4};

    auto it = std::ranges::find_last(
        values,
        {2}
    );
}
```

In this example, the type of the searched value is determined from the Range's element type.

**P3787R2**

The proposal [P3787R2 – Adjoints to Enabling list-initialization for algorithms: uninitialized_fill](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3787r2.html?utm_source=chatgpt.com) extends the same approach to the `uninitialized_fill` and `uninitialized_fill_n` algorithm families.

For example, the conceptual signature of one of these functions is:

```cpp
template<
    std::nothrow_forward_iterator I,
    class T = std::iter_value_t<I>
>
requires std::constructible_from<
    std::iter_value_t<I>,
    const T&
>
constexpr I uninitialized_fill(
    I first,
    std::nothrow_sentinel_for<I> auto last,
    const T& value
);
```

Here, the type `T` is obtained by default from the iterator's value type.

This change is important from a design perspective because Uninitialized Memory Algorithms also benefit from the same consistent approach to receiving values.

Another point is that P3787R2 also updates the feature-test macro associated with this capability.

### **Limitations and Important Considerations**

This capability does not mean that the compiler can deduce the type of every braced initializer in every template.

For example, the following code still has the same problem:

```cpp
template<typename T>
void process(T value);

int main() {
    process({10, 20}); // Error
}
```

This is because the function does not provide a default type for `T`.

It is also important to understand that braced initializers are still subject to the rules of list-initialization. Therefore, restrictions such as narrowing conversions still apply.

For example:

```cpp
struct Data {
    int value;
};

Data d{3.14}; // Error: narrowing conversion
```

**Summary:** The changes introduced by P2248R8 and its follow-up proposals do not add new capabilities to the Core Language. Instead, they simplify the use of list-initialization across many Standard Library algorithms by modifying their signatures.

## **Extending Parallel Algorithms to Ranges**

### **The Lack of Execution Policy Support in Ranges**

Parallel Algorithms have been part of the Standard Library since C++17.

These algorithms support Execution Policies, allowing implementations to change the execution model from strictly sequential execution to parallel or unsequenced execution.

For example:

```cpp
#include <algorithm>
#include <execution>
#include <vector>

int main() {
    std::vector<int> values(1'000'000, 10);

    std::for_each(
        std::execution::par,
        values.begin(),
        values.end(),
        [](int& value) {
            value *= 2;
        }
    );
}
```

In this example, using `std::execution::par` allows the implementation to execute the operation in parallel.

However, with the introduction of Ranges in C++20, the algorithms acquired a different interface:

```cpp
std::ranges::for_each(
    values,
    [](int& value) {
        value *= 2;
    }
);
```

The advantage of this design is that there is no longer a need to pass the beginning and ending iterators separately.

It also allows Views to be used to create processing pipelines.

The problem was that the standard Ranges algorithms did not provide overloads based on Execution Policies.

In other words, there was no direct way to combine the following two capabilities:

- Ranges for Range- and View-based processing.
- Execution Policies for controlling parallel execution.

The proposal [P3179R9 – C++ Parallel Range Algorithms](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3179r9.html?utm_source=chatgpt.com) was introduced to address this problem and became part of the C++26 feature set.

### **Introducing Parallel Range Algorithms**

With this change, Ranges algorithms can receive an Execution Policy as their first argument.

For example:

```cpp
#include <algorithm>
#include <execution>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values(1'000'000, 10);

    std::ranges::for_each(
        std::execution::par,
        values,
        [](int& value) {
            value *= 2;
        }
    );
}
```

In this example, unlike the regular `std::ranges::for_each` overload, the first argument is an Execution Policy.

This makes it possible to benefit from both Ranges and Parallel Execution simultaneously.

### **Differences Between the New API and Traditional Parallel Algorithms**

The changes introduced by P3179R9 are not simply about adding another argument to Ranges algorithms.

The proposal makes several important design decisions:

| Feature                  | Traditional Parallel Algorithms          | New Parallel Range Algorithms                            |
| ------------------------ | ---------------------------------------- | -------------------------------------------------------- |
| Introduction             | C++17                                    | C++26                                                    |
| Execution Policy support | Yes                                      | Yes                                                      |
| Range input              | No, iterator-based                       | Yes                                                      |
| Sentinel support         | No separate Range-based interface        | Yes                                                      |
| Iterator requirements    | At least Forward Iterator                | Random Access Iterator                                   |
| Range requirements       | No equivalent new Range-size restriction | Sized and Bounded                                        |
| Algorithm results        | Depends on the algorithm                 | Depends on the Ranges version, with specific adjustments |

An important point is that Parallel Range Algorithms have additional requirements compared with sequential Ranges algorithms to support efficient work partitioning.

### **Supported Execution Policies**

The new algorithms support the same four standard Execution Policies introduced in C++17:

| Execution Policy            | Behavior                                  |
| --------------------------- | ----------------------------------------- |
| `std::execution::seq`       | Sequential and Sequenced execution        |
| `std::execution::par`       | Allows parallel execution                 |
| `std::execution::unseq`     | Allows unsequenced execution              |
| `std::execution::par_unseq` | Allows parallel and unsequenced execution |

These policies define the execution model of an algorithm, but they do not guarantee that every implementation will necessarily use multiple threads or SIMD.

For example, `std::execution::par` allows the implementation to execute operations in parallel, but it does not guarantee that all CPU cores will be utilized.

Implementations can also provide their own custom Execution Policies.

## **Iterator and Range Requirements for Parallel Execution**

### **Why Are Random Access Iterators Required?**

One important difference between the new Parallel Range Algorithms and sequential Ranges algorithms is the requirement for Random Access.

Sequential algorithms can perform many operations using Input Iterators or Forward Iterators.

However, when executing in parallel, dividing the data into independent sections becomes important.

Suppose we have a Range containing one million elements.

For parallel execution, we can divide it into several sections:

**Dividing a Range into Four Processing Sections**

```plaintext
+----------------+----------------+----------------+----------------+
|    Section 1   |    Section 2   |    Section 3   |    Section 4   |
|   250,000      |   250,000      |   250,000      |   250,000      |
|   elements     |   elements     |   elements     |   elements     |
+----------------+----------------+----------------+----------------+

       Worker 1        Worker 2        Worker 3        Worker 4
```

This is a conceptual illustration of work partitioning. The implementation determines the actual number of workers and the size of each section.

To perform this kind of operation, knowing the positions of elements and being able to access different sections of the Range directly is very useful.

For this reason, P3179R9 requires Random Access Iterators and Random Access Ranges for its parallel algorithms.

For example:

- `std::vector` is suitable.
- `std::array` is suitable.
- `std::span` is suitable.
- `std::list` is not suitable.
- `std::forward_list` is not suitable.

Note that this restriction applies to the new Parallel Range Algorithms and should not be generalized to all Ranges algorithms.

### **The Sized and Bounded Range Requirements**

Sequential Ranges algorithms can use unbounded Ranges in certain situations.

For example:

```cpp
#include <ranges>

auto numbers = std::views::iota(0);
```

This View generates an unbounded sequence of integers.

Such a Range is useful for certain sequential algorithms. However, an unknown number of elements creates difficulties for parallel execution.

When distributing work among multiple workers, knowing the size of the processing domain in advance is beneficial.

For this reason, Parallel Range Algorithms require Ranges that:

- Provide Random Access.
- Are Sized.
- Have a well-defined processing boundary.

This is also important for Output Ranges.

For example, suppose we want to process one million elements, but the output storage has a capacity of only 500,000 elements.

The algorithm must be able to recognize this limitation and avoid writing beyond the output boundary.

### **Using Output Ranges Instead of Output Iterators**

One important design decision in P3179R9 is that Range-based overloads receive an Output Range rather than merely an Output Iterator.

For example, with the sequential API, we can write:

```cpp
std::ranges::transform(
    input,
    output.begin(),
    [](int value) {
        return value * 2;
    }
);
```

However, with the new parallel API, the general form is:

```cpp
std::ranges::transform(
    std::execution::par,
    input,
    output,
    [](int value) {
        return value * 2;
    }
);
```

Here, `output` is a Range with a specified size.

This design helps the algorithm determine the output boundaries in advance.

An important point is that if the output capacity is smaller than the number of input elements, the algorithm can process only part of the input and return iterators indicating the stopping positions.

## **Return Types in Parallel Range Algorithms**

### **Differences in the Behavior of for_each**

In the sequential Ranges version, `std::ranges::for_each` returns a Result Object containing the final iterator and the Function Object.

However, in the proposed parallel version, the return behavior is simpler.

For example:

```cpp
auto result = std::ranges::for_each(
    std::execution::par,
    values,
    [](int& value) {
        value *= 2;
    }
);
```

In the parallel version, the return value is an iterator, and the Function Object is not returned as part of the result.

This decision makes sense given the nature of parallel execution. Multiple copies or instances of the Callable may be used across different parts of the operation, so the concept of returning a single final Function Object is not equally meaningful as it is in sequential execution.

### **Handling Incomplete Output**

In algorithms such as `transform`, the size of the Output Range may be smaller than the size of the Input Range.

For example:

```cpp
#include <algorithm>
#include <execution>
#include <vector>

int main() {
    std::vector<int> input{1, 2, 3, 4, 5, 6};
    std::vector<int> output(3);

    auto result = std::ranges::transform(
        std::execution::par,
        input,
        output,
        [](int value) {
            return value * 10;
        }
    );
}
```

In this example, the Output Range has a capacity of only three elements.

Therefore, the algorithm cannot place all six input elements into the output.

Under these circumstances, the result can provide information about the stopping positions in the input and output.

This is particularly important for algorithms that operate on two or more Input Ranges and one Output Range.

### **Adjusting Return Types in reverse_copy and rotate_copy**

The proposal [P3709R2 – Reconsider parallel ranges::rotate_copy and ranges::reverse_copy](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3709r2.html?utm_source=chatgpt.com) addresses an important adjustment to the Return Types of parallel Ranges algorithms.

To understand the problem, we need to examine the behavior of two algorithms.

**The reverse_copy Algorithm**

This algorithm copies the input elements into the output in reverse order.

Suppose the input is:

```plaintext
Input:
1 2 3 4 5 6

Output:
6 5 4 3 2 1
```

If the output storage can hold only three elements, the algorithm starts processing from the end of the input.

As a result, the stopping position in the input will not necessarily be `last`.

**The rotate_copy Algorithm**

This algorithm copies elements into a new order based on the `middle` position.

For example:

```plaintext
Input:
1 2 3 4 5 6

middle:
4

Output:
4 5 6 1 2 3
```

If the Output Range does not have enough capacity, the algorithm may process part of the first input section and part of the second input section.

Consequently, a single iterator is not sufficient to represent all the information about the stopping positions.

For this reason, P3709R2 adjusts the Return Type design of these two algorithms so that stopping positions in different input sections can be reported more accurately.

In `reverse_copy`, information about the input and output positions is preserved. In `rotate_copy`, two stopping positions are provided for the two input sections.

This adjustment makes algorithm behavior more predictable when the output does not have sufficient capacity.

## **Exception Handling and the Limitations of Parallel Execution**

### **Exception Behavior in Parallel Algorithms**

One of the most important considerations when using Parallel Algorithms is how exceptions are handled.

In sequential execution, if a Function Object throws an exception that is not handled within the function, the exception can propagate to the caller.

However, the situation is different in parallel execution.

The general behavior for standard Execution Policies is as follows:

| Execution Policy | Behavior of an Uncaught Exception                                  |
| ---------------- | ------------------------------------------------------------------ |
| `seq`            | The exception propagates to the caller.                            |
| `par`            | If an exception escapes an invocation, `std::terminate` is called. |
| `unseq`          | `std::terminate` is called.                                        |
| `par_unseq`      | `std::terminate` is called.                                        |

There is one important exception: if the exception is of type `std::bad_alloc`, the Standard provides special handling, and it can propagate to the caller.

Therefore, we should not assume that a `try/catch` block in the main thread can handle every exception generated during parallel execution.

For example, the following code is not an appropriate pattern for handling errors in a parallel algorithm:

```cpp
#include <algorithm>
#include <execution>
#include <stdexcept>
#include <vector>

int main() {
    std::vector<int> values(1000);

    try {
        std::for_each(
            std::execution::par,
            values.begin(),
            values.end(),
            [](int& value) {
                if (value == 0) {
                    throw std::runtime_error("Invalid value");
                }
            }
        );
    }
    catch (const std::exception& e) {
        // This does not catch an exception escaping
        // from a parallel algorithm invocation.
    }
}
```

In this example, if an exception escapes an invocation of the parallel algorithm, the usual behavior for `par` is to call `std::terminate`.

For this reason, it is better to identify predictable errors within the processing operation and record them using a non-throwing mechanism.

### **Cancellation in Parallel Algorithms**

Another important topic when working with Parallel Algorithms is the distinction between early termination and cancellation.

In many sequential algorithms, processing can stop as soon as a result is found.

For example, `find` can stop searching after locating the requested element.

However, in parallel execution, multiple workers may be processing different sections of the data simultaneously.

Consequently, when one worker finds the desired result, other workers may still be executing their operations.

The standard Parallel Range Algorithms do not introduce a general-purpose API for manual cancellation, such as a cancellation token that can be passed to an algorithm.

Therefore, we should not assume that finding a result in one worker necessarily causes all other parallel operations to stop immediately.

It is also important to distinguish between two concepts:

- **Early Termination:** Stopping an algorithm when its semantics allow it.
- **Cancellation:** Explicitly requesting that an operation currently in progress be canceled.

These two concepts are not equivalent.

When designing parallel operations that require actual cancellation, other appropriate mechanisms should be considered, such as approaches based on `std::jthread`, `std::stop_token`, or facilities related to Senders and Receivers.

### **Forward Progress and Unsequenced Execution**

Another important topic is Forward Progress.

When working with parallel algorithms, developers must understand that operations performed by multiple workers do not necessarily execute in a specific order.

For example:

```cpp
std::ranges::for_each(
    std::execution::par,
    values,
    [](int& value) {
        process(value);
    }
);
```

We must not assume that elements will always be processed from beginning to end in their original order.

We must also not assume that each element will necessarily be processed by a specific thread.

Additional restrictions apply to `unseq` and `par_unseq`.

In particular, under `par_unseq`, operations may execute in an unsequenced manner and, in some implementations, may use vectorization.

For this reason, the following operations can cause problems:

- Using Mutexes and Blocking Synchronization within unsequenced operations.
- Waiting for another thread to finish its work.
- Depending on the execution order of elements.
- Accessing shared variables without proper synchronization.
- Performing operations that are non-repeatable or depend on shared state.

For example, the following code is not appropriately designed for parallel execution:

```cpp
#include <algorithm>
#include <execution>
#include <vector>

int main() {
    std::vector<int> values(1000);

    int counter = 0;

    std::for_each(
        std::execution::par,
        values.begin(),
        values.end(),
        [&](int&) {
            ++counter;
        }
    );
}
```

In this example, multiple workers may attempt to modify `counter` simultaneously.

This causes a Data Race and Undefined Behavior.

A simple solution is to use an Atomic variable:

```cpp
#include <algorithm>
#include <atomic>
#include <execution>
#include <vector>

int main() {
    std::vector<int> values(1000);

    std::atomic<int> counter = 0;

    std::for_each(
        std::execution::par,
        values.begin(),
        values.end(),
        [&](int&) {
            counter.fetch_add(1, std::memory_order_relaxed);
        }
    );
}
```

However, making an operation atomic does not necessarily make it efficient.

If many workers continuously modify the same shared Atomic variable, Contention may occur and reduce program performance.

In many cases, it is better for each worker to calculate its own local result and combine the results at the end.

## **Algorithm Function Object Corrections in C++26**

### **Understanding Niebloids in Ranges**

In C++20, algorithms in the `std::ranges` namespace have a special property related to Name Lookup.

For example:

```cpp
using namespace std::ranges;

std::vector<int> values{1, 2, 3};

find(
    values.begin(),
    values.end(),
    2
);
```

In this example, the call to `find` resolves to `std::ranges::find`, rather than `std::find`.

This behavior results from a specific restriction involving Argument-Dependent Lookup, or ADL.

In particular, the entities associated with Ranges algorithms:

- Are not found by ADL.
- When found through unqualified name lookup, inhibit ADL for the same function call.

In the C++ literature, these entities were commonly referred to as **Niebloids**.

An interesting point is that Niebloids are generally implemented as Function Objects in major compiler implementations. However, the previous standard wording described them as a special form of Function Template.

This difference created some ambiguities in the Standard Specification.

### **P3136R1 and the Introduction of Algorithm Function Objects**

The proposal [P3136R1 – Retiring niebloids](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3136r1.html?utm_source=chatgpt.com) was introduced to address this situation.

Instead of continuing to use the term Niebloid, this proposal formally describes the behavior of these entities under the name **Algorithm Function Objects**.

In this design, an Algorithm Function Object is a type of Customization Point Object (CPO) specified through one or more Function Templates.

In other words, the name used by the programmer to invoke an algorithm actually refers to a Function Object.

For example:

```cpp
auto operation = std::ranges::find;

std::vector<int> values{10, 20, 30};

auto result = operation(
    values,
    20
);
```

In this example, the name `std::ranges::find` refers to a Function Object that can be assigned to a variable and invoked later.

This differs from the traditional understanding of a Function Template that is used directly as a template function.

### **Benefits of Algorithm Function Objects**

One problem with the previous design was that some Ranges algorithms were not described in the Standard as being sufficiently similar to ordinary Function Objects.

For example, using them directly in certain contexts could encounter limitations depending on the implementation.

Consider the following code:

```cpp
#include <functional>
#include <ranges>
#include <vector>

int main() {
    auto transform1 =
        std::views::transform(std::ranges::size);

    auto transform2 =
        std::views::transform(std::ranges::distance);

    auto transform3 =
        std::views::transform(
            std::ref(std::ranges::distance)
        );
}
```

The idea is to allow algorithms and Ranges operations to be used like other Callable Objects in View-based pipelines.

By formally specifying these algorithms as Function Objects, their Copyability and usage behavior in different contexts become more consistent with the actual behavior of common implementations.

### **Relationship with Customization Point Objects**

In Standard Library design, it is important to distinguish between a Function Object and a Customization Point Object.

Not every Function Object is necessarily a Customization Point Object.

However, according to P3136R1, an Algorithm Function Object is defined as a CPO.

This does not mean that Ranges algorithms automatically become customizable through ADL.

In fact, their behavior of not participating in ADL is preserved.

Therefore, we should not assume that this change makes it possible to define a custom version of `std::ranges::find` in a namespace associated with user-defined types.

P3136R1 should also not be confused with the changes related to Execution Policies.

This proposal primarily concerns the formal specification and description of algorithmic entities, rather than introducing a new system for Parallel Execution.

## **Practical Examples and Combining the New Capabilities**

### **Parallel Processing with Ranges and Views**

One of the most important benefits of combining Ranges and Parallel Algorithms is the ability to process Views directly without converting them into new Containers.

For example, suppose we have a large collection of numbers and want to process only the even numbers.

With a traditional approach, we might first store the selected elements in a new Container and then execute a parallel algorithm on it.

However, Views allow us to create a processing pipeline:

```cpp
#include <algorithm>
#include <execution>
#include <ranges>
#include <vector>

int main() {
    std::vector<int> values(1'000'000);

    auto evenNumbers =
        values
        | std::views::filter([](int value) {
              return value % 2 == 0;
          });

    std::ranges::for_each(
        std::execution::par,
        evenNumbers,
        [](int& value) {
            value *= 2;
        }
    );
}
```

In this example, `evenNumbers` is a Filter View.

However, there is an important point:

**This example, as written, is not compatible with the requirements of standard Parallel Range Algorithms.**

The reason is that `filter_view` is not necessarily a Random Access Range.

This example is useful for illustrating the conceptual combination of Views and Parallel Algorithms, but actual execution requires a View that satisfies the Random Access and Sized requirements.

For example, we can use `std::views::iota` with a specified boundary:

```cpp
#include <algorithm>
#include <execution>
#include <ranges>
#include <span>
#include <vector>

int main() {
    std::vector<int> values(1'000'000, 10);

    std::span<int> data = values;

    auto indices =
        std::views::iota(
            std::size_t{0},
            data.size()
        );

    std::ranges::for_each(
        std::execution::par,
        indices,
        [&data](std::size_t index) {
            data[index] *= 2;
        }
    );
}
```

In this example:

- `std::views::iota` creates a Range with a specified boundary.
- The resulting Range provides Random Access and is Sized.
- Each operation works on an independent index.
- Each worker can process a different section of the array.

This pattern is useful for parallel processing of data stored in `std::vector` and `std::span`.

### **Parallel Matrix Transpose**

One interesting example discussed in P3179R9 is using Parallel Range Algorithms to transpose a matrix.

Suppose we have a matrix with dimensions \\(N \times M\\).

Our goal is to produce a matrix with dimensions \\(M \times N\\).

The fundamental relationship is:

\\[ B[j][i] = A[i][j] \\]

For this purpose, we can use `std::mdspan` and `std::views::cartesian_product`.

```cpp
#include <algorithm>
#include <execution>
#include <mdspan>
#include <ranges>
#include <tuple>

template<typename T>
void transpose(
    std::mdspan<T, std::dextents<std::size_t, 2>> input,
    std::mdspan<T, std::dextents<std::size_t, 2>> output
) {
    auto indices = std::views::cartesian_product(
        std::views::iota(
            std::size_t{0},
            input.extent(0)
        ),
        std::views::iota(
            std::size_t{0},
            input.extent(1)
        )
    );

    std::ranges::for_each(
        std::execution::par,
        indices,
        [&](auto index) {
            auto [i, j] = index;

            output[j, i] = input[i, j];
        }
    );
}
```

In this example:

- `std::mdspan` is used to represent the matrix.
- `std::views::iota` generates the index ranges.
- `std::views::cartesian_product` creates all possible pairs of indices.
- `std::ranges::for_each` uses an Execution Policy to perform the Transpose operation in parallel.

The important point is that each pair `(i, j)` must map to an independent output location to avoid Data Races.

In this example, each output element is written by only one operation. Therefore, provided that the Layout is valid and there is no problematic Aliasing, the write operations are independent.

In a real implementation, Cache Locality must also be considered. Parallelizing a Transpose operation does not necessarily result in maximum Performance because the memory access pattern can cause Cache Misses.

### **Combining Transform and Reduce**

One important application of Parallel Algorithms is performing a Map operation followed by a Reduce operation on a dataset.

Suppose we want to calculate the sum of the squares of all elements in an array:

\\[ Result = \sum\_{i=0}^{n-1} x_i^2 \\]

One approach is to first square all elements using `transform` and then calculate their sum using `reduce`.

In C++26, we can use Parallel Range Algorithms for the Transform stage and the existing Parallel Numeric Algorithms from C++17 for the Reduce stage.

```cpp
#include <algorithm>
#include <execution>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> input(1'000'000, 5);
    std::vector<int> transformed(input.size());

    std::ranges::transform(
        std::execution::par,
        input,
        transformed,
        [](int value) {
            return value * value;
        }
    );

    int result = std::reduce(
        std::execution::par,
        transformed.begin(),
        transformed.end(),
        0
    );
}
```

In this example, we have two parallel processing stages:

- First stage: Transform each element into its square.
- Second stage: Sum the transformed elements.

However, this example demonstrates the combination of the APIs, and creating an intermediate Container may introduce additional memory and Cache overhead for large datasets.

It is also important to note that P3179R9 does not introduce `std::ranges::reduce`. The existing `std::reduce` algorithm has been available since C++17, and this example continues to use its classic API.

For better Performance when needed, `std::transform_reduce` with an Execution Policy can combine Transform and Reduce into a single operation.

```cpp
#include <execution>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> values(1'000'000, 5);

    int result = std::transform_reduce(
        std::execution::par,
        values.begin(),
        values.end(),
        0,
        std::plus<>{},
        [](int value) {
            return value * value;
        }
    );
}
```

This approach can avoid creating an intermediate Container and provide more optimization opportunities for the implementation.

An important point is that in parallel Reduce operations, the order in which results are combined may differ. Therefore, for Floating-point calculations, we should not expect the result to always be exactly equal to a sequential sum.

## **Performance and Benchmarking**

### **Are Parallel Algorithms Always Faster?**

No.

Using Parallel Execution does not automatically guarantee increased performance.

For example, if an array contains only 100 elements, the overhead of work distribution, worker coordination, and result aggregation may be greater than the cost of executing the algorithm sequentially.

For this reason, Parallel Algorithms are more suitable for large workloads and operations with significant computational cost per element.

Important factors affecting Performance include:

- Number of input elements.
- Computational complexity of the operation performed on each element.
- Number of processor cores.
- Task creation and management overhead.
- Cache Locality.
- Memory Bandwidth.
- Contention.
- Vectorization capabilities.
- Cost of partitioning and combining results.

### **Comparing Sequential and Parallel Execution**

For benchmarking, we can perform the same operation in two different execution modes.

```cpp
#include <algorithm>
#include <chrono>
#include <execution>
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<double> values(10'000'000);

    std::iota(
        values.begin(),
        values.end(),
        1.0
    );

    auto operation = [](double value) {
        return value * value + value / 3.0;
    };

    auto start = std::chrono::steady_clock::now();

    double serialResult = std::transform_reduce(
        std::execution::seq,
        values.begin(),
        values.end(),
        0.0,
        std::plus<>{},
        operation
    );

    auto serialEnd = std::chrono::steady_clock::now();

    double parallelResult = std::transform_reduce(
        std::execution::par,
        values.begin(),
        values.end(),
        0.0,
        std::plus<>{},
        operation
    );

    auto parallelEnd = std::chrono::steady_clock::now();

    auto serialTime =
        std::chrono::duration<double, std::milli>(
            serialEnd - start
        ).count();

    auto parallelTime =
        std::chrono::duration<double, std::milli>(
            parallelEnd - serialEnd
        ).count();

    std::cout << "Serial: " << serialTime << " ms\n";
    std::cout << "Parallel: " << parallelTime << " ms\n";

    std::cout << "Serial result: " << serialResult << '\n';
    std::cout << "Parallel result: " << parallelResult << '\n';
}
```

This example is intended as an initial benchmark and is not sufficient for a scientifically reliable performance comparison.

For more reliable benchmarking, the following considerations should be addressed:

- Run each experiment multiple times.
- Warm up the Cache and Runtime.
- Prevent unrelated compiler optimizations from affecting the measurements.
- Use identical input data.
- Compare computational results.
- Examine memory consumption.
- Record the number of threads used, when possible.
- Evaluate Performance with different dataset sizes.

It is also important to understand that `std::execution::par` may be executed sequentially by an implementation or may use different backends for Parallel Execution.

Therefore, benchmark results obtained with one Compiler or Standard Library implementation should not be generalized to other implementations.

### **Avoiding Data Races and False Sharing**

One common mistake when designing parallel operations is considering only the logical independence of operations while ignoring memory behavior.

For example, if two workers modify two independent variables, there may be no Data Race. However, if these variables occupy the same Cache Line, False Sharing can still reduce Performance.

Special attention should also be paid to Containers such as `std::vector<bool>`.

Because this Container uses Packed Bits, it behaves differently from other `std::vector` specializations.

Consequently, writing to two different logical elements does not necessarily mean that the underlying memory accesses are independent, and Data Races may occur.

For parallel processing, it is preferable to use data structures that allow each worker to operate on an independent section of memory.

## **Limitations and Common Mistakes**

### **Assuming Guaranteed Parallel Execution**

Using `std::execution::par` does not guarantee that an algorithm will execute on every CPU core.

This policy only allows the implementation to use Parallel Execution.

### **Using an Incompatible Range**

Not every View is suitable for Parallel Range Algorithms.

For example, `std::views::filter` is not necessarily Random Access.

Therefore, before using an Execution Policy, we should verify that the View satisfies the algorithm's constraints.

### **Assuming a Specific Execution Order**

We must not depend on the order in which Callables are invoked during parallel execution.

If an algorithm requires a specific execution order to work correctly, its design should be reconsidered or sequential execution should be used.

### **Using Shared Mutable State**

Simultaneously modifying a shared variable without proper synchronization can cause a Data Race.

Even using Atomic operations is not always the best Performance solution.

### **Using Parallel Execution for Small Datasets**

In many cases, the overhead of managing parallel execution is greater than the performance benefit.

For this reason, decisions should be based on benchmarking.

### **Assuming the Availability of a Cancellation API**

Parallel Range Algorithms do not introduce a general-purpose API for immediately canceling operations in progress.

If an application's architecture requires Cancellation and operation lifecycle management, other appropriate mechanisms should be used.

## **Summary of WG21 Proposals and Changes**

The changes discussed in this article originate from several independent WG21 proposals, each improving a different aspect of the Standard Library's algorithm interface.

| Proposal | Main Topic                                       | Purpose                                                 |
| -------- | ------------------------------------------------ | ------------------------------------------------------- |
| P2248R8  | List-initialization                              | Enables braced initializers in algorithm arguments      |
| P3217R0  | `ranges::find_last`                              | Completes the list-initialization changes               |
| P3179R9  | Parallel Range Algorithms                        | Adds Execution Policy support to Ranges algorithms      |
| P3709R2  | `ranges::rotate_copy` and `ranges::reverse_copy` | Adjusts the Return Types of parallel algorithms         |
| P3136R1  | Algorithm Function Objects                       | Formalizes the behavior of algorithmic Function Objects |
| P3787R2  | `uninitialized_fill`                             | Completes list-initialization support                   |

### **Key Improvements**

- Braced initializers can be used in more Standard Library algorithms.
- The need to explicitly specify types in many algorithm invocations is reduced.
- Ranges algorithms can use standard Execution Policies.
- Combining Ranges, Views, and Parallel Execution becomes easier.
- Random Access and Sized Range requirements for parallel execution are clearly established.
- Handling output ranges with limited capacity has a more clearly defined structure.
- The behavior of algorithmic Function Objects is more clearly specified in the Standard.

Overall, these changes represent a step toward a more unified Standard Library design, particularly for applications involving large datasets and parallel processing.

## **WG21 References and Documentation**

The following resources provide access to the technical details and official proposal documents:

- [P2248R8 – Enabling list-initialization for algorithms](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2248r8.html?utm_source=chatgpt.com)
- [P3217R0 – Adjoints to Enabling list-initialization for algorithms: find_last](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3217r0.html?utm_source=chatgpt.com)
- [P3179R9 – C++ parallel range algorithms](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3179r9.html?utm_source=chatgpt.com)
- [P3709R2 – Reconsider parallel ranges::rotate_copy and ranges::reverse_copy](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3709r2.html?utm_source=chatgpt.com)
- [P3136R1 – Retiring niebloids](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3136r1.html?utm_source=chatgpt.com)
- [P3787R2 – Adjoints to Enabling list-initialization for algorithms: uninitialized_fill](https://open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3787r2.html?utm_source=chatgpt.com)

For checking compiler and Standard Library implementation support, the following resources are also useful:

- [C++ Draft](https://eel.is/c++draft/?utm_source=chatgpt.com)
- [C++ Reference – Algorithms](https://en.cppreference.com/w/cpp/algorithm.html?utm_source=chatgpt.com)
- [C++ Reference – Execution Policies](https://en.cppreference.com/w/cpp/algorithm/execution_policy_tag.html?utm_source=chatgpt.com)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>