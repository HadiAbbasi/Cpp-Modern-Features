<div align="center">

[🇺🇸 English](./constexpr-stable-sorting.md) | [🇮🇷 فارسی](../../fa/cpp26/constexpr-stable-sorting.md)

</div>

---

# **Constexpr Stable Sorting in C++26**

## **Introduction**

One of the important improvements introduced in C++26 to the Standard Library is the ability to execute several stable sorting algorithms during compile time (Constant Evaluation).

This capability is based on the standardization proposal **P2562R1 – constexpr Stable Sorting**.

Before C++26, many Standard Library algorithms, such as `std::sort`, already supported Constant Evaluation. However, several important algorithms, including `std::stable_sort`, did not provide this capability.

This limitation meant that programmers who needed to perform stable sorting at compile time had to implement their own algorithms or use alternative approaches.

With the adoption of P2562R1, this limitation is addressed, enabling the following algorithms to be used during Constant Evaluation:

- `std::stable_sort`
- `std::stable_partition`
- `std::inplace_merge`
- Their corresponding `std::ranges` overloads.

An important detail is that this change applies to the Standard Library, not to the Core Language itself. Furthermore, it only applies to overloads that do not accept an Execution Policy.

## **What Is Stable Sorting?**

To understand the importance of this capability, we first need to understand the difference between Stable Sorting and Unstable Sorting.

Suppose we have the following employee records:

| Name    | Age | Original Order |
| ------- | --- | -------------- |
| Alice   | 30  | 1              |
| Bob     | 25  | 2              |
| Charlie | 30  | 3              |
| David   | 25  | 4              |
| Eve     | 35  | 5              |

Our goal is to sort the employees by age.

### **Unstable Sorting**

With Unstable Sorting algorithms, the relative order of equivalent elements is not guaranteed to be preserved.

For example, the output might look like this:

| Name    | Age |
| ------- | --- |
| David   | 25  |
| Bob     | 25  |
| Charlie | 30  |
| Alice   | 30  |
| Eve     | 35  |

In this example, the order of Alice and Charlie has changed. Similarly, Bob and David have been reordered relative to their original positions.

This behavior is permitted by the standard because Unstable Sorting algorithms provide no guarantee about preserving the relative order of equivalent elements.

### **Stable Sorting**

In contrast, Stable Sorting guarantees that the relative order of equivalent elements is preserved.

Therefore, the output of a stable sort for the previous example would be:

| Name    | Age |
| ------- | --- |
| Bob     | 25  |
| David   | 25  |
| Alice   | 30  |
| Charlie | 30  |
| Eve     | 35  |

As you can see:

- Bob appears before David, just as in the original sequence.
- Alice appears before Charlie, just as in the original sequence.
- Only the order of groups with different ages has changed.

**Important:** Two elements do not need to be identical in every respect to be considered equivalent. They are equivalent from the comparator's perspective when the Comparator cannot determine that either element is less than the other.

More precisely, if both `comp(a, b)` and `comp(b, a)` return `false`, the two elements are considered equivalent.

## **Introducing the New C++26 Capability**

### **Introducing std::stable_sort**

The `std::stable_sort` function has been part of the Standard Library since the early versions of C++; however, starting with C++26, it can also be used during Constant Evaluation.

It is defined in the following header:

```cpp
#include <algorithm>
```

Its two primary overloads have the following signatures:

```cpp
template<class RandomIt>
constexpr void stable_sort(
    RandomIt first,
    RandomIt last
);

template<class RandomIt, class Compare>
constexpr void stable_sort(
    RandomIt first,
    RandomIt last,
    Compare comp
);
```

The main change in C++26 is the addition of `constexpr` to these two overloads.

### **Function Parameters**

- `first`: An iterator pointing to the first element of the range to be sorted.
- `last`: An iterator pointing one position past the last element of the range.
- `comp`: A function or callable object that determines the ordering of elements.

As with other Standard Library algorithms, the input range is defined as the half-open range `[first, last)`.

Therefore, the iterator represented by `last` is not included in the elements being sorted.

### **A Simple Compile-Time Example**

```cpp
#include <algorithm>
#include <array>

constexpr auto getSortedArray()
{
    std::array numbers{9, 3, 7, 1, 5, 2};

    std::stable_sort(numbers.begin(), numbers.end());

    return numbers;
}

constexpr auto sortedNumbers = getSortedArray();

static_assert(sortedNumbers[0] == 1);
static_assert(sortedNumbers[1] == 2);
static_assert(sortedNumbers[2] == 3);
static_assert(sortedNumbers[3] == 5);
static_assert(sortedNumbers[4] == 7);
static_assert(sortedNumbers[5] == 9);
```

In this example, the `getSortedArray` function is declared with `constexpr`.

When its result is used to initialize a `constexpr` variable, the compiler must perform the required computations during compilation.

Consequently, the array is also sorted at compile time.

Using `static_assert` also allows us to verify the correctness of the result during compilation.

**Note:** Simply declaring a function with `constexpr` does not mean that it will always execute at compile time. This depends on how the function is used and whether the requirements for a Constant Expression are satisfied.

## **Examining the Algorithms Covered by P2562R1**

Although the title of P2562R1 refers to Stable Sorting, its scope is not limited to `std::stable_sort`.

The proposal covers three families of Standard Library algorithms and their corresponding Ranges overloads.

### **Introducing std::stable_partition**

The `std::stable_partition` function divides a range into two groups according to a Predicate.

All elements for which the Predicate returns `true` are placed at the beginning of the range, while the remaining elements are placed afterward.

The important detail is that the relative order of elements within each group is preserved.

For example:

```cpp
#include <algorithm>
#include <array>

constexpr auto partitionNumbers()
{
    std::array numbers{1, 4, 3, 6, 5, 8, 7, 2};

    std::stable_partition(
        numbers.begin(),
        numbers.end(),
        [](int value) constexpr {
            return value % 2 == 0;
        }
    );

    return numbers;
}

constexpr auto result = partitionNumbers();

static_assert(result[0] == 4);
static_assert(result[1] == 6);
static_assert(result[2] == 8);
static_assert(result[3] == 2);
static_assert(result[4] == 1);
static_assert(result[5] == 3);
static_assert(result[6] == 5);
static_assert(result[7] == 7);
```

In this example, even numbers are moved to the beginning of the range, while odd numbers are moved to the end.

The original order of the even numbers, `4, 6, 8, 2`, is preserved. The same applies to the odd numbers.

Starting with C++26, this algorithm can also be used during Constant Evaluation.

### **Introducing std::inplace_merge**

The `std::inplace_merge` function merges two adjacent sorted ranges into a single sorted range.

Suppose a range is divided into two parts:

- The first part is already sorted.
- The second part is also already sorted.

The goal is to merge both parts into one sorted range.

For example:

```cpp
#include <algorithm>
#include <array>

constexpr auto mergeArrays()
{
    std::array numbers{1, 4, 7, 2, 3, 8};

    std::inplace_merge(
        numbers.begin(),
        numbers.begin() + 3,
        numbers.end()
    );

    return numbers;
}

constexpr auto result = mergeArrays();

static_assert(result[0] == 1);
static_assert(result[1] == 2);
static_assert(result[2] == 3);
static_assert(result[3] == 4);
static_assert(result[4] == 7);
static_assert(result[5] == 8);
```

In this example:

- The first range contains `1, 4, 7`.
- The second range contains `2, 3, 8`.
- The `middle` iterator identifies the boundary between these two ranges.

The `std::inplace_merge` function merges the two parts while preserving the relative order of equivalent elements.

Starting with C++26, this function also supports Constant Evaluation.

## **Examining the Ranges Equivalents**

One of the important design improvements in C++20 was the introduction of the Ranges Library. In addition to traditional algorithms, this library provides newer versions of algorithms using Concepts, Projections, and range-based interfaces.

P2562R1 also covers these versions.

### **Introducing std::ranges::stable_sort**

This algorithm has been available since C++20, and C++26 adds Constant Evaluation support.

Its two primary overloads are:

```cpp
namespace std::ranges {

    template<
        random_access_iterator I,
        sentinel_for<I> S,
        class Comp = ranges::less,
        class Proj = identity
    >
    requires sortable<I, Comp, Proj>
    constexpr I stable_sort(
        I first,
        S last,
        Comp comp = {},
        Proj proj = {}
    );

    template<
        random_access_range R,
        class Comp = ranges::less,
        class Proj = identity
    >
    requires sortable<iterator_t<R>, Comp, Proj>
    constexpr borrowed_iterator_t<R> stable_sort(
        R&& r,
        Comp comp = {},
        Proj proj = {}
    );

}
```

An important difference between this version and traditional `std::stable_sort` is its support for Ranges and Projections.

**What Is a Projection?**

Suppose we have a collection of employee records and want to sort them by age.

With the traditional version, we need to write a Comparator:

```cpp
#include <algorithm>
#include <array>

struct Employee
{
    int age;
    int id;
};

constexpr auto sortEmployees()
{
    std::array employees{
        Employee{30, 101},
        Employee{25, 102},
        Employee{30, 103},
        Employee{20, 104}
    };

    std::stable_sort(
        employees.begin(),
        employees.end(),
        [](const Employee& a, const Employee& b) constexpr {
            return a.age < b.age;
        }
    );

    return employees;
}

constexpr auto employees = sortEmployees();

static_assert(employees[0].id == 104);
static_assert(employees[1].id == 101);
static_assert(employees[2].id == 103);
static_assert(employees[3].id == 102);
```

However, with the Ranges version, we can directly specify that sorting should be performed based on the `age` member:

```cpp
#include <algorithm>
#include <array>

struct Employee
{
    int age;
    int id;
};

constexpr auto sortEmployees()
{
    std::array employees{
        Employee{30, 101},
        Employee{25, 102},
        Employee{30, 103},
        Employee{20, 104}
    };

    std::ranges::stable_sort(
        employees,
        {},
        &Employee::age
    );

    return employees;
}

constexpr auto employees = sortEmployees();

static_assert(employees[0].id == 104);
static_assert(employees[1].id == 101);
static_assert(employees[2].id == 103);
static_assert(employees[3].id == 102);
```

In this example:

- The second argument, `{}`, specifies that the default Comparator should be used.
- The third argument, `&Employee::age`, is a Projection.
- Instead of comparing `Employee` objects directly, the algorithm compares their `age` values.

As a result, we can sort objects by one of their members without writing a Lambda for the Comparator.

**Note:** Using a Projection does not eliminate the need for a Comparator. Both can be specified together when necessary.

### **Introducing std::ranges::stable_partition**

The Ranges version of this algorithm also supports Constant Evaluation starting with C++26.

Its primary overloads have the following signatures:

```cpp
namespace std::ranges {

    template<
        bidirectional_iterator I,
        sentinel_for<I> S,
        class Proj = identity,
        indirect_unary_predicate<projected<I, Proj>> Pred
    >
    requires permutable<I>
    constexpr subrange<I> stable_partition(
        I first,
        S last,
        Pred pred,
        Proj proj = {}
    );

    template<
        bidirectional_range R,
        class Proj = identity,
        indirect_unary_predicate<
            projected<iterator_t<R>, Proj>
        > Pred
    >
    requires permutable<iterator_t<R>>
    constexpr borrowed_subrange_t<R> stable_partition(
        R&& r,
        Pred pred,
        Proj proj = {}
    );

}
```

In this version, both a Predicate and a Projection can be used.

For example, suppose we want to move employees aged 30 or older to the beginning of the collection:

```cpp
#include <algorithm>
#include <array>

struct Employee
{
    int age;
    int id;
};

constexpr auto partitionEmployees()
{
    std::array employees{
        Employee{25, 101},
        Employee{35, 102},
        Employee{30, 103},
        Employee{20, 104}
    };

    std::ranges::stable_partition(
        employees,
        [](int age) constexpr {
            return age >= 30;
        },
        &Employee::age
    );

    return employees;
}

constexpr auto employees = partitionEmployees();

static_assert(employees[0].id == 102);
static_assert(employees[1].id == 103);
static_assert(employees[2].id == 101);
static_assert(employees[3].id == 104);
```

In this example, the Predicate receives the `age` value rather than the entire `Employee` object because the Projection extracts the required member first.

### **Introducing std::ranges::inplace_merge**

The Ranges version of `inplace_merge` also supports Constant Evaluation starting with C++26.

Unlike the traditional version, it supports Ranges and provides Comparator and Projection parameters.

An example:

```cpp
#include <algorithm>
#include <array>

constexpr auto mergeArrays()
{
    std::array numbers{1, 4, 7, 2, 3, 8};

    std::ranges::inplace_merge(
        numbers,
        numbers.begin() + 3
    );

    return numbers;
}

constexpr auto result = mergeArrays();

static_assert(std::ranges::is_sorted(result));
```

Here, `middle` specifies the boundary between the two already-sorted ranges.

**Important difference:** Unlike the traditional version, the Ranges overload that accepts a Range requires only the Range and the boundary iterator.

## **Differences Between Regular and Parallel Overloads**

An important detail of P2562R1 is that it does not make every overload of the algorithms discussed here `constexpr`.

The proposal only covers overloads that do not accept an Execution Policy.

For example, the following overloads support Constant Evaluation starting with C++26:

```cpp
std::stable_sort(first, last);

std::stable_sort(first, last, comp);
```

However, the following overload remains non-`constexpr`:

```cpp
std::stable_sort(
    std::execution::par,
    first,
    last
);
```

The reason for this limitation is that Parallel Algorithms depend on execution mechanisms and thread management, which are incompatible with the requirements of Constant Evaluation.

Therefore, we should not assume that C++26 makes all Parallel Algorithms executable at compile time.

The same limitation applies to Execution Policy overloads in the other algorithm families covered by this proposal.

## **Constant Evaluation Requirements**

Adding `constexpr` to a function does not mean that every type of input and every Comparator can be used during compile time.

Several important requirements must be satisfied.

### **Iterator Requirements**

For `std::stable_sort`, the Iterator must satisfy the `LegacyRandomAccessIterator` requirements.

This means that the algorithm requires random access to elements.

For example, the following provide suitable Iterators:

- `std::array`
- `std::vector`
- Built-in arrays
- Other Containers that provide Random Access Iterators.

However, Iterators from `std::list` and `std::forward_list` are not suitable for `std::stable_sort`.

The reason is that these Iterators do not support random access or direct movement to arbitrary positions.

In contrast, the Ranges version uses the following Concept:

`std::random_access_iterator`

For its Range overload, it also requires:

`std::random_access_range`

**Important:** `std::ranges::stable_sort` also supports Sentinels. Therefore, the Sentinel type does not necessarily have to be identical to the Iterator type.

### **Comparator Requirements**

The Comparator must be executable during compile time.

For example:

```cpp
constexpr bool compare(int a, int b)
{
    return a < b;
}
```

This Comparator is suitable for Constant Evaluation.

However, the following function is not suitable for Constant Evaluation:

```cpp
bool compare(int a, int b)
{
    return a < b;
}
```

Because `compare` is not declared `constexpr`, it cannot be executed as part of a Constant Expression.

However, this does not mean that every Comparator must explicitly be declared with the `constexpr` keyword. The actual requirement is that invoking it during Constant Evaluation must be permitted.

For Lambdas, `constexpr` Lambdas can be used:

```cpp
auto compare = [](int a, int b) constexpr {
    return a < b;
};
```

Also, since C++17, Lambdas that satisfy the necessary conditions are implicitly `constexpr`. Therefore, a simple Lambda such as the following does not need an explicit `constexpr`:

```cpp
auto compare = [](int a, int b) {
    return a < b;
};
```

### **Strict Weak Ordering Requirement**

The Comparator must satisfy the Strict Weak Ordering requirements.

This requirement is not specific to Constant Evaluation. It also applies to ordinary Runtime execution of sorting algorithms.

For example, the following Comparator is valid:

```cpp
constexpr bool compare(int a, int b)
{
    return a < b;
}
```

However, the following Comparator is incorrect:

```cpp
constexpr bool compare(int a, int b)
{
    return a <= b;
}
```

This is because it returns `true` even when comparing two equal values, violating the Strict Weak Ordering requirements.

In Stable Sorting, equivalence between elements is determined according to this relationship.

### **Requirements for Element Types**

The element type must also support the operations required by the algorithm during Constant Evaluation.

For example, a sorting algorithm may require:

- Move Construction
- Move Assignment
- Swap
- Iterator dereferencing and operations
- Element comparisons

If any of these operations cannot be performed during compile time, Constant Evaluation will fail.

We should also remember that declaring an algorithm `constexpr` does not automatically make all operations of user-defined classes `constexpr`.

## **Memory and Allocation Considerations**

One of the main challenges in implementing Stable Sorting algorithms is their potential need for temporary memory.

To understand this, we need to know that Stable Sorting algorithms commonly use Merge Sort or merging-based approaches.

### **Why Does Stable Sort Need Temporary Memory?**

In many implementations, merging two sorted ranges requires a temporary buffer.

This buffer makes it possible to move elements more efficiently.

In typical implementations, when sufficient memory is available, the comparison complexity of `std::stable_sort` is:

\\[ O(N\log N) \\]

However, when sufficient temporary memory is unavailable, the algorithm can use an alternative approach with the following complexity:

\\[ O(N\log^2 N) \\]

Therefore, access to temporary memory can have a significant impact on algorithm performance.

### **Allocation Challenges During Constant Evaluation**

In ordinary implementations, dynamic memory allocation can be performed using the library's Allocation Mechanism.

However, there are restrictions during Constant Evaluation.

Starting with C++20, Dynamic Allocation became possible during Constant Evaluation, subject to specific conditions.

For example, memory allocated during compile time must be released within the same evaluation. An unreleased dynamic allocation cannot remain part of the final Constant Expression result.

For this reason, using `std::vector` inside a `constexpr` function is possible, but a Vector containing unreleased dynamically allocated memory cannot be returned as the final result of a Constant Expression.

### **P2562R1 Implementation Strategies**

P2562R1 allows Standard Library implementers to use different approaches to provide Constant Evaluation support.

For example, an implementation can use `std::is_constant_evaluated()` to distinguish between the compile-time execution path and the ordinary Runtime execution path.

With this approach, a different algorithm that does not require Dynamic Allocation can be used during Constant Evaluation.

For example, the libstdc++ implementation of `std::stable_sort` uses a Non-Allocating path during Constant Evaluation.

This is the same path that can be used when a temporary buffer is unavailable.

Interestingly, this path can use algorithms such as Merge Without Buffer and `std::rotate`.

Therefore, adding `constexpr` support does not necessarily mean implementing an entirely new algorithm. Instead, the implementation can select an appropriate execution path depending on the type of evaluation.

### **Are All Allocations Allowed During Compile Time?**

No.

Constant Evaluation rules do not permit every type of memory allocation.

For example, the following considerations are important:

- Allocation must satisfy the requirements of Constant Evaluation.
- Allocated memory must be managed correctly throughout the same Constant Evaluation.
- The final result must not contain unreleased Dynamic Allocation.
- The Standard Library implementation must provide an execution path compatible with Constant Evaluation.

Therefore, we should not assume that every operation of a Container that became `constexpr` in C++20 can be performed without restrictions during compile time.

## **Exception Handling During Constant Evaluation**

Another important consideration is how Exceptions behave during Constant Evaluation.

In C++, a Constant Expression cannot finish with an unresolved thrown Exception.

For example, if a Comparator throws an Exception during compile-time sorting and that Exception is not handled, the Constant Expression evaluation becomes invalid.

Example:

```cpp
#include <algorithm>
#include <array>
#include <stdexcept>

constexpr auto sortNumbers()
{
    std::array numbers{5, 3, 1};

    std::stable_sort(
        numbers.begin(),
        numbers.end(),
        [](int a, int b) constexpr {
            if (a < 0 || b < 0)
                throw std::runtime_error("Invalid value");

            return a < b;
        }
    );

    return numbers;
}

constexpr auto result = sortNumbers();
```

In this example, because all values are positive, the Exception-throwing path is never executed, so there is no problem with Constant Evaluation.

However, if a negative value is present and the Comparator checks it, an unhandled Exception will make Constant Evaluation invalid.

**Note:** This does not mean that `throw` is completely forbidden inside `constexpr` functions. Since C++20, a `constexpr` function can contain paths that throw Exceptions, provided those paths are not executed during Constant Expression evaluation, or the Exception is handled in a permitted way.

## **Compile-Time Complexity and Compiler Limits**

One issue to consider when using `constexpr` algorithms is the computational cost during compilation.

During ordinary execution, the algorithm's cost is primarily paid at Runtime. However, with Constant Evaluation, this cost is transferred to the Compilation stage.

### **std::stable_sort Complexity**

The comparison complexity of `std::stable_sort` is as follows:

| Execution Conditions                | Complexity         |
| ----------------------------------- | ------------------ |
| With sufficient temporary memory    | \\(O(N\log N)\\)   |
| Without sufficient temporary memory | \\(O(N\log^2 N)\\) |

These complexities also matter during Constant Evaluation.

For example, if the number of elements is very large, the compiler must perform a substantial number of operations during compilation.

This can significantly increase Compilation time.

### **Evaluation Step Limits**

Compilers generally impose limits on Constant Evaluation to prevent excessive resource consumption.

These limits may include:

- Maximum number of operations during Constant Evaluation
- Maximum Recursive Evaluation depth
- Resource consumption limits during Compilation

The exact limits depend on the Compiler and its version.

For example, a compiler may easily sort a small array but encounter an Evaluation limit error when sorting a much larger array.

Therefore, `constexpr` support does not mean that compile-time execution has unlimited capacity.

### **Important Note About Recursive Algorithms**

Some sorting algorithms, such as Merge Sort, can be implemented recursively.

In such cases, Recursion depth may matter in addition to the number of operations.

However, the actual implementation of `std::stable_sort` is not required to use any particular recursive algorithm, and its details depend on the Implementation.

As a result, we should not make definitive claims about the Recursion depth or exact number of operations of a particular implementation without examining its Source Code.

## **Practical Applications of Constexpr Stable Sorting**

This C++26 capability can be particularly useful in projects where data is already known or can be generated during compile time.

### **Creating Compile-Time Lookup Tables**

One important application is creating sorted Lookup Tables during compile time.

Suppose a system has several Commands, each identified by a numeric ID.

We can store this information in an array and sort it by ID before the program starts.

```cpp
#include <algorithm>
#include <array>
#include <cstdint>

struct Command
{
    std::uint16_t id;
    const char* name;
};

constexpr auto createCommandTable()
{
    std::array commands{
        Command{40, "Delete"},
        Command{10, "Create"},
        Command{30, "Update"},
        Command{20, "Read"}
    };

    std::stable_sort(
        commands.begin(),
        commands.end(),
        [](const Command& a, const Command& b) constexpr {
            return a.id < b.id;
        }
    );

    return commands;
}

constexpr auto commandTable = createCommandTable();

static_assert(commandTable[0].id == 10);
static_assert(commandTable[1].id == 20);
static_assert(commandTable[2].id == 30);
static_assert(commandTable[3].id == 40);
```

In this example, the Lookup Table is available in sorted form from the beginning of the program.

The advantage is that there is no need to perform Sorting at Runtime.

However, if the goal is to perform fast lookups by ID, algorithms such as Binary Search can also be used.

### **Sorting Metadata**

Another important application is sorting Metadata.

Suppose we have a Plugin or Reflection system that generates information about classes, methods, or properties during compile time.

We may want to sort this information according to:

- Class name
- Property ID
- Data type
- Priority
- Method name
- Declaration registration order

Using `std::stable_sort`, we can sort this information during compile time.

It is important to understand that P2562R1 does not introduce Reflection into C++. This capability can simply be used alongside Reflection, Metadata generated by it, or other Compile-Time Metadata Generation techniques.

### **Preparing Deterministic Data**

Some projects require data generated during compile time to have a specific and predictable ordering.

For example:

- Generating Command tables
- Generating Serialization tables
- Preparing internal Registries
- Sorting Protocol information
- Preparing data required by State Machines

In these situations, Stable Sorting helps preserve the relative order of equivalent elements.

This can be useful for avoiding unnecessary changes in data ordering when the input is modified.

However, it is important to remember that Determinism does not depend solely on Stable Sorting. The Comparator must also behave deterministically, and the input data and other Compile-Time operations must be predictable.

## **Compile-Time vs. Runtime Sorting**

With this capability, programmers can decide at which stage sorting should take place based on the requirements of their projects.

| Feature                    | Compile-Time Sorting                   | Runtime Sorting          |
| -------------------------- | -------------------------------------- | ------------------------ |
| Execution time             | During Compilation                     | During program execution |
| Runtime CPU cost           | None                                   | Yes                      |
| Impact on Compilation time | Yes                                    | No                       |
| Support for Runtime input  | No                                     | Yes                      |
| Suitable for constant data | Yes                                    | Yes                      |
| Suitable for dynamic data  | No                                     | Yes                      |
| Evaluation Step limits     | Yes                                    | No                       |
| Requires `constexpr`       | When compile-time evaluation is needed | No                       |

### **When Is Compile-Time Sorting Appropriate?**

This capability makes sense when:

- The required data is known in advance.
- The number of elements is relatively small.
- Sorting needs to be performed only once.
- The sorted result is used in different parts of the program.
- Reducing unnecessary Runtime operations is important.

### **When Is Runtime Sorting Better?**

If data is received from files, networks, databases, or user input, Compile-Time Sorting is generally not useful.

Also, if the dataset is very large, transferring the sorting cost to compilation may significantly increase Compilation time.

In these situations, using Runtime algorithms is usually preferable.

## **Comparing std::sort and std::stable_sort**

A common mistake is to assume that `std::stable_sort` is simply another version of `std::sort`.

These two algorithms differ in their behavioral guarantees and complexity.

| Feature                                | `std::sort`              | `std::stable_sort`                      |
| -------------------------------------- | ------------------------ | --------------------------------------- |
| Stable                                 | No                       | Yes                                     |
| Random Access Iterator                 | Required                 | Required                                |
| Comparator support                     | Yes                      | Yes                                     |
| Compile-Time support in C++20          | Yes                      | No                                      |
| Compile-Time support in C++26          | Yes                      | Yes                                     |
| Comparison complexity                  | \\(O(N\log N)\\)         | \\(O(N\log N)\\) with sufficient memory |
| Potential temporary memory requirement | Implementation-dependent | Yes                                     |

**Important:** If preserving the relative order of equivalent elements is unnecessary, `std::sort` is generally the more appropriate choice.

However, if the relative order of equivalent elements must be preserved, `std::stable_sort` should be used.

We should not replace the ordinary sorting algorithm with the stable version merely because it now supports `constexpr`.

## **Examining the Feature-Test Macro**

To detect whether the Standard Library supports the new capability, we can use a Feature-Test Macro.

The relevant macro is:

```cpp
__cpp_lib_constexpr_algorithms
```

The value of this macro for the `constexpr` algorithm support introduced in C++20 is:

```cpp
201806L
```

However, in C++26, with the adoption of P2562R1, its value has been increased to:

```cpp
202306L
```

Therefore, we can use this macro to detect support for the new capability:

```cpp
#include <algorithm>
#include <version>

#if defined(__cpp_lib_constexpr_algorithms) && \
    __cpp_lib_constexpr_algorithms >= 202306L

    #define HAS_CONSTEXPR_STABLE_SORT 1

#else

    #define HAS_CONSTEXPR_STABLE_SORT 0

#endif
```

In this example, if the Standard Library supports the updated `constexpr` algorithms feature, `HAS_CONSTEXPR_STABLE_SORT` will be defined as `1`.

**Note:** The value `201806L` indicates support for the `constexpr` algorithms introduced in C++20. By itself, it does not guarantee support for Stable Sorting.

Also, including `<version>` is an appropriate way to access Feature-Test Macros in modern Standard Library implementations.

## **Compiler Support Status**

Support for new standard features does not depend solely on the Compiler version. The version of the Standard Library being used is also important.

For example, one version of Clang may use `libstdc++`, while another may use `libc++`.

Therefore, the Compiler and Standard Library must be checked separately.

According to the C++26 Compiler Support table on cppreference, the reported support status for P2562R1 is as follows:

| Implementation  | Version with Support                            |
| --------------- | ----------------------------------------------- |
| GCC / libstdc++ | GCC 15                                          |
| Clang / libc++  | libc++ 21                                       |
| MSVC STL        | No specific version listed in the support table |
| Apple Clang     | No specific version listed in the support table |

This information concerns Standard Library support and should not be interpreted as full C++26 feature support by the Compiler.

For up-to-date information, consult the following resources:

- [C++26 Compiler Support – cppreference](https://en.cppreference.com/w/cpp/compiler_support/26?utm_source=chatgpt.com)
- [GCC Implementation of P2562R1](https://gcc.gnu.org/?utm_source=chatgpt.com)
- [libc++ Implementation of P2562R1](https://libcxx.llvm.org/?utm_source=chatgpt.com)

## **Important Considerations and Common Mistakes**

### **Incorrectly Assuming an Algorithm Is Stable**

It is important to understand that sorting elements based on a particular member does not necessarily mean that the algorithm is Stable.

For example, if two employees have the same age, `std::sort` does not guarantee that their original relative order will be preserved.

If preserving this order is important, `std::stable_sort` should be used.

### **Assuming constexpr Always Executes at Compile Time**

The presence of `constexpr` does not guarantee that a function will always execute during compilation.

If the function is called in an ordinary Runtime context, it may execute at Runtime.

To require compile-time evaluation, we can use `consteval` or contexts such as initializing a `constexpr` variable.

### **Ignoring Compiler Limitations**

Sorting large datasets during compilation may exceed the compiler's Evaluation Step limits.

Therefore, the size of the data, the number of operations, and Compilation time should all be considered during system design.

### **Using an Incorrect Comparator**

The Comparator must satisfy Strict Weak Ordering.

Using `<=` instead of `<` in a typical ascending-order Comparator can violate this contract.

### **Assuming Support for Parallel Sorting**

This new capability does not make Parallel overloads `constexpr`.

P2562R1 only covers overloads without an Execution Policy.

### **Assuming Reflection Has Been Introduced**

This capability does not directly introduce Reflection features into the language.

However, it can be used to sort Metadata generated through Reflection or other Compile-Time Metadata Generation techniques.

## **Summary**

P2562R1 is one of the practical C++26 improvements that extends Compile-Time Programming capabilities.

Previously, algorithms such as `std::sort` supported Constant Evaluation, but Stable Sorting algorithms did not provide this capability.

With this change, the following algorithms can also be used during Constant Evaluation:

- `std::stable_sort`
- `std::stable_partition`
- `std::inplace_merge`
- Their corresponding Ranges overloads.

The most important benefits of this change include:

- Creating sorted Compile-Time Lookup Tables.
- Sorting Metadata during compilation.
- Reducing unnecessary Runtime operations.
- Preserving the relative order of equivalent elements in generated data.
- Improving consistency across Compile-Time capabilities in the Standard Library.

However, using this capability requires consideration of algorithmic complexity, Constant Evaluation limits, memory requirements, and Compilation time.

Ultimately, P2562R1 is an important step in the evolution of Compile-Time Programming in C++, reducing the gap between the Runtime and Compile-Time capabilities of the Standard Library algorithms.

## **References**

- **WG21 Proposal:** [P2562R1 – constexpr Stable Sorting](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2562r1.pdf?utm_source=chatgpt.com)
- **cppreference:** [std::stable_sort](https://en.cppreference.com/w/cpp/algorithm/stable_sort?utm_source=chatgpt.com)
- **cppreference:** [std::ranges::stable_sort](https://en.cppreference.com/w/cpp/algorithm/ranges/stable_sort?utm_source=chatgpt.com)
- **cppreference:** [std::inplace_merge](https://en.cppreference.com/w/cpp/algorithm/inplace_merge?utm_source=chatgpt.com)
- **cppreference:** [C++26 Compiler Support](https://en.cppreference.com/w/cpp/compiler_support/26?utm_source=chatgpt.com)
- **GCC Implementation:** [libstdc++ implementation of constexpr stable_sort](https://gcc.gnu.org/?utm_source=chatgpt.com)
- **LLVM Implementation:** [libc++ implementation of P2562R1](https://libcxx.llvm.org/?utm_source=chatgpt.com)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>